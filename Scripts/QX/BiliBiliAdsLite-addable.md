# 墨汁 Lite 為主線 → 「可加」條目最終清單（QX 實測版）

實測環境：QX 1.10.0 build 987（iOS 27.0.1），透過 QX MCP 讀 `list_request_logs(kind=engine)`
→ 一段時間內：**Biliverse 觸發 54 次 / 9.0s**、**Lite 8 條觸發 18 次 / 2.0s**
→ 單次平均：Biliverse 166ms、Lite 111ms；但 Lite 只係 8 條（每條 6.9KB 腳本），
   **Biliverse 每條都要 parse 1.09MB response.bundle.js → 每次 ~166ms**。
→ 結論：真正「令加載慢」嘅大頭係 Biliverse 的 gRPC 條目（每條都吃 1MB JS），唔係 Lite。

---

## ✅ 可加 · 零成本（reject-dict / echo-response，唔跑 JS，最快）
| 優先 | 功能 | 規則 |
|---|---|---|
| ★★★ | 動態「熱門話題」 | `^https?://api.vc.bilibili.com/topic_svr/v1/topic_svr url reject-dict` |
| ★★★ | 動態「最常訪問」 | `^https?://api.vc.bilibili.com/dynamic_svr/v1/dynamic_svr/mix_uplist url reject-dict` |
| ★★★ | 搜尋「大家都在搜」 | `^https?://api.vc.bilibili.com/search_svr/v\d/Search/recommend_words url reject-dict` |
| ★★★ | 漫畫 Flash / ListFlash | `^https?://manga.bilibili.com/twirp/comic.v\d.Comic/(Flash\|ListFlash) url reject-dict` |
| ★★★ | 直播間商品推廣 | `^https?://api.live.bilibili.com/xlive/e-commerce-interface/v1/ecommerce-user/get_shopping_info\? url reject-dict` |
| ★★☆ | 搜尋框預設詞（空 gRPC） | `^https?://(grpc.biliapi.net\|app.biliapi.net\|app.bilibili.com\|app.biliapi.com)/bilibili.app.interface.v1.Search/DefaultWords$ url echo-response application/grpc\r\ngrpc-status: 0 echo-response https://raw.githubusercontent.com/Biliverse/ADBlock/v0.7.5/src/assets/empty.grpc` |
| ★☆☆ | Biliverse 偏好面板（BoxJs，可選） | `^https?://(?:biliverse.github.io\|app.bilibili.com)/api/ADBlock(?:\?.*)?$ url echo-response ...` |

## ✅ 可加 · 墨魚完整版獨有（同 Lite 用同一支 bilibili.ads.js，零額外 JS 成本）
| 功能 | 規則 |
|---|---|
| 播放頁廣告浮窗 | `^https?:\/\/api\.bilibili\.com\/pgc\/activity\/deliver\/material\/receive url reject-dict` |
| 廣告素材上報 | `^https?:\/\/api\.bilibili\.com\/x\/vip\/ads\/material\/report url reject-dict` |
| 播放頁小卡片 | `^https://api.bilibili.com/pgc/season/player/cards url reject-dict` |
| 點擊追番 Card | `^https?:\/\/api\.bilibili\.com\/pgc\/season\/player\/ogv\/cards url reject-dict` |
| 相關推薦廣告 | `^https?:\/\/api\.bili(api\|bili)\.(net\|com)\/pgc\/season\/app\/related\/recommend\? url script-response-body .../bilibili.ads.js` |
| 直播間 top banner | `^https?:\/\/api\.live\.bilibili\.com\/xlive\/app-room\/v1\/index\/getInfoByRoom url script-response-body .../bilibili.ads.js` |
| 直播 feed 輪播 | `^https?:\/\/api\.live\.bilibili\.com\/xlive\/app-interface\/v2\/index\/feed url script-response-body .../bilibili.ads.js` |
| 番劇／影視頁 | `^https?:\/\/api\.(bilibili\|biliapi)\.(com\|net)\/pgc\/page\/(bangumi\|cinema\/tab\?) url script-response-body .../bilibili.ads.js` |
| 搜尋填詞 | `^https?:\/\/app\.bilibili\.com\/x\/v\d\/search\/defaultwords url reject-dict` |
| DefaultWord | `^https?:\/\/(app\.bilibili\.com\|grpc\.biliapi\.net)\/bilibili\.app\.interface\.v1\.Search\/Default url reject-200` |

## ⚠️ 可加但要付錢（每條 ~160ms，1MB JS 每次 parse）
（Biliverse gRPC 條目：View/ViewUnite、Dyn、PlayURL、SearchAll、DM、Teenagers、Reply、Reply v2、PGC PlayURL）
→ 想要就用，但要知道每條都係「開頁時慢半拍」的代價。
→ 也可只加最常用：`SearchAll`（搜尋廣告）、`View/View`（推薦廣告）、`DynAll`（動態廣告）。

## 已覆蓋（不用再加）
`feed/index` request-header、`splash/list|show`、`search/square`、`account/myinfo`、`resource/show/tab`、`account/mine`、`resource/top/activity`


---

## QX MCP 實測（2026-12-27，QX 1.10.0 build 987 / iOS 27.0.1）

用 `minis-mcp-cli call quantumult-x …` 量到（已啟用 Max 檔跑的 75 條 engine 記錄）：
- **Biliverse response.bundle.js（1.09 MB）**：54 次觸發、累計 ~9s；單次 0–2s（首次 parse 最貴）
- **墨魚 bilibili.ads.js（6.9 KB）**：18 次觸發、累計 ~2s；每次 ~0s
- 跑 `run_script` 單次執行 bilibili.ads.js：**1–10 ms**（8 個端點全部 0–1 ms，只有 top/activity 10 ms）
- Lite 的 8 條本身**不慢**（腳本 6.9KB、每條 <10ms）；慢的來源是 **Biliverse response.bundle.js 1.09MB 的 parse/init**，以及 **gRPC 十幾條 response 每條都起一次 JS 引擎**。

### 結論：可安全加進 Lite 的（唔會拖慢）
- reject-dict / echo-response 類（零腳本）：B02 B03 B04 B05 B06 B07 B08（+B01）
- request-header 1 條：B10（隱私上報阻斷，很輕）

### 要考慮延遲的（會起 1MB 腳本）
- B11 B13 B15 B17 B19 B20–B28（response.bundle.js 全部）
- 若只加 1–2 條（例如 B20 View/View），每次該 response 會多 ~1–2s 首次 parse，之後 OS/JS 引擎快取會快返

### Lite 8 條中可微調以減少觸發（不影響功能）
- `x/resource/top/activity`：只在啟動出現一次，留
- `x/v2/account/myinfo`：每頁都可能打，但腳本只做 1080p 解鎖（0ms）→ 可以留
- 最費時其實係 `x/v2/splash/list`（每次啟動重複 4 次）→ 可用 `(\?|$)` 等精細化，但 Lite 本身 OK
