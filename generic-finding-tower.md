# Plan: React Dashboard untuk WbsBackupService

## Context
Membuat dashboard frontend menggunakan React + Vite + Tailwind CSS untuk memonitoring dan mengelola MariaDB Backup Service. Dashboard ini akan mengkonsumsi REST API yang sudah ada di `/api/backup`.

## API Endpoints yang Digunakan

| Method | Endpoint | Fungsi |
|--------|----------|--------|
| GET | `/api/backup/health` | Health check service & database |
| GET | `/api/backup/status` | Status, statistik, dan daftar backup terbaru |
| GET | `/api/backup/config` | Konfigurasi backup saat ini |
| POST | `/api/backup/execute` | Trigger backup manual |
| GET | `/api/backup/files` | Daftar semua file backup |
| DELETE | `/api/backup/files/{filename}` | Hapus file backup |
| POST | `/api/backup/cleanup` | Trigger cleanup backup lama |

## Struktur Folder

```
wbsBackupService/
└── frontend/
    ├── index.html
    ├── package.json
    ├── vite.config.js
    ├── tailwind.config.js
    ├── postcss.config.js
    └── src/
        ├── main.jsx
        ├── App.jsx
        ├── index.css
        ├── api/
        │   └── backupApi.js          # API service layer
        ├── components/
        │   ├── Header.jsx            # Header dengan title
        │   ├── StatusCard.jsx        # Card untuk status metrics
        │   ├── HealthIndicator.jsx   # Database connection status
        │   ├── BackupTable.jsx       # Tabel daftar backup files
        │   ├── ActionButtons.jsx     # Execute backup, cleanup buttons
        │   └── ConfigDisplay.jsx     # Display konfigurasi
        └── hooks/
            └── useBackupData.js      # Custom hook untuk fetch data
```

## Fitur Dashboard

### 1. Status Overview (Top Section)
- Status koneksi database (online/offline dengan indikator warna)
- Scheduler enabled/disabled
- Schedule info (daily at XX:XX atau cron expression)
- Total backup count
- Total backup size

### 2. Quick Actions
- **Execute Backup** - Trigger backup manual (button dengan loading state)
- **Cleanup** - Trigger cleanup backup lama
- **Refresh** - Refresh data dashboard

### 3. Backup Files Table
- Kolom: Filename, Size, Created Date, Compressed, Actions
- Action: Delete file backup
- Sorting by date (newest first)
- Pagination (optional)

### 4. Configuration Display
- Database config (host, port, name)
- Storage path
- Retention settings

## Tech Stack
- **Vite** - Build tool
- **React 18** - UI library
- **Tailwind CSS** - Styling
- **Axios** - HTTP client
- **React Icons** (optional) - Icons

## Implementation Steps

### Step 1: Setup Project
- Buat folder `frontend`
- Inisialisasi Vite + React
- Install dependencies: axios, tailwindcss, postcss, autoprefixer
- Configure Tailwind CSS

### Step 2: API Service Layer
- Buat `api/backupApi.js` dengan fungsi untuk setiap endpoint
- Configure base URL (gunakan env variable untuk flexibility)

### Step 3: Custom Hooks
- Buat `hooks/useBackupData.js` untuk fetch dan refresh data

### Step 4: Components
- `Header.jsx` - Judul dashboard
- `StatusCard.jsx` - Card untuk metrics
- `HealthIndicator.jsx` - Badge status koneksi
- `BackupTable.jsx` - Tabel dengan delete action
- `ActionButtons.jsx` - Button group untuk actions
- `ConfigDisplay.jsx` - Pre/formatted config display

### Step 5: Main App Assembly
- Gabungkan semua components di `App.jsx`
- Add auto-refresh interval (optional, setiap 30 detik)
- Error handling dan loading states

### Step 6: Styling & Polish
- Responsive design (mobile-friendly)
- Loading spinners
- Toast notifications untuk actions
- Color scheme: green untuk success, red untuk error, blue untuk info

## Files to Create

1. `frontend/package.json`
2. `frontend/vite.config.js`
3. `frontend/tailwind.config.js`
4. `frontend/postcss.config.js`
5. `frontend/index.html`
6. `frontend/src/main.jsx`
7. `frontend/src/App.jsx`
8. `frontend/src/index.css`
9. `frontend/src/api/backupApi.js`
10. `frontend/src/hooks/useBackupData.js`
11. `frontend/src/components/Header.jsx`
12. `frontend/src/components/StatusCard.jsx`
13. `frontend/src/components/HealthIndicator.jsx`
14. `frontend/src/components/BackupTable.jsx`
15. `frontend/src/components/ActionButtons.jsx`
16. `frontend/src/components/ConfigDisplay.jsx`

## Verification
1. Run `npm install` di folder frontend
2. Run `npm run dev` untuk start dev server
3. Pastikan backend Spring Boot running di port 8080
4. Test semua fitur:
   - Lihat status dashboard
   - Execute backup manual
   - Lihat daftar backup files
   - Delete backup file
   - Trigger cleanup
5. Check responsive di berbagai ukuran layar
