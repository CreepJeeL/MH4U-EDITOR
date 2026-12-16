# Validasi — apa yang terbukti dan apa yang belum

Input: `user1` dari `MH4U save.zip` milik pengguna (81.408 byte). File ini **tidak** disertakan di repo.

## Terbukti pada save asli
Dijalankan dengan kode inti Java yang sama dengan aplikasi, dan crypto lewat **port Java 1:1 dari `Mh4uSave.kt`** (bukan Kotlin-nya sendiri):

| Pemeriksaan | Hasil |
|---|---|
| Dekripsi, magic 16, checksum | cocok |
| Dekripsi → enkripsi tanpa edit | **identik byte-per-byte** dengan file asli (juga untuk `encryptVerified`) |
| Profil | `JeeLxD`, HR 1, HR Points 2610, Zenny 14795 |
| Offset terkonfirmasi | Item Box 181 slot terpakai; Equipment Box 32 rekaman (rapat, 0–31); 7 salinan perlengkapan terpasang identik dengan isi box; Palico "Miko" (EXP 5460) dan "Calico" (EXP 280); rekaman #51 hanya sisa flag; Guild Quest kosong |
| Validator pada save asli | 0 temuan |
| Tidak ditemukan penghitung jumlah item/equipment | pemindaian nilai 181/182 (item) tidak menemukan apa pun di luar region yang dikenal; untuk 32 (equipment) hasilnya tidak konklusif |
| Edit nyata (tambah item, tambah equipment, jewel pada senjata terpasang, rename + EXP Palico) | validasi lolos; hanya 8–12 byte plaintext berubah |
| **Dekripsi independen** hasil ekspor memakai Python (`cryptography`/Blowfish), bukan kode proyek | checksum valid; nilai edit tepat di offset turunan source C#; profil, indeks terpasang, Palico tim, Guild Quest identik |

## Tes otomatis
- `CoreSelfTest`: 199 pemeriksaan sintetis (tabel nama, Item, Equipment, talisman, gear terpasang, Palico, Guild Quest, validator, penjaga byte, crypto, file rusak) + 19 pemeriksaan pada save asli (opsional, `MH4U_USER1`). Semua lulus.
- **Uji mutasi:** 8 kerusakan sengaja pada kode inti (mis. tanpa sinkronisasi salinan terpasang, relic boleh ditulis, penjaga dimatikan) → seluruhnya terdeteksi oleh tes.
- Seluruh kode Java (core, UI, tes) lolos `javac` terhadap stub Android (`tools/localcheck`); typo yang disisipkan sengaja terdeteksi.

## BELUM terbukti
- `Mh4uSave.kt` hasil perubahan **belum dikompilasi** (perubahan kecil: `encryptVerified`, `buffer`, `fromPlain`, `@JvmStatic`).
- **Build Gradle dan APK belum pernah berhasil**; UI belum dikompilasi terhadap `android.jar` asli (stub ditulis dari ingatan API, jadi tidak membuktikan kecocokan tanda tangan).
- Aplikasi belum dijalankan di perangkat/emulator Android (tata letak, dialog, picker, alur SAF).
- Hasil edit **belum dimuat di 3DS atau Citra**; tidak ada bukti game menerimanya tanpa masalah.
- **Guild Quest belum teruji pada data nyata** (save contoh tidak punya quest aktif); hanya diuji dengan data sintetis.
- Aturan yang tak terverifikasi: batas EXP Palico, batas level quest 140, kecocokan jewel–slot, nama Waist.
