# CLAUDE.md

## What this is

3D-DAT (Suchi, Neuberger, Salykov, Weibel, Patten, Vincze, "3D-DAT: 3D-Dataset Annotation Toolkit for Robotic
Vision", ICRA 2023): a Blender 2.92 addon plus a Python package (`v4r_dataset_toolkit`) for annotating 6D object
poses in multi-view RGB-D recordings of table-top scenes. The user places object meshes roughly in the Blender
viewport over the camera images; an "Align" button refines the pose by ICP against a TSDF reconstruction of the
scene; the poses are saved per scene and can be reprojected into every view to produce masks and boxes. An
optional NeRF component (Instant-DexNerf, git submodule) produces depth images from RGB only.

## Layout

- `__init__.py` - Blender addon entry (`bl_info`, register/unregister); on import it copies
  `blender/3D-DAT-single.blend` into Blender's `scripts/startup/bl_app_templates_system/3D-DAT/` (File > New > 3D-DAT).
- `blender/v4r_annotation_tool.py` - operators `v4r.load_dataset`, `v4r.import_scene`, `v4r.add_object`,
  `v4r.align_object`, `v4r.save_pose`, `v4r.import_reconstruction` and the side panels; module globals
  `SCENE_FILE_READER`, `SCENE_MESH`. `blender/v4r_blender_utils.py` holds the bpy work the operators call
  (`load_objects`, `load_cameras`, `add_object`, `align_current_object`, `save_pose`, ...).
  `blender/cycle_cameras.py` - Ctrl+Shift+arrow / Shift+wheel to step through the views.
- `v4r_dataset_toolkit/` - `io.py` (`SceneFileReader` for the dataset.yaml layout, `Pose`, `CameraInfo`),
  `objects.py` (object library), `meshreader.py`, `reconstructor.py` (Open3D ScalableTSDFVolume integration,
  writes `reconstruction.ply`, `reconstruction_align.ply` (500k Poisson-disk points), `reconstruction_visual.ply`),
  `icp.py` (`multiscale_icp`, correspondence distance 1.4 x voxel_size), `autoalign.py` (point-to-plane then
  4-scale point-to-point ICP, voxel 4 mm), `pyrender_wrapper.py` (disables MSAA for exact mask colours).
- `scripts/reconstruct.py` (TSDF reconstruction per scene), `scripts/vis_masks.py` (reproject annotated models,
  `-o` writes per-object masks, `-v` shows an OpenCV window), `scripts/vis_annotation.py` (Open3D viewer),
  `scripts/create_depth_nerf.py` (calls Instant-DexNerf; needs the CUDA build).
- `config/config.yaml` - example dataset config. `setup.py` - package `v4r_dataset_toolkit` (deps: numpy, open3d,
  trimesh[easy], pyyaml, tqdm, opencv-python, matplotlib, pyglet==1.5.21, pyrender, configparser; scipy is used
  but not declared).
- Dataset layout (README): `dataset.yaml`, `objects/<library>.yaml` + meshes, `scenes/<id>/{rgb,depth}/*.png`,
  `scenes/<id>/groundtruth_handeye.txt` (camera-to-world, `id tx ty tz qx qy qz qw`), `camera.yaml`;
  generated: `annotations/<id>/poses.yaml`, `reconstructions/<id>/*.ply`.

## Upstream install

Blender 2.92 tarball; symlink the repo into `2.92/scripts/addons/`; `2.92/python/bin/python3.7m -m pip install
<repo>`; enable "User Interface: 3D-DAT - Annotation Plugin" (Testing tab); File > New > 3D-DAT. Scripts are run
with Blender's `python3.7m`. The example dataset link in the README (Google Drive) returns 404 (checked
2026-12-17).

## Docker (replication)

- `Dockerfile` (`ubuntu:20.04`): Blender 2.92.0 in `/opt/blender` (`blender`, `blender-python` on PATH), pinned
  Python 3.7 wheels in Blender's Python (open3d 0.17.0, numpy 1.21.6, scipy 1.7.3, trimesh 3.23.5 without the
  `easy` extra, pyrender 0.1.45 with PyOpenGL 3.1.6 for OSMesa, opencv-python-headless), the toolkit installed
  with `pip install --no-deps`, repo linked as addon `3d-dat`. `PYOPENGL_PLATFORM=osmesa`; CPU only. Runs as
  user `dat` (uid 1000).
- `docker/run_demo.sh` (default CMD): 5 steps, outputs under `$DEMO_OUT` (default: a `mktemp -d` directory),
  `DEMO_VIEWS` (36) sets the number of views; prints `[demo] RESULT: PASS|FAIL`.
  1. `docker/gen_synthetic_scene.py` renders a synthetic table-top scene with pyrender (640x480, 36 views on two
     rings, 1 mm depth noise, three meshes in mm with scale 0.001: L block, box, cylinder "can") in the
     dataset layout, plus ground-truth poses and visibility masks (moved out of the dataset tree).
  2. upstream `scripts/reconstruct.py`.
  3. `docker/blender_annotate.py` in `blender --background`: enables the addon, File > New > 3D-DAT, then the
     operator bodies (Load Dataset, Import Scene, Add Object, Align, Save Objects) through
     `v4r_blender_utils` because the operators call `bpy.context.window.cursor_set()` (no window in background
     mode). Robustness sweep (one Align from 2-20 mm offsets) then the annotation: each object placed 5 mm /
     5 deg off its true pose, Align pressed twice, `poses.yaml` saved.
  4. upstream `scripts/vis_masks.py -o` (masks rendered from the saved annotation, OSMesa).
  5. `docker/evaluate.py`: ADD (ADD-S for the can) vs ground truth, PASS if < 10 % of the diameter for every
     object and mean mask IoU > 0.9.

```bash
docker build -t osrr/markus-suchi__3d-dat:demo .
docker run --rm -e NVIDIA_VISIBLE_DEVICES=void osrr/markus-suchi__3d-dat:demo
docker run --rm -e DEMO_OUT=/out -v "$PWD/out:/out" osrr/markus-suchi__3d-dat:demo     # keep outputs
docker run --rm -v /path/to/dataset:/data osrr/markus-suchi__3d-dat:demo \
    blender-python /opt/3d-dat/scripts/reconstruct.py -d /data/dataset.yaml
```

Not covered: the GUI itself (needs X11: `-e DISPLAY -v /tmp/.X11-unix:/tmp/.X11-unix ... blender`) and the
Instant-DexNerf depth generator (per-scene NeRF training on CUDA, NVIDIA licence).
