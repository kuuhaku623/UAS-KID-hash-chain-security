# UAS-KID-hash-chain-security
🔐 Log Audit Koperasi Anti-Manipulasi

Membuktikan bahwa catatan transaksi tidak diutak-atik setelah dicatat

📌 Daftar Isi

Latar belakang · Cara kerja · Hasil · Cara menjalankan · Struktur · Batasan · Tim

🎯 Latar Belakang

Koperasi mahasiswa mencatat transaksi simpan-pinjam dalam file log yang diperiksa auditor setiap akhir bulan. Auditor harus yakin bahwa:

tidak ada baris yang diubah, dihapus, disisipkan, atau ditukar, dan
log benar-benar diterbitkan bendahara resmi.

Kami membangun sistemnya, menyerangnya sendiri, lalu mengukur lapisan mana yang bertahan.

⚙️ Cara Kerja
Transaksi
Hash chain
HMAC
Merkle tree per 512 entri
Tanda tangan bendahara
Auditor
Lapisan	Yang dijaga
Hash chain SHA-256	Integritas dan urutan
HMAC-SHA256	Autentikasi antarpemegang kunci
Merkle tree	Lokalisasi dan bukti per entri
Ed25519	Keaslian penerbit dan nirsangkal

Setiap entri menyimpan id, timestamp, data, prev_hash, hash, dan hmac. Setiap batch menghasilkan satu checkpoint berisi nomor batch, jumlah entri, root Merkle, dan waktu, yang ditandatangani bendahara.

📊 Hasil Evaluasi

Konfigurasi: seed 2123 · 5.000 entri · batch 512 · 10 checkpoint.

Deteksi serangan
Kode	Serangan	V-hash	V-hmac	V-ttd
A1	Ubah nilai satu baris	✅	✅	✅
A2	Hapus baris	✅	✅	✅
A3	Sisipkan baris palsu	✅	✅	✅
A4	Tukar urutan	✅	✅	✅
A5	Hitung ulang hash tanpa kunci	❌	✅	✅
A6	Hitung ulang dengan kunci HMAC bocor	❌	❌	✅
A7	Potong entri terakhir	❌	❌	✅

✅ terdeteksi · ❌ lolos · V-ttd mendeteksi ketujuh skenario yang diuji.

Matriks deteksi serangan

Kinerja
Jumlah entri	Verifikasi penuh	Bukti Merkle satu entri
1.000	31,53 ms	2,74 ms
10.000	334,17 ms	2,90 ms

Grafik waktu verifikasi

Verifikasi penuh tumbuh hampir linear, sedangkan bukti satu entri hampir tetap (9 hash per batch 512). Angka waktu bergantung pada perangkat. Overhead kriptografi sekitar 96 byte mentah per entri.

🚀 Cara Menjalankan
bash
git clone https://github.com/USERNAME/audit-log-koperasi.git
cd audit-log-koperasi

python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt

Notebook eksperimen

bash
jupyter notebook notebooks/Proyek_KID_2026_Audit_log_selesai.ipynb

Verifikator mandiri (hanya memerlukan log, checkpoint, dan public key)

bash
python src/buat_data.py
python src/verifikator.py data/log.jsonl data/checkpoint.json data/public_key.pem

Coba ubah satu angka jumlah di data/log.jsonl, lalu verifikasi ulang. Contoh keluaran jika baris 2501 diubah:

text
TIDAK VALID (1 temuan)
 - baris 2501: isi tidak cocok dengan hash

Pengujian

bash
python -m unittest discover -s tests -v
📁 Struktur Repositori
text
audit-log-koperasi/
├── notebooks/     # eksperimen lengkap beserta keluarannya
├── src/           # primitif, pembuat data, dan verifikator mandiri
├── tests/         # uji serangan terhadap verifikator mandiri
├── hasil/         # grafik hasil evaluasi
├── docs/          # laporan evaluasi keamanan
├── requirements.txt
└── README.md

📄 Analisis lengkap ada di laporan evaluasi keamanan.

⚠️ Batasan
Kunci HMAC diturunkan dari seed agar simulasi bisa diulang. Jangan dipakai di sistem nyata.
Penghapusan batch terakhir beserta checkpoint-nya dan kebocoran private key belum ditangani. Auditor sebaiknya menyimpan salinan checkpoint sendiri.
Public key harus diterima auditor lewat jalur tepercaya, bukan bersama file log.
Rotasi kunci dengan key_id masih berupa usulan.
Ketidakcocokan root Merkle hanya bisa ditunjuk per rentang batch.
👥 Tim
Nama	Bagian presentasi
Akeyla Fadilah Alfath Herliyanantha	Konfigurasi dan kunci
Pandu Sakti Weldiansah	Primitif, log, dan rantai hash
Muhammad Pasha Paksi Pasukopati	Verifikator dan serangan
Fahmi Nafiandika Saputra	Analisis dan kesimpulan
