# <h1 align="center">Laporan Praktikum Modul 13 MULTI LINKED LIST</h1>
<p align="center">Khairil Ikhsan Hasibuan - 109082500174</p>

## Dasar Teori
# MULTI LINKED LIST

## 13.1 Pengertian Multi Linked List

**Multi Linked List (MLL)** adalah struktur data yang tersusun dari beberapa list yang saling terhubung. Setiap elemen di dalam struktur ini dapat memiliki list tersendiri yang berhubungan dengan elemen lainnya. Secara umum, Multi Linked List memiliki dua bagian utama, yaitu **list induk** (*parent list*) dan **list anak** (*child list*). Contoh penerapan Multi Linked List dapat dilihat pada pengelolaan data pegawai dan data anak. Pada contoh tersebut, list pegawai berfungsi sebagai **list induk**, sedangkan list anak digunakan untuk menyimpan informasi anak dari setiap pegawai. Dengan begitu, setiap elemen pegawai dapat terhubung dengan list anak yang berisi beberapa data.

##

## 13.2 Struktur Data dan Representasi Pointer

Multi Linked List merupakan struktur data yang menggunakan pointer untuk menghubungkan setiap elemen di dalam list. Struktur ini menerapkan konsep *Doubly Linked List* yang memiliki dua pointer, yaitu `next` dan `prev`, untuk menghubungkan elemen sebelumnya dan elemen berikutnya.

Berikut adalah komponen-komponen yang terdapat dalam struktur Multi Linked List:

| No. | Struktur Data | Keterangan |
|---|---|---|
| 1 | Elemen List Anak | Menyimpan informasi anak pada bagian `info` bertipe `infotypeanak`, serta memiliki pointer `next` dan `prev` untuk menghubungkan elemen anak lainnya. |
| 2 | List Anak | Digunakan untuk mengelola kumpulan elemen anak. Memiliki pointer `first` sebagai penunjuk elemen pertama dan `last` sebagai penunjuk elemen terakhir. |
| 3 | Elemen List Induk | Menyimpan informasi induk pada bagian `info`, memiliki `lanak` bertipe `listanak` untuk menghubungkan induk dengan daftar anak, serta pointer `next` dan `prev`. |
| 4 | List Induk | Digunakan untuk mengelola seluruh elemen induk. Memiliki pointer `first` dan `last` sebagai penanda awal dan akhir list. |

Suatu list dikatakan kosong apabila pointer `L.first` memiliki nilai `Nil` (`NULL`), yang memberi tanda bahwa belum terdapat elemen di dalam list tersebut.

##

## 13.3 Operasi Insert pada Multi Linked List

Operasi *insert* merupakan proses penambahan elemen baru ke dalam struktur Multi Linked List. Penambahan elemen ini dibedakan menjadi dua jenis, yaitu insert induk dan insert anak.

Berikut penjelasan dari kedua jenis operasi tersebut:

| No. | Jenis Insert | Keterangan |
|---|---|---|
| 1 | Insert Induk | Proses menambahkan elemen baru ke dalam list induk. Operasi ini menggunakan konsep yang sama seperti pada *Singly Linked List*, *Doubly Linked List*, dan *Circular Linked List*, yaitu `insertFirst`, `insertAfter`, dan `insertLast`. |
| 2 | Insert Anak | Proses menambahkan elemen baru ke dalam list anak. Sebelum penambahan dilakukan, elemen induk harus dicari terlebih dahulu menggunakan fungsi `findElm`. Setelah induk ditemukan, elemen anak dibuat melalui `alokasiAnak`, kemudian dimasukkan ke dalam list anak milik induk tersebut. Salah satu caranya adalah menggunakan `insertLastAnak` untuk menambahkan elemen pada posisi terakhir. |

##

## 13.4 Operasi Delete pada Multi Linked List

Operasi *delete* merupakan proses untuk menghapus elemen dari struktur Multi Linked List. Penghapusan data dibagi menjadi dua jenis, yaitu penghapusan elemen induk dan elemen anak.

Berikut penjelasan dari kedua jenis operasi tersebut:

| No. | Operasi | Penjelasan |
|---|---|---|
| 1 | Delete Anak | Digunakan ketika hanya data anak tertentu yang ingin dikeluarkan dari daftar. Prosesnya dilakukan dengan menelusuri list anak pada induk, lalu melepaskan elemen yang dipilih. Beberapa operasi yang digunakan antara lain `delFirstAnak`, `delLastAnak`, `delAfterAnak`, dan `delPAnak`. |
| 2 | Delete Induk | Digunakan untuk menghilangkan satu data induk dari kumpulan list. Karena data induk memiliki daftar anak yang terhubung, penghapusan juga mencakup seluruh elemen anak di dalam daftar. Jadi, tidak ada data anak yang masih tersimpan tanpa hubungan induknya. |

##

## 13.5 Primitif dan Operasi Lainnya pada ADT Multi Linked List

Dalam pengelolaan Multi Linked List, terdapat beberapa fungsi tambahan yang digunakan untuk membantu proses pengaturan data. Fungsi-fungsi tersebut berperan untuk memeriksa kondisi list, mengatur penggunaan memori, melakukan pencarian, hingga menampilkan dan menghitung elemen yang tersimpan.

Berikut merupakan beberapa operasi pendukung beserta kegunaannya:

| No. | Kelompok Operasi | Fungsi / Prosedur | Keterangan |
|---|---|---|---|
| 1 | Pengecekan List | `ListEmpty`, `ListEmptyAnak` | Digunakan untuk mengetahui apakah list induk maupun list anak belum memiliki elemen. |
| 2 | Pembuatan List | `CreateList`, `CreateListAnak` | Berfungsi untuk menyiapkan list induk dan list anak dalam kondisi awal atau kosong. |
| 3 | Pengelolaan Memori | `alokasi`, `alokasiAnak`, `dealokasi`, `dealokasiAnak` | Digunakan untuk menyediakan ruang memori ketika elemen dibuat serta melepaskan memori ketika elemen tidak digunakan lagi. |
| 4 | Pencarian Data | `findElm`, `fFindElm`, `fFindElmanak` | Membantu menemukan elemen berdasarkan informasi yang dimiliki atau memastikan apakah alamat elemen tertentu terdapat di dalam list. |
| 5 | Pencarian Elemen Sebelumnya | `findBefore`, `findBeforeAnak` | Digunakan untuk mendapatkan alamat elemen yang berada tepat sebelum elemen tertentu. |
| 6 | Menampilkan Data | `printInfo`, `printInfoAnak` | Berfungsi untuk menampilkan seluruh informasi yang tersimpan pada list induk maupun list anak. |
| 7 | Menghitung Elemen | `nbList`, `nbListAnak` | Digunakan untuk mengetahui banyaknya elemen yang terdapat pada masing-masing list. |
| 8 | Menghapus Seluruh Data | `delAll` | Berfungsi untuk mengosongkan list induk beserta seluruh elemen anak yang terhubung dan mengembalikan memori yang digunakan. |

##

## Guided 1

### 1. mll.h

```C++
#ifndef MLL_H
#define MLL_H

#include <iostream>
#include <string>

using namespace std;

struct DataMakanan
{
    string idMakanan;
    string namaMakanan;
    float harga;
};

struct KategoriMakanan
{
    string idKategori;
    string namaKategori;
};

typedef struct nodeParent *NodeParent;
typedef struct nodeChild *NodeChild;

struct nodeChild
{
    DataMakanan isidata;
    NodeChild next;
    NodeChild prev;
};

struct listAnak
{
    NodeChild first;
    NodeChild last;
};

struct nodeParent
{
    KategoriMakanan isidata;
    NodeParent next;
    NodeParent prev;
    listAnak L_Anak;
};

struct listInduk
{
    NodeParent first;
    NodeParent last;
};

// isEmpty & create list
bool isEmptyInduk(listInduk LInduk);
bool isEmptyAnak(listAnak LAnak);
void createListInduk(listInduk &LInduk);
void createListAnak(listAnak &LAnak);

// alokasi & dealokasi
NodeParent alokasiNodeParent(string idKategori, string namaKategori);
NodeChild alokasiNodeChild(string idMakanan, string namaMakanan, float harga);
void dealokasiNodeChild(NodeChild &nodeAnak);
void dealokasiNodeParent(NodeParent &nodeInduk);

// operasi pada parent
void insertFirstParent(listInduk &LInduk, NodeParent nodeBaruParent);
void insertLastParent(listInduk &LInduk, NodeParent nodeBaruParent);
void insertAfterParent(listInduk &LInduk, NodeParent nodeBaruParent, NodeParent nodePrevParent);
void deleteFirstParent(listInduk &LInduk);
void deleteLastParent(listInduk &LInduk);
void deleteAfterParent(listInduk &LInduk, NodeParent nodePrev);
void findParentByID(listInduk &LInduk, string IDCari);
void updateDataParentByID(listInduk &LInduk, string IDCari, string newNamaKategori);

// operasi pada child
void insertFirstChild(listAnak &LAnak, NodeChild nodeBaruChild);
void insertLastChild(listAnak &LAnak, NodeChild nodeBaruChild);
void insertAfterChild(listAnak &LAnak, NodeChild nodeBaruChild, NodeChild nodePrevChild);
void deleteFirstChild(listAnak &LAnak);
void deleteLastChild(listAnak &LAnak);
void deleteAfterChild(listAnak &LAnak, NodeChild nodePrev);
void findChildByID(listInduk &LInduk, string IDCari);
void updateDataChildByID(listInduk &LInduk, string IDCari, string newNamaMakanan, float newHarga);

// operasi print
void printStrukturMLL(listInduk &LInduk);
void printListInduk(listInduk &LInduk);
void printListAnak(listInduk &LInduk, NodeParent nodeInduk);

// operasi hapus list
void hapusListInduk(listInduk &LInduk);
void hapusListAnak(listAnak &LAnak);

#endif
```
File `mll.h` berisi deklarasi struktur data dan fungsi yang digunakan untuk membuat program Multi Linked List dengan contoh data kategori makanan dan daftar makanan, di file ini terdapat dua bagian utama, yaitu parent untuk menyimpan kategori makanan dan child untuk menyimpan data makanan. Selain itu, terdapat beberapa fungsi untuk mengatur data, seperti membuat list, menambahkan dan menghapus data, mencari data berdasarkan ID, mengubah informasi, serta menampilkan isi list, file ini juga menggunakan `#ifndef MLL_H` dan `#define MLL_H` agar deklarasi yang ada di dalamnya tidak terbaca berulang kali saat proses kompilasi.


