# Panduan Hosting Catatan di Cloudflare (Workers & Pages)

Aplikasi **Catatan** sudah dikonfigurasi penuh untuk **Cloudflare Workers & Pages** (menggunakan `wrangler.jsonc` + `worker/index.ts` + Static Assets di `dist/`), sehingga fitur **Dashboard, Firebase, PWA, dan Scan Struk Pembelian (`/api/scan-receipt`)** langsung aktif saat Anda klik **Deploy** di dashboard Cloudflare.

---

## 1. Deploy dari GitHub (`Workers & Pages → Create application → From Git repository`)

1. Ekstrak file `anggafinance-source.zip` lalu upload / push seluruh isinya ke repository GitHub Anda (`angga2fa/Uangangan`).
2. Di **Cloudflare Dashboard**, buka **Workers & Pages → + Create application → From Git repository**.
3. Pilih repository **`Uangangan`**, klik **Next**, lalu pastikan pengaturannya:
   - **Project name**: `uangangan` *(harus sama dengan `"name"` di `wrangler.jsonc`)*
   - **Build command**: `bun run build` atau `npm run build`
   - **Deploy command**: `npx wrangler deploy`
   - **Preview command**: `npx wrangler preview`
4. Klik **Deploy**.
5. Setelah deploy selesai, buka proyek **`uangangan`** di Cloudflare → **Settings → Variables and Secrets → Add**:
   - **Type**: `Secret`
   - **Name**: `GEMINI_API_KEY`
   - **Value**: API key Gemini Anda dari `https://aistudio.google.com/apikey`
   Lalu jalankan **Retry deployment / Redeploy** sekali agar `GEMINI_API_KEY` aktif.

> Catatan: Jika Anda memilih nama proyek berbeda di Cloudflare (misalnya `catatan-keuangan`), ubah baris `"name": "uangangan"` di file `wrangler.jsonc` agar sama persis dengan nama proyek di dashboard.

---

## 2. Pengaturan Wajib Firebase (`catatan-angga`)

Agar **Masuk dengan Google** dan penyimpanan Cloud berjalan di domain `.workers.dev` atau domain kustom Anda:
1. Buka **Firebase Console** → project `catatan-angga`.
2. Di **Authentication → Sign-in method**, pastikan provider **Google** sudah aktif.
3. Di **Authentication → Settings → Authorized domains**, klik **Add domain** lalu masukkan domain Cloudflare Anda (misalnya `uangangan.<subdomain>.workers.dev`).
4. Di **Firestore Database → Rules**, pastikan `firestore.rules` terbaru sudah dipublikasikan.

---

## 3. Cek Setelah Online

- Buka `https://<domain-anda>/api/health` → harus tampil `{"ok":true,"platform":"cloudflare-pages"}` (atau status `200 OK`).
- Buka halaman utama, coba login Google atau Mode Tamu, muat ulang halaman, dan uji fitur **Scan Struk**.
