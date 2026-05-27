Algoritma Genetika - Pertemuan 10

Identitas

NIM: H1D024108
Dua digit terakhir NIM: 08

Penentuan Metode (berdasarkan NIM H1D024108)

Seleksi: RWS (digit pertama = 0)
Crossover: Uniform (digit kedua = 8)
Mutasi: Uniform (0+8=8, digit terakhir=8)

Deskripsi Studi Kasus

Sebuah toko mempunyai gudang dengan kapasitas maksimal 15. Program ini menggunakan algoritma genetika untuk mencari kombinasi barang yang memberikan keuntungan tertinggi tanpa melampaui kapasitas gudang.

Data barang yang tersedia:

Barang1: keuntungan 10, ukuran 5
Barang2: keuntungan 40, ukuran 4
Barang3: keuntungan 30, ukuran 6
Barang4: keuntungan 50, ukuran 3
Barang5: keuntungan 35, ukuran 7
Struktur File

InisiasiPopulasi.py
Modul ini bertugas membangkitkan populasi awal secara acak. Setiap individu direpresentasikan sebagai kromosom biner dengan panjang sama dengan jumlah barang. Gen bernilai 1 berarti barang dipilih, dan 0 berarti tidak.

EvaluasiFitness.py
Modul ini menghitung nilai fitness setiap individu. Fitness dihitung dari total keuntungan barang yang terpilih. Jika total ukuran barang melebihi kapasitas gudang (15), maka fitness diberikan nilai 0 sebagai penalti.

selection.py
Modul seleksi menggunakan metode Roulette Wheel Selection (RWS). Individu dipilih secara probabilistik berdasarkan proporsi fitness masing-masing. Semakin tinggi fitness, semakin besar peluang menjadi parent.

crossover.py
Modul crossover menerapkan metode Uniform Crossover. Setiap gen pada anak ditentukan oleh mask acak. Jika mask bernilai 0, gen diambil dari parent1; jika mask bernilai 1, gen diambil dari parent2. Tidak ada pertukaran blok, setiap gen bisa berasal dari salah satu parent secara independen.

mutation.py
Modul mutasi menggunakan metode Uniform Mutation. Setiap gen dalam kromosom memiliki peluang sebesar mutation_rate untuk berubah nilai (0 jadi 1 atau 1 jadi 0). Ini bertujuan menjaga keragaman genetik dalam populasi.

main.py
File utama yang menyatukan seluruh modul. Program menjalankan algoritma genetika selama 50 generasi dengan jumlah individu per populasi sebanyak 20. Pada akhir proses, ditampilkan grafik perkembangan fitness, lalu dicetak barang-barang yang terpilih beserta total keuntungan dan total ukuran.# H1D024108_ALTHAF-NADHIF-SAPUTRA_SHIFTG_SHIFTD_PERT10
