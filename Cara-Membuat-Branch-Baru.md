1. Pastikan kalian sudah berada di branch `dev`.

![image](https://github.com/user-attachments/assets/df3a350b-227f-4273-87ea-3318895b142b)

2. Klik dropdown branch yang ada dan ketik nama branch yang ingin dibuat. Lalu, pencet yang bertulisan "Create branch ... from `main`".

![image](https://github.com/user-attachments/assets/07c1a7f9-5a4d-4f7b-93d5-86129f1f9092)

3. Branch sudah dibuat dan bisa digunakan untuk pengembangan fitur tertentu.

4. Pada command line masing-masing komputer, pindah ke direktori `paku`.

5. Kalian bisa menjalankan perintah `git fetch origin` untuk mengupdate branch-branch baru dari GitHub.

6. Untuk pindah ke branch tertentu, gunakan perintah `git switch <nama_branch>`.

7. Untuk mengetahui sedang berada di branch apa, gunakan perintah `git status`. Contoh output dari perintah tersebut adalah sebagai berikut.

```
On branch feat/auth
Your branch is up to date with 'origin/feat/auth'.

nothing to commit, working tree clean
```

Pesan ini memberitahu bahwa sedang berada di branch `feat/auth` dan tidak ada changes yang perlu di-commit.