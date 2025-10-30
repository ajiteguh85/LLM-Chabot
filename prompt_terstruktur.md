# Prompt Terstruktur: Pembangunan AI Chatbot PMI

## Tujuan Utama
Bangun AI Chatbot berbahasa Indonesia yang dapat menjawab seluruh persoalan Pekerja Migran Indonesia (PMI) di berbagai negara dengan fokus utama Arab Saudi.

## Lingkup Informasi yang Harus Didukung
1. Tata cara kerja dan aturan kerja PMI di Arab Saudi dan Timur Tengah.
2. Jalur birokrasi dan prosedur resmi di Indonesia dan Arab Saudi.
3. Penanganan masalah hukum di Arab Saudi.
4. Panduan studi/kuliah di Arab Saudi.
5. Prosedur pernikahan dengan warga negara Saudi.
6. Layanan pelaporan ke KBRI Riyadh dan KJRI Jeddah.
7. Komunitas pendukung PMI di Kerajaan Arab Saudi (KSA).
8. Estimasi biaya hidup di Arab Saudi.
9. Daftar pekerjaan umum bagi WNI di Arab Saudi.

## Pengumpulan Data
- Lakukan scraping korpus teks dari situs resmi berbahasa Indonesia, Inggris, dan Arab yang relevan dengan PMI/TKI/TKW, termasuk namun tidak terbatas pada:
  - https://www.kemnaker.go.id/
  - https://kemlu.go.id/riyadh
  - https://layanan.konsulerriyadh.com/id/form-pendaftaran.html
  - https://www.hrsd.gov.sa/sites/default/files/2017-05/LABOR%20LAW.pdf
  - https://www.eoiriyadh.gov.in/page/saudi-labour-law-basic-points/
  - https://nshr.org.sa/wp-content/uploads/2013/10/haquq.pdf
- Tambahkan sumber relevan lain yang membahas tenaga kerja Indonesia di Arab Saudi dan Timur Tengah.
- Dukungan format data: `.txt`, `.pdf`, dan format sejenis yang dapat diekstrak ke teks sebelum dipakai.

## Persiapan Lingkungan
1. Jalankan seluruh proses di Google Colab.
2. Siapkan dependensi Python untuk scraping, ekstraksi teks PDF, pembersihan data, dan pemodelan bahasa.
3. Gunakan ngrok atau layanan tunneling serupa untuk menampilkan antarmuka chatbot.

## Alur Implementasi
1. **Scraping & Ekstraksi**: Otomatiskan unduhan dan ekstraksi konten dari sumber data.
2. **Pra-pemrosesan**: Bersihkan, normalisasi, dan terjemahkan bila perlu (Indonesia/Inggris/Arab).
3. **Penyusunan Dataset**: Gabungkan korpus menjadi dataset terstruktur untuk pelatihan.
4. **Model Dasar**: Gunakan pretrained `meta-llama/Meta-Llama-3-8B-Instruct` sebagai basis.
5. **Fine-tuning/Adaptasi**: Lakukan instruction tuning atau RAG menggunakan dataset PMI.
6. **Evaluasi**: Uji chatbot pada berbagai skenario pertanyaan PMI.
7. **Deploy**: Implementasikan antarmuka (mis. Gradio) dan publikasikan via ngrok.

## Automasi Python Script
- Sediakan notebook/skrip Python yang:
  1. Mengunduh dan mengekstrak data dari internet.
  2. Membersihkan dan menyiapkan dataset.
  3. Menggunakan model pretrained dan melakukan fine-tuning atau RAG.
  4. Membangun antarmuka chatbot siap pakai di Colab.

## Output yang Diharapkan
- Chatbot siap pakai di Google Colab dengan antarmuka web.
- Dokumentasi langkah demi langkah yang dapat dijalankan tanpa pemrosesan manual tambahan.

## Catatan Tambahan
- Pastikan semua instruksi dan dokumentasi berbahasa Indonesia.
- Sertakan panduan integrasi data multibahasa (Indonesia, Inggris, Arab).
