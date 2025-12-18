# jarkom-modul-Final-Fairuzhr1149

Nama | Fairuz Hanf Rahmadi 
NRP | 5025241126
Kelas | A

## 1.Menggunakan metode VLSM, buatlah pembagian subnet untuk masing-masing gedung dengan cara yang seefisien mungkin!

### Screenshot
<img width="1567" height="802" alt="Subnet Final praktikum real no fake" src="https://github.com/user-attachments/assets/06e3ada7-b51f-4719-9faa-9aa30fb4cbb7" />

## Penjelasan

DHCP-Group-1 = 50 Host / PC
DNS-Group-1 = 10 Host / PC
Webserver-Group-1 = 100 Host / PC
Webserver-Group-2 = 200 Host / PC
Client-Group-1 = 250 Host / PC
Client-Group-2 = 1000 Host / PC
Client-Group-3 = 5000 Host / PC


berdasarkan ketentuan di atas, saya membuat tabel VLSM seperti berikut:

<img width="753" height="594" alt="Screenshot 2025-12-07 213635" src="https://github.com/user-attachments/assets/f88be8da-a475-45f6-9e27-64f161cefd6a" />

disini cara menghitung hostnya adalah
jumlah host yang diminta (disediakan oleh soal atau perkirakan sendiri untuk kebutuhan dunia nyata) + interface kosong lainnya (router atau node lain yang tidak di isi, masing masing bernilai satu)

contoh dari tabel diatas:
Client-Group-3 = 5000
Client-Group-3 - Blackmar-Dexter - Smith-Morra (eth 2) = 5000 + 1 + 1 = 5002

lalu untuk Tree nya saya buat seperti di bawah ini

<img width="646" height="747" alt="Screenshot 2025-12-07 184720" src="https://github.com/user-attachments/assets/00c45c75-0a98-418a-af5d-a29d9ba0d4d5" />


untuk pembagian networknya, bagian kiri adalah subnet utama, lalu yang dikanan adalah subnet sisa nya

cara menghitung alamat network:
netmask dibagi menjadi 8 bit (2^8) seperti ini:
00000000 00000000 00000000 00000000
jika misal netmask /21 berarti:
11111111 11111111 11111000 00000000
disini berarti alamat ip yang tersedia sebanyak 2^11

kita anggap bahwa disini netmask dibagi setiap kelipatan 8
jadi untuk menghitung sisa kita cari kelipatan 8 terdekat (di atas nya)
jadi untuk /21  berarti yang paling dekat adalah 24
lalu kita kurangkan 
24 - 21 = 3
berarti sisa adalah 2^3 = 8
berarti ip sisa adalah diatas xx.xx.8.xx

misal untuk subnet besar 192.168.xx.xx
maka alamat network adalah 192.168.8.0
0 disini berarti dapat menggunakan semua ip dari 1 - 254
jika netmask 27 misalnya, maka  sisa adalah 32 - 27 = 5 → 2^5 = 32
maka alamat adalah 192.168.0.32

