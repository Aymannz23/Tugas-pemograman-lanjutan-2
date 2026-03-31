#include <iostream>
#include <string>
using namespace std;

// Fungsi menghitung umur dalam tahun
int umurTahun(int tglLahir, int blnLahir, int thnLahir,
              int tglNow, int blnNow, int thnNow) {
    int umur = thnNow - thnLahir;

    if (blnNow < blnLahir || (blnNow == blnLahir && tglNow < tglLahir)) {
        umur--;
    }

    return umur;
}

// Fungsi menghitung umur dalam bulan
int umurBulan(int tglLahir, int blnLahir, int thnLahir,
              int tglNow, int blnNow, int thnNow) {
    int total = (thnNow - thnLahir) * 12 + (blnNow - blnLahir);

    if (tglNow < tglLahir) {
        total--;
    }

    return total;
}

// Fungsi menentukan hari (Zeller)
string hariDariTanggal(int tgl, int bln, int thn) {
    if (bln < 3) {
        bln += 12;
        thn--;
    }

    int k = thn % 100;
    int j = thn / 100;

    int h = (tgl + (13 * (bln + 1)) / 5 + k + k/4 + j/4 + 5*j) % 7;

    string namaHari[] = {
        "Sabtu", "Minggu", "Senin", "Selasa",
        "Rabu", "Kamis", "Jumat"
    };

    return namaHari[h];
}

int main() {
    int tglLahir, blnLahir, thnLahir;
    int tglNow, blnNow, thnNow;

    cout << "Masukkan tanggal lahir (tgl bln thn): ";
    cin >> tglLahir >> blnLahir >> thnLahir;

    cout << "Masukkan tanggal sekarang (tgl bln thn): ";
    cin >> tglNow >> blnNow >> thnNow;

    cout << "\n=== HASIL ===" << endl;
    cout << "Umur (tahun): "
         << umurTahun(tglLahir, blnLahir, thnLahir, tglNow, blnNow, thnNow) << endl;

    cout << "Umur (bulan): "
         << umurBulan(tglLahir, blnLahir, thnLahir, tglNow, blnNow, thnNow) << endl;

    cout << "Hari lahir: "
         << hariDariTanggal(tglLahir, blnLahir, thnLahir) << endl;

    return 0;
}
