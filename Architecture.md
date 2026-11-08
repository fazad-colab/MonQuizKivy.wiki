# 🏗️ Architecture
┌─────────────────────────────┐
│   Application Android        │
│   (Kivy / KivyMD)            │
│   - UI élèves & professeurs  │
│   - quiz hors-ligne          │
│   - synchronisation          │
└──────────────┬──────────────┘
│ HTTPS / JSON
│ (Bearer token)
┌──────────────▼──────────────┐
│   Backend Flask              │
│   (PythonAnywhere / local)   │
│   - API REST                 │
│   - sessions Bearer          │
│   - anti-triche              │
│   - salles multijoueurs      │
└──────────────┬──────────────┘
│ SQLite (WAL)
┌──────────────▼──────────────┐
│   mathquiz.db                │
│   (SQLite)                   │
└──────────────────────────────┘
