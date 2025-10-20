# Langkah Langkah Praktikum
### 1. Pemakaian Alert sebagai Property Window
Langkah pertama memperkenalkan fungsi dasar dari JavaScript dalam menampilkan pesan kepada pengguna menggunakan `alert().`
Fungsi ini bekerja dengan menampilkan jendela pop-up berisi teks tertentu yang ingin disampaikan kepada pengguna. Biasanya, alert digunakan 
sebagai notifikasi sederhana, seperti ucapan selamat datang atau peringatan input.
Saat halaman web dijalankan, pop-up akan langsung muncul di layar, menandakan bahwa JavaScript sudah berhasil dijalankan di dalam browser.
<img width="1920" height="1080" alt="Screenshot (74)" src="https://github.com/user-attachments/assets/ff85149e-e185-4176-8026-e8f1b64cea02" />

### 2. Pemakaian Method dalam Objek
Pada langkah ini, mahasiswa diajak mengenal objek dan method di JavaScript.
Objek seperti `Math`, `Date`, dan `String` memiliki kumpulan fungsi (method) yang dapat digunakan untuk memanipulasi data.
Sebagai contoh, method `Math.sqrt()` digunakan untuk menghitung akar kuadrat dari suatu bilangan.
Ketika kode ini dijalankan, JavaScript akan memproses angka yang dimasukkan dan menampilkan hasil perhitungannya langsung ke halaman web.
Langkah ini membantu mahasiswa memahami bahwa JavaScript tidak hanya menampilkan teks, tapi juga dapat digunakan untuk perhitungan logis dan matematis.
<img width="1920" height="1080" alt="Screenshot (75)" src="https://github.com/user-attachments/assets/fe146e88-d491-4804-99f9-30b68c1d8d4c" />

### 3. Pemakaian Prompt
Langkah ketiga memperkenalkan cara mengambil input dari pengguna melalui fungsi `prompt()`.
Ketika kode dijalankan, browser akan menampilkan sebuah kotak dialog dengan kolom teks yang dapat diisi oleh pengguna.
Input yang dimasukkan akan disimpan ke dalam variabel, lalu bisa digunakan kembali dalam proses berikutnya, seperti menampilkan pesan sapaan di halaman.
Melalui langkah ini, mahasiswa belajar bagaimana JavaScript berinteraksi secara langsung dengan pengguna, menciptakan pengalaman web yang lebih dinamis.
<img width="1920" height="1080" alt="Screenshot (76)" src="https://github.com/user-attachments/assets/7900b702-0d96-469e-922a-8e587f03e603" />

### 4. Pembuatan Fungsi dan Cara Pemanggilannya
Di tahap ini, diperkenalkan dengan konsep fungsi (function) dalam JavaScript.
Fungsi adalah blok kode yang dirancang untuk menjalankan tugas tertentu dan dapat dipanggil berulang kali.
Dalam contoh praktikum, fungsi dibuat untuk menampilkan pesan alert saat tombol diklik.
Ketika pengguna menekan tombol di halaman web, event `onclick` akan memicu pemanggilan fungsi tersebut, lalu menampilkan pop-up.
Langkah ini penting untuk memahami konsep modularitas kode bagaimana potongan kecil program dapat digunakan berkali-kali tanpa menulis ulang.
<img width="1920" height="1080" alt="Screenshot (77)" src="https://github.com/user-attachments/assets/06321714-30f9-4c91-8623-18640dd1daf9" />

### 5. Dasar Pemrograman di JavaScript (Operasi Aritmatika)
Langkah kelima berfokus pada penerapan operasi matematika dasar di JavaScript seperti penjumlahan, pengurangan, perkalian, dan pembagian.
Dalam latihan, dua variabel angka `(a dan b)` didefinisikan, kemudian dilakukan operasi penjumlahan `(a + b)`.
Hasil perhitungan ditampilkan menggunakan `document.write()`.
Tujuan dari langkah ini adalah memperlihatkan bahwa JavaScript dapat digunakan tidak hanya untuk menampilkan data, tapi juga untuk melakukan perhitungan logis yang bisa dikembangkan menjadi aplikasi berbasis kalkulasi seperti kasir atau sistem nilai mahasiswa.
<img width="1920" height="1080" alt="Screenshot (78)" src="https://github.com/user-attachments/assets/314cbe78-38f6-4c68-94e8-dc3d6efb1e3a" />

### 6. Seleksi Kondisi (If..Else)
Pada langkah ini, mahasiswa belajar tentang pengambilan keputusan (decision making) menggunakan struktur `if...else`.
Program akan memeriksa kondisi tertentu, lalu menjalankan blok kode berdasarkan hasil pengecekan tersebut (true atau false).
Sebagai contoh, jika nilai yang dimasukkan pengguna lebih besar atau sama dengan 60, program menampilkan pesan “Lulus”.
Jika tidak, maka akan muncul pesan “Belum Lulus”.
Konsep ini sangat penting dalam logika pemrograman karena memungkinkan aplikasi menyesuaikan perilaku berdasarkan situasi atau input pengguna.
<img width="1920" height="1080" alt="Screenshot (79)" src="https://github.com/user-attachments/assets/f9259d53-d40f-4d04-a22e-c27bb7fa0107" />

