# flet build app.zip repro

Minimal reproduction: desktop `flet build` on flet `0.86.0.dev1` fails at
Flutter asset bundling with:

```
No file or variants found for asset: app/app.zip.
```

The released `flet-build-template.zip` declares `app/app.zip` assets
unconditionally (a comment-stripping YAML rewrite in the release pipeline
removes the cookiecutter conditional that gates them to web builds), while
serious_python 4.x no longer produces `app.zip` on native platforms.

## Reproduce

```sh
pip install "flet[cli]==0.86.0.dev1"
flet build macos   # or: flet build windows
```

The CI workflow in this repo (`.github/workflows/repro.yml`) runs exactly
that on a GitHub-hosted macOS runner; see the Actions tab for a failing run.

The app itself (`main.py`) is a one-line hello world; app code is irrelevant
to the failure.
