# BiliBiliAdsLitePlus.conf — 墨魚 Lite 原樣 + 零成本加料

**用途**：取代 BiliBiliAdsMax.conf（該檔含 Biliverse 1MB 腳本，實測慢）。
**原則**：只用 `reject-dict` / `echo-response` 或 6.9KB 的 `bilibili.ads.js`，**不引 1MB response.bundle.js / 215KB request.bundle.js**。

## 內容（25 條生效）

| 段 | 來源 | 條數 |
|---|---|---|
| [A] | 墨魚 Lite 原樣 8 條 | 8 |
| [B] | Biliverse ADBlock 零成本加料（reject-dict ×3 + DefaultWords echo-response） | 4 |
| [C] | 墨魚完整版零成本條目（同用 bilibili.ads.js 或 reject-dict） | 13 |

## 與 Max 的差別（拿掉的 = 慢的來源）
- ❌ 全部 13 條 Biliverse `response.bundle.js`（1.09MB）gRPC 條目
- ❌ Biliverse `request.bundle.js`（215KB）`cm.bilibili.com` 隱私上報條目
- ❌ Biliverse boxjs.json echo-response 條目
- ❌ 墨魚完整版內用 BiliUniverse 1MB 腳本的 gRPC 條目

## 實測（QX 1.10.0 build 987）
- Max 檔：Biliverse bundle 54 次 + request 12 次（~9s）+ Lite 18 次（~2s）
- Lite+：只跑 bilibili.ads.js（6.9KB），每次 0–10ms

## 安裝
QX → 重寫 → 引用：把原 Max 那條 URL 換成
`https://raw.githubusercontent.com/r666bc/minis-qx/main/Scripts/QX/BiliBiliAdsLitePlus.conf`
（原有 Max 條目請設為 enabled=false）

---

## v2 追加（2026-12-28）

`BiliBiliAdsLitePlus2.conf`：hostname 由 10 個縮到 5 個（移除 grpc.biliapi.net 等），並新增 3 條 **jsonjq**（QX 原生，無 JS 引擎）:
- `app.bilibili.com/x/v2/splash/(brand/list|event/list2)` → 刪 data.account/event_list/preload/show（同 Biliverse 做法）
- `api.bilibili.com/x/web-interface/wbi/index/top/feed/rcmd?` → .data.item |= map(select(.goto!="ad"))
- `api.bilibili.com/x/vip/ads/materials?` → .code=-404 / .message="-404" / .ttl=1 / .data=null

共 28 條生效。
