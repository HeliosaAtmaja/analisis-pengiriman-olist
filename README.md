# Keterlambatan Pengiriman vs Rating Pelanggan: Olist E-Commerce

Proyek portofolio analisis data menggunakan **SQL (DuckDB)** dan **Python** pada data asli marketplace Brasil, Olist: sekitar 99 ribu pesanan periode 2016–2018.

**Pertanyaan bisnis:**
> Seberapa besar keterlambatan pengiriman merusak rating pelanggan, dan di wilayah serta kategori produk mana masalahnya paling parah?

📓 Notebook: [`Analisis_Pengiriman_vs_Rating_Olist.ipynb`](Analisis_Pengiriman_vs_Rating_Olist.ipynb)

## Temuan Utama

| Metrik | Tepat waktu | Terlambat |
|---|---|---|
| Jumlah pesanan (delivered) | 89.936 (93,2%) | 6.534 (6,8%) |
| Rata-rata rating | 4,29 | 2,27 |
| Rating buruk (1–2 bintang) | 9,2% | 62,4% |

1. **Keterlambatan jarang, tetapi dampaknya besar.** Pesanan terlambat hanya 6,8% dari total, namun menyumbang **32,5% dari seluruh ulasan buruk** (3.979 dari 12.236).
2. **Rating hampir terpotong separuh.** Rata-rata rating turun dari 4,29 menjadi 2,27. Pelanggan yang menerima barang terlambat **6,8 kali lebih mungkin** memberi rating 1–2 bintang.
3. **Wilayah lebih menentukan daripada kategori produk.** Tingkat keterlambatan per wilayah berkisar **4,0%–17,4%**, sedangkan per kategori hanya **4,3%–8,1%**.
4. **Rio de Janeiro (RJ) adalah prioritas utama.** Tingkat terlambatnya 12,1% dengan 12.350 pesanan, atau sekitar 1.500 pesanan terlambat. Jumlah ini kira-kira 12 kali lebih banyak dari Maranhão (MA), padahal persentase MA lebih tinggi (17,4%). Tingkat terlambat RJ juga hampir 3 kali São Paulo (4,5%).

![Dashboard](dashboard_olist.png)

## Rekomendasi

- **Prioritaskan perbaikan logistik di RJ:** evaluasi mitra kurir, lokasi gudang/seller, dan waktu proses sebelum pengiriman.
- **Kalibrasi ulang estimasi pengiriman** untuk wilayah dengan tingkat terlambat tinggi (MA, CE, BA).
- **Komunikasi proaktif** (notifikasi dini, permintaan maaf, voucher) untuk pesanan yang berisiko terlambat.
- **Fokus pada wilayah dan rute, bukan kategori produk**, karena variasi antar kategori kecil.

## Metode

1. **Data:** 7 tabel CSV (orders, order_items, order_reviews, customers, products, sellers, payments) dan terjemahan kategori, di-query langsung dengan DuckDB.
2. **Definisi terlambat:** tanggal diterima pelanggan > tanggal estimasi, dibandingkan di level tanggal (`CAST ... AS DATE`) agar paket yang tiba pada hari yang dijanjikan tidak dihitung terlambat.
3. **Hanya pesanan `delivered`** dengan tanggal diterima yang terisi, karena keterlambatan hanya bisa diukur pada pesanan yang sudah sampai.
4. **Rating dirata-ratakan per pesanan** sebelum JOIN, karena sebagian pesanan punya lebih dari satu ulasan.
5. **Batas minimal volume** (500 pesanan per wilayah, 1.000 per kategori) agar persentase tidak ekstrem karena sampel kecil.

Teknik SQL yang dipakai: `JOIN` / `LEFT JOIN` hingga 4 tabel, CTE (`WITH`), `CASE WHEN`, `GROUP BY` + `HAVING`, `COALESCE`, `DATE_DIFF`, dan window function.

## Keterbatasan

- Analisis ini menunjukkan **hubungan, bukan sebab-akibat**. Faktor lain seperti kualitas produk dan pelayanan seller belum dikontrol.
- Patokan keterlambatan adalah estimasi Olist sendiri. Wilayah dengan estimasi longgar bisa tampak "tepat waktu" walau pengirimannya lama.
- Hanya pesanan yang memiliki ulasan yang masuk analisis rating.
- Data historis 2016–2018 dari satu marketplace.

## Sumber Data & Tools

- Data: [Brazilian E-Commerce Public Dataset by Olist (Kaggle)](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce). File CSV tidak disertakan di repo ini, silakan unduh dari Kaggle.
- Tools: SQL (DuckDB) · Python · pandas · matplotlib · Google Colab · dibantu AI (Claude), dengan setiap hasil diperiksa ulang.

## Kontak

**Heliosa Atmaja** · [LinkedIn](https://www.linkedin.com/in/heliosa-/) · heliosaatmaja@gmail.com
