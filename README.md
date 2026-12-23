# PDFTextExtractor (SamplePDFScanner)

<img src="SamplePDFScanner/Assets/AppIcon.png" width="96" alt="SamplePDFScanner icon: a PDF page whose lines of text are pulled out, with a spark for the language model">

A small .NET 9 console program that pulls the text out of a PDF by asking a local language model. It sends the PDF
to [LM Studio](https://lmstudio.ai)'s OpenAI-style chat endpoint (`http://localhost:1234/v1/chat/completions`) and
prints the model's reply and the token counts.

## Download

Builds for Windows, macOS and Linux (x64 and Arm64 each) are on the repository's
[Releases](https://github.com/Harlock123/PDFTextExtractor/releases) page: `latest` is the newest build of main, and
each `v*` tag is a release. Each download is one self-contained program (no .NET install needed). It's a console
program: run it from a terminal or command prompt.

- **Windows:** unzip `SamplePDFScanner-win-x64.zip` (or `-win-arm64`) and run `SamplePDFScanner.exe file.pdf`.
- **macOS:** `tar -xzf SamplePDFScanner-osx-arm64.tar.gz` (Apple silicon; `-osx-x64` for Intel) and run
  `./SamplePDFScanner file.pdf`. The first time, macOS won't run it because it isn't signed with an Apple developer
  ID: open **System Settings › Privacy & Security**, click **Allow Anyway** next to SamplePDFScanner, and run it
  again. If that option doesn't appear, run `xattr -d com.apple.quarantine SamplePDFScanner` once in the folder
  you unpacked it to.
- **Linux:** `tar -xzf SamplePDFScanner-linux-x64.tar.gz` (or `-linux-arm64`) and run `./SamplePDFScanner file.pdf`.

`SamplePDFScanner --version` (or `-v`) prints the version.

## Using it

Start LM Studio's local server on port 1234 with a model loaded that accepts a PDF sent as an `image_url` data URI.
The program asks for `qwen3-32b`; to use another model, change the name in `SamplePDFScanner/Program.cs`.

```bash
./SamplePDFScanner path/to/file.pdf
```

## Building

Needs the [.NET 9 SDK](https://dotnet.microsoft.com/download/dotnet/9.0) or newer.

```bash
dotnet build SamplePDFScanner.sln -c Release -warnaserror
dotnet run --project SamplePDFScanner -- path/to/file.pdf
```

The release builds are single files (`-p:PublishAot=false -p:PublishSingleFile=true`, see
`.github/workflows/build.yml`); a plain `dotnet publish -r <rid>` makes a native-AOT program instead.
