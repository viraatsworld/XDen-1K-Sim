# XDen-1K-SIM

**Dataset:** [huggingface.co/datasets/viraatsworld/XDen-1K-SIM](https://huggingface.co/datasets/viraatsworld/XDen-1K-SIM) · **Original data:** [XDen-1K](https://huggingface.co/datasets/zhangjxx/XDen-1K) · **Original paper:** [arXiv:2512.10668](https://arxiv.org/abs/2512.10668)

XDen-1K-SIM is a simulation-ready extension of [XDen-1K](https://huggingface.co/datasets/zhangjxx/XDen-1K). The original dataset provides meshes and X-ray density volumes as separate files. This dataset combines them into assets with physically accurate mass, center of mass and inertia tensor computed from the measured density, so each object can be loaded directly into a physics simulator with realistic weight distribution.

The GitHub repository holds only this README and `physics.GIF`. The data (30.7 GB) is hosted on [Hugging Face](https://huggingface.co/datasets/viraatsworld/XDen-1K-SIM). See [Download](#download) to fetch everything or a single format.

- **842 objects** from XDen-1K, each in three formats:
  - **USD** for NVIDIA Isaac Sim
  - **URDF** for Gazebo
  - **MJCF** for MuJoCo
- **Real-world size** from the XDen-1K metadata, in meters
- **Mass properties** computed from the measured per-point density, the same in all three formats
- **Textured visual geometry**: full resolution in the USD; for the URDF and MJCF, simplified with a target of 20% of the triangles, which cuts the dataset from about 55 GB to 30.7 GB without changing collision or physics (see [Visual mesh simplification](#visual-mesh-simplification))
- **Convex collision shapes** ready for physics
- **PNG textures** and a **photo** (`.jpg`) of each real object, from XDen-1K
- **Tested**: every MJCF dropped onto a floor in MuJoCo, every URDF checked with Gazebo

XDen-1K has 882 samples. 40 of them were removed because their density data does not match their mesh, so their mass properties could not be computed reliably. They are listed in [Removed samples](#removed-samples).

### Measured vs. uniform density

![Hammer drop in Isaac Sim: measured density vs. uniform density](physics.GIF)

Two hammers dropped in Isaac Sim:

- **Red claw hammer** (`Dataset/13_Hammer/Hammer_13.usd`, measured density): the center of mass sits 2.2 cm from the geometric center, toward the dense steel head. The hammer tips forward and lands head first.
- **Wooden hammer** (uniform density, the simulator default): the center of mass stays at the geometric center, so mass follows volume rather than material and the long handle outweighs the head. The hammer tips backward and lands handle first.

---

## Download

The files are on the Hugging Face Hub. Install the client (it provides the `hf` command):

```bash
pip install -U huggingface_hub
```

**Everything (30.7 GB):**

```bash
hf download viraatsworld/XDen-1K-SIM --repo-type dataset --local-dir XDen-1K-SIM
```

**Only one format.** Each format needs its textures, and the URDF and MJCF also need the `meshes/` folder:

| Format | Files downloaded | Size |
|---|---|---|
| USD (Isaac Sim) | `*.usd` + `<name>_textures/` | 15.3 GB |
| MJCF (MuJoCo) | `*.xml` + `meshes/` + `<name>_textures/` | 24.8 GB |
| URDF (Gazebo) | `*.urdf` + `meshes/` + `<name>_textures/` | 24.8 GB |
| Metadata only | `*.csv` + `mass_props.json` | 1 MB |

```bash
# USD only (Isaac Sim)
hf download viraatsworld/XDen-1K-SIM --repo-type dataset --local-dir XDen-1K-SIM \
  --include "*.usd" --include "*_textures/*"

# MJCF only (MuJoCo)
hf download viraatsworld/XDen-1K-SIM --repo-type dataset --local-dir XDen-1K-SIM \
  --include "*.xml" --include "*/meshes/*" --include "*_textures/*"

# URDF only (Gazebo)
hf download viraatsworld/XDen-1K-SIM --repo-type dataset --local-dir XDen-1K-SIM \
  --include "*.urdf" --include "*/meshes/*" --include "*_textures/*"

# Metadata only: summary tables and the mass properties of every object
hf download viraatsworld/XDen-1K-SIM --repo-type dataset --local-dir XDen-1K-SIM \
  --include "*.csv" --include "*/mass_props.json"

# One object, all formats
hf download viraatsworld/XDen-1K-SIM --repo-type dataset --local-dir XDen-1K-SIM \
  --include "Dataset/13_Hammer/*"
```

Notes:

- Patterns can be combined. For example, add `--include "*/mass_props.json" --include "*.jpg" --include "*.csv"` to any command to also get the mass properties, the photos and the summary tables.
- In these patterns `*` also matches `/`, so `*.usd` finds the USD in every object folder and `*/meshes/*` takes the whole `meshes/` folder, both `visual/` and `collision/`.
- Add `--dry-run` to list the files and their size without downloading.
- The files keep their folder layout, so the relative paths between them still work.

The same from Python:

```python
from huggingface_hub import snapshot_download

snapshot_download(
    repo_id="viraatsworld/XDen-1K-SIM",
    repo_type="dataset",
    local_dir="XDen-1K-SIM",
    allow_patterns=["*.xml", "*/meshes/*", "*_textures/*"],  # MJCF only; omit for everything
)
```

---

## Use in Isaac Sim

Tested in IsaacSim 6.2.0. Open a `.usd` directly, or add it to an existing stage as a reference:

```python
import omni.usd

stage = omni.usd.get_context().get_stage()
prim = stage.DefinePrim("/World/hammer", "Xform")
prim.GetReferences().AddReference("/path/to/XDen-1K-SIM/Dataset/13_Hammer/Hammer_13.usd")
```

Keep each `<name>_textures/` folder next to its `.usd`, because textures are referenced by relative path.

---

## Use in MuJoCo

Tested with MuJoCo 4.0.1. Each MJCF is a single free body, so attach it into a scene that has a floor:

```python
import mujoco

scene = mujoco.MjSpec()
scene.worldbody.add_geom(type=mujoco.mjtGeom.mjGEOM_PLANE, size=[1, 1, 0.1])
scene.worldbody.add_light(pos=[0, 0, 2], dir=[0, 0, -1])

obj = mujoco.MjSpec.from_file("/path/to/XDen-1K-SIM/Dataset/13_Hammer/Hammer_13.xml")
frame = scene.worldbody.add_frame(pos=[0, 0, 0.2])
frame.attach_body(obj.worldbody.bodies[0], "hammer_", "")   # name prefix, suffix

model = scene.compile()
data = mujoco.MjData(model)
```

Several objects can be attached the same way, each with its own prefix. The textured parts are in geom group 2 and the collision pieces in geom group 3 (hidden by default in the viewer).

---

## Use in Gazebo

Tested with Gazebo Harmonic (gz-sim 8). Start a world, then spawn an object from another terminal:

```bash
gz sim empty.sdf

gz service -s /world/empty/create --reqtype gz.msgs.EntityFactory --reptype gz.msgs.Boolean --timeout 5000 \
  --req 'sdf_filename: "/path/to/XDen-1K-SIM/Dataset/13_Hammer/Hammer_13.urdf", name: "hammer_13", pose: {position: {z: 0.2}}'
```

With ROS 2 (`ros_gz_sim`):

```bash
ros2 run ros_gz_sim create -world empty -file /path/to/XDen-1K-SIM/Dataset/13_Hammer/Hammer_13.urdf -name hammer_13 -z 0.2
```

Or include it in a world file:

```xml
<include>
  <uri>/path/to/XDen-1K-SIM/Dataset/13_Hammer/Hammer_13.urdf</uri>
  <name>hammer_13</name>
  <pose>0 0 0.2 0 0 0</pose>
</include>
```

Use an absolute path to the `.urdf`; its meshes and textures are then found by relative path.

---

## Contents

The objects are in `Dataset/`, one folder per sample, named `<id>_<Category>`. The summary tables are at the top level:

```
XDen-1K-SIM/
├── Dataset/
│   ├── 13_Hammer/
│   │   ├── Hammer_13.usd              # the asset to load in Isaac Sim
│   │   ├── Hammer_13.urdf             # the asset to load in Gazebo
│   │   ├── Hammer_13.xml              # the asset to load in MuJoCo (MJCF)
│   │   ├── Hammer_13_textures/        # textures, shared by the USD, URDF and MJCF
│   │   │   ├── part_0.png
│   │   │   └── ...                    # one PNG per textured part
│   │   ├── meshes/                    # used by the URDF and MJCF only (the USD contains its geometry)
│   │   │   ├── visual/                # textured parts, simplified: part_<i>.obj + part_<i>.mtl
│   │   │   └── collision/             # convex collision pieces: hull_<k>.obj + collision.mtl
│   │   ├── mass_props.json            # mass, center of mass and inertia used in all three formats
│   │   └── 13_Hammer.jpg              # photo of the real object (ori_image.jpg from XDen-1K)
│   └── ...                            # 842 object folders
├── README.md
├── physics.GIF                        # the hammer drop shown at the top of this README
├── summary.csv                        # one row per sample: id, category, scale, mass, status
├── sim_summary.csv                    # one row per sample: URDF/MJCF files, triangle counts, collision pieces, drop test
└── removed_samples.csv                # the 40 XDen-1K samples left out of this dataset, and why
```

All files of an object refer to each other by relative path, so keep each object folder together.

The folder and file names use the `category` field of the XDen-1K `metadata.json`, with spaces and other symbols replaced by `_`. The id makes every name unique, because many objects share a category (e.g. 57 cups). Category spellings are kept as in the original metadata, so a few categories appear in more than one form (e.g. `Brush` / `brush`, `Fountain Pen` / `Fountain_Pen`).

### Visual mesh simplification

The OBJ files in `meshes/visual/` are simplified with a target of **20% of the triangles** of the original mesh. Parts that would lose visible detail at 20% keep more, so overall 32% of the triangles are kept. This reduces the dataset from about 55 GB to 30.7 GB.

Only `meshes/visual/` is affected. **Collision and physics are not changed:**

- The collision pieces in `meshes/collision/` were computed from the full-resolution mesh, before simplification.
- Mass, center of mass and inertia come from the density point cloud and are written explicitly into every URDF and MJCF, so they do not depend on any mesh.
- In MuJoCo the visual geoms have no contacts, and in Gazebo collisions use only the `<collision>` meshes.
- The USD is not simplified: it keeps the full-resolution geometry.

Each simplified part may differ from the original surface by at most 0.2 mm and must keep its shading. Parts that fail either check keep more triangles. The details are in [URDF and MJCF assembly](#6-urdf-and-mjcf-assembly).

### USD structure

```
/World                      default prim
└── /World/object           rigid body: RigidBodyAPI + MassAPI
    ├── part_0              mesh, UVs, textured material, collider
    ├── part_1
    └── ...
/World/Looks                materials (UsdPreviewSurface)
```

| Attribute on `/World/object` | Meaning |
|---|---|
| `physics:mass` | total mass (kg) |
| `physics:centerOfMass` | center of mass in the object frame (m) |
| `physics:diagonalInertia` | principal moments of inertia (kg·m²) |
| `physics:principalAxes` | orientation of the principal axes (quaternion) |

Each part has `CollisionAPI` with a `convexDecomposition` approximation. The stage uses meters (`metersPerUnit = 1`). Textures are referenced as `./<name>_textures/part_<i>.png`.

### URDF and MJCF structure

Both files describe one free rigid body, in the same frame and units (m, kg) as the USD.

| | URDF (Gazebo) | MJCF (MuJoCo) |
|---|---|---|
| Body | link `object` | body `<Category>_<id>` with a `freejoint` |
| Mass properties | `<inertial>`: mass, center of mass, full inertia tensor | `<inertial>`: `mass`, `pos`, `fullinertia` |
| Visual geometry | one `<visual>` per part: `meshes/visual/part_<i>.obj` | one geom per part, geom group 2, no contacts |
| Collision geometry | one `<collision>` per convex piece: `meshes/collision/hull_<k>.obj` | one geom per convex piece, geom group 3 |
| Textures | `part_<i>.mtl` → `map_Kd ../../<name>_textures/part_<i>.png` | `<texture file="<name>_textures/part_<i>.png">` |

The inertia tensor is given about the center of mass, in the object frame. The MJCF contains only the object (no floor or lights), so it can be attached into any scene: see [Using the assets in MuJoCo](#using-the-assets-in-mujoco).

### mass_props.json

```json
{
  "mass_kg": 0.3639,
  "center_of_mass_m": [x, y, z],
  "inertia_tensor_kgm2": [[...], [...], [...]],
  "diagonal_inertia_kgm2": [I1, I2, I3],
  "principal_axes_quat_wxyz": [w, x, y, z],
  "geometric_center_m": [x, y, z]
}
```

All values are in SI units, in the same frame as the USD, URDF and MJCF geometry.

### Summary tables

| File | Columns |
|---|---|
| `summary.csv` | `id`, `category`, `folder`, `usd`, `max_size_cm`, `to_meters` (scale factor), `mass_kg`, `status`, `seconds` (build time) |
| `sim_summary.csv` | `id`, `category`, `folder`, `urdf`, `mjcf`, `visual_parts`, `original_faces` and `visual_faces` (triangles before and after simplification), `visual_mean_err_mm` and `visual_max_err_mm` (surface deviation of the simplified meshes), `hulls` (collision pieces), `mujoco_load_s`, `drop_lin_speed` (m/s after the drop test), `drop_penetration_mm`, `mujoco_ok`, `status` |
| `removed_samples.csv` | `id`, `folder`, `mismatch_frac`, `n_points`, `pointcloud_extent_m`, `mesh_extent_m`, `mass_kg` |

Paths in the tables are relative to `Dataset/`: `folder` is the object folder (e.g. `0_Toy`), `urdf` and `mjcf` include the folder (e.g. `0_Toy/Toy_0.urdf` is `Dataset/0_Toy/Toy_0.urdf`), and `usd` is the file name inside `folder`. In `removed_samples.csv`, `folder` is the name the sample would have had; no such folder exists.

---

## Method

### Inputs from XDen-1K

For each sample, these files of the original dataset are used:

| File | Used for |
|---|---|
| `dataset/<id>/mesh.glb` | geometry and textures (one mesh per part) |
| `dataset/<id>/dense_pc.ply` | density point cloud: `x, y, z` plus `intensity` = density in g/cm³ |
| `metadata.json` | object category and real size `[x, y, z]` in cm |
| `dataset/<id>/ori_image.jpg` | photo of the real object, copied unchanged as `<id>_<Category>.jpg` (same name as its folder) |

The `intensity` values in `dense_pc.ply` are the same per-part densities listed in each sample's `part_lac_density.json`. For example, sample 13 (Hammer) ranges from 1.446 to 5.132 g/cm³ in both files.

### 1. Real-world scale

In XDen-1K, both `mesh.glb` and `dense_pc.ply` are normalized to the range [-1, 1], so the largest side of every object is 2.0 units. The real size comes from `metadata.json` (in cm). Mesh and point cloud are therefore scaled by

```
to_meters = max(size_cm) / 100 / 2
```

For example, sample 13 (Hammer) has size `[2.5, 16.3, 10.7]` cm, giving `to_meters = 0.0815`.

### 2. Density

Densities are converted from g/cm³ to kg/m³ (×1000). Points with zero or invalid density (empty space) are discarded.

### 3. Mass

`dense_pc.ply` is a regular 3-D grid that fills the object's volume: interior points are included, not just the surface. Each point therefore stands for one small voxel of material. The voxel size `h` is the grid spacing, measured as the median distance from each point to its nearest neighbour. The mass is the sum over all voxels:

```
m = Σ ρ_i · h³
```

A mesh-based estimate (mean density × mesh volume) would need watertight meshes. None of the XDen-1K meshes is watertight, so every object uses the voxel sum above.

### 4. Center of mass and inertia

Each point carries mass `m_i = m · ρ_i / Σρ`. Then:

```
center of mass   c = Σ m_i · p_i / m
inertia tensor   I = Σ m_i · ( |r_i|² · E − r_i r_iᵀ ),   r_i = p_i − c
```

The tensor is diagonalized. The eigenvalues become `physics:diagonalInertia`, and the eigenvectors become the `physics:principalAxes` quaternion (stored as w, x, y, z). Because heavy parts (such as a hammer head) carry more of the mass, the center of mass is generally not at the geometric center of the object.

### 5. USD assembly

Each USD is built from `mesh.glb`, with every part scaled by the same `to_meters` factor. It contains:

- one `UsdGeom.Mesh` per part at full resolution, with its UV coordinates and base-color texture (`UsdPreviewSurface` material, PNG in `<name>_textures/`);
- `RigidBodyAPI` and `MassAPI` on `/World/object`, filled from `mass_props.json`;
- `CollisionAPI` with convex decomposition on every part.

### 6. URDF and MJCF assembly

The URDF and MJCF are built from the same `mesh.glb`, `to_meters` factor and `mass_props.json` as the USD:

- **Collision shapes:** both simulators need convex collision shapes. MuJoCo replaces every collision mesh with its convex hull, and Gazebo is slow and unstable with large non-convex meshes. The full-resolution parts are therefore merged and split into convex pieces with [CoACD](https://github.com/SarahWeiii/CoACD) (concavity threshold 0.05, with its manifold pre-processing because the meshes are not watertight). Hollow objects keep their opening: for example, #101 Cup uses 35 pieces and #114 Bowl 49. Across the dataset the number of pieces ranges from 1 to 668, with a median of 8. The 30 objects with more than 64 pieces have complex shapes, such as the lattice ball #407 (668 pieces). They simulate correctly but are slower to simulate.
- **Visual meshes:** every part is written as an OBJ with UV coordinates and vertex normals. Each part's `.mtl` file points to the same PNG texture the USD uses, in `<name>_textures/`. The original meshes have up to 500,000 triangles per object, which makes the full-resolution OBJ files large (about 39 GB in total) and slow to load. Each part is therefore simplified with quadric edge collapse ([MeshLab](https://github.com/cnr-isti-vclab/PyMeshLab), the texture-preserving variant, so the UV layout and texture stay valid):
  - the target is 20% of the part's triangles; parts with fewer than 2,000 triangles are not simplified;
  - the simplified part is accepted only if it passes two checks against the original:
    - **shape:** the surface moves by at most 0.2 mm anywhere (Hausdorff distance, measured in both directions with 100,000 samples);
    - **shading:** the share of the surface whose shading normal turns by more than 30° grows by at most 0.1 percentage points. This catches thin sliver triangles on flat, thin parts (blades, cloth), which barely move the surface but render with visible artifacts;
  - if either check fails, the part is simplified again keeping 40%, then 60%, then 80% of the triangles, and kept at full resolution if 80% still fails.

  Across the dataset the visual meshes keep 115 million of the original 359 million triangles (32%; median 26% per object). Of the 4,332 parts, 2,068 were accepted at 20%, 1,391 at 40%, 600 at 60% and 179 at 80%. The other 94 are kept at full resolution: they are either below 2,000 triangles or failed the checks at 80%. The mean surface deviation per object is 0.003 mm (median over objects), and no part deviates by more than 0.2 mm. The visual meshes take 14.6 GB, against about 39 GB at full resolution. The triangle counts and deviation of every object are listed in `sim_summary.csv`.
- **Mass properties:** mass, center of mass and the full inertia tensor are copied from `mass_props.json`, so neither simulator computes inertia from the non-watertight meshes. The one exception is three objects whose density grid is a single voxel thick (#334 Fork, #623 Dining Knife, #634 Ruler). For these, the largest principal moment equals the sum of the other two, and rounding then fails MuJoCo's check `A + B ≥ C`. In their URDF and MJCF, that moment is reduced by one part in a million.

### Validation

- **Size:** the bounding box of every USD was measured and matches the `metadata.json` size within 5% on every axis, for every object.
- **Alignment:** the density point cloud and the mesh share the same frame (their bounding-box centers coincide), so the center of mass is placed correctly on the geometry.
- **Mass range:** across the 842 objects, masses range from 3.7 g (Disk, #679) to 2.47 kg (Dumbbell, #198), with a median of 110 g.
- **MuJoCo:** every MJCF loads in MuJoCo 4.0.1 (median 0.27 s with the simplified visual meshes, 0.74 s at full resolution) and was dropped from 2 cm onto a floor for 3 s. All 842 land without passing through the floor (median penetration 0.12 mm, maximum 2.2 mm). The drop test was run with both the full-resolution and the simplified visual meshes, and the results are identical for all 842 objects, because only the collision pieces take part in contacts. A few objects with rounded shapes, such as #148 Kettle and #439 Bottle, are still rolling after 3 s because MuJoCo's default contacts have no rolling friction. The results are listed per object in `sim_summary.csv`.
- **Gazebo:** every URDF passes `gz sdf -k`. 20 objects, covering the most complex collision shapes, the flat and rolling objects, and random picks, were dropped in Gazebo Harmonic (gz-sim 8, default DART physics). All 20 came to rest on the floor without errors (lowest collision point within 0.1 mm of the floor). #10 Hammer and #101 Cup rest at the same height in Gazebo and MuJoCo, to within 0.2 mm. The test was repeated with the simplified visual meshes, which Gazebo loads for rendering, and all 20 again came to rest on the floor without errors.

---

## Removed samples

40 of the 882 XDen-1K samples are **not included** in this dataset: they have no folder, no USD, URDF or MJCF, and no row in `summary.csv` or `sim_summary.csv`. Their ids are listed below and in `removed_samples.csv`.

For each sample, the geometry comes from `mesh.glb` but the mass comes only from `dense_pc.ply`. Normally both files describe the same object. For these 40 samples, the original `dense_pc.ply` has a different shape from its `mesh.glb`. For example:

- **#844 Jar:** the mesh is a tall jar 7 cm wide, but the point cloud is a flat disc about 20 cm across.
- **#457 Pillow:** the point cloud has only 658 coarse points and a different size from the mesh. It gives 4.8 kg, more than the pillow could weigh even if it were solid at its densest material.

Their mass, center of mass and inertia would therefore be computed from a different shape than the one that is simulated, so these objects would not behave realistically. This is a problem in the original data, not in the method, which is the same for every sample.

Samples were flagged by comparing the bounding box of `dense_pc.ply` with that of `mesh.glb`:

```
mismatch = max over axes |extent_pointcloud − extent_mesh| / largest mesh dimension
```

Every sample with a mismatch above 0.10 was removed. `removed_samples.csv` lists all 40 with both extents and the mass that was computed for them.

**Severe mismatch (≥ 0.3), 19 samples:**

| id | category | mismatch | computed mass (kg) |
|---|---|---|---|
| 844 | Jar | 0.96 | 0.571 |
| 105 | Bottle | 0.92 | 0.113 |
| 645 | Bucket | 0.83 | 0.050 |
| 654 | Air Pump | 0.78 | 0.083 |
| 848 | Bottle | 0.78 | 0.549 |
| 367 | Bottle | 0.76 | 1.673 |
| 377 | Bottle | 0.69 | 1.015 |
| 877 | Portable Fan | 0.66 | 0.781 |
| 477 | Bottle | 0.65 | 0.110 |
| 310 | Bottle | 0.61 | 1.502 |
| 328 | Magnet | 0.58 | 0.013 |
| 794 | Box | 0.53 | 0.026 |
| 758 | Toy | 0.44 | 0.031 |
| 171 | Plant | 0.43 | 0.018 |
| 236 | Hanger | 0.42 | 0.081 |
| 457 | Pillow | 0.42 | 4.812 |
| 259 | Basket | 0.35 | 0.048 |
| 391 | Ball | 0.35 | 0.026 |
| 777 | Doll | 0.33 | 0.262 |

**Moderate mismatch (0.1 to 0.3), 21 samples:**

| id | category | mismatch | computed mass (kg) |
|---|---|---|---|
| 798 | Ruler | 0.28 | 0.050 |
| 757 | Box | 0.28 | 0.009 |
| 80 | Bucket | 0.24 | 0.235 |
| 199 | Cup | 0.23 | 0.114 |
| 879 | Toy | 0.21 | 0.009 |
| 267 | Portable Fan | 0.21 | 0.351 |
| 382 | Cup | 0.15 | 1.063 |
| 187 | Fork | 0.15 | 0.051 |
| 185 | Sponge Cloth | 0.15 | 0.026 |
| 338 | Bowl | 0.15 | 0.034 |
| 526 | Knife | 0.14 | 1.776 |
| 332 | Bottle | 0.13 | 0.013 |
| 19 | Torch | 0.13 | 0.029 |
| 291 | Kettle | 0.13 | 2.461 |
| 881 | Toy | 0.13 | 0.030 |
| 223 | Doll | 0.12 | 0.068 |
| 655 | Doll | 0.12 | 0.149 |
| 880 | Toy | 0.12 | 0.078 |
| 232 | Jar | 0.11 | 0.172 |
| 120 | Hat | 0.11 | 0.075 |
| 354 | Bottle | 0.10 | 0.857 |

The bounding-box comparison catches clear inconsistencies between the two files. It cannot guarantee that the 842 included objects are exact, only that nothing obviously wrong was found.

---

## Known issues

- **Coordinate frame:** geometry keeps the axes of the original meshes, where the vertical axis of upright objects (bottles, cups) is +Y. The USD stage is labelled Z-up, and Gazebo and MuJoCo also treat +Z as up, so in all three simulators these objects may start lying on their side.
- **#39 Scissors** has no textures in its original mesh and uses one solid color per part.
- **#547 Clip** stores its texture as an emissive texture with a black base color in the original mesh, so it renders black.
- **#516 Cup** has no photo in the original dataset, so its folder has no `.jpg`. Every other folder has one.

---

## Credits

XDen-1K-SIM is derived from [XDen-1K](https://huggingface.co/datasets/zhangjxx/XDen-1K). All geometry, textures and density measurements come from the original dataset. Please cite the original XDen-1K work ([arXiv:2512.10668](https://arxiv.org/abs/2512.10668)) and follow its licence when using this dataset.
