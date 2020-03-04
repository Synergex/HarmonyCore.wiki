# Updating to Harmony Core

* [Updating to Harmony Core 1.1.97](#updating-to-harmony-core-1197-net-core-31) (.NET Core 3.1)

## Updating to Harmony Core 1.1.97 (.NET Core 3.1)

The process for updating an existing Harmony Core development solution to the latest version of Harmony Core generally involves five steps:

1. Update your NuGet Package References
   * Harmony Core packages
   * Synergy packages
   * Other packages

2. Update the Synergy/DE Build package version in the repository project.

3. Extract and install the latest CodeGen templates.

4. Download ann install the [latest version of CodeGen](https://github.com/Synergex/CodeGen/releases)

5. Re-generate your code.
