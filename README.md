# YuE2 INT8 / BF16 listening comparison

> Static GitHub Pages project. Live URL: **https://github.sglang-yue2.amd.io/**

40.96 s standard requests (`--tokens 1024 --abc 128 --frames 1024`, seed 831001, `cot=full`),
plus one 2048-token ODE32 run. Each 40 s track has a full mix, a pure instrumental intro when present,
and an isolated vocal stem (Demucs `htdemucs`).

## Results

| track | model | ODE | total | AR / NAR / VAE | audio | RMS / peak | vocal onset | intro | vocal | full | notes |
|---|---|---:|---:|---|---:|---:|---:|---|---|---|---|
| bf16_ode2_1024 | BF16 exact | 2 | **70.38s** | 63.93 / 2.02 / 4.42 | 40.96s | 3339 / 32283 | 11.21s | [intro](audio/bf16_ode2_1024_intro.mp3) | [vocal](audio/bf16_ode2_1024_vocal.mp3) | [full](audio/bf16_ode2_1024_full.mp3) | 40.96 s request; BF16 baseline. |
| int8_ode2_1024 | INT8 H128 | 2 | **46.96s** | 43.99 / 1.04 / 1.92 | 40.96s | 2511 / 13830 | 0.18s | — | [vocal](audio/int8_ode2_1024_vocal.mp3) | [full](audio/int8_ode2_1024_full.mp3) | 40.96 s request; INT8 H128. |
| bf16_ode32_1024 | BF16 exact | 32 | **80.29s** | 62.83 / 15.54 / 1.91 | 40.96s | 3087 / 28239 | 0.00s | — | [vocal](audio/bf16_ode32_1024_vocal.mp3) | [full](audio/bf16_ode32_1024_full.mp3) | 40.96 s request; BF16 ODE32. |
| int8_ode32_1024 | INT8 H128 | 32 | **65.79s** | 45.21 / 16.16 / 4.41 | 40.96s | 3310 / 29751 | 9.81s | [intro](audio/int8_ode32_1024_intro.mp3) | [vocal](audio/int8_ode32_1024_vocal.mp3) | [full](audio/int8_ode32_1024_full.mp3) | 40.96 s request; INT8 ODE32, second run. |
| int8_ode32_1024_run1 | INT8 H128 | 32 | **61.12s** | 43.93 / 15.29 / 1.89 | 40.96s | 2540 / 13811 | 0.17s | — | [vocal](audio/int8_ode32_1024_run1_vocal.mp3) | [full](audio/int8_ode32_1024_run1_full.mp3) | Same request as above, first run: shows run-to-run variance. |
| int8_ode32_2048 | INT8 H128 | 32 | **89.59s** | 61.95 / 21.08 / 6.56 | 59.00s | 2889 / 28433 | 9.81s | [intro](audio/int8_ode32_2048_intro.mp3) | [vocal](audio/int8_ode32_2048_vocal.mp3) | [full](audio/int8_ode32_2048_full.mp3) | 2048-token request; stopped at 59.00 s instead of the expected ~68-82 s (early EOS). |

## What RMS and peak mean

- **RMS** is the root-mean-square amplitude in int16 units. It approximates average loudness.
- **peak** is the maximum absolute sample. 32767 is full scale; a 32k peak is near full scale, while 14k has more headroom.
  Neither metric is a quality score; listen to the files.
- **中文：** `total` 是服务端 `inference_time_s`；AR/NAR/VAE 是分段时间。`RMS` 是均方根振幅，
  越大整体越响；`peak` 是最大绝对采样值，32767 为满幅。两者都不是音质评分。

## Read the timing

`total` is the server `inference_time_s`; AR/NAR/VAE are the stage timings from the server log.
These are warm-server runs. The first request after a restart can be slower; the two INT8 ODE32 rows
show the observed run-to-run variance (including different vocal onsets).

## Known caveats

- The 2048-token ODE32 INT8 run stopped at **59.00 s** instead of the expected ~68–82 s (early EOS).
- INT8 ODE32 `warm2` has a 9.81 s instrumental intro, while `run1` starts vocals at ~0.17 s with the same seed.
- `cot=off` is omitted: BF16 and INT8 `cot=off` outputs were byte-identical, so they are not a precision comparison.
- Demucs separation and the onset detector are approximate; vocal/intro clips are for listening, not a formal stem benchmark.

## Files

- `index.html` — interactive page with players and intro comparison.
- `manifest.json` — exact generation-time / audio / clip metadata.
- `audio/*.mp3` — 128 kbps listening copies; original 48 kHz WAVs are kept outside the repository.
- `CNAME` — custom domain `github.sglang-yue2.amd.io`.
- `.nojekyll` — serve the static files without Jekyll.
- `.github/workflows/pages.yml` — GitHub Actions Pages deployment.

## Local preview

```bash
cd AMD-sglang-yue2
python3 -m http.server 8000
# open http://localhost:8000/
```

## Reproduce the audio

The source WAVs are intentionally not committed. On the benchmark host:

```bash
cd /path/to/sglang-dev
bash test_yue2.sh --tokens 1024 --abc 128 --frames 1024 --ode 2  --name int8_std_ode2_1024_warm2
bash test_yue2.sh --tokens 1024 --abc 128 --frames 1024 --ode 32 --name int8_std_ode32_1024_warm2
# BF16: kill the server, then USE_INT8=0 bash start_yue2.sh; repeat with --ode 2/32
# ODE32 long test: --tokens 2048 --ode 32
```

## Deploy to GitHub Pages

Create a repository, for example `AMD-sglang-yue2`, and push this directory to `main`:

```bash
git init -b main
git add .
git commit -m "docs: add YuE2 listening comparison"
git remote add origin git@github.com:<GITHUB_OWNER>/AMD-sglang-yue2.git
git push -u origin main
```

### Option A: GitHub Actions (included)

1. Repository **Settings → Pages → Build and deployment → Source: GitHub Actions**.
2. Push to `main`; `.github/workflows/pages.yml` stages `index.html`, `README.md`, `manifest.json`,
   `audio/`, `CNAME`, and `.nojekyll`, then deploys.
3. **Settings → Pages → Custom domain** = `github.sglang-yue2.amd.io`.
4. Enable **Enforce HTTPS** after GitHub issues the certificate.

### Option B: Deploy from a branch

1. **Settings → Pages → Source: Deploy from a branch**.
2. Branch `main`, folder `/ (root)`.
3. `.nojekyll` keeps the static files intact.

### Custom domain DNS

The `CNAME` file already contains:

```text
github.sglang-yue2.amd.io
```

Create a DNS record at the `sglang-yue2.amd.io` zone:

```text
Type:  CNAME
Name:  github
Value: <GITHUB_OWNER>.github.io
```

Use the Pages hostname for the account or organization that owns the repository, e.g.
`<org>.github.io`. Do not add `https://` to the CNAME value. After DNS resolves, set the custom
domain in Pages and enable HTTPS.

Audio uses relative paths (`audio/*.mp3`), so it works both on the default
`<owner>.github.io/AMD-sglang-yue2/` URL and on the custom domain.
