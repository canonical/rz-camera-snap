# rz-camera-snap

Snap packaging for CSI MIPI camera bring-up on Renesas RZ platforms.

## Supported platforms

The snap now builds as `rz-camera-controller` and supports:

- RZ/G2L with the `ov5645` CSI camera
- RZ/G3E with the `ar0234` CSI camera
- RZ/V2H and RZ/V2N with the `ar0234` CSI camera

It bundles `media-ctl`, `v4l2-ctl`, `gst-launch-1.0`, `gst-discoverer-1.0`,
and helper scripts to configure the media pipeline before capture.

## Build

```bash
snapcraft pack
```

## Install

The snap is strictly confined and runs on both Ubuntu Core and Ubuntu Classic.
It gets access to the codec devices through a `custom-device` slot:

- Ubuntu Core: the `rz-codec-devices` slot of the `renesas-rz` gadget snap.
  Run all snap commands with `sudo` and write output files under
  `/var/snap/rz-camera-controller/common/`, not `~/`.
- Ubuntu Classic: the snap's own `rz-codec-devices-slot` slot.

```bash
sudo snap install rz-camera-controller --channel=candidate
# Ubuntu Core
sudo snap connect rz-camera-controller:rz-codec-devices renesas-rz:rz-codec-devices
# Ubuntu Classic
sudo snap connect rz-camera-controller:rz-codec-devices rz-camera-controller:rz-codec-devices-slot
# Both
sudo snap connect rz-camera-controller:camera
sudo snap connect rz-camera-controller:hardware-observe
sudo snap connect rz-camera-controller:media-control
sudo snap connect rz-camera-controller:wayland ubuntu-frame:wayland
```

The `wayland` connection is only needed to show video with Ubuntu Frame.

## Configure the camera pipeline

Use the `config` app to detect the attached sensor, select the required media
bus format for the platform, and configure the pipeline on `/dev/media0`.

```bash
rz-camera-controller.config
```

To see the resolutions exposed by the detected platform:

```bash
rz-camera-controller.config --help
```

You can also request a specific supported resolution:

```bash
rz-camera-controller.config 1920x1080
```

The original RZ/G2L + `ov5645` flow keeps its default `1280x960` pipeline.
For `ar0234` platforms, the helper script auto-detects the platform and picks
the proper media bus format and default resolution.

## Run GStreamer

After configuring the camera, use the bundled GStreamer tools from the snap:

```bash
rz-camera-controller.gst-launch --version
rz-camera-controller.gst-discoverer --help
```

The `gst-launch` wrapper also prepares the OMX configuration and Wayland
runtime environment so the pipeline can be used with Ubuntu Frame/Wayland
setups.

## Low-level tools

The snap also exposes:

```bash
rz-camera-controller.media-ctl
rz-camera-controller.v4l2-ctl
```
