# runtime-csharp

A Cojudge runtime plugin: run C# locally without Docker, using the official
.NET 10 SDK from [Microsoft](https://dotnet.microsoft.com/download/dotnet/10.0).

```bash
cojudge plugin install cojudge/runtime-csharp
```

Checking answers on problems also needs the grader (`cojudge/runtime-java`),
which is installed alongside. The Playground works without it. Requires
Cojudge 0.14.11 or newer.

The SDK is downloaded at install time from `builds.dotnet.microsoft.com`
(pinned, sha256-verified); this repo only holds the manifest. Install runs a
one-time warm-up build so the first run is fast. Runs never download
anything: each build uses a `nuget.config` with no package sources (the
targeting packs ship with the SDK), and telemetry is off. Code is compiled
with `LangVersion` 12, the C# version of the .NET 8 Docker image.

.NET is distributed under the [MIT License](https://github.com/dotnet/sdk/blob/main/LICENSE.TXT).