### 2. mll.cpp

```C++
#include "mll.h"
#include <iostream>
#include <string>

using namespace std;

// isEmpty & create list
bool isEmptyInduk(listInduk LInduk)
{
    if (LInduk.first == NULL)
    {
        return true;
    }
    else
    {
        return false;
    }
}

bool isEmptyAnak(listAnak LAnak)
{
    if (LAnak.first == NULL)
    {
        return true;
    }
    else
    {
        return false;
    }
}

void createListInduk(listInduk &LInduk)
{
    LInduk.first = LInduk.last = NULL;
}

void createListAnak(listAnak &LAnak)
{
    LAnak.first = LAnak.last = NULL;
}

// alokasi & dealokasi
NodeParent alokasiNodeParent(string idKategori, string namaKategori)
{
    NodeParent nodeBaruParent = new nodeParent;
    nodeBaruParent->isidata.idKategori = idKategori;
    nodeBaruParent->isidata.namaKategori = namaKategori;
    nodeBaruParent->next = NULL;
    nodeBaruParent->prev = NULL;
    createListAnak(nodeBaruParent->L_Anak);
    return nodeBaruParent;
}

NodeChild alokasiNodeChild(string idMakanan, string namaMakanan, float harga)
{
    NodeChild nodeBaruChild = new nodeChild;
    nodeBaruChild->isidata.idMakanan = idMakanan;
    nodeBaruChild->isidata.namaMakanan = namaMakanan;
    nodeBaruChild->isidata.harga = harga;
    nodeBaruChild->next = NULL;
    nodeBaruChild->prev = NULL;
    return nodeBaruChild;
}

void dealokasiNodeChild(NodeChild &nodeAnak)
{
    if (nodeAnak != NULL)
    {
        nodeAnak->next = nodeAnak->prev = NULL;
        delete nodeAnak;
        nodeAnak = NULL;
    }
}

void dealokasiNodeParent(NodeParent &nodeInduk)
{
    if (nodeInduk != NULL)
    {
        nodeInduk->next = nodeInduk->prev = NULL;
        delete nodeInduk;
        nodeInduk = NULL;
    }
}

// operasi pada parent
void insertFirstParent(listInduk &LInduk, NodeParent nodeBaruParent)
{
    if (isEmptyInduk(LInduk) == true)
    {
        LInduk.first = LInduk.last = nodeBaruParent;
    }
    else
    {
        nodeBaruParent->next = LInduk.first;
        LInduk.first->prev = nodeBaruParent;
        LInduk.first = nodeBaruParent;
    }
    cout << "Node parent " << nodeBaruParent->isidata.namaKategori << " berhasil ditambahkan kedalam urutan pertama di list Induk!" << endl;
}

void insertLastParent(listInduk &LInduk, NodeParent nodeBaruParent)
{
    if (isEmptyInduk(LInduk) == true)
    {
        LInduk.first = LInduk.last = nodeBaruParent;
    }
    else
    {
        nodeBaruParent->prev = LInduk.last;
        LInduk.last->next = nodeBaruParent;
        LInduk.last = nodeBaruParent;
    }
    cout << "Node parent " << nodeBaruParent->isidata.namaKategori << " berhasil ditambahkan kedalam urutan terakhir di list Induk!" << endl;
}

void insertAfterParent(listInduk &LInduk, NodeParent nodeBaruParent, NodeParent nodePrevParent)
{
    if (nodePrevParent == NULL)
    {
        cout << "Node Prev Parent tidak valid!" << endl;
    }
    else
    {
        if (nodePrevParent == LInduk.last)
        {
            insertLastParent(LInduk, nodeBaruParent);
            return;
        }
        else
        {
            nodeBaruParent->next = nodePrevParent->next;
            nodeBaruParent->prev = nodePrevParent;
            (nodePrevParent->next)->prev = nodeBaruParent;
            nodePrevParent->next = nodeBaruParent;
            cout << "Node parent " << nodeBaruParent->isidata.namaKategori << " berhasil ditambahkan kedalam list induk setelah node parent " << nodePrevParent->isidata.namaKategori << endl;
        }
    }
}

void deleteFirstParent(listInduk &LInduk)
{
    if (isEmptyInduk(LInduk) == true)
    {
        cout << "List Induk kosong!" << endl;
    }
    else
    {
        NodeParent nodeHapus = LInduk.first;
        if (LInduk.first == LInduk.last)
        { // KASUS KHUSUS 1 ELEMEN
            LInduk.first = NULL;
            LInduk.last = NULL;
        }
        else
        {
            LInduk.first = LInduk.first->next;
            LInduk.first->prev = NULL;
            nodeHapus->next = NULL;
        }
        if (nodeHapus->L_Anak.first != NULL)
        {
            hapusListAnak(nodeHapus->L_Anak);
        }
        dealokasiNodeParent(nodeHapus);
        cout << "Node pertama list induk berhasil dihapus beserta anak-anaknya!" << endl;
    }
}

void deleteLastParent(listInduk &LInduk)
{
    if (isEmptyInduk(LInduk) == true)
    {
        cout << "List Induk kosong!" << endl;
    }
    else
    {
        NodeParent nodeHapus = LInduk.last;
        if (LInduk.first == LInduk.last)
        {
            LInduk.first = NULL;
            LInduk.last = NULL;
        }
        else
        {
            LInduk.last = LInduk.last->prev;
            nodeHapus->prev = NULL;
            LInduk.last->next = NULL;
        }
        if (nodeHapus->L_Anak.first != NULL)
        {
            hapusListAnak(nodeHapus->L_Anak);
        }
        dealokasiNodeParent(nodeHapus);
        cout << "Node terakhir list induk berhasil dihapus beserta anak-anaknya!" << endl;
    }
}

void deleteAfterParent(listInduk &LInduk, NodeParent nodePrev)
{
    if (isEmptyInduk(LInduk) == true)
    {
        cout << "List induk kosong!" << endl;
    }
    else
    {
        if (nodePrev != NULL && nodePrev->next != NULL)
        {
            NodeParent nodeHapus = nodePrev->next;
            nodePrev->next = nodeHapus->next;
            if (nodeHapus->next != NULL)
            {
                (nodeHapus->next)->prev = nodePrev;
            }
            else
            {
                LInduk.last = nodePrev;
            }
            nodeHapus->next = NULL;
            if (nodeHapus->L_Anak.first != NULL)
            {
                hapusListAnak(nodeHapus->L_Anak);
            }
            dealokasiNodeParent(nodeHapus);
            cout << "Node parent setelah node " << nodePrev->isidata.namaKategori << " berhasil dihapus beserta anak-anaknya!" << endl;
        }
        else
        {
            cout << "Node prev tidak valid!" << endl;
        }
    }
}

void findParentByID(listInduk &LInduk, string IDCari)
{
    if (isEmptyInduk(LInduk) == true)
    {
        cout << "List induk kosong!" << endl;
    }
    else
    {
        NodeParent nodeBantu = LInduk.first;
        int index = 1;
        int ketemu = false;
        while (nodeBantu != NULL)
        {
            if (nodeBantu->isidata.idKategori == IDCari)
            {
                cout << "Data ID parent ditemukan pada list induk posisi ke-" << index << "!" << endl;
                cout << "ID : " << nodeBantu->isidata.idKategori << endl;
                cout << "Posisi dalam list induk : posisi ke-" << index << endl;
                cout << "Nama Kategori : " << nodeBantu->isidata.namaKategori << endl;
                ketemu = true;
                break;
            }
            else
            {
                nodeBantu = nodeBantu->next;
                index++;
            }
        }
        if (!ketemu)
        {
            cout << "Data ID parent tidak ditemukan didalam list induk!" << endl;
        }
    }
}

void updateDataParentByID(listInduk &LInduk, string IDCari, string newNamaKategori)
{
    if (isEmptyInduk(LInduk) == true)
    {
        cout << "List Induk kosong!" << endl;
    }
    else
    {
        NodeParent nodeBantu = LInduk.first;
        bool ketemu = false;
        while (nodeBantu != NULL)
        {
            if (nodeBantu->isidata.idKategori == IDCari)
            {
                // Proses Update
                nodeBantu->isidata.namaKategori = newNamaKategori;
                cout << "Update Parent Berhasil!" << endl;
                cout << "Node parent dengan ID " << IDCari << " berhasil diupdate menjadi : " << endl;
                cout << "Nama Kategori baru  : " << newNamaKategori << endl;
                ketemu = true;
                break;
            }
            else
            {
                nodeBantu = nodeBantu->next;
            }
        }
        if (!ketemu)
        {
            cout << "Parent dengan ID " << IDCari << " tidak ditemukan" << endl;
        }
    }
}

// operasi pada child
void insertFirstChild(listAnak &LAnak, NodeChild nodeBaruChild)
{
    if (isEmptyAnak(LAnak))
    {
        LAnak.first = LAnak.last = nodeBaruChild;
    }
    else
    {
        nodeBaruChild->next = LAnak.first;
        LAnak.first->prev = nodeBaruChild;
        LAnak.first = nodeBaruChild;
    }
    cout << "Node child " << nodeBaruChild->isidata.namaMakanan << " berhasil ditambahkan kedalam urutan pertama di list Anak!" << endl;
}

void insertLastChild(listAnak &LAnak, NodeChild nodeBaruChild)
{
    if (isEmptyAnak(LAnak))
    {
        LAnak.first = LAnak.last = nodeBaruChild;
    }
    else
    {
        nodeBaruChild->prev = LAnak.last;
        LAnak.last->next = nodeBaruChild;
        LAnak.last = nodeBaruChild;
    }
    cout << "Node child " << nodeBaruChild->isidata.namaMakanan << " berhasil ditambahkan kedalam urutan terakhir di list Anak!" << endl;
}

void insertAfterChild(listAnak &LAnak, NodeChild nodeBaruChild, NodeChild nodePrevChild)
{
    if (nodePrevChild == NULL)
    {
        cout << "Node Prev Parent tidak valid!" << endl;
    }
    else
    {
        if (nodePrevChild == LAnak.last)
        {
            insertLastChild(LAnak, nodeBaruChild);
            return;
        }
        else
        {
            nodeBaruChild->next = nodePrevChild->next;
            nodeBaruChild->prev = nodePrevChild;
            (nodePrevChild->next)->prev = nodeBaruChild;
            nodePrevChild->next = nodeBaruChild;
            cout << "Node child " << nodeBaruChild->isidata.namaMakanan << " berhasil ditambahkan kedalam list anak setelah node child " << nodePrevChild->isidata.namaMakanan << endl;
        }
    }
}

void deleteFirstChild(listAnak &LAnak)
{
    if (isEmptyAnak(LAnak) == true)
    {
        cout << "List anak kosong!" << endl;
    }
    else
    {
        NodeChild nodeHapus = LAnak.first;
        if (LAnak.first == LAnak.last)
        { // KASUS KHUSUS 1 ELEMEN
            LAnak.first = NULL;
            LAnak.last = NULL;
        }
        else
        {
            LAnak.first = LAnak.first->next;
            LAnak.first->prev = NULL;
            nodeHapus->next = NULL;
        }
        dealokasiNodeChild(nodeHapus);
        cout << "Node pertama list anak berhasil dihapus!" << endl;
    }
}

void deleteLastChild(listAnak &LAnak)
{
    if (isEmptyAnak(LAnak) == true)
    {
        cout << "List anak kosong!" << endl;
    }
    else
    {
        NodeChild nodeHapus = LAnak.last;
        if (LAnak.first == LAnak.last)
        {
            LAnak.first = NULL;
            LAnak.last = NULL;
        }
        else
        {
            LAnak.last = LAnak.last->prev;
            nodeHapus->prev = NULL;
            LAnak.last->next = NULL;
        }
        dealokasiNodeChild(nodeHapus);
        cout << "Node terakhir list anak berhasil dihapus!" << endl;
    }
}

void deleteAfterChild(listAnak &LAnak, NodeChild nodePrev)
{
    if (isEmptyAnak(LAnak) == true)
    {
        cout << "List induk kosong!" << endl;
    }
    else
    {
        if (nodePrev != NULL && nodePrev->next != NULL)
        {
            NodeChild nodeHapus = nodePrev->next;
            nodePrev->next = nodeHapus->next;
            if (nodeHapus->next != NULL)
            {
                (nodeHapus->next)->prev = nodePrev;
            }
            else
            {
                LAnak.last = nodePrev;
            }
            nodeHapus->next = NULL;
            dealokasiNodeChild(nodeHapus);
            cout << "Node child setelah node " << nodePrev->isidata.namaMakanan << " berhasil dihapus!" << endl;
        }
        else
        {
            cout << "Node prev tidak valid!" << endl;
        }
    }
}

void findChildByID(listInduk &LInduk, string IDCari)
{
    if (isEmptyInduk(LInduk) == true)
    {
        cout << "List induk kosong!" << endl;
    }
    else
    {
        NodeParent nodeBantuParent = LInduk.first;
        int indexParent = 1;
        int ketemu = false;
        while (nodeBantuParent != NULL)
        {
            NodeChild nodeBantuChild = nodeBantuParent->L_Anak.first;
            int indexChild = 1;
            while (nodeBantuChild != NULL)
            {
                if (nodeBantuChild->isidata.idMakanan == IDCari)
                {
                    cout << "Data ID child ditemukan pada list anak dari node parent " << nodeBantuParent->isidata.namaKategori << " pada posisi ke-" << indexChild << "!" << endl;
                    cout << "--- Data Child ---" << endl;
                    cout << "ID Child : " << nodeBantuChild->isidata.idMakanan << endl;
                    cout << "Posisi dalam list anak : posisi ke-" << indexChild << endl;
                    cout << "Nama Makanan : " << nodeBantuChild->isidata.namaMakanan << endl;
                    cout << "Harga : " << nodeBantuChild->isidata.harga << endl;
                    cout << "---------------------------" << endl;
                    cout << "--- Data Parent ---" << endl;
                    cout << "ID Parent : " << nodeBantuParent->isidata.idKategori << endl;
                    cout << "Posisi dalam list induk : posisi ke-" << indexParent << endl;
                    cout << "Nama kategori : " << nodeBantuParent->isidata.namaKategori << endl;
                    ketemu = true;
                    break;
                }
                else
                {
                    nodeBantuChild = nodeBantuChild->next;
                    indexChild++;
                }
            }
            if (ketemu)
            {
                break;
            }
            else
            {
                nodeBantuParent = nodeBantuParent->next;
                indexParent++;
            }
        }
        if (!ketemu)
        {
            cout << "Data ID child tidak ditemukan didalam list anak!" << endl;
        }
    }
}

void updateDataChildByID(listInduk &LInduk, string IDCari, string newNamaMakanan, float newHarga)
{
    if (isEmptyInduk(LInduk) == true)
    {
        cout << "List Induk kosong!" << endl;
    }
    else
    {
        NodeParent nodeBantuParent = LInduk.first;
        bool ketemu = false;
        // Loop Parent (karena child ada di dalam parent)
        while (nodeBantuParent != NULL)
        {
            NodeChild nodeBantuChild = nodeBantuParent->L_Anak.first;
            // Loop Child
            while (nodeBantuChild != NULL)
            {
                if (nodeBantuChild->isidata.idMakanan == IDCari)
                {
                    // Proses Update
                    nodeBantuChild->isidata.namaMakanan = newNamaMakanan;
                    nodeBantuChild->isidata.harga = newHarga;
                    cout << "Update Child Berhasil!" << endl;
                    cout << "Lokasi : Ada di dalam Parent " << nodeBantuParent->isidata.namaKategori << endl;
                    cout << "Node child dengan ID " << IDCari << " berhasil diupdate menjadi : " << endl;
                    cout << "Nama Makanan Baru  : " << newNamaMakanan << endl;
                    cout << "Harga Baru : " << newHarga << endl;
                    ketemu = true;
                    break; // Break loop child
                }
                else
                {
                    nodeBantuChild = nodeBantuChild->next;
                }
            }
            if (ketemu)
            {
                break; // Break loop parent jika sudah ketemu di dalam
            }
            else
            {
                nodeBantuParent = nodeBantuParent->next;
            }
        }
        if (!ketemu)
        {
            cout << "Child dengan ID " << IDCari << " tidak ditemukan di parent manapun." << endl;
        }
    }
}

// operasi print
void printStrukturMLL(listInduk &LInduk)
{
    if (isEmptyInduk(LInduk))
    {
        cout << "List induk kosong!" << endl;
    }
    else
    {
        NodeParent nodeBantuParent = LInduk.first;
        int indexParent = 1;
        while (nodeBantuParent != NULL)
        {
            cout << "=== Parent " << indexParent << " ===" << endl;
            cout << "ID Kategori : " << nodeBantuParent->isidata.idKategori << endl;
            cout << "Nama Kategori : " << nodeBantuParent->isidata.namaKategori << endl;

            // print list anak dari node parentnya
            NodeChild nodeBantuChild = nodeBantuParent->L_Anak.first;
            if (nodeBantuChild == NULL)
            {
                cout << "  (tidak ada child)" << endl;
            }
            else
            {
                int indexChild = 1;
                while (nodeBantuChild != NULL)
                {
                    cout << "  - Child " << indexChild << " :" << endl;
                    cout << "      ID Makanan : " << nodeBantuChild->isidata.idMakanan << endl;
                    cout << "      Nama Makanan : " << nodeBantuChild->isidata.namaMakanan << endl;
                    cout << "      Harga : " << nodeBantuChild->isidata.harga << endl;
                    nodeBantuChild = nodeBantuChild->next;
                    indexChild++;
                }
            }
            cout << "---------------------------" << endl;
            nodeBantuParent = nodeBantuParent->next;
            indexParent++;
        }
    }
}

void printListInduk(listInduk &LInduk)
{
    if (isEmptyInduk(LInduk))
    {
        cout << "List induk Kosong!" << endl;
    }
    else
    {
        NodeParent nodeBantuParent = LInduk.first;
        int index = 1;
        while (nodeBantuParent != NULL)
        {
            cout << "=== Parent " << index << " ===" << endl;
            cout << "ID Kategori : " << nodeBantuParent->isidata.idKategori << endl;
            cout << "Nama Kategori : " << nodeBantuParent->isidata.namaKategori << endl;
            cout << "---------------------------" << endl;
            nodeBantuParent = nodeBantuParent->next;
            index++;
        }
    }
}

void printListAnak(listInduk &LInduk, NodeParent nodeInduk)
{
    if (isEmptyInduk(LInduk) == true || nodeInduk == NULL)
    {
        cout << "List induk kosong atau node induk tidak valid!" << endl;
    }
    else
    {
        NodeChild nodeBantuChild = nodeInduk->L_Anak.first;
        if (nodeBantuChild == NULL)
        {
            cout << "node parent " << nodeInduk->isidata.namaKategori << " tidak memiliki list anak!" << endl;
        }
        else
        {
            cout << "=== List Anak Node Parent " << nodeInduk->isidata.namaKategori << " ===" << endl;
            int index = 1;
            while (nodeBantuChild != NULL)
            {
                cout << "Child " << index << " :" << endl;
                cout << "ID Makanan : " << nodeBantuChild->isidata.idMakanan << endl;
                cout << "Nama Makanan : " << nodeBantuChild->isidata.namaMakanan << endl;
                cout << "Harga : " << nodeBantuChild->isidata.harga << endl;
                cout << "---------------------------" << endl;
                nodeBantuChild = nodeBantuChild->next;
                index++;
            }
        }
    }
}

// operasi hapus list
void hapusListInduk(listInduk &LInduk)
{
    NodeParent nodeBantu = LInduk.first;
    while (nodeBantu != NULL)
    {
        NodeParent nodeHapus = nodeBantu;
        nodeBantu = nodeBantu->next;
        // panggil prosedur hapusListAnak() untuk menghapus child-child nya
        hapusListAnak(nodeHapus->L_Anak);
        dealokasiNodeParent(nodeHapus);
    }
    LInduk.first = LInduk.last = NULL;
}

void hapusListAnak(listAnak &LAnak)
{
    NodeChild nodeBantu = LAnak.first;
    while (nodeBantu != NULL)
    {
        NodeChild nodeHapus = nodeBantu;
        nodeBantu = nodeBantu->next;
        dealokasiNodeChild(nodeHapus);
    }
    LAnak.first = LAnak.last = NULL;
}
```
File `mll.cpp` berisi kode untuk menjalankan fungsi-fungsi yang sudah dideklarasikan pada `mll.h`, kode ini digunakan untuk mengatur data kategori makanan sebagai parent dan data makanan sebagai child, di dalamnya terdapat proses pembuatan list, penambahan data, penghapusan data, pencarian berdasarkan ID, serta perubahan informasi kategori maupun makanan. Selain itu, terdapat fungsi untuk menampilkan isi list dan menghapus seluruh data yang tersimpan, setiap node parent yang dihapus juga akan menghapus semua data child yang terhubung dengannya.

