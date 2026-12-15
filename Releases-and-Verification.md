# Releases and Verification

Every release is built by GitHub Actions from a tagged commit, on GitHub's own Windows, Linux
and macOS machines, and the files you download are exactly the files that run built. Nothing is built or
changed by hand. Three things let you check that.

## 1. Hashes

Each release has a `SHA256SUMS.txt`, and its notes list the SHA-256 of every file. Check a download:

```bash
sha256sum --ignore-missing -c SHA256SUMS.txt       # Linux, or Git Bash on Windows
shasum -a 256 --ignore-missing -c SHA256SUMS.txt   # macOS
```

```powershell
Get-FileHash .\pex-<version>.zip           # PowerShell: compare with the list
```

Files from Nexus Mods are the same zips: check them against the same list.

## 2. Build provenance

Each file carries a signed attestation saying which repository, commit and workflow run built it.
With the GitHub CLI:

```bash
gh attestation verify pex.exe -R cecell/skqe-papyrus-tools
gh attestation verify pex-<version>-linux-x64.zip -R cecell/skqe-papyrus-tools
```

## 3. VirusTotal

The release workflow sends every file to VirusTotal and puts the results, with links to the full
reports, in the release notes on GitHub.

pex isn't code-signed (on a Mac, see [[macOS]] for what that means), and unsigned tools sometimes draw a detection from one engine's
machine-learning model (names ending in `!ml`). Those are guesses about the file's shape, not a
match with known malware. If your antivirus flags pex:

- compare the file's hash with the release notes, so you know it is the file that was built;
- look at the VirusTotal report linked there;
- report it to your antivirus vendor as a false positive. Microsoft's form is the
  [WDSI file submission](https://www.microsoft.com/wdsi/filesubmission).

## Where releases go

- [GitHub releases](https://github.com/cecell/skqe-papyrus-tools/releases): the zip for
  Windows; a zip and a tar.gz each for Linux x64, Linux ARM64 and macOS; the bare `pex.exe` and `pex` (Linux x64), `SHA256SUMS.txt`, and the notes.
- [Nexus Mods](https://www.nexusmods.com/skyrimspecialedition/mods/198554): the Windows zip as the main
  file, the Linux x64, Linux ARM64 and macOS zips as files of their own, and a changelog per version.

## Versions

The version is in `pex --version`. Each release's notes (`release_notes/<version>.md` in the
repository) say what changed in plain words.
