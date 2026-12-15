# Buat Invoice

Buat invoice, penawaran harga, dan kwitansi yang rapi langsung di browser, lalu cetak atau simpan sebagai PDF. Gratis, tanpa daftar akun. Semua data tersimpan di browser pengguna.

## Fitur

**Tiga jenis dokumen**
- **Invoice**: jatuh tempo, info rekening, uang muka, dan sisa tagihan.
- **Penawaran harga**: masa berlaku. Bisa dijadikan invoice dengan satu klik dari riwayat.
- **Kwitansi**: terbilang dalam kotak, kotak meterai otomatis untuk nilai di atas Rp5 juta (UU No. 10 Tahun 2020), dan cetak 2 rangkap (asli dan arsip) dalam satu halaman A4.

**Isi dokumen**
- Logo, data usaha, dan info rekening tersimpan untuk dokumen berikutnya.
- Nomor otomatis per jenis dan per bulan, misalnya `INV/2026/12/001`, `PNW/…`, `KWT/…`.
- Daftar barang dengan jumlah desimal (1,5 kg), satuan, dan harga. Urutan bisa dipindah.
- Diskon persen atau rupiah, PPN dengan tarif yang bisa diubah, ongkos kirim atau biaya lain, dan uang muka.
- Terbilang bahasa Indonesia sampai triliun.
- Tanda tangan digambar langsung di layar atau diunggah, plus stempel LUNAS atau BELUM LUNAS.
- Pilihan warna aksen.
- Pelanggan dan barang lama muncul sebagai saran. Alamat, telepon, satuan, dan harga terisi otomatis.

**Setelah jadi**
- Pratinjau A4 langsung, cetak atau simpan PDF dengan nama file sesuai nomor dokumen. Dokumen panjang otomatis lanjut ke halaman berikutnya dengan judul tabel berulang.
- Kirim ringkasan tagihan lewat WhatsApp ke nomor pelanggan.
- Riwayat: cari, filter belum lunas atau lunas, tandai lunas, duplikat, buat kwitansi dari invoice, dan ringkasan tagihan yang belum dibayar serta yang lewat jatuh tempo.
- Ekspor dan impor cadangan dalam satu file JSON.

## Menjalankan

Cukup buka `index.html` di browser. Tidak perlu build atau server.

## Catatan

- Data hanya tersimpan di browser yang dipakai. Ekspor cadangan secara berkala.
- Kalau dokumen yang sudah ada di riwayat diganti jenisnya (misalnya invoice menjadi kwitansi), dokumen baru dibuat dan dokumen aslinya tetap utuh.
- Aplikasi ini membantu membuat dokumen. Untuk faktur pajak resmi, tetap gunakan sistem dari Direktorat Jenderal Pajak.
