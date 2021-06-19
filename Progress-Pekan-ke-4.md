Pada pekan ke-4 perkembangan personal project sudah lebih baik dibandingkan pekan. Dimana pada pekan ketiga terjadi error yang menyebabkan router link tidak dapat terhubung antara page satu dengan page lainnya. Setelah diteliti lebih dalam error tersebut disebkan oleh komponen Api pada beberapa page.ts. Lalu di pekan ke-4 ini perkembangan project telah sampai pada proses pembuatan product detail. Hanya saja masih terdapat sangat banyak kekurangan. Untuk itu dalam setiap pekannya dilakukan pembaharuan agar dapat menampilkan hasil seperti yang diinginkan. Berikut beberapa lampiran project Online-Absence :

1. Login
![login](https://user-images.githubusercontent.com/84328024/122645526-0c0c1880-d145-11eb-888e-3001a0f5930b.png)
Pada halaman login terdiri atas field yang terdiri atas email dan password. Serta dilengkapi dengan tiga button, yaitu button create account yang apabila di klik akan mengarahkan pada halaman register, lalu button forgot yang jika di klik akan mengarahkan pada halaman forgot password serta button utama yaitu login akan mengarahkan pada halaman admin dashboard.

2. Register
![register](https://user-images.githubusercontent.com/84328024/122645487-06163780-d145-11eb-8966-62ce3cf4c31d.png)
Lebih lengkap dari halaman login, pada halaman register ini terdiri atas field name, email, password, serta re-type password. Halaman register juga di lengkapi dengan tiga button yaitu button I have an acoount yang akan mengarah pada halaman login, halaman forgot yang juga akan mengarahkan pada halaman forgot password serta button utama yaitu register jika di klik tidak mengarah kemanapun. Sebab pada button register belum dilengkapi dengan router link. 

3. Forgot
![forgot](https://user-images.githubusercontent.com/84328024/122645524-0adaeb80-d145-11eb-815e-b79608d88b67.png)
Halaman forgot terdiri dari field email, new password dan juga re-type new password. Halaman ini digunakan untuk user yang ingin login namun lupa dengan password mereka. Forgot terdiri atas tiga button yaitu Create Acoount yang akan mengarah ke halaman register, serta halaman forgot dan send. Untuk button forgot dan send keduanya tidak terhubung ke halaman manapun sebab belum dilengkapi dengan router link di dalamnya. 

4. Admin Dashboard
![admin dashboard](https://user-images.githubusercontent.com/84328024/122645490-08789180-d145-11eb-8c6d-0fdfe0066bdd.png)
Admin dashboard adalah halaman selanjutnya dari halaman login. Pada halaman ini terdiri atas menu dan submenu. Dengan menu yaitu class dan didalamnya bersisi kelas-kelas yang diambil oleh mahasiswa. Sebagai contoh pada tampilan di atas submenu terdiri atas kelas Teknologi Website Lanjut, Pemrograman Visual serta Sekutitas Komputer. Pada Admin dashboard hanya terdiri satu button yaitu button admin yang belum dilengkapi dengan router link. Pada submenu Teknologi Website Lanjut router link akan mengarahkan pada halaman admin product. Dan untuk submenu Pemrograman Visual serta Sekuritas Komputer keduanya masih dalam proses pembuatan. 

5. Admin Product
![admin product](https://user-images.githubusercontent.com/84328024/122645521-09a9be80-d145-11eb-8ae8-e2ce2e279836.png)
Pada halaman Admin Product halaman berisi sebuah button yaitu button Isi Daftar Hadir yang jika di klik akan mengarahkan pada halaman Product Detail. 

6. Product Detail
![product detail](https://user-images.githubusercontent.com/84328024/122645527-0d3d4580-d145-11eb-9d8e-2cb6f95fc2ae.png)
Halaman product detail terdiri atas form yang didalamya berisi NIM, Nama, Kelas, Program Studi serta  Fakultas. Serta dua buah button yaitu button batal dan juga simpan. Pada button batal di klik akan mengembalikan ke halaman admin product. Serta button simpan jika di klik akan menampilkan isi dari form tersebut. Isi tersebut akan ditampilkan pada halaman Admin Dashboard. Namun pada saat menampilkan hasil tersebut, hasil yang ditampilkan justru tidak sesuai dengan judul di atas atau penempatan isi tersebut tidak tepat. Dari kesalahan tersebut akan dilakukan explorasi lebih lanjut akan output atau hasil yang ditampilkan sesuai dengan yang diinginkan. 
Berikut tampilakn data yang diinput dengan data yang ditampilkan.
    ### a. Input Data### 
![Screenshot (171)](https://user-images.githubusercontent.com/84328024/122646241-62c72180-d148-11eb-91b2-23a0ea711177.png)
    ### b. Tampil Data### 
![Screenshot (172)](https://user-images.githubusercontent.com/84328024/122646238-6064c780-d148-11eb-8862-44300b0101e1.png)


