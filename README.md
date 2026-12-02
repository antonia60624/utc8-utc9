# utc8-utc9

> Two time zones, one present.

```
  UTC+8 · Taipei              UTC+9 · Tokyo
  ┌──────────────┐            ┌──────────────┐
  │   20:00:00   │  ── 1h ──▶ │   21:00:00   │
  └──────────────┘            └──────────────┘
```

A tiny static page that keeps two clocks in sync, one hour apart.
Everything else is encrypted (`AES-256-GCM`, key derived with `PBKDF2-SHA256`) and only opens with the right key.

| | |
|---|---|
| window | `2026.12.03 → 2026.12.13` |
| zones | `Asia/Taipei` · `Asia/Tokyo` |
| build | `0117` · `0428` |
| updates | nightly, before 20:00 UTC+8 |

No key, no present.
