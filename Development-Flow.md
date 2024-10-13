# Pendahuluan
Terdapat 2 branch utama dalam repository Paku, yaitu branch `main` dan `dev`. Branch `main` adalah branch yang berisi kode yang sudah production-ready. Branch `dev` adalah branch yang digunakan untuk tahap pengembangan. Pada penggunaannya, kita tidak menggunakan branch `dev` secara langsung, melainkan menggunakan branch masing-masing yang bernama feature branch. Branch-branch ini biasanya dimulai dengan prefix `feat/`.

# Pembuatan Branch
Feature branch baru dibuat ketika kalian ingin mengembangkan suatu fitur baru. Sebagai contoh, pengembangan fitur explore module dilakukan di feature branch `feat/explore`, pengembangan fitur timeline page dilakukan di feature branch `feat/timeline`, dan seterusnya. Dilakukan pemisahan ini untuk menghindari banyaknya konflik saat pengembangan.

1. Pastikan kalian sudah berada di branch `dev`.

   ![image](https://github.com/user-attachments/assets/df3a350b-227f-4273-87ea-3318895b142b)

2. Klik dropdown branch yang ada dan ketik nama branch yang ingin dibuat. Lalu, pencet yang bertulisan "Create branch ... from `main`".

   ![image](https://github.com/user-attachments/assets/07c1a7f9-5a4d-4f7b-93d5-86129f1f9092)

3. Branch sudah dibuat dan bisa digunakan untuk pengembangan fitur tertentu.

   ![image](https://github.com/user-attachments/assets/36f38bc5-7f41-4bf3-b01a-139479185cca)

# Penggunaan Branch
Pengerjaan kode seharusnya ada di branch selain branch `main` dan `dev`. Ini dilakukan untuk mempermudah kolaborasi sehingga tidak sering terjadi konflik karena adanya update kode yang bersamaan. Berikut adalah perintah-perintah `git` yang sering digunakan untuk bekerja dengan branch.

1. Pindah branch: `git switch <nama_branch>`
   ```
   $ git switch main
   Switched to branch 'main'
   ```

2. Update informasi dari GitHub: `git fetch origin`
   ```
   $ git fetch origin
   remote: Enumerating objects: 14, done.
   remote: Counting objects: 100% (14/14), done.
   remote: Compressing objects: 100% (9/9), done.
   remote: Total 12 (delta 7), reused 6 (delta 3), pack-reused 0 (from 0)
   Unpacking objects: 100% (12/12), 7.45 KiB | 2.48 MiB/s, done.
   From github.com:PBP-2024-F04/paku
      159bbc9..557722b  main       -> origin/main
    * [new branch]      dev        -> origin/dev
    * [new branch]      feat/auth  -> origin/feat/auth
   ```

3. Update kode baru dari GitHub: `git pull`
4. Push kode ke GitHub: `git push`
5. Melihat status: `git status`
   ```
   $ git status
   On branch main
   Your branch is up to date with 'origin/main'.
   ```

# Pembuatan Pull Request

Jika kalian sudah selesai dengan pengembangan fitur kalian, saatnya kalian membuat pull request. Pull request adalah metode yang digunakan untuk menggabungkan kode kalian yang kalian buat di feature branch masing-masing ke branch tujuan, dalam kasus ini branch `dev`. 

1. Kunjungi tautan `https://github.com/PBP-2024-F04/paku/pulls`. Lalu, klik button yang bertulisan "New pull request"
  
   ![image](https://github.com/user-attachments/assets/7eca3831-5aa6-409d-b516-42e505d12113)

2. Ubah branch `compare` dengan feature branch kalian. Pastikan bahwa branch basenya adalah `dev`.

   ![image](https://github.com/user-attachments/assets/496b3261-6172-45ee-8a82-869246072d40)

3. Klik "Create pull request"

   ![image](https://github.com/user-attachments/assets/1de5ca6c-b74e-4b69-9e13-ad41a619c8ab)