### 3. Main.cpp

```C++
#include "mll.h"
#include <iostream>

using namespace std;

int main()
{
    // 1. Inisialisasi List
    listInduk L;
    createListInduk(L);
    cout << "=== MENU RESTORAN DIBUAT ===" << endl
         << endl;

    // 2. Membuat Data Parent (Kategori Makanan)
    // Kita simpan pointer-nya agar mudah memasukkan anak nanti
    NodeParent Kat1 = alokasiNodeParent("K01", "Makanan Berat");
    insertFirstParent(L, Kat1);

    NodeParent Kat2 = alokasiNodeParent("K02", "Minuman");
    insertAfterParent(L, Kat2, Kat1);

    NodeParent Kat3 = alokasiNodeParent("K03", "Dessert");
    insertLastParent(L, Kat3);

    cout << endl;

    // 3. Memasukkan Data Child (Menu Makanan) ke Kategori Tertentu

    // --> Isi Kategori Makanan Berat (K01)
    NodeChild Mkn1 = alokasiNodeChild("M01", "Nasi Goreng Spesial", 25000);
    insertFirstChild(Kat1->L_Anak, Mkn1);

    NodeChild Mkn2 = alokasiNodeChild("M02", "Ayam Bakar Madu", 30000);
    insertLastChild(Kat1->L_Anak, Mkn2);

    // --> Isi Kategori Minuman (K02)
    NodeChild Min1 = alokasiNodeChild("D01", "Es Teh Manis", 5000);
    insertLastChild(Kat2->L_Anak, Min1);

    NodeChild Min2 = alokasiNodeChild("D02", "Jus Alpukat", 15000);
    insertFirstChild(Kat2->L_Anak, Min2);

    // --> Isi Kategori Dessert (K03)
    NodeChild Des1 = alokasiNodeChild("S01", "Puding Coklat", 10000);
    insertLastChild(Kat3->L_Anak, Des1);
    cout << endl;

    cout << "=== TAMPILAN AWAL MENU ===" << endl;
    printStrukturMLL(L);
    cout << endl;

    // 4. Test Pencarian (Find)
    cout << "=== TEST PENCARIAN ===" << endl;
    findParentByID(L, "K02"); // Cari Kategori Minuman
    cout << "---------------------------" << endl;
    findChildByID(L, "M01"); // Cari Nasi Goreng
    cout << "---------------------------" << endl;
    findChildByID(L, "X99"); // Cari data ngawur (harus not found)
    cout << "---------------------------" << endl;
    cout << endl;

    // 5. Test Update Data
    cout << "=== TEST UPDATE ===" << endl;
    // Update Nama Kategori (Parent)
    // Mengubah "Dessert" menjadi "Makanan Penutup"
    updateDataParentByID(L, "K03", "Makanan Penutup");
    cout << "---------------------------" << endl;

    // Update Data Makanan (Child)
    // Mengubah "Nasi Goreng Spesial" jadi "Nasgor Gila", harga naik jadi 28000
    updateDataChildByID(L, "M01", "Nasgor Gila", 28000);
    cout << "---------------------------" << endl;

    cout << "\n=== SETELAH UPDATE ===" << endl;
    // Kita cek apakah data berubah
    printListInduk(L); // Cek nama kategori saja
    cout << endl;
    printListAnak(L, Kat1); // Cek list anak di kategori 1
    cout << endl;

    // 6. Test Penghapusan (Delete)
    cout << "=== TEST DELETE ===" << endl;

    // Hapus Child: Hapus Jus Alpukat (D02) dari Minuman
    cout << "> Menghapus Child D02..." << endl;
    deleteFirstChild(Kat2->L_Anak);

    // Hapus Parent: Hapus Kategori Dessert/Makanan Penutup (K03)
    // DeleteLastParent akan menghapus elemen terakhir (K03)
    cout << "> Menghapus Parent Terakhir (K03)..." << endl;
    deleteLastParent(L);

    cout << "\n=== TAMPILAN AKHIR MENU ===" << endl;
    printStrukturMLL(L);

    return 0;
}

```
File `main.cpp` merupakan program utama yang digunakan untuk mencoba fungsi-fungsi Multi Linked List yang sudah dibuat sebelumnya, di program ini dibuat tiga kategori menu restoran, yaitu Makanan Berat, Minuman, dan Dessert. Setiap kategori kemudian diisi dengan beberapa data makanan atau minuman, setelah semua data dimasukkan, program menampilkan daftar menu, mencoba pencarian data berdasarkan ID, dan mengubah beberapa informasi kategori maupun makanan, program juga menguji proses penghapusan data anak dan kategori dan di bagian akhir daftar menu ditampilkan kembali untuk melihat hasil dari operasi yang telah dilakukan.


