# OpenDesign Go

OpenDesign Cloud API gateway (amr-link.open-design.ai/v1)

This repository maintains the Nuo Hub distribution recipe for `io.github.runnuo.OpenDesignGo` on Linux x86-64. Desktop identifies this package as `opendesign-go`. The publisher maintains the implementation separately.

- [Package recipe](package.toml) records the runtime ID, version, server digest and content hashes.
- [Listing](metainfo.toml) supplies the display name, summary and developer namespace.
- [Original integration icon](icon.png) and [editable SVG](icon.svg) maintained by Runnuo.
- [Nuo Hub](https://runnuo-hub.github.io/registry/) distributes approved builds. Open **Extensions** in a compatible Nuo Desktop build and search for `opendesign-go`.

## Rebuild the icon

After editing `icon.svg`, run the following command with librsvg and ImageMagick 7.

```sh
rsvg-convert -w 512 -h 512 icon.svg | magick - -filter Lanczos -resize 128x128 -strip -depth 8 -define png:exclude-chunk=all -define png:compression-level=9 PNG32:icon.png
```

## Updates

Submit changes by pull request. Follow the [review guide](https://github.com/runnuo-hub/hub). Changes are eligible for publication after review and inclusion in the [signed registry](https://github.com/runnuo-hub/registry). The distribution ID identifies the integration and implies no endorsement by upstream projects.
