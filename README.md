# Content Plan Dashboard (deploy)

File: `index.html` (static, tanpa build) + `vercel.json`.

## Deploy ke Vercel
1. Install CLI: `npm i -g vercel`
2. Di folder ini jalankan: `vercel --prod`
   (atau drag-and-drop folder ke vercel.com/new)

## Konfigurasi form request
Buka `index.html`, cari `var CFG={endpoint:"",wa:""}` lalu isi salah satu:
- `wa`: nomor WhatsApp admin, contoh `6281234567890`. Request dibuka sebagai pesan WA siap kirim.
- `endpoint`: URL penerima POST JSON (Formspree, Google Apps Script ke Sheets, dll).

## Cara pakai
- Pengunjung umum: `https://domainmu.vercel.app/` -> hanya melihat form request.
- Kamu (admin): `https://domainmu.vercel.app/#admin` -> dashboard penuh (Konten, Kalender, Event, Brief Ads).
- Data dashboard tersimpan di browser admin (localStorage), tidak dibagikan ke pengunjung.
