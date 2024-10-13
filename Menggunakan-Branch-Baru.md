Pengerjaan kode seharusnya ada di branch selain branch `main` dan `dev`. Ini dilakukan untuk mempermudah kolaborasi sehingga tidak sering terjadi konflik karena adanya update kode yang bersamaan. 

# Cheatsheet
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