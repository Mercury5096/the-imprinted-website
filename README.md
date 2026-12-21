# 《銘印病棟：殘像》The Imprinted: Residual

Unity 2D 恐怖探索課堂專案。`Assets/Scenes/GameStart.unity` 是 Build Settings 的正式入口；`Prototype_1F.unity` 已接入手機與 E01／E02 證據原型，`Prototype_B1.unity`、`Prototype_Final.unity` 已建立樓層切換基礎。

## 開場與開發測試

請從 `GameStart.unity` 執行完整流程。`Assets/Game/Art/Evidence/video/GameStart/Game opening.mp4` 已接到入口場景；影片播完後切換至 `gameStart.png`，主選單淡入。選單尺寸依 Game View 解析度等比例調整，包含 4K 縮小預覽。主選單可開新遊戲、讀取 1 個自動槽／3 個手動槽及瀏覽成就；有自動存檔時，開新遊戲前會要求確認覆寫。精彩回顧仍未接入。選取 `GameStartController` 物件可在 Inspector 更換 `Opening Animation` 影片與 `Menu Background` 圖片。1F 開場台詞在 `Prologue1F` 物件設定；`GameStartController` 的 `Intro Dialogue` 僅是其他場景沒有序章控制器時的備援欄位。

主選單選項在滑鼠移入時會亮起；讀檔頁顯示各存檔槽狀態，成就頁列出已配置的成就。沒有成就資料時會顯示空狀態。

舊版 `GameStart.mp4` 曾回報 H.264 時間戳異常及音訊緩衝溢位；這是歷史紀錄，不代表目前 `Game opening.mp4` 的編碼狀況。新素材尚未完成播放品質驗收。播放時影片直接輸出至開場相機，主選單再使用獨立圖片，避免對每幀影片做額外的全螢幕 IMGUI 貼圖繪製。

若影片在 Editor 的 Game View 仍卡頓，先改用一般解析度重測，再用實際目標平台的 Development Build 測試同一段影片。舊的 H.264 警告不代表目前檔案仍有相同問題，也不能只憑 Editor 表現判定正式版播放品質。

開發測試時，在同一物件勾選 `Enable Debug Mode`，再獨立設定 `Skip Opening Animation`、`Skip Main Menu`、`Skip Intro Dialogue`、`Start Floor` 與 `Spawn Point`。`Spawn Point` 留空會使用該場景原本 Player 位置；指定時填該樓層 `SceneSpawnPoint.spawnId`，例如 B1 的 `From1F`／`FromFinal`、Final 的 `FromB1`、1F 的 `FromB1`。`Load Test Save` 會讀取測試環境的自動槽。Editor／Development Build 的 Run 與 Collection 位於 `Application.persistentDataPath/test-profile/`，正式建置使用獨立正式資料路徑。

## 1F 序章劇情

從 `GameStart.unity` 選「開新遊戲」會在 1F 播放黑屏甦醒文字、淡入場景，再以空白鍵推進主角獨白；對話逐字顯示，第一次按空白鍵補完當句，下一次進入下一句。結束後以黑色底框顯示移動、空白鍵調查／互動提示與「尋找離開醫院的方法」；操作提示至少顯示 8 秒，玩家移動後才消失。`Intro_Door` 首次調查後播放手機教學，並以黑色底框提示按 P 開手機、遇到異常訊號時使用相機拍照調查；`Intro_Notice` 可重複閱讀，但首次閱讀的獨白只播一次。若直接走向護理站，手機教學會先補播，再響起電話並更新探索目標。電話可依原有互動流程調查；這階段不發放新 Evidence。

自由探索時，畫面右上角的 `ESC 操作說明` 可開啟暫停選單，查看操作說明／遊戲提示、儲存或讀取 Run、瀏覽成就、返回首頁或退出遊戲。手動槽覆寫前會再次確認；返回首頁可選擇儲存、不儲存或取消。暫停時停止遊戲時間與音效。若手機已開啟，ESC 會先關閉放大照片、再關閉手機；閱讀公告時，ESC 可關閉公告。正式遊戲的暫停選單掛在 `GameStartController` 物件上的 `GamePauseMenuController`，說明文字可在 Inspector 修改。退出遊戲在 Editor 會停止 Play；正式建置會關閉程式。

在 1F Hierarchy 選取 `Prologue1F`：`Prologue1FController` 的各組 Lines／Notice Text 可改台詞，Audio Clips 可更換六個音效，`StoryDialogueController` 可調整逐字速度。`Intro_Door` 與 `Intro_Notice` 的 `PrologueInteractable` 可調互動距離。音效素材統一位於 `Assets/Game/Audio/`；六個建議音效目前均已綁定，單一 AudioClip 遺失時事件仍可完成。電話鈴聲沿用 `Phone_E01` 的 AudioSource、動畫及調查流程。

Debug 測試可在 `GameStartController` 勾選 `Enable Debug Mode`、`Skip Main Menu`、`Skip Intro Dialogue`，直接進 1F 並跳過甦醒與獨白；`Intro_Door`、`Intro_Notice` 和護理站前置事件仍可獨立測試。開始 B1／Final 時不執行 1F 序章。序章狀態由 Run Save 保存，跨樓層與讀檔還原；新遊戲重置。E01 仍由現有 `PhoneInvestigationInteraction`、`PhoneUIController` 和 Evidence Zone 處理，序章只提供首次鈴聲前的引導。

## Git 執行檔位置（本機）

這台電腦的 `git` 目前不在 PowerShell 的 PATH；已安裝的 GitHub Desktop 內含 Git：

`C:\Users\Administrator\AppData\Local\GitHubDesktop\app-3.6.11\resources\app\git\cmd\git.exe`

例如在專案根目錄執行 `& 'C:\Users\Administrator\AppData\Local\GitHubDesktop\app-3.6.11\resources\app\git\cmd\git.exe' status`。GitHub Desktop 更新後版本資料夾可能改名，可在 `$env:LOCALAPPDATA\GitHubDesktop\app-*\resources\app\git\cmd\git.exe` 尋找新版路徑。

## AI 開發前閱讀

1. [核心系統規則](Docs/SYSTEM_RULES.md)：現行行為、擴充邊界、回歸項目。
2. [專案地圖](Docs/PROJECT_MAP.md)：場景、腳本、素材與未完成項。
3. 依任務讀對應 C#、Scene；需要近期手機修正背景時再讀 [手機功能交接](START/手機功能交接_2026-11-10.md)。

歷史設計與進度文件見 `START/`、`Assets/Game/Design/`；已核對的重複純文件及原位置紀錄見 [封存索引](Docs/_Archive/ARCHIVE_INDEX.md)。歷史文件與目前程式不一致時，以現有實作為技術事實並標記差異。
