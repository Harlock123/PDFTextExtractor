# AGENTS.md

Notes for anyone, human or AI agent, changing this code. `README.md` covers downloading and using it.

## What this is

SamplePDFScanner, a small C# console program on .NET 9 that pulls the text out of a PDF by asking a local
language model. It reads the PDF, encodes it as Base64, and sends it to LM Studio's OpenAI-style chat endpoint
(`http://localhost:1234/v1/chat/completions`). It then prints the model's reply and the token counts.

## Commands

```bash
dotnet build SamplePDFScanner.sln -c Release -warnaserror           # no global.json: any .NET 9 or later SDK
dotnet run --project SamplePDFScanner -- path/to/file.pdf          # needs LM Studio running on localhost:1234
```

The only argument is the path to a `.pdf` file (or `--version` / `-v`, which prints `SamplePDFScanner <version>`
and exits). There are no tests.

## Layout

- `SamplePDFScanner/Program.cs`: everything.
  - `RequestPayload`, `Message`, `ContentItem` and `ImageUrl` model the chat request; `ApiResponse`, `Choice`,
    `ResponseMessage` and `Usage` model the reply. All use `System.Text.Json` with explicit `JsonPropertyName`s.
  - `ChatJsonContext` is the source-generated `System.Text.Json` context for both (camelCase policy).
  - `Program.Main` checks the argument; `ExtractTextFromPdf` builds the request, posts it and returns the text.
- `SamplePDFScanner/SamplePDFScanner.csproj`: `net9.0`, nullable and implicit usings on, `PublishAot` and
  `InvariantGlobalization` set, `<Version>` (the one place the version lives) and `ApplicationIcon`.
- `SamplePDFScanner/Assets/`: the icon (see below).
- `.github/workflows/build.yml`: CI (see below); `packaging/release-install.md` starts each tagged release's notes.
- `SamplePDFScanner/bin/` and `obj/`: build output from an early commit, still tracked in git. A build rewrites
  these files; don't commit the changes.
- `.idea/`: Rider settings.

## Rules that keep it working

- **The endpoint and model are constants.** `LM_STUDIO_URL` and the model name (`qwen3-32b`) are hard-coded in
  `Program.cs`. The model must be one loaded in LM Studio, and it must accept a PDF sent as an `image_url` data
  URI.
- **Keep the JSON names.** The `JsonPropertyName` attributes match the OpenAI chat format (`max_tokens`,
  `image_url`, `finish_reason`); renaming the C# properties is safe, changing the attributes is not.
- **AOT.** `PublishAot` is on, so serialization goes through the source-generated `ChatJsonContext`, never
  reflection: a new JSON type needs a `[JsonSerializable]` line there. `dotnet build -warnaserror` fails on any
  trim/AOT warning, and CI checks a native-AOT publish starts.
- **The icon.** `Assets/AppIcon.svg` (and `AppIcon-small.svg`, a pixel-grid version for 24 px and under) is the
  source; `Assets/make-icons.sh` renders `AppIcon.ico` (embedded in the .exe), `AppIcon.png` and `AppIcon.icns`.
  Change the SVGs, run the script, look at the results at 16 and 32 px, and commit what it writes.
- **One file per download.** Releases are self-contained single files (`-p:PublishAot=false -p:PublishSingleFile=true`
  with `IncludeNativeLibrariesForSelfExtract` and `IncludeAllContentForSelfExtract`); CI fails if the publish
  folder holds anything but the program, and checks `--version` on linux-x64 and osx-arm64.
- **Encoding.** `Program.cs` and the `.csproj` are UTF-8 with a byte-order mark; keep them that way.

## Making a change

- Build, then run it against a real PDF with LM Studio running, and read the output.
- CI (`.github/workflows/build.yml`) builds with warnings as errors, publishes Windows, Linux and macOS (x64 and
  Arm64; macOS on a macos-15 runner, ad hoc signed), keeps a rolling `latest` pre-release from main, and makes a
  release on each `v*` tag. To release, bump `<Version>`, push, and tag `vX.Y.Z` once CI passes.
- Never commit sample PDFs that hold personal or health information.
