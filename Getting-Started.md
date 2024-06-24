Untuk memulai pengembangan, pertama tama perlu memiliki folder repository agar bisa bekerja didalamnya. Pada project kali ini folder repository telah disiapkan pada github, kita hanya perlu men-clone repository dari github.


## Pre-requisite

- Memiliki akun github
- Memiliki git yang telah terinstall pada laptop masing-masing. [Tutorial](https://youtu.be/uIjoN19McGU?si=qKL5EdYwE3a4bTpN) 
- Memiliki code editor yang telah terinstall (mis. vscode)
- Nodejs telah terinstall, disarankan install melalui nvm. [Tutorial](https://youtu.be/gDJcEt7pPv8?si=8mitgSYHB3c56rVo)
- PNPM telah terinstall. Untuk menginstall PNPM, Jika Nodejs telah terinstall jalankan `npm install -g pnpm`.


## Setup Repository

1. Pastikan kamu telah menjadi kolabolator pada repository yang akan kamu kerjakan.
2. Buka halaman repository pada github.
3. Pada halaman utama repository, klik tombol `code` berwarna hijau, dan salin link pada tab `https`.
4. Buka lokasi folder yang akan diletakkan untuk menyimpan folder clone repository menggunakan file manager.
5. Pada lokasi folder tujuan, klik search bar dibagian atas dan ketikkan `cmd`, klik Enter.
6. Jendela CMD  akan terbuka, jalankan perintah berikut untuk memulai cloning repository.
    
    ```powershell
    git clone <repository-link>
    ```
    
7. Buka folder project (repository hasil clone) menggunakan code editor. Misal menggunakan vscode.
8. Buka terminal pada code editor (untuk vscode klik `ctrl + [backtics]` ), jalankan perintah berikut.
    
    ```powershell
    pnpm install
    ```
    
9. Cloning repository telah berhasil di-set up. Selamat bekerja!