## Unguided 

## 13.2 Latihan

### 2. Implementasi Multi Linked List (`multilist.h`, `multilist.cpp`, `main.cpp`)

Perhatikan program 46 `multilist.h`, buat `multilist.cpp` untuk implementasi semua fungsi dan prosedur pada `multilist.h`. Buat `main.cpp` untuk pemanggilan fungsi-fungsi tersebut.

### 3. ADT Circular Linked List (`circularlist.h`, `circularlist.cpp`, `main.cpp`)

Buatlah ADT Circular Linked List sebagai berikut di dalam file `"circularlist.h"`:

```text
Type infotype : mahasiswa <
    Nama : string
    Nim : string
    Jenis_kelamin : char
    Ipk : float >
Type address : pointer to ElmList
Type ElmList <
    info : infotype
    next : address >
Type List <
    First : address >
```

Terdapat 11 fungsi/prosedur untuk ADT `circularlist`:

* `procedure CreateList( input/output L : List )`
* `function alokasi( x : infotype ) -> address`
* `procedure dealokasi( input/output P : address )`
* `procedure insertFirst( input/output L : List, input P : address )`
* `procedure insertAfter( input/output L : List, input Prec : address, input P : address )`
* `procedure insertLast( input/output L : List, input P : address )`
* `procedure deleteFirst( input/output L : List, input/output P : address )`
* `procedure deleteAfter( input/output L : List, input Prec : address, input/output P : address )`
* `procedure deleteLast( input/output L : List, input/output P : address )`
* `function findElm( L : List, x : infotype ) -> address`
* `procedure printInfo( input L : List )`

