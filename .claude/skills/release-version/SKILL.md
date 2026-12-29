---
name: release-version
description: Release a new version of the Obfuscar.MsBuild NuGet package. Sets the package version, commits, and pushes a matching git tag, which triggers the GitHub Actions publish workflow to pack and push to NuGet.org via Trusted Publishing. Use whenever the user asks to release, publish, ship, or cut a new version / tag.
---

# Release a new version

This repo publishes `Obfuscar.MsBuild` to NuGet.org through the GitHub Actions
workflow at `.github/workflows/publish.yml`. **A release is caused by pushing a
semver-shaped git tag** (`*.*.*` or `v*.*.*`). The tag name becomes the package
version (a leading `v` is stripped). The workflow authenticates to NuGet via
Trusted Publishing (OIDC — no stored API key) and runs `dotnet nuget push
--skip-duplicate`.

Pushing commits alone does **not** release anything — only the tag does.

## Step 0 — Decide the version

Ask the user for the version if they didn't give one. It must be a **new,
higher** version than anything already published — NuGet rejects a duplicate
(`--skip-duplicate` means the run won't fail, but it also won't republish, so a
reused number silently does nothing).

Confirm it isn't already taken:

```powershell
(Invoke-RestMethod https://api.nuget.org/v3-flatcontainer/obfuscar.msbuild/index.json).versions
```

Call the chosen value `$VER` below. Do not use a tag that already exists
(`git tag --list $VER` must be empty); never move or force-push an existing tag —
pick the next number instead.

## Step 1 — Sync the csproj version

The tag drives the version on release, but keep the csproj in step so a manual
`workflow_dispatch` run doesn't publish something stale. In
`src/Obfuscar.MSBuild/Obfuscar.MsBuild.csproj` set:

- `<Version>$VER</Version>`

> Note: if the user is releasing *because* they upgraded Obfuscar, the version
> normally equals the bundled Obfuscar version — see the `upgrade-obfuscar`
> skill, which bumps `<Version>`, the release notes, and the `Obfuscar`
> dependency together. Don't duplicate that work here; just release what's
> committed.

## Step 2 — Commit and push

```powershell
git add -A
git commit -m "Release $VER"
git push
```

End the commit message with the attribution line the session requires, if any.

## Step 3 — Tag and push the tag (this is the release)

```powershell
git tag $VER
git push origin $VER
```

## Step 4 — Confirm the workflow started and watch it

```powershell
gh run list --workflow=publish.yml --limit 3
gh run watch <run-id>
```

Report success or failure with the actual result. On failure, read the failing
step's log (`gh run view <run-id> --log-failed`) and diagnose — common causes
seen before:
- **Restore fails**: the bundled `Obfuscar` version isn't published yet.
- **OIDC `login` 401 "No matching trust policy"**: the NuGet Trusted Publishing
  policy doesn't match the repo (owner/name/workflow/branch). If the GitHub repo
  was renamed, the policy must be updated/recreated on nuget.org by the user.
- **Push step can't find the `.nupkg`**: glob didn't expand; the step resolves
  the file explicitly with `Get-ChildItem`.

The user performs anything requiring their credentials (nuget.org policy edits,
`gh auth login`). Never enter API keys yourself.

## Step 5 — Wait for it to go live, then refresh the local cache

After a green workflow run there's a short **indexing lag** before NuGet.org
actually serves the new version (a 404 right after the run is normal). Poll the
flat-container package URL until the `.nupkg` is retrievable, then clear the
local NuGet cache so the user can restore it immediately without waiting out the
cached "not found" response.

```powershell
$pkg = 'obfuscar.msbuild'                       # lowercase package id
$url = "https://api.nuget.org/v3-flatcontainer/$pkg/$VER/$pkg.$VER.nupkg"
$deadline = (Get-Date).AddMinutes(20)
$live = $false
do {
    try { $live = (Invoke-WebRequest -Method Head -Uri $url -UseBasicParsing -ErrorAction Stop).StatusCode -eq 200 }
    catch { $live = $false }
    if (-not $live) {
        if ((Get-Date) -ge $deadline) { break }
        Start-Sleep -Seconds 20
    }
} while (-not $live)

if ($live) {
    "$pkg $VER is live on NuGet.org."
    dotnet nuget locals http-cache --clear     # drop cached index responses so the new version is seen at once
} else {
    "Still not live after 20 min — publish succeeded; this is just indexing lag. Check again later."
}
```

- Run the poll loop in the background (it can take several minutes) rather than
  blocking; report when it goes live.
- Clear **only** `http-cache` (`dotnet nuget locals http-cache --clear`). That's
  the cache holding the index/registration responses that otherwise hide a
  brand-new version, so it's all that's needed to see the release. Do **not** use
  `locals all --clear` — that also wipes the global-packages folder and forces a
  needless re-download of every package on the next restore.
- If it doesn't appear within the timeout, don't treat it as a failure — the
  push already succeeded; it's indexing lag. Tell the user it will show up
  shortly.

## Step 6 — Downstream note

- **Floor-resolution gotcha**: a consumer referencing `Version="X"` resolves to
  the *lowest listed* version ≥ X. Publishing a higher version does not move
  consumers off an older listed version — the older one must be **unlisted** on
  nuget.org. Flag this if the release is meant to fix a broken earlier version;
  offer to help the user unlist the bad one.

## Guardrails

- Only release when the user asks. Releasing is outward-facing and effectively
  irreversible (you can unlist but not delete), so confirm the version before
  pushing the tag.
- Never merge, and never publish from your own machine — publishing goes through
  the workflow, not a local `dotnet nuget push`.
