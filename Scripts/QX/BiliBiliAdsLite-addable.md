# 以 墨魚 Lite 為主線 → 可從 Biliverse ADBlock v0.7.5 及墨魚完整版「加進 Lite」的條目

Lite 現有 8 條（不可動）：
```
splash/show (reject-200) · splash/list · account/myinfo · feed/index
resource/show/tab · account/mine · resource/top/activity · search/square
```

## ✅ 可加 · Biliverse ADBlock v0.7.5 (QX snippet) 獨有、Lite 完全冇覆蓋

| # | 功能 | 規則（QX 語法） | 動作 |
|---|---|---|---|
| B02 | 搜尋「大家都在搜」 | `^https?://api.vc.bilibili.com/search_svr/v\d/Search/recommend_words` | reject-dict |
| B03 | 動態「熱門話題」 | `^https?://api.vc.bilibili.com/topic_svr/v1/topic_svr` | reject-dict |
| B04 | 動態「最常訪問」 | `^https?://api.vc.bilibili.com/dynamic_svr/v1/dynamic_svr/mix_uplist` | reject-dict |
| B05 | 漫畫 Flash | `^https?://manga.bilibili.com/twirp/comic.v\d.Comic/Flash` | reject-dict |
| B06 | 漫畫 ListFlash | `^https?://manga.bilibili.com/twirp/comic.v\d.Comic/ListFlash` | reject-dict |
| B07 | 直播間商品推廣 | `^https?://api.live.bilibili.com/xlive/e-commerce-interface/v1/ecommerce-user/get_shopping_info\?` | reject-dict |
| B08 | 搜尋框預設詞 | `^https?://(grpc.biliapi.net\|app.biliapi.net\|app.bilibili.com\|app.biliapi.com)/bilibili.app.interface.v1.Search/DefaultWords$` | echo-response 空 grpc |
| B10 | B站商業上報＋第三方歸因（隱私） | `^https?://(cm.bilibili.com/cm/api/(conversion/mobile/v2\|fees/wise)\|adtrack.qianwen.com/v3/ad/(show/)?bilibili\|tkio-redirect.solar-engine.com/receive/turl/)` | script-request-header |
| B11 | 直播間 banner/shopping | `^https?://api.live.bilibili.com/xlive/(app-room/v1/index/getInfoByRoom\|app-interface/v2/(index/feed\|room/recList))` | response.bundle |
| B13 | web 首頁推薦 rcmd | `^https?://api.bili(bili.com\|api.net)/x/(web-interface/wbi/index/top/feed/rcmd\|vip/ads/materials)\?` | response.bundle |
| B15 | 番劇頁／影視頁 | `^https?://api.bili(bili.com\|api.net)/pgc/page/(bangumi\|cinema/tab\?)` | response.bundle |
| B17 | 開屏 brand/list、event/list2 | 同 B11 的 x/v2 那條 | response.bundle |
| B19 | 首頁 story | `^https?://app.bili(bili.com\|api.net)/x/v2/(splash/(brand/list\|event/list2)\|feed/index/(relate/)?story)` | response.bundle |
| B20 | 視頻詳情 gRPC（UP主推薦廣告等） | `^https?://(grpc\|app).bili(bili.com\|api.net)/bilibili.app.(view.v1.View/(View\|TFInfo\|RelatesFeed\|PlayerRelates\|ViewProgress)\|viewunite.v1.View/(View\|RelatesFeed\|AIRelateAsync\|ViewProgress\|PlayPause\|ViewEndPage)\|playerunite.v1.Player/PlayViewUnite)$` | response.bundle |
| B21 | 動態 gRPC | `.../bilibili.app.dynamic.v2.Dynamic/Dyn(All\|Video)(Personal)?$` | response.bundle |
| B22 | 播放地址 gRPC | `.../bilibili.app.playurl.v1.PlayURL/PlayView$` | response.bundle |
| B23 | 搜尋結果 gRPC | `.../bilibili.polymer.app.search.v1.Search/SearchAll$` | response.bundle |
| B24 | 彈幕 gRPC | `.../bilibili.community.service.dm.v1.DM/(DmView\|DmSegMobile)` | response.bundle |
| B25 | 青少年彈窗 | `.../bilibili.app.interface.v1.Teenagers/ModeStatus` | response.bundle |
| B26 | 評論 gRPC | `.../bilibili.main.community.reply.v1.Reply/(MainList\|DetailList\|ReplyInfo)$` | response.bundle |
| B27 | 評論編輯器商業能力 | `.../bilibili.main.community.reply.v2.Reply/SubjectDescription$` | response.bundle |
| B28 | 番劇播放 gRPC | `.../bilibili.pgc.gateway.player.v2.PlayURL/PlayView$` | response.bundle |
| B01 | Biliverse BoxJs 偏好面板 | `^https://(?:biliverse.github.io\|app.bilibili.com)/api/ADBlock(?:\?.*)?$` | echo-response |

