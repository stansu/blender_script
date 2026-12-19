# blender_script

> 🌐 [English](README.md) | 繁體中文

這是我在 2015–2017 年間、從事 3D 製作流程時寫的 Blender Python 腳本集合。內容包含 NLA 編輯、骨架命名檢查、FBX 批次匯入／匯出、材質轉換與 Material ID AOV、背面剔除切換、隨機顏色、小工具面板、語音朗讀等。

這些是舊版腳本，當年是針對當時的 Blender 版本（約 2.7x）撰寫。執行前請先確認 API 名稱與你目前的 Blender 版本（4.x／5.x）是否相容；多數腳本很小，容易修改。

## 檔案分類

| 類別 | 檔案 |
| --- | --- |
| NLA／動畫 | `add_nla.py`、`nla_toggle.py`、`playback_once.py` |
| 骨架／骨骼命名 | `check_bones_name.py`、`export_bones_name.py`、`bakeBlenderInstanceKey_multiObjects.py` |
| 批次匯入／匯出 | `batch_export_fbx.py`、`import_multi_fbx.py` |
| 材質 | `Create_Internal_Mats.py`、`internalToEevee.py`、`material_id.py`、`material_id_aov.py`、`material_use_backface_culling.py`、`random_color.py` |
| 視窗／UI | `manipulatorCycle.py`、`override.py`、`translateToggle.py`、`ui_panel_stan.py` |
| 其他 | `espeak.py`、`sculptRefineMethod.py`、`sketchup_rename_uv.py`、`updateTissue.py`、`test.py` |

## 使用方式

多數腳本可單獨執行：在 Blender 開啟 Scripting 工作區，開啟檔案後執行；或使用命令列：

```bash
blender -b --python path/to/script.py
```

部分腳本需要先選取物件、指定骨架或特定場景。請先打開檔案看上方註解，依你的場景調整路徑與物件名稱。

## 測試／驗證

沒有自動化測試。可用下列方式檢查：

```bash
python3 -m py_compile *.py
```

`py_compile` 只檢查 Python 語法，不會偵測 Blender API 變更。功能驗證需在 Blender 以代表性場景進行：開啟腳本、檢查它建立或修改的 operator／骨骼／材質，再 undo。請在 `.blend` 副本上測試。

## 備註

- 這些腳本是個人生產流程工具，不是打包好的 add-on。
- 許多修正與當時的 Blender 版本有關。
- 授權：GPL-3.0（見 `LICENSE`）。
