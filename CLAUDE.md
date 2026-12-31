# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Part of Eric Zimmerman's DFIR tool suite: User Access Logging (UAL, `C:\Windows\System32\LogFiles\Sum`) on Windows Server.

- **`SumData`** (`netstandard2.0`, LangVersion 10): the library, on NuGet as `SumData` (no other repository uses it). ManagedEsent calls Windows' `esent.dll`, so it only runs on Windows.
  - `new Sum(directory)` reads only that folder (subfolders: `Sum.FindDatabaseDirectories(dir[, unreadable])`): `SystemIdentity.mdb` (`SYSTEM_IDENTITY`, `ROLE_IDS`, `CHAINED_DATABASES`), `Current.mdb`, the chained (yearly, `{GUID}.mdb`) databases it lists, and any other `.mdb` in the folder (a yearly database it doesn't list, or no SystemIdentity.mdb). Throws only for a missing directory or when neither SystemIdentity.mdb nor Current.mdb is there.
  - **`EseWorkspace`** (internal): every database is read from a copy in `<temp>\SumData-<guid>`, never in place (`<temp>`: the system's temp folder for `new Sum(directory)`, the 2026.10 API, unchanged, or the folder given to `new Sum(directory, tempDirectory)`; SumECmd passes `--temp`, or by default `Temp` next to SumECmd (`TempFolder.cs`, the same file as in AmcacheParser, WxTCmd, SQLECmd and SrumECmd; Eric, 2026-10-20: nothing in the user's %TEMP%), created when needed and removed when empty, and stops with exit code 1 if it can't be written to (no fallback: the user gives `--temp`)) (ESE writes its checkpoint, logs and temp files in the folders it is given, replays logs into databases and attaches read-write; the old code did all of that in the evidence folder). The `Svc*` `.log`/`.chk`/`.jrs` files are copied too and replayed (`Recovery`, `AlternateDatabaseRecoveryDirectory` = the copies, `JET_bitReplayIgnoreMissingDB` = 0x4); if that fails, ESE runs without recovery. A copy that still won't attach is repaired once with `esentutl.exe /p` (there is no API for it), and that is reported in `Warnings`. The folder is deleted at the end.
    - The repair (`esentutl /p`) is stopped after 1 minute without CPU use or file changes, or after 5 minutes (`WaitWhileActive`, Issues #270; it was 30 minutes). Keep the start message at Information: a silent repair looks like a hang.
  - Problems go to `ParseErrors` (a database, table or row that could not be read: the rest is kept), `FailedDatabases` (missing or could not be opened) and `Warnings` (logs not replayed, repaired copies). Every row is read on its own; column ids are looked up once per table (`GetColumnDictionary`); a missing column gives null/defaults. FILETIMEs out of range are `DateTimeOffset.MinValue` plus a `ParseErrors` entry.
  - Types as in the schema: `TotalAccesses` UInt32 (clamped to `int.MaxValue` with an error, as `ClientEntry.TotalAccesses` is an int), `Day1..Day366` and `OSBuildNumber` UInt16 (they were read as Int16: counts over 32,767 were negative).
  - **Years**: `CHAINED_DATABASES.Year` for the yearly databases; `Current.mdb` has none, so `ChainedDatabase.Year` comes from its data (the latest client access, role access or DNS time), else the newest chained year + 1, else the file's last write year. `YearSource` says which. (It was `DateTime.Now.Year`.)
  - `SystemIdentInfo`: the first four properties are the original CSV columns; the rest of `SYSTEM_IDENTITY` (host, domain, hardware, serials, time zone, ...) was added after them in 2026.10.0. Text is NUL padded in the database and trimmed.
- **`SumECmd`** (`net472;net10.0`): `-d` (required; from 2026.11 searched recursively, Issues #265 / PR #12 by reece394: `Sum.FindDatabaseDirectories` gives every folder with a SystemIdentity.mdb or Current.mdb, each is read with its own `new Sum(folder, temp)`, and all go into **one set of CSVs**, one run time; every row type has `SourceDirectory`, set by the library, as its last column; an unreadable folder is reported and gives 1, the rest is exported), `--csv` (required), `--wd` (day detail CSV), `--dt`, `--temp` (where the copies are made, see `EseWorkspace`), `--co` (Issues #259, on by default, `--co false` turns it off: the console messages also go to `<timestamp>_SumECmd_<version>_ConsoleLog.txt` in `--csv`, the same UTC timestamp as the CSVs, `ConsoleLog.cs`, template `[HH:mm:ss.fff LVL] {Message:l}`). Seven CSVs named `<timestamp>_SumECmd_{SUMMARY|DETAIL}_<name>_Output.csv`; their column order must not change (Timeline Explorer's plugins match the headers), new columns go at the end. The columns are listed in `SumCsv` (`SumECmd/CsvRecordWriters.cs`: CsvHelper 34 record writers, since SumData's properties are mostly get-only and the library has no CsvHelper attributes), so a new SumData property needs a column there; `CsvOutput.Options` keeps CsvHelper 33's bytes (True/False, quotes only for a comma, quote, CR/LF or a leading/trailing space, UTF-8 with a BOM). `Main` returns the exit code (Eric's rule, 2026-10-22: 1 only when the tool fails): 1 for invalid arguments, a missing `-d` folder, a database that can't be read (access denied, locked, IO errors) or an export that failed; databases that are missing from `-d` or damaged are reported and give 0. Non-Windows exits with 1.

Input may be corrupt or hostile: keep what can be read and report the rest.

## Commands

The SDK is pinned in `global.json` (.NET 10). Tests use NUnit 5 + FluentAssertions 7 (pinned to `[7.2.2,8.0.0)`, since 8.x requires a commercial license). Windows only.

```bash
dotnet build -c Release                       # Sum.slnx
dotnet test -c Release                        # all tests (CI: windows-latest)
dotnet pack -c Release                        # SumData package
```

## Tests (`SumTest`, net10.0)

- `UalBuilder` creates UAL databases with ManagedEsent, with the column names and types of real ones (Server 2012 R2). A "dirty" database is ended with `JET_bitTermDirty` (0x8; `TermGrbit.Abrupt` still shut it down cleanly), leaving `Svc*.log` next to it.
- `SumTests`: every table, the day dates and years, unsigned values, bad values in a row, a folder that must not change (read-only files), replay from logs (no repair), repair without logs, a database that can't be opened, no SystemIdentity.mdb, no temp folders left. `WriteSyntheticFolders` (`[Explicit]`) writes the test folders to `SUM_SYNTHETIC` for comparing versions.
- `SampleTests`: the DFIR Artifact Museum's `Windows/SUM/Win2012R2/StolenSzechuan` (MIT), from `SUM_SAMPLES` or `Corpus/SUM` in a parent folder (`D:\Corpus\SUM` here); skipped without it. Expected values come from libesedb. Never copy sample or corpus files into the repo.
- `CliTests`: `SumECmd.dll` as a process: CSV headers and rows, exit codes.
- Validation of a change: old vs new SumECmd on copies of the sample and of the synthetic folders, CSVs compared row by row.

## Versioning and release

- **Library:** MinVer sets the version from the git tag (bare tags like `2026.10.0`); there is no `<Version>` in its csproj. To release: push to `master`, then `git tag <ver> && git push origin <ver> && gh release create <ver> --verify-tag --generate-notes`. `.github/workflows/publish.yml` (GuidMapping's, with `run_test` on `windows-latest`) pushes to NuGet with trusted publishing (`NUGET_USER` repo variable).
- **CLI:** `<Version>` in `SumECmd/SumECmd.csproj`, bumped by hand; the user builds, signs and releases it.
- Release builds are staged, signed and zipped by `Build-ZimmermanTools.ps1` in the get-zimmermantools repository (cloned next to this one). Its program table says what goes in this tool's download zip (the files taken from the build, folders copied from the repositories, files kept from the current release zip); a new output file, a content folder or a change in how the tool is built (single file, another framework) needs that entry updated.
- pdbs are embedded in the assemblies (`DebugType embedded`, `EmbedUntrackedSources`) and Release builds set `ContinuousIntegrationBuild` (source paths `/_/...`), both in `Directory.Build.props`: stack traces and Exceptionless reports have file and line numbers, and no .pdb file ships. Don't add `DebugType` (or `DebugSymbols`, `IncludeSymbols`, snupkg) to project files.
