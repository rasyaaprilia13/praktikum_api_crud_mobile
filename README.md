# praktikum_api_crud

## 1.	TUJUAN PRAKTIKUM

Tujuan utama dari praktikum ini supaya kita sebagai pemula bisa lebih menguasai bagaimana implementasi perintah dasar di aplikasi mobile menggunakan layanan backend dengan arsitektur RESTful API di flutter. Dengan itu kita dapat mengambil Pelajaran dan penguasaan terkait :
1)	Penguasaan implementasi siklus dasar CRUD melalui request HTTP (post, get, put, delete)
2)	Bisa lebih memahami tentang state management, yaitu bagaimana penanganan input/output yang diberikan dengan menggunakan FutureBuilder untuk menampilkan hasil data masih loading, sukses dan error
3)	Memahami struktur aplikasi, yang mana yang akan menjadi model, layanan yang akan mengeksekusi perintah dan tampilan UI nya

## 2.	DASAR TEORI

Beriku penjelasan singkat  tentang API, REST, JSON, http package : 
-	API (Application Programming Interface)
Seperangkat aturan yang memungkinkan dua aplikasi berbeda untuk saling berkomunikasi satu sama lain. API yang menjadi perantara aplikasi front end dengan data yang ada di server (back end). API yang menetapkan cara standar bagaimana client dan server bisa saling mengirimkan informasi yang dibutuhkan
-	REST (Representational State Transfer)
Adalah gaya arsitektur terpopuler untuk merancang API, yang terkhusus menggunakan protokol HTTP. API yang mengikuti prinsip REST ini disebut RESTful API. Bisa disebut sebagai endpoint/metode http standar untuk melakukan operasi data contohnya :
a.	Get (READ) : untuk mengambil dan menampilkan resource
b.	Post (CREATE) : untuk membuat resource baru
c.	Put (UPDATE) : untuk mengubah seluruh resource
d.	Patch (UPDATE) : untuk merubah Sebagian resource nya
e.	Delete (DELETE) : untuk menghapus resource
-	JSON (JavaScript Object Notation)
Adalah format datayang ringan berupa teks supaya mudah dibaca oleh pengguna dan mudah dikelola di mesin. Merupakan format standar yang digunakan dalam API
-	http Package (Dart/Flutter)
Adalah http clien yang digunakan di flutter untuk melakukan semua operasi jaringan, seperti fungsi-fungsi http.get(), http.post(), http.put(), dan http.delete() yang bertugas mengirim request HTTP ke URL tertentu.


## 3.	 LANGKAH-LANGKAH IMPLEMENTASI

Langkah 1 : Membuat proyek flutter baru dan penambahan package http
Yang pertama kali dilakukan adalam membuat proyek flutter baru di terminal menggunakan perintah ”flutter create praktikum_api_ crud” , setelah itu menambahkan package http nya di file .env di bagian bawah dependencies menggunakan versi terbaru package nya
Dokumentasi :
  
Setelah itu melakukan instalasi package nya supaya bisa berjalan, menggunakan perintah ”flutter pub get”

Langkah 2 : Membuat model data (user model)
Didalam folder lib membuat file baru yang bernama user_model.dart, yang didalmnya terdapat class user yang mendefinisikan field sesuai dengan data API. Datanya bersifat immutable (tidak bisa dirubah setelah dibuat). Model disini tugasnya untuk menterjemahkan dari bahasa yang dipakai oleh API (JSON) ke bahasa yang digunakan oleh flutter.

Langkah 3 : Membaca data (READ – GET Request)
Berikutnya didalam folder lib membuat file baru yang bermama api_service.dart, yang didalamnya terdapat class api yang mengambil data untuk dibaca dari fungsi fetchUsers(). Sehingga saat pertama kali membuka halaman daftar pengguna maka akan ditampilkan beberapa data pengguna yang merupakan hasil request oleh fungsi fetchUsers() tersebut ke Alamat API.

Langkah 4 : Memodifikasi main.dart
Langkah beriktnya adalah memodifikasi file main.dart yang mencakup penambahan class MyApp, UserListPage, dan buildUserListView. Di file main inilah yang akan menampilkan data dari semua operasi CRUD di file api_service.dart.

Langkah 5 : Menjalankan aplikasi
Coba dijalankan aplikasi nya dengan flutter run, disini saya menggunakan emulator Android Studio untuk menampilkan hasil praktikum awal menampilkan daftar pengguna.
Dokumentasi :
<img width="303" height="477" alt="image" src="https://github.com/user-attachments/assets/9f508705-bcaa-405b-a443-3237ed914dd7" />