**Keterangan:**

* Fungsi `findElm` mencari elemen di dalam list `L` berdasarkan `nim`:
  * Mengembalikan elemen dengan `info.nim == x.nim` jika ditemukan.
  * Mengembalikan `Nil` jika tidak ditemukan.

Buatlah implementasi ADT pada file `"circularlist.cpp"`. Tambahkan fungsi berikut pada file `"main.cpp"`:

* Fungsi `createData( in nama, nim : string, jenis_kelamin : char, ipk : float )` untuk mengalokasikan sebuah elemen list dengan info sesuai input.

```cpp
address createData(string nama, string nim, char jenis_kelamin, float ipk)
{
    /**
     * PR : mengalokasikan sebuah elemen list dengan info sesuai input
     * FS : address P menunjuk elemen dengan info sesuai input
     */
    infotype x;
    address P;
    x.nama = nama;
    x.nim = nim;
    x.jenis_kelamin = jenis_kelamin;
    x.ipk = ipk;
    P = alokasi(x);
    return P;
}
```

Cobalah hasil implementasi ADT pada file `"main.cpp"`:

```cpp
int main()
{
    List L, A, B, L2;
    address P1 = Nil;
    address P2 = Nil;
    infotype x;
    createList(L);

    cout << "coba insert first, last, dan after" << endl;
    P1 = createData("Danu", "04", 'l', 4.0);
    insertFirst(L, P1);

    P1 = createData("Fahmi", "06", 'l', 3.45);
    insertLast(L, P1);

    P1 = createData("Bobi", "02", 'l', 3.71);
    insertFirst(L, P1);

    P1 = createData("Ali", "01", 'l', 3.3);
    insertFirst(L, P1);

    P1 = createData("Gita", "07", 'p', 3.75);
    insertLast(L, P1);

    x.nim = "07";
    P1 = findElm(L, x);
    P2 = createData("Cindi", "03", 'p', 3.5);
    insertAfter(L, P1, P2);

    x.nim = "02";
    P1 = findElm(L, x);
    P2 = createData("Hilmi", "08", 'p', 3.3);
    insertAfter(L, P1, P2);

    x.nim = "04";
    P1 = findElm(L, x);
    P2 = createData("Eli", "05", 'p', 3.4);
    insertAfter(L, P1, P2);

    printInfo(L);
    return 0;
}
```
## Soal No 2
### multilist.h

```C++
/* file : multilist.h
   contoh ADT list berkait dengan representasi fisik pointer
   representasi address dengan pointer */
#ifndef MULTILIST_H_INCLUDED
#define MULTILIST_H_INCLUDED

#include <iostream>
#include <cstddef>

using namespace std;

#define Nil NULL

/* info tipe adalah integer */
typedef int infotypeanak;
typedef int infotypeinduk;
typedef struct elemen_list_induk *address;
typedef struct elemen_list_anak *address_anak;

/* list kosong jika L.first = Nil
   setiap elemen address P dapat diacu P->info atau P->next */

struct elemen_list_anak {
    /* struct ini untuk menyimpan elemen anak dan pointer penunjuk
       elemen tetangganya */
    infotypeanak info;
    address_anak next;
    address_anak prev;
};

struct listanak {
    /* struct ini digunakan untuk menyimpan list anak itu sendiri */
    address_anak first;
    address_anak last;
};

struct elemen_list_induk {
    /* struct ini untuk menyimpan elemen induk dan pointer penunjuk
       elemen tetangganya */
    infotypeinduk info;
    listanak lanak;
    address next;
    address prev;
};

struct listinduk {
    /* struct ini digunakan untuk menyimpan list induk itu sendiri */
    address first;
    address last;
};

/********* pengecekan apakah list kosong ***********/
bool ListEmpty(listinduk L);
/* mengembalikan nilai true jika list induk kosong */
bool ListEmptyAnak(listanak L);
/* mengembalikan nilai true jika list anak kosong */

/********* pembuatan list kosong *********/
void CreateList(listinduk &L);
/* I.S. sembarang
   F.S. terbentuk list induk kosong */
void CreateListAnak(listanak &L);
/* I.S. sembarang
   F.S. terbentuk list anak kosong */

/********* manajemen memori *********/
address alokasi(infotypeinduk P);
/* mengirimkan address dari alokasi sebuah elemen induk
   jika alokasi berhasil, maka nilai address tidak Nil dan jika gagal
   nilai address Nil */
address_anak alokasiAnak(infotypeanak P);
/* mengirimkan address dari alokasi sebuah elemen anak
   jika alokasi berhasil, maka nilai address tidak Nil dan jika gagal
   nilai address_anak Nil */
void dealokasi(address P);
/* I.S. P terdefinisi
   F.S. memori yang digunakan P dikembalikan ke sistem */
void dealokasiAnak(address_anak P);
/* I.S. P terdefinisi
   F.S. memori yang digunakan P dikembalikan ke sistem */

/********* pencarian sebuah elemen list *********/
address findElm(listinduk L, infotypeinduk X);
/* mencari apakah ada elemen list dengan P->info = X
   jika ada, mengembalikan address elemen tsb, dan Nil jika sebaliknya */
address_anak findElm(listanak Lanak, infotypeanak X);
/* mencari apakah ada elemen list dengan P->info = X
   jika ada, mengembalikan address elemen tsb, dan Nil jika sebaliknya */
bool fFindElm(listinduk L, address P);
/* mencari apakah ada elemen list dengan alamat P
   mengembalikan true jika ada dan false jika tidak ada */
bool fFindElmanak(listanak Lanak, address_anak P);
/* mencari apakah ada elemen list dengan alamat P
   mengembalikan true jika ada dan false jika tidak ada */
address findBefore(listinduk L, address P);
/* mengembalikan address elemen sebelum P
   jika P berada pada awal list, maka mengembalikan nilai Nil */
address_anak findBeforeAnak(listanak Lanak, infotypeanak X, address_anak P);
/* mengembalikan address elemen sebelum P dimana P->info = X
   jika P berada pada awal list, maka mengembalikan nilai Nil */

/********* penambahan elemen **********/
void insertFirst(listinduk &L, address P);
/* I.S. sembarang, P sudah dialokasikan
   F.S. menempatkan elemen beralamat P pada awal list */
void insertAfter(listinduk &L, address P, address Prec);
/* I.S. sembarang, P dan Prec alamat salah satu elemen list
   F.S. menempatkan elemen beralamat P sesudah elemen beralamat Prec */
void insertLast(listinduk &L, address P);
/* I.S. sembarang, P sudah dialokasikan
   F.S. menempatkan elemen beralamat P pada akhir list */
void insertFirstAnak(listanak &L, address_anak P);
/* I.S. sembarang, P sudah dialokasikan
   F.S. menempatkan elemen beralamat P pada awal list */
void insertAfterAnak(listanak &L, address_anak P, address_anak Prec);
/* I.S. sembarang, P dan Prec alamat salah satu elemen list
   F.S. menempatkan elemen beralamat P sesudah elemen beralamat Prec */
void insertLastAnak(listanak &L, address_anak P);
/* I.S. sembarang, P sudah dialokasikan
   F.S. menempatkan elemen beralamat P pada akhir list */

/********* penghapusan sebuah elemen *********/
void delFirst(listinduk &L, address &P);
/* I.S. list tidak kosong
   F.S. P adalah alamat elemen pertama list sebelum dihapus
        elemen pertama list hilang beserta seluruh anaknya
        first elemen yang baru adalah successor first elemen yang lama */
void delLast(listinduk &L, address &P);
/* I.S. list tidak kosong
   F.S. P adalah alamat elemen terakhir list sebelum dihapus
        elemen terakhir list hilang beserta seluruh anaknya
        last elemen yang baru adalah predecessor last elemen yang lama */
void delAfter(listinduk &L, address &P, address Prec);
/* I.S. list tidak kosong, Prec alamat salah satu elemen list
   F.S. P adalah alamat dari Prec->next, menghapus Prec->next dari list
        beserta seluruh anaknya */
void delP(listinduk &L, infotypeinduk X);
/* I.S. sembarang
   F.S. jika ada elemen list dengan alamat P, dimana P->info = X,
        maka P dihapus beserta seluruh anaknya dan P di-dealokasi,
        jika tidak ada maka list tetap */
void delFirstAnak(listanak &L, address_anak &P);
/* I.S. list tidak kosong
   F.S. P adalah alamat elemen pertama list sebelum dihapus
        elemen pertama list hilang dan list mungkin menjadi kosong
        first elemen yang baru adalah successor first elemen yang lama */
void delLastAnak(listanak &L, address_anak &P);
/* I.S. list tidak kosong
   F.S. P adalah alamat elemen terakhir list sebelum dihapus
        elemen terakhir list hilang dan list mungkin menjadi kosong
        last elemen yang baru adalah predecessor last elemen yang lama */
void delAfterAnak(listanak &L, address_anak &P, address_anak Prec);
/* I.S. list tidak kosong, Prec alamat salah satu elemen list
   F.S. P adalah alamat dari Prec->next, menghapus Prec->next dari list */
void delPAnak(listanak &L, infotypeanak X);
/* I.S. sembarang
   F.S. jika ada elemen list dengan alamat P, dimana P->info = X,
        maka P dihapus dan P di-dealokasi,
        jika tidak ada maka list tetap, list mungkin akan menjadi kosong
        karena penghapusan */

/********** proses semua elemen list *********/
void printInfo(listinduk L);
/* I.S. list mungkin kosong
   F.S. jika list tidak kosong menampilkan semua info yang ada pada list
        beserta list anak dari masing-masing induk */
int nbList(listinduk L);
/* mengembalikan jumlah elemen pada list */
void printInfoAnak(listanak Lanak);
/* I.S. list mungkin kosong
   F.S. jika list tidak kosong menampilkan semua info yang ada pada list */
int nbListAnak(listanak Lanak);
/* mengembalikan jumlah elemen pada list anak */

/********** proses terhadap list **********/
void delAll(listinduk &L);
/* menghapus semua elemen list dan semua elemen di-dealokasi */

#endif
```

