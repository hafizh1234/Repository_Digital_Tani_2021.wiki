Repository Penyimpanan kode _mobile_ android dari Skripsi Digital Tani 2021
***

# Pengembangan Fitur Konsultasi Grup dan Pencatatan Kinerja Pakar IPB pada IPB Digitani dengan Metode Prototyping

## Latar Belakang Masalah
Fitur konsultasi pada IPB Digitani yang ada saat ini hanya berupa konsultasi pribadi antara seorang petani yang menanyakan permasalahan pertanian kepada seorang pakar. Sehingga apabila permasalahan pertanian tadi sudah diselesaikan, petani-petani lain tidak dapat mendapatkan jawaban yang sudah diberikan oleh pakar. Setelah pakar selesai menjawab permasalahan petani maka akan dicatat sebagai suatu kinerja pengabdian kepada masyarakat oleh pihak Tani Center IPB selaku LPPM IPB. Di samping itu, pihak Tani Center sebagai admin belum mempunyai menu khusus apapun sehinggamasih belum bisa untuk melihat permasalahan-permasalahan yang ditemukan petani dan solusi-solusi yang diberikan oleh pakar IPB.

## Tujuan
Tujuan dari penelitian ini adalah sebagai berikut.
1. Untuk memediasi seluruh user dalam melakukan live chatting antar user
dalam menyampaikan keluhan pertanian berupa konsultasi kepada user
pakar IPB baik pada konsultasi grup ataupun pribadi.
2. Mengakomodasi pencatatan kinerja pakar IPB sebagai pengabdian
kepada masyarakat setelah pakar IPB yang bersangkutan menyelesaikan 
keluhan pertanian.
3. Memberikan akses kepada admin untuk mengakses seluruh menu untuk 
pemantauan setiap kinerja pengabdian pakar IPB dan setiap konsultasi di 
setiap grup konsultasi.

## Ruang Lingkup
Ruang lingkup yang akan dicapai pada penelitian ini, yaitu:
1. Pengembangan fitur dilakukan dalam lingkup Front-End aplikasi mobile 
dengan versi Sistem Operasi minimal Lolipop 5.1 dan lingkungan 
pengujian Android 10 dengan Bahasa pemrograman Kotlin.
2. Pengembangan difokuskan pada tiga fitur utama, yaitu chatting antar 
user, pencatatan kinerja oleh seluruh pakar IPB sehingga pakar IPB yang
mencatat kinerjanya dan admin dapat melihat kembali seluruh riwayat 
pencatatan kinerja yang telah dilakukan, serta menu khusus admin untuk 
memantau semua user dalam melakukan konsultasi dan pengabdian.