**Lite 已覆蓋（不需重複）**：`feed/index?` 的 request-header（B09）、首頁 story（B19 已由 Lite 的 `feed/index` 接住，但要留意 Lite 正則會一併吃掉 story）

## ✅ 可加 · 墨魚完整版（BiliBiliAds.conf）獨有、Lite 冇

| 功能 | 規則 | 動作 |
|---|---|---|
| 播放頁廣告浮窗 | `^https?://api.bilibili.com/pgc/activity/deliver/material/receive` | reject-dict |
| 廣告素材上報 | `^https?://api.bilibili.com/x/vip/ads/material/report` | reject-dict |
| 播放頁小卡片 | `^https://api.bilibili.com/pgc/season/player/cards` | reject-dict |
| 點擊追番 Card | `^https?://api.bilibili.com/pgc/season/player/ogv/cards` | reject-dict |
| 相關推薦廣告 | `^https?://api.bili(api\|bili).(net\|com)/pgc/season/app/related/recommend\?` | bilibili.ads.js |
| 直播間 top banner | `^https?://api.live.bilibili.com/xlive/app-room/v1/index/getInfoByRoom` | bilibili.ads.js |
| 直播 feed 輪播 | `^https?://api.live.bilibili.com/xlive/app-interface/v2/index/feed` | bilibili.ads.js |
| 番劇／影視頁 | `^https?://api.(bilibili\|biliapi).(com\|net)/pgc/page/(bangumi\|cinema/tab\?)` | bilibili.ads.js |
| 搜尋填詞 | `^https?://app.bilibili.com/x/v\d/search/defaultwords` | reject-dict |
| DefaultWord | `^https?://(app.bilibili.com\|grpc.biliapi.net)/bilibili.app.interface.v1.Search/Default` | reject-200 |
| 漫畫（合併） | `^https?://manga.bilibili.com/twirp/comic.v\d.Comic/(Flash\|ListFlash\|GetActivityTab)` | reject-dict |

## ⚠️ 唔建議加的（會拖慢 / 冲突）
- `account/myinfo` 1080p 解鎖 → 已有
- `x/resource/show/tab` → 已有
- 新增全部 `response.bundle.js` (1MB) 條目：每個 response 都要在 JS 引擎解析 gRPC，**第一次會慢**；但如果 Biliverse 只係個別觸發，影響有限。真正令首頁慢嘅係 Lite 自身 8 條每條都跑 `bilibili.ads.js`（6.9KB）。

## 建議最小加載（快 + 全）
只加 **reject-dict / echo-response** 類（零腳本成本）：B02 B03 B04 B05 B06 B07 B08（+B01 可選）
再加 **1 條** request-header（隱私）：B10
其餘 gRPC 那批（B20–B28）要看部機夠不夠力，全部加就用回 Biliverse 全 snippet。
