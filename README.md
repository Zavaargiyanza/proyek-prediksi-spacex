# proyek-prediksi-spacex
Capstone project untuk memprediksi keberhasilan peluncuran roket SpaceX
Langkah 1: Persiapan Library
Langkah awal dari setiap proyek analisis data adalah mengimpor library yang dibutuhkan. Di sini, kita mengimpor pandas untuk manipulasi data, matplotlib untuk membuat plot dasar, dan seaborn untuk visualisasi data statistik yang lebih menarik.Langkah 2: Memuat dan Memeriksa Data
Dataset spacex_launch_data.csv dimuat ke dalam sebuah DataFrame pandas. Setelah itu, dilakukan inspeksi awal menggunakan .head() untuk melihat lima baris pertama dan .info() untuk mendapatkan ringkasan teknis (tipe data, nilai non-null) dari setiap kolom.
Langkah 3: Pembersihan dan Persiapan Data
Pada tahap ini, dilakukan pembersihan data untuk memastikan kualitas dan konsistensinya. Proses ini mencakup penggabungan kolom tanggal dan waktu, konversi Payload Mass (kg) ke format numerik, pengisian nilai yang hilang dengan nilai rata-rata, dan penyeragaman nama Launch Site.Langkah 4: Analisis Keberhasilan Misi per Situs Peluncuran
Visualisasi ini dibuat untuk membandingkan jumlah keberhasilan dan kegagalan misi di setiap situs peluncuran. Tujuannya adalah untuk melihat secara visual apakah ada situs tertentu yang memiliki tingkat keberhasilan yang lebih tinggi atau lebih sering digunakan.
Langkah 5: Analisis Pengaruh Berat Muatan
Sebuah box plot dibuat untuk membandingkan distribusi statistik berat muatan (Payload Mass) antara misi yang sukses dan yang gagal. Ini membantu untuk mengidentifikasi apakah berat muatan merupakan faktor yang berpotensi mempengaruhi hasil dari sebuah misi peluncuran.
Langkah 6: Transformasi Data untuk Model AI
Model machine learning memerlukan input berupa angka. Oleh karena itu, fitur kategori seperti Launch Site diubah menjadi format numerik menggunakan One-Hot Encoding. Demikian pula, target Mission Outcome diubah menjadi format biner (1 untuk Sukses, 0 untuk Gagal).
Langkah 7: Membangun dan Mengevaluasi Model Prediksi
Data dibagi menjadi 80% data latih dan 20% data uji. Sebuah model klasifikasi Decision Tree dilatih menggunakan data latih, kemudian diuji pada data uji untuk mengukur performanya. Akurasi model dihitung untuk mengetahui seberapa baik model dapat memprediksi hasil misi pada data yang belum pernah dilihat sebelumnya.
Langkah 8: Interpretasi Model AI
Untuk memahami bagaimana model membuat keputusan, pohon keputusan (Decision Tree) yang telah dilatih divisualisasikan. Grafik ini menunjukkan alur logika dan aturan "jika-maka" yang digunakan oleh model untuk sampai pada sebuah prediksi, memberikan wawasan tentang fitur mana yang dianggap paling penting oleh model.