## Kode Pengembangan Aplikasi 
Pengembangan dilakukan dengan dua iterasi menggunakan komunikasi REST API dari Retrofit untuk HTTP _request_ dan _response_ dan dengan menggunakan Socket.io untuk mengakomodasi kebutuhan pengembangan fitur konsultasi secara _realtime_. Pengembangan akan dibahas dengan fokus untuk penyelesaian fitur-fitur utama aplikasi, yaitu fitur konsultasi, pengabdian pakar IPB, dan menu khusus admin IPB, kemudian dilanjutkan dengan semua fitur pendukung dari semua fitur utama. Namun, sebelum masuk ke dalam pembahasan masing-masing fitur dan pembahasan pemanggilan data yang dibutuhkan masing-masing fitur, akan lebih baik jika pembahasan dimulai dari pembahasan kode program untuk mempersiapan komunikasi REST API.
Terdapat 2 file Kotlin untuk pembuatan REST API, yaitu: file [ApiInterface.kt](https://github.com/hafizh1234/Repository_Digitani_IPB_Mobile_2021/blob/1e72ea61f7abb22c8f12ca86d203ceddd9bf70ab/ApiInterface.kt)
 dan file [ApiClientChatNew.kt](https://github.com/hafizh1234/Repository_Digitani_IPB_Mobile_2021/blob/1e72ea61f7abb22c8f12ca86d203ceddd9bf70ab/ApiClientChatNew.kt). ApiInterface.kt dalam aplikasi berperan sebagai interface Kotlin yang mempersiapkan metode-metode pengambilan data dengan menerapkan anotasi yang sudah disiapkan oleh Library Retrofit pada setiap fungsi-fungsi abstrak dalam file ApiInterface.kt. Untuk anotasi yang disediakan adalah @GET, @POST, @PUT, @DELETE, @Part dan @Header sebagai method untuk request HTTP kepada server dari endpoints URL yang disediakan server. Untuk menggunakan interface Retrofit, haruslah dibuat suatu objek Retrofit yang mengimplementasikan JavaClass ApiInterface. Pembuatan objek Retrofit dan implementasi JavaClass dari ApiInterface ditunjukkan dengan metode build() dan create(ApiInterface::class.java) pada file ApiClientChatNew.kt. File ApiInterface.kt dan ApiClientChatNew.kt akan digunakan untuk semua HTTP request kepada server menggunakan REST API dalam aplikasi IPB Digitani pada penelitian ini dengan mengganti URL yang menjadi parameter fungsi baseUrl(URL) dari kelas ApiClientChatNew.kt sesuai endpoints yang disediakan server. 

### Pengembangan Fitur Konsultasi Iterasi Pertama
Pengembangan fitur konsultasi dibagi 2 menjadi fitur konsultasi grup yang akan dikembangkan sebagai _chatting_ grup dan fitur konsultasi pribadi yang akan dikembangkan sebagai _chatting_ pribadi. Fitur konsultasi grup akan terbagi menjadi tahapan izin masuk grup konsultasi, terima dan tolak perizinan masuk grup, pengiriman pesan teks dengan dan atau tanpa gambar, dan hapus pesan teks. Kemudian, untuk _chatting_ pribadi akan dikembangkan dengan tahapan membuat menu "tambah teman", "terima / tolak permintaan pertemanan", "cari pakar IPB", "pengiriman pesan teks dengan atau tanpa gambar dalam ruangan _chatting_ pribadi".

1. Fitur konsultasi grup menggunakan REST API<br>
Fitur konsultasi grup terbagi atas izin masuk grup, terima/tolak permintaan izin masuk grup, dan memulai mengirimkan pesan menggunakan REST API dengan atau tanpa gambar sebagai attachment pesan, serta fitur hapus pesan dan unduh gambar. Pengiriman gambar dikirimkan dengan mengubah gambar yang ingin dikirim ke dalam objek dari kelas  MultiPartBody.Part yang merupakan kelas hasil turunan kelas RequestBody sehingga gambar akan dikirim bersamaan dengan parameter lainnya yang juga sebagai RequestBody(). Pada point ini, akan dijelaskan fitur izin masuk grup, pengiriman pesan teks dengan/tanpa gambar di dalam grup konsultasi, dan penghapusan pesan. Sementara, fitur terima/tolak izin masuk grup tidak akan dibahas pada point ini, karena fitur tersebut merupakan fitur menu khusus admin dan akan dibahas pada menu khusus admin. Izin masuk grup akan terkirim ke admin, apabila seorang user sudah diterima izin masuknya, maka user tersebut langsung dapat mengirimkan pesan, sementara apabila user tersebut ditolak maka akan dikeluarkan dari keanggotaan grup.
* Implementasi izin masuk grup<br>
Izin masuk grup diimplementasikan dengan membuat data keanggotaan baru dari suatu grup, sehingga pada RDBMS terdapat objek baru dari entitas "keanggotaan". Untuk implementasinya dapat dilihat di [GrupAllPeople.kt](https://github.com/hafizh1234/Repository_Digitani_IPB_Mobile_2021/blob/ab883e58d73384e2deb674d54ca7aad99fb5f4fe/GrupAllPeople.kt). Terdapat dua kali pemanggilan retrofit secara sekuensial untuk getAllMembers() dan getRooms(). Hal ini disebabkan, untuk mendapatkan semua keanggotaan dalam suatu grup, harus diketahui semua grup yang user tersebut sudah menjadi member baik di approve atau tidak, lalu semua type Member user yang menunjukkan bahwa user tersesut admin atau bukan, dan semua id Ruangan tmpat user tergabung. Barulah bisa menampilkan ruangan yang belum pernah diminta izin masuknya. Selanjutnya, apabila ingin meminta izin masuk grup, maka user akan memanggil fungsi postPermissionToAdmin() yang akan memanggil metode postMember() untuk membuat keanggotaan baru sebagai member biasa dan belum approved ("CHAT_MEMBER:REGULAR","is_approved=false).
* Implementasi pengiriman pesan dalam grup menggunakan metode REST API<br>
Pengiriman pesan dalam grup konsultasi terbagi 2, yaitu pengiriman dengan menggunakan attachment berupa gambar atau teks saja. Untuk pengiriman menggunakan gambar, maka gambar harus diubah terlebih dahulu ke MultiPartBody.Part, lalu bisa dikirimkan karena MultiPartBody.Part merupakan turunan dari kelas RequestBody pada Kotlin. Untuk implementasinya ada pada fungsi uploadFile() pada [RuangChatGroup.kt](https://github.com/hafizh1234/Repository_Digitani_IPB_Mobile_2021/blob/292975f8c591b582ed5a9122f10e449548527074/RuangChatGroup.kt). Untuk pesan dengan gambar, semua argument dari fungsi postMessage() adalah dalam RequestBody() untuk menyesuaikan data yang diterima server.
* Implementasi pengiriman pesan tanpa gambar menggunakan metode REST API<br>
Pengiriman pesan tanpa gambar adalah dengan mengirimkan header, idMember pengirim pesan, pesan teks, dan tipe pesan, yaitu "CHAT_MESSAGE:ONLY_TEXT". Untuk pengiriman pesan dengan teks adalah pada fungsi kirimPesan() pada [RuangChatGroup.kt](https://github.com/hafizh1234/Repository_Digitani_IPB_Mobile_2021/blob/292975f8c591b582ed5a9122f10e449548527074/RuangChatGroup.kt). Implementasi cahtting pesan menggunakan postMessages() dari ApiInterface.kt.
* Implementasi hapus pesan dan unduh gambar<br>
Penghapusan pesan dibagi atas dua kondisi, yaitu pada saat suatu pesan sudah dihapus oleh beberapa anggota grup, tapi belum dihapus oleh seluruh anggota grup, dan kondisi kedua saat suatu pesan dihapus oleh seluruh anggota grup. Kondisi pertama, hanya akan mengupdate atribut deleted_by_str dari pesan dnegan cara mencatat siapa saja anggota grup yang sudah menghapus pesan. Sementara, untuk kondisi kedua, pesan akan benar benar dihapus dari database menggunakan metode @DELETE. Kedua kondisi ini dikodekan dengan fungsi updateMessage dan deleteMessage pada [RuangChatGroup.kt](https://github.com/hafizh1234/Repository_Digitani_IPB_Mobile_2021/blob/292975f8c591b582ed5a9122f10e449548527074/RuangChatGroup.kt).<br>
Pengunduhan gambar dilakukan dengan cara merequest url dari server menggunakan metode metode getGambarInPesan() pada ApiInterface.kt yang diimplementasikan menjadi fungsi unduhGambar() pada RuangChatGroup.kt. Pengunduhan gambar akan dilanjutkan dengan menyimpan gambar dalam storage menggunakan kelas ContentResolver dengan mengisi dengan mengcopy setiap byte dari gambar menggunakan openInputStream(), salah satu fungsi dari ContentResolver.<br>
2. Fitur konsultasi grup menggunakan Socket.io
Implementasi chatting grup menggunakan Socket.io dimulai dengan menghubungkan client dengan server dari mSocket.connect() pada [RuangChatGroup.kt](https://github.com/hafizh1234/Repository_Digitani_IPB_Mobile_2021/blob/7eb2fa6a423a3e33be88db3851d4132251390e89/RuangChatGroup.kt). Setelah itu, dibuat listener untuk masing-masing event dari socket.io yang dikirim oleh server kepada client. Listener akan bekerja untuk selalu menerima data yang dikirim server dengan argument spesifik sesuai tugasnya masing-masing(misalkan "user:room:join") adalah argument untuk listener untuk mendengarkan data yang di emit oleh server dengan argument yang sama(data dari server: socket.emit("user:room:join"). Untuk Socket.io, setelajh terhubung ke server, untuk menginisialisasi data dan mengupdate data, dilakukan pengiriman mSocket.emit("



