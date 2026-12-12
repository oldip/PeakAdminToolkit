# PEAK Admin Toolkit 1.0.1

[English](README.md) · [下載](https://github.com/oldip/PeakAdminToolkit/releases) · [翻譯貢獻](docs/CONTRIBUTING.zh-TW.md)

PEAK 的 BepInEx 管理工具。按 **F8** 開啟介面，視窗依解析度縮放。
支援英文、簡體與繁體中文。

## 功能

| 頁面 | 功能 |
|---|---|
| 概覽 | 目前語言與 Host／Client 狀態 |
| 物品 | 物品卡片、遊戲圖示、分類、多語言搜尋與生成 |
| 自身工具 | 無敵、無限體力、飛行、免摔傷、清除負面狀態 |
| 玩家 | 正常／無懲罰復活、自己的完全重生、傳送與掉落物找回 |
| 世界 | 當天時刻調整、全隊傳送至下一區營火旁、山頂或地深冥淵出口 |

Host、Client 都可提出生成與復活請求；PEAK 3.1.0 起，遊戲只接受房主發起的
玩家傳送，因此非房主的傳送按鈕會顯示提示且不可用。自身工具只作用於自己。
掉落物找回需要 Host，只列出昏迷／死亡時自動掉落且仍在地上的物品，不包含主動丟棄的物品。
時刻與全隊傳送請求支援 Host／Client。

自己的完全重生在正常、受傷、詛咒、昏迷或死亡時均可使用。
自己可清除詛咒與可清除狀態，補滿可用體力。存活／昏迷恢復保留手持物與背包；
只有死亡時使用遊戲原生復活流程。
時刻按鈕為 05:00、13:00、21:00、01:00。

無懲罰復活略過新增詛咒與飢餓，不保證補滿體力或移除既有狀態。
飛行保留碰撞，飛行中及結束後兩秒免摔傷。全隊跳區不會點燃營火；地深冥淵可傳送至出口傳送門旁，再自行進入。
特殊變體、未使用物品與大廳玩具可在「其他」篩選中開啟。

## 安裝

1. 安裝 PEAK 的 BepInEx。
2. 從 Releases 下載 `PeakAdminToolkit-1.0.1.zip` 並解壓。
3. 關閉 PEAK，將 `PeakAdminToolkit.dll` 放入 `BepInEx/plugins`。
4. 啟動遊戲，按 F8。只保留一個工具版本。

描述與介面翻譯已內建，執行時只需要工具 DLL。
自身工具預設關閉；關閉視窗仍保持開啟中的工具，停用模組或切換場景會重設。

## 設定

| 設定 | 選項 |
|---|---|
| General.Enabled | 啟用／停用工具 |
| Interface.ToggleKey | 預設 F8；None 停用快捷鍵 |
| Interface.Language | Auto、en、zh-CN、zh-TW；Auto 跟隨 PEAK |

## 建置

需要 Windows、.NET SDK，以及本機 PEAK／BepInEx 參考檔。

```powershell
.\tests\run.ps1 -ManagedDirectory '<PEAK>\PEAK_Data\Managed' -BepInExCoreDirectory '<PEAK>\BepInEx\core'
.\build.cmd -ManagedDirectory '<PEAK>\PEAK_Data\Managed' -ReferenceDirectory '<PEAK>\BepInEx\core'
.\package.ps1
.\tests\check-release.ps1
```

建置結果位於 `out/`，翻譯原始碼位於 `locales/`。
程式碼與翻譯貢獻方式見 [貢獻指南](docs/CONTRIBUTING.zh-TW.md)。

## 授權

[MIT](LICENSE)。物品描述致謝與授權見 [來源聲明](THIRD_PARTY_NOTICES.md)。