### 7. Penggunaan Switch untuk Seleksi Kondisi
Langkah ketujuh melanjutkan konsep percabangan, namun dengan bentuk yang lebih efisien menggunakan `switch` statement.
Struktur `switch`cocok digunakan saat ada banyak pilihan kondisi yang perlu diuji terhadap satu variabel.
Dalam contoh latihan, pengguna diminta memasukkan nama hari.
Program kemudian menampilkan pesan yang berbeda sesuai hari yang dimasukkan (misalnya “Senin” atau “Jumat”).
Jika input tidak cocok dengan salah satu case yang ada, maka program menjalankan bagian `default`.
Dengan demikian, mahasiswa memahami cara membuat percabangan yang lebih terstruktur dan mudah dibaca dibandingkan banyak `if...else` bertumpuk.
<img width="1920" height="1080" alt="Screenshot (80)" src="https://github.com/user-attachments/assets/e8b63242-6b7c-46ad-aa03-c8f4d48b6abb" />

### 8. Pembuatan Form Input dan Button
Langkah ini mengajarkan cara membuat form sederhana dan menghubungkannya dengan JavaScript menggunakan event handler.
Dalam contoh, terdapat sebuah input teks untuk nama dan sebuah tombol dengan event `onclick`.
Ketika tombol diklik, JavaScript mengambil nilai dari input menggunakan `document.getElementById()`, lalu menampilkan pesan sapaan melalui `alert()`.
Langkah ini menggambarkan bagaimana JavaScript dapat digunakan untuk memproses data dari form HTML, membuka jalan bagi pengembangan aplikasi interaktif seperti sistem login atau pengisian data pengguna.
<img width="1920" height="1080" alt="Screenshot (81)" src="https://github.com/user-attachments/assets/053edf13-4c06-4d26-8030-f963c86304ba" />

### 9. HTML DOM (Checkbox dengan Perhitungan Otomatis)
Langkah terakhir adalah penerapan HTML DOM (Document Object Model) — konsep yang memungkinkan JavaScript berinteraksi langsung dengan elemen-elemen HTML.
Dalam latihan ini, digunakan beberapa checkbox untuk memilih menu makanan dengan harga tertentu.
Ketika pengguna mencentang salah satu atau beberapa checkbox, fungsi `hitungTotal()` akan dijalankan.
JavaScript kemudian menjumlahkan harga setiap item yang dicentang dan menampilkan totalnya di input teks.
Melalui contoh ini, mahasiswa belajar bagaimana JavaScript dapat memanipulasi elemen HTML secara dinamis, membaca status checkbox, 
dan memperbarui data secara real-time tanpa harus memuat ulang halaman.
Langkah ini menggambarkan dasar dari interaktivitas modern di web — seperti fitur keranjang belanja online atau kalkulator otomatis.
<img width="1920" height="1080" alt="Screenshot (82)" src="https://github.com/user-attachments/assets/418e5323-0898-4a0e-bc91-45453ef256db" />




#  Pertanyaan dan Tugas
**1. Buat script untuk melakukan validasi pada isian form.** 

JAWABAN:

### CODE:
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Validasi Form</title>
    <script>
        function validateForm() {
            // Ambil nilai dari masing-masing input form
            var nama = document.forms["formData"]["nama"].value;
            var email = document.forms["formData"]["email"].value;
            var password = document.forms["formData"]["password"].value;

            // Cek apakah nama kosong
            if (nama == "") {
                alert("Nama tidak boleh kosong!");
                document.forms["formData"]["nama"].focus();
                return false;
            }

            // Cek apakah email kosong
            if (email == "") {
                alert("Email tidak boleh kosong!");
                document.forms["formData"]["email"].focus();
                return false;
            }

            // Validasi format email menggunakan pola sederhana
            var polaEmail = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
            if (!polaEmail.test(email)) {
                alert("Format email tidak valid! Gunakan format seperti: nama@email.com");
                document.forms["formData"]["email"].focus();
                return false;
            }

            // Cek apakah password kosong
            if (password == "") {
                alert("Password tidak boleh kosong!");
                document.forms["formData"]["password"].focus();
                return false;
            }

            // Cek panjang password minimal 6 karakter
            if (password.length < 6) {
                alert("Password harus memiliki minimal 6 karakter!");
                document.forms["formData"]["password"].focus();
                return false;
            }

            // Jika semua validasi lolos
            alert("Form berhasil dikirim! Data valid ✅");
            return true;
        }
    </script>
</head>
<body>
    <h2>Form Validasi Data Mahasiswa</h2>
    <form name="formData" onsubmit="return validateForm()">
        <label>Nama:</label><br>
        <input type="text" name="nama" placeholder="Masukkan nama"><br><br>

        <label>Email:</label><br>
        <input type="text" name="email" placeholder="Masukkan email"><br><br>

        <label>Password:</label><br>
        <input type="password" name="password" placeholder="Masukkan password"><br><br>

        <input type="submit" value="Kirim">
    </form>
