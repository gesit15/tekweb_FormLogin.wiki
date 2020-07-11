1. pertama buka XAMPP di PC.
![image](https://user-images.githubusercontent.com/62542630/87216033-f2bff100-c365-11ea-8af8-c67b49e7dbd2.png)

2. Download file CI 4 dan Stisla-master
![image](https://user-images.githubusercontent.com/62542630/87216049-1d11ae80-c366-11ea-81af-180f514b7ec2.png)

3. Pindahkan file CI 4 kedalam htdoc dan rename menjadi sistem-login
![image](https://user-images.githubusercontent.com/62542630/87216069-49c5c600-c366-11ea-9e39-c6d4fb6c6996.png)

4. Pindahkan Folder yang ada di dalam Folder Stelsa-master kedalam xampp->htdoc->sistem-login->public->templates dan pastekan
![image](https://user-images.githubusercontent.com/62542630/87216110-a32df500-c366-11ea-8023-97936ed7673f.png)

5. Buka Visual Studio dan buka App.php ganti localhost dengan http://localhost/sistem-login/public/ dan indexpage di hapus
![image](https://user-images.githubusercontent.com/62542630/87216181-53036280-c367-11ea-80c8-909c80fab32b.png)

6. Buka localhost/myadmin atau sqlyog dan bikin database seperti berikut
![image](https://user-images.githubusercontent.com/62542630/87216412-ab3b6400-c369-11ea-98cb-6c6c4d953ba1.png)

7.  Kemudian buka file database.php dan ubah seperti berikut
![image](https://user-images.githubusercontent.com/62542630/87216435-ee95d280-c369-11ea-88f8-e5411658548f.png)

8. Ganti file bernama env menjadi .env dan rubah seperti berikut
![image](https://user-images.githubusercontent.com/62542630/87216450-1be28080-c36a-11ea-8b59-f27f133e4b39.png)

9. Dibagian Folder Views buat file berama Login.php dan Register.php
![image](https://user-images.githubusercontent.com/62542630/87216485-72e85580-c36a-11ea-9920-28f432f477af.png)

10. Didalam file login.php buat coding seperti berikut
![image](https://user-images.githubusercontent.com/62542630/87216509-a1663080-c36a-11ea-9cb4-1cc11a6ab360.png)
![image](https://user-images.githubusercontent.com/62542630/87216512-ab882f00-c36a-11ea-862f-a6f036be4b72.png)
![image](https://user-images.githubusercontent.com/62542630/87216517-b5119700-c36a-11ea-9ecb-d7057ff37f3d.png)

11. Didalam File register.php buat coding seperti berikut
![image](https://user-images.githubusercontent.com/62542630/87216539-dbcfcd80-c36a-11ea-8d6e-64fe50789ac9.png)
![image](https://user-images.githubusercontent.com/62542630/87216540-e5593580-c36a-11ea-9b1b-f50775061293.png)

12.  Lalu di bagian controller di dalam file user.php buat coding seperti berikut
![image](https://user-images.githubusercontent.com/62542630/87216566-22252c80-c36b-11ea-8377-8a510da02e4e.png)

13. Dibagian Folder templates buat file bernama content.php , footer.php , header.php , dan wrapper.php
![image](https://user-images.githubusercontent.com/62542630/87216632-a24b9200-c36b-11ea-982a-51079b0f1f18.png)

14. footer.php
![image](https://user-images.githubusercontent.com/62542630/87216640-b55e6200-c36b-11ea-8259-994e2b5638ab.png)

15. Header.php
![image](https://user-images.githubusercontent.com/62542630/87216643-be4f3380-c36b-11ea-888b-b034dfb46c49.png)

16. Wrapper.php
![image](https://user-images.githubusercontent.com/62542630/87216647-d6bf4e00-c36b-11ea-97fe-44e5221fe945.png)

17. test localhost bagian login 
![image](https://user-images.githubusercontent.com/62542630/87216716-81377100-c36c-11ea-8003-8ec25f79db86.png)

18. test bagian register
![image](https://user-images.githubusercontent.com/62542630/87216731-944a4100-c36c-11ea-8183-5a696b805c7f.png)

19. Jika sudah berhasil langkah selanjutnya membuat File di dalem folder model yang di namakan M_User.php
![image](https://user-images.githubusercontent.com/62542630/87216753-c196ef00-c36c-11ea-84fa-ec4e246ccad3.png)

20. membuat file koneksi.php dan maksukan kedalam folder sistem-login
![image](https://user-images.githubusercontent.com/62542630/87216767-e68b6200-c36c-11ea-82d5-3c3776b62315.png)

21. membuat file index.html agar kita setelah submit di login akan mengarah ke halaman selanjutnya
![image](https://user-images.githubusercontent.com/62542630/87216789-1aff1e00-c36d-11ea-8302-c30e18d4cf2f.png)

22. jika sudah selesai tinggal menjalankan!
     pertama buka halaman login dilanjut register/buat kaun baru seperti berikut
![image](https://user-images.githubusercontent.com/62542630/87216809-4b46bc80-c36d-11ea-8649-a2b65af50a6c.png)

23. masukkan akun yang sudah di buat seperti contoh berikut
![image](https://user-images.githubusercontent.com/62542630/87216831-729d8980-c36d-11ea-9b2e-867ea8ab0e1a.png)

24. maka akan berhasil masuk seperti berikut
![image](https://user-images.githubusercontent.com/62542630/87216848-99f45680-c36d-11ea-8836-f17fa4c61f6b.png)

25. SELESAI



