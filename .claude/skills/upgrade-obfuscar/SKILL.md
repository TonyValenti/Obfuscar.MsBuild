---
name: upgrade-obfuscar
description: Upgrade the bundled Obfuscar NuGet dependency to the latest version and bump every version number in this repo that tracks it (the Obfuscar.MsBuild package version, its release notes, and the Obfuscar.MsBuild PackageReferences in the example/test projects) so they all match. Use whenever the user asks to upgrade/update Obfuscar, bump the Obfuscar version, or get on the latest Obfuscar.
---

# Upgrade Obfuscar

This repo ships `Obfuscar.MsBuild`, a NuGet package that wraps the `Obfuscar`
obfuscator as an MSBuild task. **By convention, the `Obfuscar.MsBuild` package
version is kept identical to the `Obfuscar` version it bundles.** Upgrading
therefore means: find the latest `Obfuscar`, then set every tracking version
number in the repo to that same value.

## Step 1 — Find the latest Obfuscar version

Query the NuGet flat-container index and pick the highest **stable** (non
pre-release) version:

```powershell
$v = (Invoke-RestMethod https://api.nuget.org/v3-flatcontainer/obfuscar/index.json).versions |
     Where-Object { $_ -notmatch '-' } |                 # drop -beta / -rc etc.
     ForEach-Object { [version]$_ } |
     Sort-Object |
     Select-Object -Last 1
$v.ToString()
```

- Only include a pre-release version if the user explicitly asks for one.
- Compare against the version currently in the csproj. If it's already on the
  latest, tell the user there's nothing to do and stop — do not make a no-op
  commit.

Call the chosen value `$NEW` below.

## Step 2 — Update the version numbers

All authoritative versions live in
`src/Obfuscar.MSBuild/Obfuscar.MsBuild.csproj`. Re-read the file first (line
numbers drift); match on the surrounding text, not line numbers. Set all three
to `$NEW`:

1. The package's own version:
   `<Version>$NEW</Version>`
2. The dependency being bundled:
   `<PackageReference Include="Obfuscar" Version="$NEW">`
3. The release notes string:
   `<PackageReleaseNotes>Includes 'Obfuscar' v$NEW in a solution-level NuGet package</PackageReleaseNotes>`

Then update the **self-references** to the `Obfuscar.MsBuild` package in the
projects that consume it at the matching version. Find them with:

```powershell
Select-String -Path (Get-ChildItem -Recurse -Filter *.csproj) `
  -Pattern 'Include="Obfuscar\.MsBuild"\s+Version="'
```

As of writing these are:
- `src/Examples/net5.0/net5.0.csproj`
- `src/Examples/netstandard1.7/netstandard1.7.csproj`
- `src/Examples/netstandard2.1/netstandard2.1.csproj`
- `src/Obfuscar.MsBuild(Tests)/Obfuscar.MsBuild(Tests).csproj`

Set each `Obfuscar.MsBuild` `PackageReference` `Version` to `$NEW`. (Rely on the
grep above in case projects were added or removed.)

### Leave these alone

- **Legacy example projects** `src/Examples/net2.0` and `src/Examples/net4.0`
  use old `packages.config`-style paths (e.g. `packages\Obfuscar.3.0.2\...`,
  `Obfuscar.MsBuild.2.2.38`). They are already out of sync and are not part of
  the release convention. Don't touch them unless the user asks.
- `src/__SHARED/AssemblyInfo.Nuget.g.targets` — its `AssemblyVersion` /
  `FileVersion` / `Version` (e.g. `22.04.16.0968`) is a **date-based assembly
  version**, unrelated to the Obfuscar version. Never change it here.

## Step 3 — Verify

Confirm the bumped `Obfuscar` version actually exists on NuGet (Step 1 already
guarantees this if you took it from the index) and that the solution restores:

```powershell
dotnet restore src/Obfuscar.MSBuild/Obfuscar.MsBuild.csproj
```

If restore fails because the new `Obfuscar` version isn't published yet, revert
and tell the user.

## Step 4 — Report, don't auto-release

Summarize exactly which versions changed and from/to what. **Do not commit, tag,
or publish** unless the user asks — releasing is a separate, deliberate step.

If the user does want to release afterward, the flow is: commit, push, then
create and push a git tag named `$NEW` (e.g. `git tag $NEW; git push origin
$NEW`). The `.github/workflows/publish.yml` workflow triggers on a pushed
`*.*.*` tag and publishes that version to NuGet via Trusted Publishing.

### Known downstream gotcha (mention it)

A consumer with a floor reference like `Version="2.5.3"` resolves to the
*lowest listed* version ≥ that floor. Publishing a new high version does **not**
move those consumers off an older listed version — the older one has to be
**unlisted** on nuget.org for the floor to roll forward. Flag this if the user
is upgrading to escape a broken earlier release.
