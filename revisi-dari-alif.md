
# Pembagian TUgas

Nama | Tugas 
--- | ---
ALif | Tujuan Khusus, Pengujian, Tinjauan pustaka, Hasil testing
Bagas | Format, Ruang lingkup, tujuan, latar belakang, metodologi, hasil analisis

## jadwal grafik

![Gambar WhatsApp 2025-06-05 pukul 21 38 24_2acd3930](https://github.com/user-attachments/assets/d18dc631-1655-44d7-ac73-b3e638e66a0e)
https://docs.google.com/spreadsheets/d/1Yhiz8l3ZHD-qpOgi2ILn_3B8zs81UHiwat38fqy18Sk/edit?usp=sharing 

## Tinjau pustaka

Pengerjaan disini: https://www.overleaf.com/project/6842d48a597503a2bf724a97

PDF: https://drive.google.com/file/d/1VvtaULOpqAFMktf27fDOoyvYqg5owzhn/view?usp=drive_link



## Tujuan khusus

Terdapat dua tujuan khusus yang menjadi dasar pembuatan dan pengembangan proyek Free Programming Course (FPC).
Pertama, menyajikan proyek strategis yang benar-benar bermanfaat bagi masyarakat dalam jangka panjang. Proyek ini merupakan realisasi kecil dari cita-cita bangsa, "Mencerdaskan kehidupan bangsa", di mana setiap warga Indonesia berhak terlibat dan berkontribusi mencapainya. Proyek ini dirancang menggunakan sumber daya seminimal mungkin sehingga tidak memerlukan biaya dalam pengerjaan maupun pemeliharaan. Pertimbangan teknisnya meliputi:

- Tidak menggunakan database berbayar

- Memanfaatkan layanan hosting gratis Netlify yang menyediakan fitur lengkap:
Hosting, keamanan HTTPS, dan pengelolaan Domain Name System (DNS).

Kedua, melanjutkan visi proyek pendahulu bernama "Warkop Website"—sebuah repositori pembelajaran di GitHub berisi materi-materi untuk memandu pengguna mempelajari pemrograman hingga mampu membuat website sendiri. Sebagai sumber materi gratis yang dapat diakses melalui browser (Chrome, Firefox, dll.), "Warkop Website" menjadi fondasi bagi pengembangan FPC. Proyek baru ini mewujudkan kelanjutan idenya dengan menyediakan platform pembelajaran online interaktif yang tetap gratis, sekaligus menyempurnakan kemudahan belajar melalui:

- Penambahan fitur 'QUIZ'

- Penggunaan DNS resmi (rm-fpc.netlify.app) yang terakses secara global.

## Pengujian

Pada pengujian sistem Free Programming Course(FPC) dengan Vue.js kami menggunakan pendekatan pengujian Black Box. Dimana fokus kami pada waktu yang singkat ini adalah membuat aplikasi website yang dapat dijalankan tanpa ada kendala dan pengujian yang lebih lanjut akan dilakukan oleh pihak Netlify sebagai penyedia layanan hosting. Secara garis besar mengenai pengujian netlify build and deploy, Netlify sebagai penyedia layanan hosting melakukan analisis terhadap setiap baris code yang ada didalam proyek. Tujuan analisis tersebut adalah untuk mencari baris code atau logika yang mungkin akan mengakibatkan bug atau error. Sebagai contoh adalah, image file yang tidak tersedia didalam directory proyek, tetapi ada didalam source code. Jika kita jalankan pada tahap testing maka tidak akan terjadi error, akan tetapi disaat kita melakukan build and deploy ini akan menjadi masalah serius. 

Langkah pengujian kami:

Penggujian ini dilakukan didalam halaman Quiz pada platfrom Free Programming Course. Halaman Quiz ini adalah bagian inti dari proyek, dan juga yang memiliki urutan algoritma paling rumit didalam proyek. Terdapat setidaknya 634 baris pada algoritma halaman quiz, dapat di telusuri disini: https://github.com/playmakermz/Rm-FPC/blob/main/src/Quiz/Template.vue.

Pengujian black box, Misalkan kita memilih opsi jawaban A pada Quiz bertema "LaTex" yang tertulis `\start{document}` pada soal "Perintah apa yang digunakan untuk memulai isi utama dokumen dalam LaTex?". Menghasilkan keluaran berita bahwasannya jawaban kita salah pada bagian bawah quiz.

Maka kita dapat mengetuk tombol "Try Again" pada bagian bawah untuk memulai kembali sesi Quiz tersebut. Percobaan kedua kita akan pilih opsi jawaban B tertulis `\begin{document}`, yang menghasilkan keluaran berita bahwasannya jawaban kita benar.

Kita bisa tuliskan alur diatas melalui tabel sebagai berikut.
Ketentuan:
- Jika Opsi jawaban yang diambil tidak tepat berdasarkan soal yang tersedia, maka akan mengeluarkan berita "Jawaban Salah"
- Jika opsi jawaban yang diambil tepat dan sesuai berdasarkan soal yang tersedia, maka akan mengeluarkan berita "Jawaban benar"

Soal | ... | ...
--- | --- | ---
Opsi jawaban | Benar | Salah 
Hasil | Jawaban Benar, maka Berita mengeluarkan informasi "Jawaban Benar" | Jawaban Salah, maka Berita mengeluarkan informasi "Jawaban Salah"

## hasil testing
