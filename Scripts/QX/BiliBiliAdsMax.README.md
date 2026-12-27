# BiliBiliAdsMax.conf — 哔哩哔哩广告净化[最全版 · Lite 为主]

以 `https://ddgksf2013.top/rewrite/BiliBiliAdsLite.conf`（墨鱼 Lite，QX UA 下載）為主線，
合併墨魚完整版獨有能力 + Biliverse ADBlock v0.7.5（QX snippet）全部能力。

## 檔案
- `BiliBiliAdsMax.conf` — 主規則檔（39 條生效規則）
- `BiliBiliAdsMax.bak.conf` — 修改前備份

## 三條來源
1. 墨魚 Lite（QX UA 需為 `Quantumult X/1.5.4`，否則 302 到首頁）→ 8 條主線
   - 去除網頁後重寫為：`https://ddgksf2013.top/scripts/bilibili.ads.js`
2. 墨魚完整版 `BiliBiliAds.conf` → 獨有的直播间 / 漫画 / 番剧影视 / 搜索填词 / 广告浮窗 / 商品推广
3. Biliverse ADBlock v0.7.5 `BiliBili.ADBlock.snippet` → 评论广告 / 弹幕 / 青少年弹窗 / 隐私追踪阻断 / gRPC 净化
   - 脚本：request.bundle.js、response.bundle.js（默认参数，无需 BoxJs）

## 結構
| 段 | 內容 | 條數 |
|---|---|---|
| [A] | 墨魚 Lite 主線（原樣） | 8 |
| [B] | 墨魚完整版獨有 | 10 |
| [C] | Biliverse ADBlock v0.7.5 QX snippet | 21 |
| [D] | 附加（CC 字幕、皮膚、漫畫完整版 jsonjq）— 默認註釋 | 0 |
| [E] | hostname 匯總 | — |

## 去重處理（QX 同 URL 只跑第一條重寫）
- `feed/index` 由 [A] 墨魚接管；Biliverse 只補 `feed/index/story`、`feed/index/relate/story`
- `splash/list`、`splash/show` 由 [A] 墨魚接管；Biliverse 只補 `splash/brand/list`、`splash/event/list2`
- `search/square` 由 [A] 墨魚接管（已從 Biliverse 段移除）
- `xlive/.../getInfoByRoom`、`xlive/.../index/feed`、`get_shopping_info` 由 [B] 墨魚接管；Biliverse 只補 `room/recList`
- `pgc/page/bangumi`、`pgc/page/cinema/tab` 由 [B] 墨魚接管（Biliverse 那條移除）
- `manga .../Flash`、`ListFlash` 由 [B] 墨魚 `reject-dict` 接管（Biliverse 那兩條註釋掉）
- [A] 的 `feed/index` 正則改為 `(\?|$)`，避免喫掉 `feed/index/story`

## 安裝（Quantumult X）
1. QX → 重寫 → 引用 → 右上角 + → 粘貼本檔案 raw URL
   （或把 `BiliBiliAdsMax.conf` 放到本機/GitHub raw，QX 用 `rewrite_remote` 一行）
2. 把第 28 行 `hostname = …` 的內容加入 QX 設定 `[mitm]` 段的 hostname
3. QX → 設置 → MITM → 生成證書 → 安裝並信任
4. 重啟 QX；哔哩哔哩清除緩存或卸載重裝

## 可選項（去掉行首 // 即啟用）
- D.1 繁体 CC 字幕轉中文簡體（需加 hostname `aisubtitle.hdslb.com, i0.hdslb.com`）
- D.2 去除統一設置皮膚
- D.3 墨魚漫畫完整版（需要 `jsonjq-response-body`，QX 需配合 KOP 解析器）
