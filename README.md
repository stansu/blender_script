# blender_script

> 🌐 English | [繁體中文](README.zh-TW.md)

A collection of Blender Python scripts I wrote between 2015 and 2017 while working with 3D production pipelines. They cover NLA editing, rig/bone-name checks, batch FBX import/export, material conversions and material-ID AOVs, backface-culling toggles, random colours, small UI panels, text-to-speech and more.

These are legacy scripts: they were written for the Blender versions of that period (around 2.7x). Check the API names against your Blender version (4.x / 5.x) before running; most are small and easy to adapt.

## What is in here

| Area | Files |
| --- | --- |
| NLA and animation helpers | `add_nla.py`, `nla_toggle.py`, `playback_once.py` |
| Rigging / bone names | `check_bones_name.py`, `export_bones_name.py`, `bakeBlenderInstanceKey_multiObjects.py` |
| Batch import / export | `batch_export_fbx.py`, `import_multi_fbx.py` |
| Materials | `Create_Internal_Mats.py`, `internalToEevee.py`, `material_id.py`, `material_id_aov.py`, `material_use_backface_culling.py`, `random_color.py` |
| Viewport / UI helpers | `manipulatorCycle.py`, `override.py`, `translateToggle.py`, `ui_panel_stan.py` |
| Other helpers | `espeak.py`, `sculptRefineMethod.py`, `sketchup_rename_uv.py`, `updateTissue.py`, `test.py` |

## Usage

Most scripts are standalone: open Blender, switch to the Scripting workspace, open the file and run it, or run headlessly:

```bash
blender -b --python path/to/script.py
```

Some scripts expect a selected object, active armature, or specific scene setup. Open the file first and read the top comments; adjust paths and object names for your scene.

## Tests / verification

There is no automated test suite for these legacy scripts. Verify with:

```bash
python3 -m py_compile *.py
```

`py_compile` only checks Python syntax and will not catch Blender API changes. Functional checks must be done in Blender with a representative scene (open the script, inspect the operator/bone/material it creates or modifies, then undo). Test on a copy of your `.blend` file.

## Notes

- These scripts were written for personal production workflows; they are not packaged add-ons.
- Many of the fixes are Blender-version specific.
- License: GPL-3.0 (see `LICENSE`).