</body>
</html>
```
### OUTPUT:
<img width="1920" height="1080" alt="Screenshot (83)" src="https://github.com/user-attachments/assets/36478a07-c609-4d91-a207-91d9331cc8fe" />


 **PENJELASAN:**
### Langkah 1. Membuat Struktur Dasar Halaman HTML
Tahap pertama dimulai dengan membuat struktur dasar halaman menggunakan tag HTML.
Tag `<html>`, `<head>`, dan `<body>` disusun untuk membentuk kerangka dokumen web.
Bagian <head> berisi judul halaman dan kode JavaScript, sedangkan bagian `<body>` digunakan untuk menampilkan form input kepada pengguna.
Langkah ini bertujuan agar halaman siap digunakan untuk menerima data sekaligus menjalankan validasi dengan JavaScript.

### Langkah 2. Membuat Elemen Form
Selanjutnya, dibuat sebuah form dengan nama formData yang berisi tiga elemen input: Nama, Email, dan Password.
Setiap input diberi atribut name agar JavaScript bisa mengenali dan mengambil nilainya.
Form juga memiliki atribut `onsubmit="return validateForm()"`, yang artinya ketika tombol submit ditekan, fungsi `validateForm()` akan dijalankan terlebih dahulu untuk melakukan validasi sebelum form benar-benar dikirim.
Hal ini sangat penting untuk mencegah pengguna mengirim data kosong atau salah format.

### Langkah 3. Mengambil Nilai dari Setiap Input
Di dalam fungsi `validateForm()`, langkah pertama adalah mengambil nilai dari masing-masing input menggunakan:
```
var nama = document.forms["formData"]["nama"].value;
var email = document.forms["formData"]["email"].value;
var password = document.forms["formData"]["password"].value;
```
Perintah ini memungkinkan JavaScript membaca data yang dimasukkan pengguna pada setiap kolom.
Langkah ini krusial karena seluruh proses validasi bergantung pada nilai input tersebut.

### Langkah 4. Validasi Input Nama
Langkah berikutnya adalah mengecek apakah kolom nama telah diisi.
Jika kosong, JavaScript menampilkan pesan peringatan dengan fungsi alert`("Nama tidak boleh kosong!")`.
Selain itu, fokus dikembalikan ke kolom nama agar pengguna langsung memperbaiki kesalahan tanpa harus menggulir halaman.
Tujuannya adalah meningkatkan pengalaman pengguna dan mencegah data kosong terkirim.

### Langkah 5. Validasi Input Email
Setelah nama, langkah selanjutnya adalah memvalidasi kolom email.
Pertama, diperiksa apakah kolom email diisi. Jika kosong, pengguna diberi peringatan agar segera melengkapinya.
Setelah itu, dilakukan validasi format menggunakan RegExp (Regular Expression) dengan pola:
```
var polaEmail = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
```
Pola ini memastikan email memiliki format yang benar, misalnya user@example.com.
Jika format salah, akan muncul pesan `“Format email tidak valid!”`.
Langkah ini penting agar data email yang masuk ke sistem sesuai standar komunikasi elektronik.

### Langkah 6. Validasi Input Password
Setelah memastikan email benar, validasi dilanjutkan ke kolom password.
Pertama, dicek apakah kolom password kosong. Jika iya, pengguna mendapat peringatan agar mengisi kolom tersebut.
Kemudian dilakukan pengecekan panjang karakter:
```
if (password.length < 6) {
    alert("Password harus memiliki minimal 6 karakter!");
}
```
Tujuannya adalah memastikan password cukup kuat dan tidak mudah ditebak.
Dengan validasi ini, sistem menjadi lebih aman dan pengguna terdorong untuk membuat password yang lebih baik.

### Langkah 7. Menampilkan Pesan Berhasil
Jika seluruh validasi sudah terpenuhi (nama tidak kosong, email valid, dan password sesuai syarat), maka program menampilkan pesan sukses:
alert("Form berhasil dikirim! Data valid ✅");
Langkah ini memberi konfirmasi bahwa data siap diproses ke tahap berikutnya.
Selain itu, return true; digunakan agar form dapat dikirim setelah semua validasi berhasil.

### Langkah 8. Menjalankan Validasi Saat Submit
Seluruh logika validasi di atas dijalankan secara otomatis ketika pengguna menekan tombol Kirim pada form.
Hal ini karena event `onsubmit="return validateForm()"` memastikan bahwa JavaScript akan memeriksa data terlebih dahulu sebelum form benar-benar dikirim ke server.
Jika ada kesalahan, return false akan menghentikan proses pengiriman, sehingga data tidak masuk sebelum benar-benar valid.

### Langkah 9. Uji Coba dan Validasi Akhir
Langkah terakhir adalah melakukan pengujian.
Coba jalankan file HTML di browser, lalu:
Tekan submit tanpa mengisi apapun → muncul pesan peringatan.
Masukkan email dengan format salah → muncul pesan kesalahan format.
Isi semua dengan benar → muncul pesan “Form berhasil dikirim!”.
Setelah pengujian berhasil, lakukan validasi HTML di situs `https://validator.w3.org`
 untuk memastikan kode sudah sesuai standar web internasional.
