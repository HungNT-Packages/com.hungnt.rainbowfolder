# HungNT 3rd-party: Rainbow Folders

Asset gốc: [Rainbow Folders 2 (Borodar)](https://assetstore.unity.com/packages/tools/utilities/rainbow-folders-2-143526)

## Cài đặt

Thêm vào `Packages/manifest.json`:

```json
"com.hungnt.thirdparty.rainbowfolder": "https://github.com/HungNT-UPM/com.hungnt.thirdparty.rainbowfolder.git"
```

Hoặc Package Manager → **Add package from git URL...**:

```
https://github.com/HungNT-UPM/com.hungnt.thirdparty.rainbowfolder.git
```

## Note

- Plugin **Editor-only** — không ảnh hưởng build runtime. Ship dưới dạng `RainbowFolders.dll` (PluginImporter chỉ bật platform Editor).
- Giữ nguyên namespace asset gốc: `Borodar.RainbowFolders`.
- Layout giữ nguyên cấu trúc gốc `Plugins/Borodar/RainbowFolders` (asset gốc copy vào `Assets/Plugins/Borodar`).
- Dùng: right-click folder trong Project window → **Rainbow Folders** → chọn màu / icon / preset.