### multilist.cpp

```C++

#include "multilist.h"

/* Pengecekan list */
bool ListEmpty(listinduk L) {
    return L.first == Nil;
}

bool ListEmptyAnak(listanak L) {
    return L.first == Nil;
}

/* Membuat list kosong */
void CreateList(listinduk &L) {
    L.first = Nil;
    L.last = Nil;
}

void CreateListAnak(listanak &L) {
    L.first = Nil;
    L.last = Nil;
}

/* Alokasi dan dealokasi */
address alokasi(infotypeinduk X) {
    address P = new elemen_list_induk;
    P->info = X;
    P->next = Nil;
    P->prev = Nil;
    CreateListAnak(P->lanak);
    return P;
}

address_anak alokasiAnak(infotypeanak X) {
    address_anak P = new elemen_list_anak;
    P->info = X;
    P->next = Nil;
    P->prev = Nil;
    return P;
}

void dealokasi(address P) {
    if (P != Nil) {
        delete P;
    }
}

void dealokasiAnak(address_anak P) {
    if (P != Nil) {
        delete P;
    }
}

/* Pencarian elemen */
address findElm(listinduk L, infotypeinduk X) {
    address P = L.first;

    while (P != Nil) {
        if (P->info == X) {
            return P;
        }
        P = P->next;
    }

    return Nil;
}

address_anak findElm(listanak L, infotypeanak X) {
    address_anak P = L.first;

    while (P != Nil) {
        if (P->info == X) {
            return P;
        }
        P = P->next;
    }

    return Nil;
}

bool fFindElm(listinduk L, address P) {
    address Q = L.first;

    while (Q != Nil) {
        if (Q == P) {
            return true;
        }
        Q = Q->next;
    }

    return false;
}

bool fFindElmanak(listanak L, address_anak P) {
    address_anak Q = L.first;

    while (Q != Nil) {
        if (Q == P) {
            return true;
        }
        Q = Q->next;
    }

    return false;
}

address findBefore(listinduk L, address P) {
    if (P == Nil || P == L.first || !fFindElm(L, P)) {
        return Nil;
    }

    return P->prev;
}

address_anak findBeforeAnak(listanak L, infotypeinduk X, address_anak P) {
    if (P == Nil || P == L.first || !fFindElmanak(L, P)) {
        return Nil;
    }

    if (P->info == X) {
        return P->prev;
    }

    return Nil;
}

/* Penambahan elemen induk */
void insertFirst(listinduk &L, address P) {
    if (P == Nil) return;

    if (ListEmpty(L)) {
        L.first = P;
        L.last = P;
    } else {
        P->next = L.first;
        L.first->prev = P;
        L.first = P;
    }

    P->prev = Nil;
}

void insertAfter(listinduk &L, address P, address Prec) {
    if (P == Nil || Prec == Nil || !fFindElm(L, Prec)) return;

    if (Prec == L.last) {
        insertLast(L, P);
    } else {
        P->next = Prec->next;
        P->prev = Prec;
        Prec->next->prev = P;
        Prec->next = P;
    }
}

void insertLast(listinduk &L, address P) {
    if (P == Nil) return;

    if (ListEmpty(L)) {
        insertFirst(L, P);
    } else {
        P->prev = L.last;
        P->next = Nil;
        L.last->next = P;
        L.last = P;
    }
}

/* Penambahan elemen anak */
void insertFirstAnak(listanak &L, address_anak P) {
    if (P == Nil) return;

    if (ListEmptyAnak(L)) {
        L.first = P;
        L.last = P;
    } else {
        P->next = L.first;
        L.first->prev = P;
        L.first = P;
    }

    P->prev = Nil;
}

void insertAfterAnak(listanak &L, address_anak P, address_anak Prec) {
    if (P == Nil || Prec == Nil || !fFindElmanak(L, Prec)) return;

    if (Prec == L.last) {
        insertLastAnak(L, P);
    } else {
        P->next = Prec->next;
        P->prev = Prec;
        Prec->next->prev = P;
        Prec->next = P;
    }
}

void insertLastAnak(listanak &L, address_anak P) {
    if (P == Nil) return;

    if (ListEmptyAnak(L)) {
        insertFirstAnak(L, P);
    } else {
        P->prev = L.last;
        P->next = Nil;
        L.last->next = P;
        L.last = P;
    }
}

/* Penghapusan elemen induk */
void delFirst(listinduk &L, address &P) {
    if (ListEmpty(L)) {
        P = Nil;
        return;
    }

    P = L.first;

    if (L.first == L.last) {
        L.first = Nil;
        L.last = Nil;
    } else {
        L.first = P->next;
        L.first->prev = Nil;
    }

    P->next = Nil;
    P->prev = Nil;
}

void delLast(listinduk &L, address &P) {
    if (ListEmpty(L)) {
        P = Nil;
        return;
    }

    P = L.last;

    if (L.first == L.last) {
        L.first = Nil;
        L.last = Nil;
    } else {
        L.last = P->prev;
        L.last->next = Nil;
    }

    P->next = Nil;
    P->prev = Nil;
}

void delAfter(listinduk &L, address &P, address Prec) {
    if (Prec == Nil || !fFindElm(L, Prec) || Prec->next == Nil) {
        P = Nil;
        return;
    }

    P = Prec->next;

    if (P == L.last) {
        delLast(L, P);
    } else {
        Prec->next = P->next;
        P->next->prev = Prec;
        P->next = Nil;
        P->prev = Nil;
    }
}

void delP(listinduk &L, infotypeinduk X) {
    address P = findElm(L, X);

    if (P == Nil) return;

    address_anak PA;

    while (!ListEmptyAnak(P->lanak)) {
        delFirstAnak(P->lanak, PA);
        dealokasiAnak(PA);
    }

    address hapus;

    if (P == L.first) {
        delFirst(L, hapus);
    } else if (P == L.last) {
        delLast(L, hapus);
    } else {
        delAfter(L, hapus, P->prev);
    }

    dealokasi(hapus);
}

/* Penghapusan elemen anak */
void delFirstAnak(listanak &L, address_anak &P) {
    if (ListEmptyAnak(L)) {
        P = Nil;
        return;
    }

    P = L.first;

    if (L.first == L.last) {
        L.first = Nil;
        L.last = Nil;
    } else {
        L.first = P->next;
        L.first->prev = Nil;
    }

    P->next = Nil;
    P->prev = Nil;
}

void delLastAnak(listanak &L, address_anak &P) {
    if (ListEmptyAnak(L)) {
        P = Nil;
        return;
    }

    P = L.last;

    if (L.first == L.last) {
        L.first = Nil;
        L.last = Nil;
    } else {
        L.last = P->prev;
        L.last->next = Nil;
    }

    P->next = Nil;
    P->prev = Nil;
}

void delAfterAnak(listanak &L, address_anak &P, address_anak Prec) {
    if (Prec == Nil || !fFindElmanak(L, Prec) || Prec->next == Nil) {
        P = Nil;
        return;
    }

    P = Prec->next;

    if (P == L.last) {
        delLastAnak(L, P);
    } else {
        Prec->next = P->next;
        P->next->prev = Prec;
        P->next = Nil;
        P->prev = Nil;
    }
}

void delPAnak(listanak &L, infotypeanak X) {
    address_anak P = findElm(L, X);

    if (P == Nil) return;

    address_anak hapus;

    if (P == L.first) {
        delFirstAnak(L, hapus);
    } else if (P == L.last) {
        delLastAnak(L, hapus);
    } else {
        delAfterAnak(L, hapus, P->prev);
    }

    dealokasiAnak(hapus);
}

/* Menampilkan dan menghitung elemen */
void printInfo(listinduk L) {
    if (ListEmpty(L)) {
        cout << "List induk masih kosong." << endl;
        return;
    }

    address P = L.first;
    int nomor = 1;

    while (P != Nil) {
        cout << "Induk " << nomor << " : " << P->info << endl;
        cout << "Daftar anak : ";
        printInfoAnak(P->lanak);
        P = P->next;
        nomor++;
    }
}

int nbList(listinduk L) {
    int jumlah = 0;
    address P = L.first;

    while (P != Nil) {
        jumlah++;
        P = P->next;
    }

    return jumlah;
}

void printInfoAnak(listanak L) {
    if (ListEmptyAnak(L)) {
        cout << "Belum ada data anak." << endl;
        return;
    }

    address_anak P = L.first;

    while (P != Nil) {
        cout << P->info;

        if (P->next != Nil) {
            cout << " -> ";
        }

        P = P->next;
    }

    cout << endl;
}

int nbListAnak(listanak L) {
    int jumlah = 0;
    address_anak P = L.first;

    while (P != Nil) {
        jumlah++;
        P = P->next;
    }

    return jumlah;
}

/* Menghapus seluruh isi list */
void delAll(listinduk &L) {
    address P;
    address_anak PA;

    while (!ListEmpty(L)) {
        delFirst(L, P);

        while (!ListEmptyAnak(P->lanak)) {
            delFirstAnak(P->lanak, PA);
            dealokasiAnak(PA);
        }

        dealokasi(P);
    }

    L.first = Nil;
    L.last = Nil;
}

```

