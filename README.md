# FAAD2 with DRM support

This is [FAAD2](https://github.com/FreewareAdvancedAudio/faad2), the AAC decoder, kept at the last
commit which can decode Digital Radio Mondiale (DRM): `0fb0973` of 2026-10-22, five commits after
2.11.4. The next change of the decoder, `60840b9`, replaced it with a layer over FAAD3, which has no
DRM. The decoder here is unmodified.

It decodes DRM AAC, HE-AAC (SBR) and parametric stereo, not xHE-AAC.
[Dream](https://github.com/Drm-tools/dream) loads the library `libfaad_drm` when it starts.

    cmake -B build -DCMAKE_BUILD_TYPE=Release
    cmake --build build
    sudo cmake --install build

See `README` for the licence (GPL) and the original text.