Langkah 6 : Memodifikasi api_service
Langkah berikutnya adalah menambahkan method create – post request ke file api_service.dart. di method ini nantinya user baru dan pekerjaan baru bisa dibuat dan dikirimkan ke API untuk disimpan sebagai entitas baru di database nya. Jadi method ini berperan di backend nya yang langsung mengirim datanya ke server baik itu menerima, membuat atau menangani request dan respons server.

Langkah 7 : Menambah file add_user_page di folder lib
Untuk mendukung method create mengirimkan data yang ingin ditambahkan, maka file ini adalah file interface nya untuk operasi create tadi. Pada file ini yang menyediakan form untuk input data, memvalidasi inputan, dan memicu proses pengiriman request ke method create yang akan diteruskan ke alamat API

Langkah 8 : Menampilkan form tambah data
Hasil yang ditampilkan ada tanda ”+” dipojok kanan bawah, dan saat di klik muncul form inputan untuk menambahkan user dengan pekerjaan baru.
Dokumentasi :
<img width="390" height="735" alt="image" src="https://github.com/user-attachments/assets/def5d3fd-efa9-47f5-bbb8-3860da78e2cf" />
<img width="573" height="212" alt="image" src="https://github.com/user-attachments/assets/ce6d2ec6-db7c-40b2-87a5-e53383cbb1d3" />

Langkah 9 : Implementasi method update dan halamannya
Langkah selanjutnya menambahkan metode update dibawah metode create di file api_service.dart, method ini lah yang nanti berfungsi mengirimkan request ke server apabila ada perubahan dari user yang sudah ada. 
Setelah itu untuk tampilan interface operasi update ini membuat file edit_user_page.dart yang nantinya akan menginisialisasi permintaan update oleh pengguna di data yang sudah ada. Tampilannya hampir sama dengan yang create namun disini akan langsung menampilkan data lamanya di form saat halam dimuat. Pengguna bisa mengetik dan mengganta di form text yang disediakan
Dokumentasi :
<img width="367" height="691" alt="image" src="https://github.com/user-attachments/assets/0596a278-6189-4a8f-82a8-69f85253dbd6" />
<img width="494" height="134" alt="image" src="https://github.com/user-attachments/assets/4e5dd9a3-e6f4-4f17-b4fc-3684a4b32857" />

Langkah 10 : Implementasi method delete dan halamannya
Menambahkan method delete dibawah method update pada file api_service.dart. Kemudian mengintegrasikan ke UserListPage yang ada di main untuk menambahkan button dan menambahkan tampilan AlertDialog untuk tampilan mengkonfirmasi sebelum menghapus datanya. Di implementasi ini juga banyak memodifikasi kode yang ada di main seperti menampilkan tampilan button edit dan delete.
Dokumentasi :
<img width="569" height="163" alt="image" src="https://github.com/user-attachments/assets/3175e04f-7d84-414f-b55f-0169e79a865d" />
<img width="388" height="766" alt="image" src="https://github.com/user-attachments/assets/caf233a4-55a5-455e-8059-cff7757febd5" />


## 4.	ANALISIS KODE

•	Pada file user_model.dart :

class User {
  final int id;
  final String email; … });
	Kode ini yang mendefinisikan struktur pasti dari data pengguna yang akan ada dan digunakan didalam aplikasi 

