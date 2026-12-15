DEEP BLUE ULTIMATE — PEMBUAT APK ANDROID

Paket ini membungkus game HTML v19.24 ke dalam aplikasi Android lokal.
Game utama berada di www/index.html. Server multiplayer tetap online melalui:
wss://deep-blue-server.enzonic.dev

CARA BUILD HANYA DENGAN HP (BUILD DI CLOUD GITHUB ACTIONS)
1. Ekstrak ZIP ini di HP.
2. Buka https://github.com dan login/buat akun.
3. Buat repository baru bernama deep-blue-ultimate-apk. Pilih Public atau Private.
4. Upload seluruh ISI folder hasil ekstrak (bukan folder luarnya) ke repository, termasuk folder .github.
   Pastikan file .github/workflows/build-apk.yml ikut ter-upload.
5. Buka tab Actions pada repository. Jika diminta, aktifkan Actions.
6. Pilih workflow "Build DEEP BLUE APK" lalu tekan Run workflow.
7. Tunggu sampai workflow selesai dengan tanda hijau.
8. Buka hasil run, bagian Artifacts, lalu unduh DEEP-BLUE-ULTIMATE-APK.
9. Ekstrak ZIP artifact. Di dalamnya ada app-debug.apk.
10. Pasang APK di Android. Jika diminta, izinkan pemasangan dari sumber ini.
11. Setelah dites di HP, unggah app-debug.apk ke MediaFire dan bagikan linknya.

CATATAN
- Ini APK debug untuk dibagikan dan dites, belum APK release bertanda tangan untuk Play Store.
- Game berjalan dari file lokal di APK; fitur multiplayer membutuhkan internet dan server Enzonic tetap aktif.
- Beberapa font/CDN eksternal di game mungkin masih memerlukan internet.
- Jangan mengubah URL WebSocket kecuali server memang diganti.
