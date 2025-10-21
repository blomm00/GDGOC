# GDGOC
Membuat program sederhana yang memuat variabel,perulangan,percabangan.

#include <stdio.h>
#include <string.h>

int main() {
    int jumlah_hari, i;
    float pengeluaran, total = 0, rata_rata;
    char kategori[20];

    printf("Masukkan jumlah hari: ");
    scanf("%d", &jumlah_hari);

    // Perulangan untuk input pengeluaran
    for(i = 1; i <= jumlah_hari; i++) {
        printf("Masukkan pengeluaran hari ke-%d: ", i);
        scanf("%f", &pengeluaran);
        total += pengeluaran;
    }

    // Hitung rata-rata
    rata_rata = total / jumlah_hari;

    // Percabangan menentukan kategori
    if(rata_rata >= 1000000)
        strcpy(kategori, "Boros");
    else if(rata_rata >= 500000)
        strcpy(kategori, "Sedang");
    else
        strcpy(kategori, "Hemat");

    // Output hasil
    printf("-----------------------------\n");
    printf("Total pengeluaran: Rp%.2f\n", total);
    printf("Rata-rata pengeluaran: Rp%.2f\n", rata_rata);
    printf("Kategori: %s\n", kategori);

    return 0;
}
