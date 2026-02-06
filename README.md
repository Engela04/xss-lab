Latihan 2
Bandingkan Kode:
Saat memakai textContent, browser akan menampilkan semua karakter apa adanya. Jadi meskipun user mengetik sesuatu seperti:
<script>alert('hack')</script>
yang muncul di halaman hanya tulisan itu saja, bukan script yang dijalankan.

Berbeda dengan innerHTML yang membaca input sebagai struktur HTML, textContent tidak memberi kesempatan bagi browser untuk mengeksekusi tag atau script.
Karena itu, tidak ada kode berbahaya yang bisa berjalan, sehingga aman dari serangan XSS.

Pertanyaan Refleksi:
1. Mengapa <img onerror> bisa menjalankan JavaScript?
Karena onerror adalah event handler HTML. Saat gambar gagal dimuat, isi atribut tersebut dijalankan sebagai JavaScript oleh browser.
2. Perbedaan Stored XSS dan Reflected XSS dari sisi attacker?
Stored XSS disimpan di server dan menyerang semua pengunjung halaman, sedangkan Reflected XSS hanya muncul lewat link/permintaan tertentu dan perlu korban mengkliknya.
3. Mengapa HttpOnly cookie penting saat ada XSS?
Karena HttpOnly mencegah JavaScript membaca cookie lewat document.cookie, sehingga attacker tidak mudah mencuri session login.
4. Jika ingin menampilkan rich text tapi tetap aman?
Gunakan HTML sanitizer (misalnya DOMPurify) untuk membersihkan input sebelum dimasukkan ke innerHTML, agar tag berbahaya dan script dihapus.
5. Apa kegunaan Content Security Policy (CSP)?
CSP membatasi sumber script yang boleh dijalankan browser, sehingga membantu memblokir script berbahaya hasil injeksi XSS.