# PvP Optimizer (Fabric 1.21.11)

**Status: BELUM PERNAH di-compile atau diuji.** Server Fabric dan Mojang tidak bisa diakses
saat kode ini ditulis. Kemungkinan masih ada error build yang perlu diperbaiki.

## Build
- Lewat GitHub: upload semua isi folder ini (termasuk `.github`) ke repository, buka tab
  Actions, lalu unduh artifact `pvp-optimizer`.
- Di komputer: pasang JDK 25, jalankan `./gradlew build` (Windows: `gradlew.bat build`).

Hasil: `build/libs/pvp-optimizer-1.0.0.jar` (bytecode Java 21). Taruh di folder `mods`
bersama Fabric API.

## Cara kerja mixin
- `MultiPlayerGameModeMixin`: setelah serangan vanilla ke End Crystal, tandai crystal tersembunyi.
- `EndCrystalMixin`: crystal tersembunyi tidak bisa dibidik.
- `EntityRenderDispatcherMixin`: crystal tersembunyi tidak digambar.
- `RespawnAnchorBlockMixin`: saat anchor diledakkan di luar Nether, hapus blok di client.

Crystal muncul lagi setelah 2x ping + 150 ms (min 250, maks 2000) jika server tidak menghapusnya.
Mengisi anchor sudah diprediksi vanilla, jadi tidak diubah.

## Pengaturan
`config/pvpoptimizer.json`, atau atur tombol di Options > Controls.

## Daftar pengujian
Singleplayer:
1. Game terbuka tanpa error mixin, HUD muncul.
2. Pukul crystal dengan tangan kosong dan pedang: hilang, bisa pasang lagi.
3. Dengan Weakness tanpa senjata: crystal tetap ada.
4. Ledakkan anchor di Overworld dan End: hilang. Di Nether: tetap ada.
5. Matikan tiap tombol: perilaku kembali vanilla.

Server lokal (online-mode sesuai akunmu), tambah ping 100-200 ms (Clumsy di Windows,
`tc netem` di Linux):
1. Bandingkan ON dan OFF untuk crystal dan anchor.
2. Di area spawn protection (pemain bukan OP): anchor harus muncul kembali.
3. Crystal yang tidak bisa dihancurkan (plugin pelindung) harus muncul kembali.
4. Ganti dimensi dan reconnect: tidak ada crystal yang tetap tersembunyi.
