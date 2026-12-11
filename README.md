# SynthVisa AI marking check (GitHub Action)

Fails your build when generated images ship without machine-readable AI marking (C2PA Content Credentials that declare AI generation), the kind of marking Article 50(2) of the EU AI Act asks generative-AI providers for.

```yaml
name: AI marking
on: [pull_request]
jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      # Generate a few sample images with your real pipeline here, then:
      - uses: synthvisa/ai-marking-check@v0
        with:
          path: ./generated-samples
```

| Input | Default | Meaning |
|---|---|---|
| `path` | (required) | Folder of images, checked recursively |
| `fail-on-unmarked` | `true` | Fail when any image is unmarked or has invalid Content Credentials |
| `detect` | `false` | Also check the SynthVisa invisible watermark. Sends images to `https://api.synthvisa.com`; nothing is stored |
| `version` | `0.2.0` | Version of [`@synthvisa/check`](https://www.npmjs.com/package/@synthvisa/check) to run |

Outputs: `marked`, `not-marked`, `invalid`. A table of results is added to the job summary.

Runs the open-source [`@synthvisa/check`](https://www.npmjs.com/package/@synthvisa/check) CLI (MIT). Results are technical indicators, not legal advice and not proof of origin.

Made by [SynthVisa](https://synthvisa.com).
