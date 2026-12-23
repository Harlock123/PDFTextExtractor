<!-- The start of every tagged release's notes (build.yml prepends it to GitHub's generated changelog). -->
## Installing

Each download is one self-contained program (no .NET install needed), with the README. It's a console program:
run it from a terminal or command prompt with the path to a PDF. It needs [LM Studio](https://lmstudio.ai) running
on `localhost:1234` with a model loaded that accepts a PDF (the model name is set in `Program.cs`).

- **Windows** (x64, Arm64): unzip `SamplePDFScanner-win-*.zip` and run `SamplePDFScanner.exe file.pdf`.
- **macOS** (Apple silicon `osx-arm64`, Intel `osx-x64`): `tar -xzf SamplePDFScanner-osx-arm64.tar.gz` and run
  `./SamplePDFScanner file.pdf`. The first time, macOS won't run it because it isn't signed with an Apple developer
  ID: open **System Settings › Privacy & Security**, click **Allow Anyway** next to SamplePDFScanner, and run it
  again. If that option doesn't appear, run `xattr -d com.apple.quarantine SamplePDFScanner` once in the folder you
  unpacked it to.
- **Linux** (x64, Arm64): `tar -xzf SamplePDFScanner-linux-x64.tar.gz` and run `./SamplePDFScanner file.pdf`.

`SamplePDFScanner` with no arguments prints its usage, and `--version` prints the version.
