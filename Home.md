
# Documentasi praktikum pembuatan form di php 
# 1
⦁	Kllik kanan pada folder tempat penyimpanan lalu pilih  new file <br>
(https://user-images.githubusercontent.com/62321882/84556542-13405f80-ad56-11ea-8338-e114b7235f30.png)
 
⦁	Kemudian menulis kode pembuatan form seperti dibawah ini <br> 
(https://user-images.githubusercontent.com/62321882/84556543-15a2b980-ad56-11ea-8c84-94cadf7c0b0f.png)
 
Pada atribut action dibuat untuk memberi aksi setelah input submit (kirim) di klik .  kemudian method digunakan post, dan input type menggunakan text, radio, dan option sesuai kebutuhan 
Setelah itu save dan akses di web kesayangan anda jangan lupa nyalakan xampp nya . 
Setelah persis dengan yang disoal untuk buat output seperti perintah
⦁	Buat lah file biodata.php dan coding seperti gambar dibawah ini <br>
(https://user-images.githubusercontent.com/62321882/84556546-19364080-ad56-11ea-8012-4396ffa85660.png)
 
 Berikut kodingan file php dan hasilnya,  hal yang harus kita lakukan terlebih dahulu adalah membuat table seperti biasanya kemudian table head digunakan untuk nama variable dan table data /td digunakan untuk isi data yang berbeda adalah pemanggilan nilai dari masing-masing variable dengan cara pertama tama mebuka tag php kemudia print menggunakan echo dan panggil name nya, untuk radio dan option maka yang terbaca adalah valuenya 
 
#2
kemudian setelah itu untuk menyelesaikan tugas nomer 2 ada beberapa perubahan yang dilakukan pada coding html dari yang diberikan , diantaranya merubah name button radio jenis kelamin menjadi 1 name dan juga name pada pilihan bahasa pemograman, untuk nama checkbox pada bahasa pemograman dapat ditulis menggunakan array agar bisa di akses salah satu seperti gambar html dibawah ini <br>
(https://user-images.githubusercontent.com/62321882/84556691-c8731780-ad56-11ea-84b5-b476391d203a.png)
kmudian setelah itu pada coding php sama saja seperti pada tugas 1 yang membedakan adalah pada print chekh box menggunakan perkondisian dan looping seperti pada codingan dibawah ini <br>
(https://user-images.githubusercontent.com/62321882/84556724-23a50a00-ad57-11ea-864e-ebf77cbb1645.png)
pada gambar diatas menggunakan perkondisian jika isset(checkbox di klik) dalam post dengan nama prog maka menjalan kan perintah variable prog sebagai wadah kosong akan menimpa isian form tersebut lalu di print, dan looping untuk mengecheck checkbox selanjutnya .. 