# Content Plan Dashboard (deploy)

File: `index.html` + `vercel.json` (statis, tanpa build). `Code.gs` dipakai di Google Apps Script, bukan di repo.

## Request masuk ke Google Sheets
1. Buat Google Sheet baru (nama bebas).
2. Extensions -> Apps Script, hapus isi lama, tempel isi `Code.gs`, Save.
3. Deploy -> New deployment -> jenis Web app. Execute as: Me. Who has access: Anyone. Deploy, izinkan akses.
4. Salin URL Web app (berakhiran /exec).
5. Di `index.html`, isi `var CFG={endpoint:"URL_TADI"};` lalu commit.
Setiap request baru jadi satu baris di tab "Request".

## Cara pakai
- Pengunjung: `https://domainmu.vercel.app/` -> hanya form request.
- Admin: `https://domainmu.vercel.app/#admin` -> dashboard lengkap (data di browser admin).
