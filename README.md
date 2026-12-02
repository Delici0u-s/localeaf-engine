# LocaLeaf engine data

Data for [LocaLeaf](https://github.com/Delici0u-s/locaLeaf)'s Firefox version, which downloads TeX Live once on
first use instead of shipping it (Firefox Add-ons limits an add-on to 250 MiB, and every file to 100 MiB).
Served by GitHub Pages at `https://delici0u-s.github.io/localeaf-engine/`.

## busytex-1.4.1/

`texlive-recommended.data` from the release of [texlyre-busytex](https://github.com/TeXlyre/texlyre-busytex)
1.4.1 ([busytex-assets.tar.gz](https://github.com/TeXlyre/texlyre-busytex/releases/download/assets-v1.4.1/busytex-assets.tar.gz),
file `busytex/texlive-recommended.data`): TeX Live 2026's "recommended" collection, packaged for the WebAssembly
TeX engine. It is **unmodified**, only cut into three pieces of 64 MiB (git refuses files over 100 MB):

```sh
cat busytex-1.4.1/texlive-recommended.data.part0 busytex-1.4.1/texlive-recommended.data.part1 busytex-1.4.1/texlive-recommended.data.part2 | sha256sum
# 7a912aa15f9e534b1948566771bf2510ca704fab3c3fdece7f75bc6558525a92  (the same as the file in the release archive)
```

LocaLeaf joins the pieces and checks that SHA-256 before using the file. `SHA256SUMS` lists the pieces' own hashes.

**Licenses:** texlyre-busytex is AGPL-3.0; the TeX Live packages inside keep their own licenses (mostly the LaTeX
Project Public License, GPL and public domain). Sources: [texlyre-busytex](https://github.com/TeXlyre/texlyre-busytex),
[TeX Live](https://tug.org/texlive/).
