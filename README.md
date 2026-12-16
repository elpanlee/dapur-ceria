# Dapur Ceria

Resep MPASI & bekal sekolah anak (261 resep), estimasi gizi, meal plan mingguan, prep bahan per takaran, pelacak bahan baru, dan catatan reaksi anak.

- Aplikasi web (PWA): bisa dipasang di layar utama iPhone dan Android, dan bisa dibuka offline.
- Di-deploy otomatis ke Cloudflare Workers (static assets) setiap ada perubahan di branch `main`.
- File aplikasi ada di folder `public/`; pengaturan deploy di `wrangler.jsonc`.

Pengaturan di Cloudflare: build command dikosongkan, deploy command `npx wrangler deploy`.

Copyright © 2026 @Elfelio
