# hsmp-content

Konten jarak jauh launcher High State Multiplayer untuk **masa develop** (format: ADR-0006 di repo launcher).

```
launcher.json        daftar server, maintenance, pengumuman, link, versi launcher
news.json            berita dan event
android/manifest.json, windows/manifest.json   daftar file game (sekarang hanya file uji kecil)
android/files/…, windows/files/…               file game
```

Alamat untuk launcher (mode developer → URL server file):
`https://raw.githubusercontent.com/novusr/hsmp-content/main/`

Belum ditandatangani: hanya terbaca oleh build debug/pratinjau. Sebelum rilis, tanda tangani dengan
`dart run hs_manifest sign … --key-file <kunci>` dan pindahkan file game ke hosting yang sanggup file besar.
Perubahan terlihat di launcher dalam ±5–10 menit (cache GitHub + jeda ambil ulang 5 menit).
