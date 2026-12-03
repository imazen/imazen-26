> **This repository is the canonical home of the imazen-26 corpus** — provenance
> manifests, the canonical train/validate/test split, the variant-set registry, and
> generation tooling. **Image bytes are not in git on canonical branches**: they are
> served from public R2 (see [`ACCESS.md`](ACCESS.md)); local checkouts may sync them
> into the class folders (gitignored). Derived render sets live on `variant/*`
> branches in Git LFS, with the objects served from R2 rather than GitHub — see
> [Variant branches](#variant-branches).
> Moved out of `imazen/codec-corpus` on 2026-08-23 so the
> corpus versions as one unit (git tags cover corpus + splits + registry together).
> Predecessor record: codec-corpus PR #12.

# <img src="https://raw.githubusercontent.com/imazen/imazen-26/main/assets/icon.svg" width="32" height="32" align="absmiddle" alt=""> imazen-26

<!-- crates.io:skip-start -->
[![CI](https://img.shields.io/github/actions/workflow/status/imazen/imazen-26/corpus-guard.yml?branch=main&style=flat-square&label=CI)](https://github.com/imazen/imazen-26/actions/workflows/corpus-guard.yml)
<!-- crates.io:skip-end -->

<a href="#license--support">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://www.imazen.io/badges/imazen-26-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://www.imazen.io/badges/imazen-26-light.svg">
    <img alt="Imazen-Supported imazen-26 spec plate" src="https://www.imazen.io/badges/imazen-26.svg">
  </picture>
</a>

A test corpus for image codecs and processing — **2,115 images, 5.1 GB** across 21
categories. Deliberately diverse: real photographs, stock photography, artwork
reproductions, born-digital government documents, document/manuscript scans, synthetic
charts and line patterns, UI screenshots, and AI-generated graphics. It spans the hard
cases that codecs trip on — photographic noise, hard-edged vector graphics, bilevel
scan texture, dense text, and large flat regions.

The public v4 export is available as [originals](https://github.com/imazen/imazen-26-originals),
[JXL in source colour](https://github.com/imazen/imazen-26-jxl-p3),
[JXL in sRGB](https://github.com/imazen/imazen-26-jxl-srgb) and
[XL](https://github.com/imazen/imazen-xl-26). Each repository has decoding instructions
and `train`, `validate` and `test` branches. See the [access index](ACCESS.md#public-v4-export)
for membership and holdout guidance.

Every file follows one naming convention (lowercase throughout):

```
<NNNN>_<category>_<descriptor>[_<keyinfo>...]_<WxH>.<ext>
```

`NNNN` is a unique id from the folder's block; `descriptor` carries the description and
attribution; `keyinfo` holds page/variant/camera/iso (f-stops written `f1p8`, no dot).

## Folders

| Folder | n | Size | Format | Dims (MP) | Source | License | Contents |
|---|--:|--:|---|---|---|---|---|
| `1000-lilith-photos-general` | 72 | 0.26 GB | jpg/heic | 6.9–12.2 | lilith (own) | PD-own | Everyday photographs (phones: Note9…S25U, iPhones), mixed subjects |
| `1200-lilith-interiors` | 49 | 0.19 GB | jpg/heic/png | 3.0–12.2 | lilith (own) | PD-own | Interior & architecture photos |
| `1400-lilith-nature` | 157 | 0.73 GB | heic/jpg/png/dng | 1.6–124 | lilith (own) | PD-own | Landscape/nature; incl. HEIC + 3 DNG raws + panoramas |
| `1600-lilith-food` | 41 | 0.12 GB | jpg/heic | 7.4–24.5 | lilith (own) | PD-own | Food & plated dishes |
| `2000-unsplash-people` | 28 | 0.08 GB | jpg | 6.0–32.7 | Unsplash | Unsplash-License | Stock portraits / people |
| `2200-unsplash-renders` | 13 | 0.04 GB | jpg | 5.8–99 | Unsplash | Unsplash-License | Abstract / 3D renders |
| `2400-unsplash-textures` | 10 | 0.09 GB | jpg | 5.6–102 | Unsplash | Unsplash-License | Surfaces / textures |
| `3000-art-institute-of-chicago-photos` | 13 | 0.03 GB | jpg | 1.8–20.9 | Art Institute of Chicago | CC0 | Open-access artwork reproductions (paintings, prints) |
| `3300-met-museum-photos` | 24 | 0.06 GB | jpg | 0.2–16 | The Met | CC0 | Open-access artwork reproductions |
| `5000-national-park-service-brochures` | 59 | 0.36 GB | png | 0.5–55.6 | NPS | PD-USGov | Park brochures/maps (born-digital PDF→PNG), color + grayscale variants |
| `5200-epa-climate-impact-2021-report` | 25 | 0.03 GB | png | 11.4 | EPA | PD-USGov | Report pages — text, tables, charts |
| `5300-noaa-hurricane-documents` | 44 | 0.04 GB | png | 8.4 | NOAA/NHC | PD-USGov | Hurricane report pages — text, maps, charts |
| `6000-lilith-scans-public-patents` | 111 | 0.09 GB | png/jpg | 7.9–8.0 | USPTO | PD | 3 US patents × {1-bit CCITT original, color rescan, gray rescan} — **bilevel + scan texture** |
| `6600-ia-scans-manuscript-illustrations` | 36 | 0.97 GB | png | 6.0–37 | Internet Archive | PD | PD plate scans (Haeckel, Hokusai, Owen Jones, Redouté, Shin-Bijutsukai, Trouvelot) |
| `6800-ia-scans-manuscript-text` | 34 | 0.25 GB | png | 6.0–30 | Internet Archive | PD | PD manuscript text-page scans (same works) |
| `7000-lilith-plots` | 126 | 0.02 GB | png | 1.0 | lilith (generated) | PD-own | Synthetic charts + line/polygon test patterns (hard-edge graphics) |
| `8000-lilith-mobile-screenshots` | 32 | 0.03 GB | png/jpg | 2.3–5.6 | various web/apps | CC0 | Phone UI and web screenshots captured by the maintainer |
| `8100-lilith-web-screenshots` | 348 | 0.23 GB | png | 0.2–5.2 | various web | PD | Website viewport crops at multiple resolutions/dpr |
| `9000-lilith-ai-clipart` | 86 | 0.03 GB | png | 1.0–1.6 | lilith (AI-gen) | PD-own | AI-generated clipart (flat / transparent) |
| `9094-lilith-ai-illustrations` | 75 | 0.22 GB | png | 1.6 | lilith (AI-gen) | PD-own | AI-generated illustrations |
| `9226-lilith-ai-products` | 732 | 1.26 GB | png/jpg | 1.0–17 | lilith (AI-gen) | PD-own | AI-generated product images, by product-category subfolders |

## Licensing status

Every image is in the public domain or dedicated to it under CC0, except the 51 Unsplash
images, which are free to use under the Unsplash License. The `license` column of each
manifest gives an image's status.

| License | Files | What |
|---|--:|---|
| PD-own | 1,343 | the maintainer's own photos, plots and AI images, dedicated to the public domain |
| PD | 524 | US patents, Internet Archive scans of public-domain works (`pd_basis` per file), and web pages from US government sites, Project Gutenberg, the Smithsonian, LKML and the Wayback Machine |
| PD-USGov | 128 | NPS, EPA and NOAA publications, works of the US federal government (17 USC §105) |
| CC0 | 69 | Art Institute of Chicago and Met open-access reproductions, and the maintainer's phone screenshots |
| Unsplash-License | 51 | free to use under the Unsplash License; attribution appreciated (photographer in the file name) |

## Variant branches

Derived render sets are distributed as `variant/*` branches of this repository,
with the bytes in Git LFS, so a consumer can check out exactly one variant
without the corpus carrying any of them on `main`.

| Branch | Contents | Pointers | Size |
|---|---|--:|--:|
| `variant/png-v3` | SDR (+ HDR where present) PNG renders | 2,233 | 15.4 GB |
| `variant/pristine-8th` | artifact-free 1/8 references, SDR + HDR | 581 | 0.23 GB |

```sh
git clone --branch variant/png-v3 --single-branch --depth 1 \
  https://github.com/imazen/imazen-26.git
```

The LFS objects themselves are **not on GitHub's LFS store**. Each variant
branch's `.lfsconfig` points Git LFS at `imazen-lfs.pages.dev`, imazen's
instance of [git-lfs-s3-proxy](https://github.com/imazen/git-lfs-s3-proxy),
which answers a download request with plain
`https://codec-corpus.r2.imazen.org/lfs/imazen-26/<sha256>` URLs. A clone
therefore needs no credentials and draws no GitHub LFS bandwidth; the objects
are the same bytes as the R2 prefixes in `ACCESS.md`, stored once more under
`lfs/imazen-26/` keyed by sha256 (`ACCESS.md` §7). `main` carries the same
`.lfsconfig`, so a branch created from it inherits the proxy before its first
object is pushed; `main` itself tracks nothing in LFS.

Pushing a new variant branch needs write access to that prefix: an R2 API token
with Object Read & Write on `codec-corpus`, handed to Git LFS as the
username/password for the proxy host — at the credential prompt on the first
push, or with `git config lfs.url` in your own clone set to the `.lfsconfig`
URL with `<id>:<secret>` as its userinfo. That URL never goes in the
repository. `scripts/lfs_r2_migrate.py` plans, server-side copies, and
hash-verifies a branch's objects against its pointers.

Each variant branch carries a `VARIANT.md` saying what the set is, how it was
produced, and where its coverage is incomplete — `variant/png-v3` mirrors
2,157 of the 2,160 images the corpus had then and lists the three that have no render in
its `MISSING.tsv`.

`corpus-guard` enforces the split: canonical branches carry no image bytes, and
on a `variant/*` branch images must be LFS pointers with the filter declared in
`.gitattributes` and a credential-free `.lfsconfig` naming the proxy. A
`variant/*` branch is never merged into `main`, and a new render pass gets a
new branch rather than rewriting an existing one.

The same bytes stay available over plain HTTPS for consumers who want a handful
of files without git or an LFS client — see [`ACCESS.md`](ACCESS.md).

## Manifests

- `<folder>/MANIFEST.tsv` — per-folder, one row per image, with full provenance
  (`original_filename`, camera/artist/contributor/`pd_basis`/`url`/`sha256` where
  applicable) and license. **Source of truth.**
- `CORPUS-MANIFEST.tsv` — unified aggregate (regenerate via
  `python3 scripts/build_corpus_manifest.py`). Column docs in `CORPUS-MANIFEST.README.md`.

Excluded from the corpus: `nope/` (rejected candidates) and the build-history archive
at `/mnt/v/output/codec-corpus/imazen-26-archive-2026-06-09/`.

## License & Support

**Imazen-Supported:** Tier 1 — Core Production · **API (Semver):** Evolving

Sustainably maintained by [Imazen](https://www.imazen.io). Our business, for the last 15 years, has been entirely focused on providing reliable OSS libraries, tools, and imaging servers to developers. Need our dual-licensed `zen*` codecs or imaging servers in closed-source or SaaS projects? One [All Products Pack](https://www.imazen.io/pricing) commercial-permissive license covers all of them (starting at $1 for qualifying startups/OSS).

## Part of the Imazen Ecosystem

| | |
|:--|:--|
| **Codecs** ¹ | [zenjpeg] · [zenpng] · [zenwebp] · [zengif] · [zenavif] · [zenjxl] · [zenjxl-decoder] · [jxl-encoder] · [zenbitmaps] · [zentiff] · [ultrahdr] |
| Internals & compression | [rav1d-safe] · [zenavif-parse] · [zenavif-serialize] · [zenav1-svt] · [zenflate] · [zenzstd] · [zenhash] |
| Processing & color | [zenresize] · [zenquant] · [zenblend] · [zenfilters] · [zensally] · [zentone] · [zenpixels] · [zenpixels-convert] · [linear-srgb] · [garb] · [zenyuv] · [lcms] |
| Pipeline, metrics & ML | [zenpipe] · [zencodec] · [zencodecs] · [zenlayout] · [zennode] · [zenwasm] · [zensim] · [zensim-regress] · [fast-ssim2] · [butteraugli] · [zenanalyze] · [zenpredict] · [zenpicker] · [zenanalyze-api] · **imazen-26** |
| Rust foundations | [archmage] · [magetypes] · [magemath] · [enough] · [how-far] · [how-far-really] · [whereat] · [zenbench] · [winarm-cpufeatures] · [cargo-copter] · [cargo-read] |
| Products & catalog | [Imageflow] ([.NET][imageflow-dotnet] · [Node][imageflow-node] · [Go][imageflow-go]) · [Imageflow Server] · [ImageResizer] (C#) · [All 80+ crates & support tiers](https://www.imazen.io/open-source) · [All Products Pack](https://www.imazen.io/pricing) |

<sub>¹ 100% safe, pure-Rust codecs</sub>

[Imazen Open Source](https://www.imazen.io/open-source) · [All Products Pack ($1+)](https://www.imazen.io/pricing) · [@imazen](https://github.com/imazen) · [@lilith](https://github.com/lilith) · [lib.rs/~lilith](https://lib.rs/~lilith)

[zenjpeg]: https://github.com/imazen/zenjpeg
[zenpng]: https://github.com/imazen/zenpng
[zenwebp]: https://github.com/imazen/zenwebp
[zengif]: https://github.com/imazen/zengif
[zenavif]: https://github.com/imazen/zenavif
[zenjxl]: https://github.com/imazen/zenjxl
[zenjxl-decoder]: https://github.com/imazen/zenjxl-decoder
[jxl-encoder]: https://github.com/imazen/jxl-encoder
[zenbitmaps]: https://github.com/imazen/zenbitmaps
[zentiff]: https://github.com/imazen/zenextras
[ultrahdr]: https://github.com/imazen/ultrahdr
[rav1d-safe]: https://github.com/imazen/rav1d-safe
[zenavif-parse]: https://github.com/imazen/zenavif
[zenavif-serialize]: https://github.com/imazen/zenavif
[zenav1-svt]: https://github.com/imazen/zenav1-svt
[zenflate]: https://github.com/imazen/zenflate
[zenzstd]: https://github.com/imazen/zenzstd
[zenhash]: https://github.com/imazen/zenhash
[zenresize]: https://github.com/imazen/zenresize
[zenquant]: https://github.com/imazen/zenquant
[zenblend]: https://github.com/imazen/zenblend
[zenfilters]: https://github.com/imazen/zenpipe
[zensally]: https://github.com/imazen/zensally
[zentone]: https://github.com/imazen/zentone
[zenpixels]: https://github.com/imazen/zenpixels
[zenpixels-convert]: https://github.com/imazen/zenpixels
[linear-srgb]: https://github.com/imazen/linear-srgb
[garb]: https://github.com/imazen/garb
[zenyuv]: https://github.com/imazen/zenjpeg
[lcms]: https://github.com/imazen/lcms
[zenpipe]: https://github.com/imazen/zenpipe
[zencodec]: https://github.com/imazen/zencodec
[zencodecs]: https://github.com/imazen/zenpipe
[zenlayout]: https://github.com/imazen/zenpipe
[zennode]: https://github.com/imazen/zennode
[zenwasm]: https://github.com/imazen/zenwasm
[zensim]: https://github.com/imazen/zensim
[zensim-regress]: https://github.com/imazen/zensim
[fast-ssim2]: https://github.com/imazen/fast-ssim2
[butteraugli]: https://github.com/imazen/butteraugli
[zenanalyze]: https://github.com/imazen/zenanalyze
[zenpredict]: https://github.com/imazen/zenanalyze
[zenpicker]: https://github.com/imazen/zenanalyze
[zenanalyze-api]: https://github.com/imazen/zenanalyze
[archmage]: https://github.com/imazen/archmage
[magetypes]: https://github.com/imazen/archmage
[magemath]: https://github.com/imazen/archmage
[enough]: https://github.com/imazen/enough
[how-far]: https://github.com/imazen/how-far
[how-far-really]: https://github.com/imazen/how-far
[whereat]: https://github.com/lilith/whereat
[zenbench]: https://github.com/imazen/zenbench
[winarm-cpufeatures]: https://github.com/imazen/winarm-cpufeatures
[cargo-copter]: https://github.com/imazen/cargo-copter
[cargo-read]: https://github.com/imazen/cargo-read
[Imageflow]: https://github.com/imazen/imageflow
[Imageflow Server]: https://github.com/imazen/imageflow-dotnet-server
[ImageResizer]: https://github.com/imazen/resizer
[imageflow-dotnet]: https://github.com/imazen/imageflow-dotnet
[imageflow-node]: https://github.com/imazen/imageflow-node
[imageflow-go]: https://github.com/imazen/imageflow-go
