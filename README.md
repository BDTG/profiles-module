# profiles-module

Module `profiles` cho [modular-app-framework](https://github.com/BDTG/modular-app-framework):
quản lý **DomainProfile** — gán chiến lược chống DPI theo (WiFi + domain), lưu
`%LOCALAPPDATA%\mf-profiles\` (atomic write).

## Build

```powershell
# 1. (1 lần) Tạo NuGet local feed — chạy trong framework repo:
#    powershell -File src/scripts/publish_local_feed.ps1
# 2. Build module:
dotnet build -c Release
```

## Ops (JSON-RPC qua ModuleHost)

- `profiles.save` `{domain, networkName, strategy, rawArgs}` — lưu/ghi đè profile
- `profiles.list` `{network?}` — danh sách profile (lọc theo mạng nếu có)
- `profiles.delete` `{domain, networkName}`
- `profiles.network` — tên WiFi hiện tại (netsh)