factory User.fromJson(Map<String, dynamic> json) {
	Kode ini yang nantinya akan menerjemahkan data dari JSON menjadi objek user dart yang mudah terbaca di flutter
	

•	Pada file api_service.dart

class ApiService {
  final String baseUrl = "https://reqres.in/api";
	Kode ini yang menjadi titik awal semua permintaan data dimulai, tempat alamat utama dari API yang digunakan untuk berkomunikasi

Future<List<User>> fetchUsers() async {
	Kode ini yang berfungsi sebagai metode GET (READ) yang akan mengambil seluruh daftar data pengguna yang ada di API

Future<Map<String, dynamic>> createUser(String name, String job) async {
	Kode ini yang berfungsi sebagai metode POST (CREATE) yang akan mengirim data pengguna baru ke API untuk dibuat dan disimpan di database

Future<Map<String, dynamic>> updateUser(String id, String name, String job) async {
	Kode ini yang berfungsi sebagai metode PUT (UPDATE) yang akan mengirim perubahan data untuk dimofikasi di resource yang sudah ada sebelumnya

Future<void> deleteUser(String id) async {
	Kode ini yang berfungsi sebagai metode DELETE (DELETE) yang akan mengirim permintaan untuk menghapus data pengguna yang sudah ada berdasarkan id nya


•	Pada file add_user_page.dart (Halaman CREATE)
Pada file ini digunakan untuk pengumpulan data baru berupa tampilan pada pengguna yang nanti akan dikirim requestnya ke API

final TextEditingController _nameController = TextEditingController();
	Kode ini berfungsi sebagai pengumpulan input an teks yang diketik oleh pengguna (nama dan pekerjaan) supaya bisa diakses saat tombol submit ditekan

final _formKey = GlobalKey<FormState>();
	Kode ini berfungsi sebagai validasi pada widget form yang memeriksa semua teks yang ada di TextFormField sebelum data dikirimkan

final response = await apiService.createUser(
	Kode ini adalah intinya dari operasi CREATE. Ini yang mengambil teks untuk dikirimkan ke ApiService melalui request ke server

Navigator.of(context).pop(true);
	Kode ini yang menutup halaman AddUserPage dan mengembalikan nilai true jika user berhasil dibuat
•	Pada file edit_user_page.dart (Halaman UPDATE)
Pada file ini memungkinkan data lama ditampilkan untuk diedit dan dikirimkan ulang melalui request PUT ke API

void initState() {
    super.initState();
    // Inisialisasi controller dengan data user yang ada
_nameController = TextEditingController(text: widget.user.firstName);
	Kode ini akan mengambil nama pengguna lama dan aka langsung menampilkan di TextFormField untuk siap diedit

final String userId = widget.user.id.toString()
	Kode ini berfungsi untuk mengidentifikasi berdasarkan id nya yang sedang diedit, id wajib dikirimkan ke API supaya tau data mana yang harusnya dirubah

final response = await apiService.updateUser(
	Kode ini digunakan untuk mengirimkan perintah update melalui request PUT ke API dengan ID, dan data yang sudah dimodifikasi

Navigator.of(context).pop(true);
	Kode ini untuk menutup halaman edit jika request sukses dikirin dan mengirim sinyal true ke halaman sebelumnya, sehingga memicu pembaruan pada daftar pengguna di halaman sebelumnya

•	Pada file main.dart

FutureBuilder<List<User>>(
          future: futureUsers,
          builder: (context, snapshot) {…}
	Kode ini yang akan menangani 3 state utama (loading, error, success) saat mengambil data dari fetchUsers()

Future<void> _refreshUserList() async {
    setState(() {
      futureUsers = apiService.fetchUsers();
    });
  }
	Kode ini yang akan memuat ulang data dari API, dipanggil setelah operasi Create, Update, Delete dan memastikan daftar di tampilan awal selalu diperbarui jika ada operasi tersebut



void _showDeleteDialog(User user) {
	Kode ini merupakan yang akan menampilkan jendela konfirmasi sebelum data pengguna benar benar dihapus, yang akan memanggil widget AlertDialog untuk memberikan peringatan kepada pengguna sekaligus meminta konfrimasi akhir

class _UserListPageState extends State<UserListPage> {
 Kode ini yang akan menampilkan tampilan utama aplikasi dan bertanggung jawab ke operasi READ dan mengintegrasikan semua operasi CUD

## 5.	KESIMPULAN & SARAN

Praktikum ini berhasil mencapai tujuan utamanya, yaitu menguasai implementasi penuh siklus CRUD (Create, Read, Update, Delete) melalui arsitektur RESTful API di Flutter. Anda sukses membagi aplikasi menjadi tiga lapisan fungsional: Model (user_model.dart) sebagai penerjemah data JSON , Layanan API (api_service.dart) yang secara eksklusif menangani komunikasi jaringan menggunakan metode HTTP (GET, POST, PUT, DELETE) , dan Tampilan UI (main.dart, add_user_page.dart, edit_user_page.dart). Poin kunci dari keberhasilan ini adalah kemampuan Anda menggunakan FutureBuilder untuk mengelola state asinkron (loading, error, success) , serta metode _refreshUserList() yang memastikan tampilan daftar pengguna di main.dart selalu diperbarui dan tersinkronisasi setelah operasi C, U, atau D dilakukan. 
Untuk meningkatkan kualitas dan keterbacaan kode aplikasi ini, saran paling sederhana dan mudah diterapkan adalah dengan melaksanakan refactoring (penataan ulang kode). Disarankan untuk memisahkan widget yang kompleks menjadi komponen yang lebih kecil dan mandiri. Hal ini dapat dilakukan dengan memindahkan tampilan satu item pengguna (Card dan ListTile) ke dalam widget UserListItem terpisah. Selain itu, method yang mengandung banyak widget dan logika seperti _showDeleteDialog sebaiknya juga diisolasi. Tindakan refactoring ini tidak mengubah fungsionalitas aplikasi, namun secara signifikan akan membuat file main.dart lebih ringkas, meningkatkan modularitas, dan mempermudah proses pemeliharaan serta pengembangan fitur di masa mendatang.
