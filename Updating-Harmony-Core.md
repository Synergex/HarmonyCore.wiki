# Updating to Harmony Core

* [Updating to Harmony Core 1.1.97](#updating-to-harmony-core-1197-net-core-31) (.NET Core 3.1)

## Updating to Harmony Core 1.1.97 (.NET Core 3.1)

The update process involves six steps:

1. Update your NuGet package references
   * Harmony Core packages
   * Synergy packages
   * Other packages

2. Update the Synergy/DE Build package version in the repository project.

3. Extract and install the latest CodeGen templates.

4. Download ann install the [latest version of CodeGen](https://github.com/Synergex/CodeGen/releases)

   It's always a good idea to keep CodeGen up to date, but new Harmony Core versions frequently require the latest version of CodeGen that is available at the time of release.

5. Re-generate your code.

   The final step of the process is to re-generate your code.

6. Update your Harmony Core project templates.

   Each Harmony Core release also includes updated project templates that go along with that release. 
