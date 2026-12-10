\# Panduan Alur Kerja Git Tim



1\. Clone repository: git clone URL-repo

2\. Buat branch sendiri: git switch -c nama-branch

3\. Edit file, lalu cek: git status

4\. Simpan perubahan: git add . lalu git commit -m "pesan"

5\. Kirim ke GitHub: git push -u origin nama-branch

6\. Buat Pull Request (base: main, compare: nama-branch) dan minta review

7\. Setelah merge: git switch main lalu git pull origin main



Aturan: jangan bekerja langsung di main dan jangan membagikan password/token GitHub.

