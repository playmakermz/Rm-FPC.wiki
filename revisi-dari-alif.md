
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

Pada pengujian sistem Free Programming Course (FPC) dengan Vue.js, kami menggunakan pendekatan pengujian Black Box. Fokus kami dalam waktu singkat ini adalah membuat aplikasi website yang dapat dijalankan tanpa kendala, sementara pengujian lebih lanjut akan dilakukan oleh Netlify sebagai penyedia layanan hosting.

Secara garis besar tentang pengujian Netlify Build and Deploy: Netlify menganalisis setiap baris kode dalam proyek untuk mendeteksi potensi bug atau error. Contohnya, ketika file gambar tidak tersedia di direktori proyek tetapi tercantum dalam source code. Jika dijalankan pada tahap pengujian, error tidak muncul; namun saat build and deploy, hal ini akan menjadi masalah serius.

Langkah pengujian kami:
Pengujian dilakukan pada halaman Quiz di platform FPC—bagian inti proyek dengan algoritma paling rumit (terdapat ±634 baris kode). Kode dapat dilihat pada:
https://github.com/playmakermz/Rm-FPC/blob/main/src/Quiz/Template.vue.

pengujian Black Box kami:

- Memilih opsi jawaban A (\start{document}) pada quiz bertema LaTeX untuk soal:
"Perintah apa yang digunakan untuk memulai isi utama dokumen dalam LaTeX?"
→ Keluaran: "Jawaban Salah" di bagian bawah quiz.

- Mengetuk tombol "Try Again" untuk memulai ulang sesi quiz.

- Memilih opsi jawaban B (\begin{document})
→ Keluaran: "Jawaban Benar".

Alur di atas dapat dirangkum dalam tabel berikut:

Opsi Jawaban | Benar | Salah
--- | --- | ---
Hasil | Jika Opsi jawaban benar, Maka keluaran adalah "Jawaban Benar" | Jika Opsi jawaban Salah, Maka Keluaran adalah "Jawaban Salah"

## hasil testing
