# IMSDK_Plugin_Inventory

Smoke test of the Qualcomm IM SDK (qimsdk) GStreamer plugin set.

## What it checks

For every element the image is built to ship:

- the element is registered (`gst-inspect-1.0 <element>` completes within the probe bound),
- no IMSDK plugin file is blacklisted (`gst-inspect-1.0 -b`), which happens when the shared object exists but a dependency is missing,
- the registered plugin file exists,
- every pad template lists capabilities, and the raw formats per direction are logged,
- the properties the IMSDK feature tests set are present (for example `rotate`, `crop` and `engine` on `qtivtransform`, `delegate` on `qtimltflite`, `module` on `qtimlpostprocess`), and enum settings such as the converter engines, TFLite delegates and post-processing modules are listed in the log.

Expected element sets follow the packaging:

| Packaging | Config 1 / base | Config 2 / overlay adds |
|---|---|---|
| Yocto (meta-qcom `gst-plugins-imsdk-oss`, `-prop`) | video transform/composer/overlay/split, batch, stream demux, RTSP bin, socket, URI decode bin, video template, beamforming, metamux, metatransform, ML audio/video converters, ML demux, meta parser/extractor, post-process, object tracker, restricted zone, TFLite, ML video bins, message broker, Redis sink | `qtiqmmfsrc`, `qtijpegenc`, `qtimlqnn`, `qtimlsnpe`, `qtimlqairt`, `qtismartvencbin` |
| Debian/Ubuntu (`pkg-qimsdk`) | the same without TFLite, ML bins and beamforming | `qtiqmmfsrc`, `qtismartvencbin` |

`qtimlonnx` is optional on Yocto and only logged. Config 2 is detected from the QNN TFLite delegate and HTP runtime, the same way as the TFLite benchmark suites, or selected with `--config`.

## Prerequisites

- `gst-inspect-1.0` (gstreamer1.0-tools).
- Yocto: `qcom-multimedia-image` (base) or `qcom-multimedia-proprietary-image` (overlay).
- Debian/Ubuntu: when no IMSDK plugin is installed the test installs `gstreamer1.0-plugins-qimsdk-oss` (or the full set for `--config config2`) through the package provider. `--install 0` disables that.

## Run

```sh
cd Runner/suites/Multimedia/GSTreamer/IMSDK/IMSDK_Plugin_Inventory
./run.sh                       # auto-detect configuration and packaging
./run.sh --config config2      # overlay image, also require the proprietary plugins
./run.sh --elements "qtivtransform qtivcomposer"
```

Options: `--config auto|config1|config2`, `--packaging auto|yocto|deb`, `--elements LIST`, `--require 0|1` (FAIL instead of SKIP when no IMSDK plugin is installed), `--install 0|1`, `--probe-timeout SEC`, `--out-dir DIR`.

## Results

`IMSDK_Plugin_Inventory.res` holds PASS, FAIL or SKIP. The `gst-inspect-1.0` output of every element is kept under `logs_IMSDK_Plugin_Inventory/inspect/`.

- FAIL: an expected element is missing, hangs while loading, is blacklisted, has no usable pad templates or lacks a required property.
- SKIP: GStreamer tools or the whole IMSDK plugin set are not installed, or Config 2 was requested on a Yocto image without the overlay runtime.