### main.cpp (Soal MLL)

```C++
#include <iostream>
#include "multilist.h"

using namespace std;

int main() {
    listinduk L;
    address P1, P2;
    address_anak A1;

    CreateList(L);

    cout << "===== MENAMBAHKAN DATA INDUK =====" << endl;

    insertFirst(L, alokasi(10));
    insertLast(L, alokasi(30));

    P1 = findElm(L, 10);
    insertAfter(L, alokasi(20), P1);

    printInfo(L);
    cout << "Total induk: " << nbList(L) << endl;

    cout << "\n===== MENAMBAHKAN DATA ANAK =====" << endl;

    P1 = findElm(L, 10);
    P2 = findElm(L, 30);

    insertFirstAnak(P1->lanak, alokasiAnak(101));
    insertLastAnak(P1->lanak, alokasiAnak(103));

    A1 = findElm(P1->lanak, 101);
    insertAfterAnak(P1->lanak, alokasiAnak(102), A1);

    insertFirstAnak(P2->lanak, alokasiAnak(301));
    insertLastAnak(P2->lanak, alokasiAnak(302));

    printInfo(L);
    cout << "Jumlah anak pada induk 10: "
         << nbListAnak(P1->lanak) << endl;

    cout << "\n===== PENGUJIAN PENCARIAN =====" << endl;

    P1 = findElm(L, 20);
    if (P1 != Nil) {
        cout << "Data induk 20 berhasil ditemukan." << endl;
    }

    P2 = findBefore(L, P1);
    if (P2 != Nil) {
        cout << "Induk sebelumnya: " << P2->info << endl;
    }

    cout << "Status elemen 20: "
         << (fFindElm(L, P1) ? "Ditemukan" : "Tidak ditemukan")
         << endl;

    P1 = findElm(L, 10);
    A1 = findElm(P1->lanak, 102);

    address_anak sebelumAnak = findBeforeAnak(P1->lanak, 102, A1);
    if (sebelumAnak != Nil) {
        cout << "Anak sebelum 102: " << sebelumAnak->info << endl;
    }

    cout << "\n===== MENGHAPUS DATA ANAK =====" << endl;

    delPAnak(P1->lanak, 102);
    printInfo(L);

    cout << "\n===== MENGHAPUS DATA INDUK =====" << endl;

    delP(L, 10);
    printInfo(L);

    cout << "\n===== MENGHAPUS SELURUH DATA =====" << endl;

    delAll(L);
    printInfo(L);

    return 0;
}
```
Program Multi Linked List (MLL) ini dibuat menggunakan konsep Doubly Linked List dan dibagi menjadi tiga file utama, yaitu multilist.h, multilist.cpp, dan main.cpp. File multilist.h digunakan untuk mendefinisikan struktur data list induk dan list anak. Setiap elemen induk memiliki pointer next dan prev serta menyimpan daftar anak melalui variabel lanak. Pada file multilist.cpp, terdapat implementasi berbagai operasi untuk mengelola data, seperti pembuatan list, alokasi dan dealokasi memori, pencarian elemen, penambahan data, penghapusan data, serta menampilkan dan menghitung jumlah elemen. Sementara itu, file main.cpp berfungsi sebagai program utama untuk menguji operasi yang telah dibuat. Pengujian dilakukan dengan menambahkan data induk dan anak, mencari elemen tertentu, menghapus data anak, menghapus induk beserta seluruh anak yang terhubung, hingga menghapus semua elemen dalam list.

## Soal No 3
### circularlist.h
```C++
#ifndef CIRCULARLIST_H_INCLUDED
#define CIRCULARLIST_H_INCLUDED

#include <iostream>
#include <string>

using namespace std;

#define Nil NULL

struct mahasiswa {
    string nama;
    string nim;
    char jenis_kelamin;
    float ipk;
};

typedef mahasiswa infotype;
typedef struct ElmList *address;

struct ElmList {
    infotype info;
    address next;
};

struct List {
    address First;
};

void createList(List &L);
address alokasi(infotype x);
void dealokasi(address &P);

void insertFirst(List &L, address P);
void insertAfter(List &L, address Prec, address P);
void insertLast(List &L, address P);

void deleteFirst(List &L, address &P);
void deleteAfter(List &L, address Prec, address &P);
void deleteLast(List &L, address &P);

address findElm(List L, infotype x);
void printInfo(List L);

#endif
```

### circularlist.cpp

