# Prebuilt XRExtras and XR8 engine for testing A-Frame 1.8 support

Built from the `feat/aframe-1-8-0` branch (commit d54477a), to test the A-Frame example projects before
XRExtras 2 and a new engine are released. Served with jsDelivr, for example:

- `https://cdn.jsdelivr.net/gh/vincentfretin/8thwall@<commit>/prebuilt/xrextras/xrextras.js`
- `https://cdn.jsdelivr.net/gh/vincentfretin/8thwall@<commit>/prebuilt/engine/xr.js`

This orphan branch only contains these built files (the jsDelivr GitHub endpoint has a 50 MB
limit per commit, the whole monorepo is too big). Not meant to be merged.

## Rebuild

```
cd packages/xrextras && npm ci && npm run build
# copy dist/xrextras.js, dist/LICENSE, dist/resources to prebuilt/xrextras/

env -u ANDROID_HOME -u ANDROID_SDK_ROOT bazel build --config=wasmreleasesimd \
  //reality/app/xr/js:xr-js //reality/app/xr/js:xr-tracking //reality/app/xr/js:xr-face \
  //reality/app/xr/js/resources
# copy xr.js, xr-tracking.js, xr-face.js from bazel-out/wasm32-opt-ST-*/bin/reality/app/xr/js/
# to prebuilt/engine/, and to prebuilt/engine/resources/ the workers from
# bazel-out/wasm32-opt/bin/reality/app/xr/js/resources/ and the static files from
# reality/app/xr/js/resources/
```

The engine built from this repository doesn't include SLAM, which is only in the
distributed engine binary.
