Flatpak notes
=============

`LADSPA_PATH`, `VST3_PATH` and `LV2_PATH` are set in a wrapper script
because variable substitution doesn't work. Audacity 4 ignores
`VST3_PATH` though, so VST3 plugins from the extension aren't found.

There is one patch:

- `patches/0001-extdeps-install-libs-to-lib.patch`: the bundled
  dependencies (`muse_deps`) get installed in `lib64` but are only
  looked up in `lib`. Check on each update if it's still needed.

The other workarounds are explained by comments in the manifest.

Audacity and FFmpeg are updated by flatpak-external-data-checker.