```C++
#include "circularlist.h"

/* Membuat list kosong */
void createList(List &L) {
    L.First = Nil;
}

/* Membuat node baru */
address alokasi(infotype x) {
    address P = new ElmList;

    P->info = x;
    P->next = Nil;

    return P;
}

/* Menghapus node dari memori */
void dealokasi(address &P) {
    if (P != Nil) {
        delete P;
        P = Nil;
    }
}

/* Menambahkan data di awal list */
void insertFirst(List &L, address P) {
    if (P == Nil) return;

    if (L.First == Nil) {
        L.First = P;
        P->next = P;
    } else {
        address Q = L.First;

        while (Q->next != L.First) {
            Q = Q->next;
        }

        P->next = L.First;
        Q->next = P;
        L.First = P;
    }
}

/* Menambahkan data setelah node tertentu */
void insertAfter(List &L, address Prec, address P) {
    if (L.First == Nil || Prec == Nil || P == Nil) {
        return;
    }

    address Q = L.First;
    bool ditemukan = false;

    do {
        if (Q == Prec) {
            ditemukan = true;
            break;
        }
        Q = Q->next;
    } while (Q != L.First);

    if (ditemukan) {
        P->next = Prec->next;
        Prec->next = P;
    }
}

/* Menambahkan data di akhir list */
void insertLast(List &L, address P) {
    if (P == Nil) return;

    if (L.First == Nil) {
        L.First = P;
        P->next = L.First;
    } else {
        address Q = L.First;

        while (Q->next != L.First) {
            Q = Q->next;
        }

        Q->next = P;
        P->next = L.First;
    }
}

/* Menghapus data pertama */
void deleteFirst(List &L, address &P) {
    if (L.First == Nil) {
        P = Nil;
        return;
    }

    P = L.First;

    if (L.First->next == L.First) {
        L.First = Nil;
    } else {
        address Q = L.First;

        while (Q->next != L.First) {
            Q = Q->next;
        }

        L.First = P->next;
        Q->next = L.First;
    }

    P->next = Nil;
}

/* Menghapus data setelah node tertentu */
void deleteAfter(List &L, address Prec, address &P) {
    P = Nil;

    if (L.First == Nil || Prec == Nil) {
        return;
    }

    address Q = L.First;
    bool ditemukan = false;

    do {
        if (Q == Prec) {
            ditemukan = true;
            break;
        }
        Q = Q->next;
    } while (Q != L.First);

    if (!ditemukan) return;

    P = Prec->next;

    // Jika node yang dihapus adalah satu-satunya node
    if (P == Prec) {
        L.First = Nil;
    } else {
        Prec->next = P->next;

        // Jika yang dihapus adalah node pertama
        if (P == L.First) {
            L.First = P->next;
        }
    }

    P->next = Nil;
}

/* Menghapus data terakhir */
void deleteLast(List &L, address &P) {
    if (L.First == Nil) {
        P = Nil;
        return;
    }

    if (L.First->next == L.First) {
        P = L.First;
        L.First = Nil;
        P->next = Nil;
    } else {
        address Q = L.First;

        while (Q->next->next != L.First) {
            Q = Q->next;
        }

        P = Q->next;
        Q->next = L.First;
        P->next = Nil;
    }
}

/* Mencari mahasiswa berdasarkan NIM */
address findElm(List L, infotype x) {
    if (L.First == Nil) {
        return Nil;
    }

    address P = L.First;

    do {
        if (P->info.nim == x.nim) {
            return P;
        }

        P = P->next;
    } while (P != L.First);

    return Nil;
}

/* Menampilkan seluruh data mahasiswa */
void printInfo(List L) {
    if (L.First == Nil) {
        cout << "List mahasiswa masih kosong." << endl;
        return;
    }

    address P = L.First;
    int nomor = 1;

    do {
        cout << "Data Mahasiswa ke-" << nomor << endl;
        cout << "Nama           : " << P->info.nama << endl;
        cout << "NIM            : " << P->info.nim << endl;
        cout << "Jenis Kelamin  : " << P->info.jenis_kelamin << endl;
        cout << "IPK            : " << P->info.ipk << endl;
        cout << "-----------------------------" << endl;

        P = P->next;
        nomor++;
    } while (P != L.First);
}
```

## main.cpp

```C++
#include <iostream>
#include "circularlist.h"

using namespace std;

/* Membuat data mahasiswa */
address createData(string nama, string nim, char jenis_kelamin, float ipk) {
    infotype data;

    data.nama = nama;
    data.nim = nim;
    data.jenis_kelamin = jenis_kelamin;
    data.ipk = ipk;

    return alokasi(data);
}

int main() {
    List L;
    address P1, P2;
    infotype cari;

    createList(L);

    cout << "===== PENGUJIAN CIRCULAR LINKED LIST =====" << endl;
    cout << "\nMenambahkan data mahasiswa..." << endl;

    // Insert First
    P1 = createData("Danu", "04", 'L', 4.00);
    insertFirst(L, P1);

    // Insert Last
    P1 = createData("Fahmi", "06", 'L', 3.45);
    insertLast(L, P1);

    // Insert First
    P1 = createData("Bobi", "02", 'L', 3.71);
    insertFirst(L, P1);

    P1 = createData("Ali", "01", 'L', 3.30);
    insertFirst(L, P1);

    // Insert Last
    P1 = createData("Gita", "07", 'P', 3.75);
    insertLast(L, P1);

    // Menambahkan mahasiswa setelah NIM 07
    cari.nim = "07";
    P1 = findElm(L, cari);

    P2 = createData("Cindi", "03", 'P', 3.50);
    insertAfter(L, P1, P2);

    // Menambahkan mahasiswa setelah NIM 02
    cari.nim = "02";
    P1 = findElm(L, cari);

    P2 = createData("Hilmi", "08", 'L', 3.30);
    insertAfter(L, P1, P2);

    // Menambahkan mahasiswa setelah NIM 04
    cari.nim = "04";
    P1 = findElm(L, cari);

    P2 = createData("Eli", "05", 'P', 3.40);
    insertAfter(L, P1, P2);

    cout << "\n===== DAFTAR MAHASISWA =====" << endl;
    printInfo(L);

    // Pengujian pencarian
    cout << "\n===== PENGUJIAN FIND ELM =====" << endl;

    cari.nim = "03";
    P1 = findElm(L, cari);

    if (P1 != Nil) {
        cout << "Mahasiswa ditemukan: "
             << P1->info.nama << endl;
        cout << "NIM: " << P1->info.nim << endl;
    } else {
        cout << "Data mahasiswa tidak ditemukan." << endl;
    }

    // Pengujian penghapusan data pertama
    cout << "\n===== PENGUJIAN DELETE FIRST =====" << endl;

    deleteFirst(L, P1);

    if (P1 != Nil) {
        cout << "Data yang dihapus: "
             << P1->info.nama << endl;
        dealokasi(P1);
    }

    // Menampilkan data setelah penghapusan
    cout << "\n===== DATA SETELAH DELETE =====" << endl;
    printInfo(L);

    return 0;
}
```
Program ini menerapkan struktur data Singly Circular Linked List untuk menyimpan data mahasiswa melalui tiga file, yaitu circularlist.h, circularlist.cpp, dan main.cpp. File circularlist.h berisi deklarasi struktur data mahasiswa dan node yang menggunakan pointer next serta First sebagai penunjuk awal list. File circularlist.cpp berisi 11 fungsi untuk mengelola list, mulai dari pembuatan, penambahan, penghapusan, pencarian berdasarkan NIM, hingga menampilkan data. Pada struktur circular, elemen terakhir selalu terhubung kembali ke elemen pertama. File main.cpp digunakan untuk menguji fungsi-fungsi tersebut dengan menambahkan, mencari, dan menampilkan data mahasiswa NIM 01 sampai 08.

### Output Unguided  :

##### Output 1
![Output1.png](Output1.png)
##### Output 2
![Output2.png](Output2.png)
##### Output 3
![Output3.png](Output3.png)

## Kesimpulan

Berdasarkan praktikum Modul 13 tentang **Multi Linked List** dan **Circular Linked List**, dapat disimpulkan beberapa hal berikut:

1. **Multi Linked List (MLL):** Multi Linked List merupakan struktur data yang menghubungkan list induk dan list anak. Struktur ini dapat digunakan untuk menyimpan hubungan satu-ke-banyak, seperti kategori makanan dengan daftar menu atau pegawai dengan data anak.

2. **Operasi pada MLL:** Proses penambahan, penghapusan, dan pencarian data dilakukan dengan memperhatikan hubungan antara induk dan anak. Ketika elemen induk dihapus, seluruh elemen anak yang terhubung juga harus dihapus agar tidak terjadi kebocoran memori.

3. **Circular Linked List:** Pada Singly Circular Linked List, elemen terakhir selalu menunjuk kembali ke elemen pertama. Oleh karena itu, proses pencarian dan penelusuran data harus memiliki kondisi berhenti yang tepat agar tidak terjadi perulangan tanpa akhir.

4. **Penerapan ADT:** Pemisahan program menjadi file header, implementasi, dan program utama membuat kode lebih terstruktur serta memudahkan pengelolaan dan pengujian setiap fungsi.


## Referensi

[1] Triase. (2020). *Diktat Edisi Revisi: STRUKTUR DATA*. Medan: Universitas Islam Negeri Sumatera Utara Medan.

[2] Indahyati, Uce., & Rahmawati Yunianita. (2020). *Buku Ajar Algoritma dan Pemrograman dalam Bahasa C++*. Sidoarjo: Umsida Press. Diakses pada 10 Maret 2024 melalui https://doi.org/10.21070/2020/978-623-6833-67-4.

[3] Malik, D. S. (2018). *C++ Programming: From Problem Analysis to Program Design* (8th ed.). Boston: Cengage Learning.

[4] Karumanchi, N. (2016). *Data Structures and Algorithms Made Easy: Data Structures and Algorithmic Puzzles* (5th ed.). CareerMonk Publications.

[5] Modul Praktikum Struktur Data. (2024). *Modul 13: MULTI LINKED LIST*. Program Studi Informatika, Fakultas Informatika, Universitas Telkom.
