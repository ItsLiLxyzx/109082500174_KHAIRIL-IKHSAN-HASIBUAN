# <h1 align="center">Laporan Praktikum Modul 8 QUEUE</h1>
<p align="center">Khairil Ikhsan Hasibuan - 109082500174</p>

## Dasar Teori

# **QUEUE (Antrean)**

## **8.1 Pengertian Queue**

Queue merupakan salah satu struktur data yang digunakan untuk menyimpan data secara berurutan. Cara kerja Queue hampir sama dengan antrean pada umumnya, yaitu data yang pertama kali masuk akan menjadi data yang pertama kali dikeluarkan. Sebagai contoh, ketika seseorang sedang mengantre untuk membeli tiket, orang yang datang lebih awal akan mendapatkan giliran terlebih dahulu. Cara kerja tersebut dikenal dengan istilah **FIFO (First In First Out)**.

Pada penerapannya, Queue bisa dibuat menggunakan array maupun linked list. Dalam praktikum ini, Queue dipelajari dengan menggunakan linked list. Pada metode ini terdapat dua bagian penting, yaitu **Head** sebagai penanda data paling depan dan **Tail** sebagai penanda data paling belakang. Ketika menambahkan data, posisi Tail akan berubah mengikuti data terbaru. Sedangkan ketika menghapus data, elemen yang berada di bagian Head akan dikeluarkan terlebih dahulu. Struktur Queue ini juga bisa dibuat menggunakan Singly Linked List ataupun Doubly Linked List.

---

## **8.2 Operasi-Operasi dalam Queue**

Dalam struktur data Queue terdapat dua operasi yang sering digunakan untuk mengatur data, yaitu Enqueue dan Dequeue.

### **8.2.1 Insert (Enqueue)**

Enqueue merupakan proses untuk menambahkan elemen baru ke dalam Queue. Penambahan data dilakukan pada posisi paling belakang atau bagian Tail. Pertama, dibuat sebuah elemen baru, kemudian pointer `next` pada elemen terakhir diarahkan ke elemen tersebut. Setelah itu, posisi Tail diperbarui supaya menunjuk ke elemen yang baru saja dimasukkan.

### **8.2.2 Delete (Dequeue)**

Dequeue adalah proses mengambil sekaligus menghapus elemen yang berada di urutan paling depan atau Head. Prosesnya dimulai dengan menyimpan elemen Head ke dalam variabel sementara. Selanjutnya, Head dipindahkan ke elemen setelahnya agar menjadi posisi paling depan yang baru. Elemen yang sebelumnya dihapus kemudian diputus hubungannya dari list dengan mengatur `next = Nil`, lalu elemen tersebut dikembalikan sebagai hasil dari proses Dequeue.

---

## **8.3 Primitif-Primitif dalam Queue**

Pada Queue terdapat beberapa fungsi dasar yang digunakan untuk mengelola data. Fungsi-fungsi tersebut dibuat dalam bentuk ADT (Abstract Data Type) yang dipisahkan menjadi dua file, yaitu file `*.h` sebagai header dan file `*.c` sebagai bagian implementasinya.

Beberapa fungsi yang digunakan dalam Queue di antaranya adalah `isEmpty` untuk mengetahui apakah antrean masih kosong, `CreateQueue` untuk membuat Queue baru, serta `alokasi` dan `dealokasi` untuk mengatur penggunaan memori. Selain itu, terdapat `findElm` untuk mencari data, `insert` untuk menambahkan elemen, dan `delete` untuk menghapus elemen. Queue juga memiliki fungsi untuk menampilkan isi antrean dan menghapus semua elemen yang tersimpan di dalamnya.

---

## **8.4 Queue (Representasi Tabel)**

### **8.4.1 Pengertian**

Selain menggunakan pointer, Queue juga dapat dibuat dengan memanfaatkan array atau tabel. Kedua cara tersebut memiliki fungsi yang sama, yaitu mengatur data yang masuk dan keluar berdasarkan prinsip FIFO. Namun, terdapat perbedaan dalam pengelolaan memorinya. Penggunaan array memiliki ukuran penyimpanan yang sudah ditentukan sejak awal, sehingga jumlah data yang bisa ditampung terbatas. Sementara itu, penggunaan pointer lebih fleksibel karena memori dapat dialokasikan sesuai kebutuhan.

Dalam representasi tabel, terdapat tiga cara yang bisa digunakan untuk mengatur posisi Head dan Tail, yaitu:

**A. Alternatif 1 (Head Diam, Tail Bergerak)**

Pada cara pertama, posisi Head tetap berada di indeks 1 selama Queue masih memiliki isi. Sementara itu, Tail akan berubah mengikuti posisi data yang terakhir dimasukkan. Jika Queue kosong, nilai Head diatur menjadi 0.

Ketika ada data baru, elemen akan dimasukkan setelah posisi Tail selama kapasitas tabel masih tersedia. Sedangkan saat melakukan penghapusan, data paling depan diambil terlebih dahulu. Setelah itu, semua elemen yang tersisa digeser satu posisi ke kiri dan nilai Tail dikurangi. Cara ini memang mudah dipahami, tetapi proses penggeseran data membuatnya kurang efisien.

**B. Alternatif 2 (Head Bergerak, Tail Bergerak)**

Pada alternatif kedua, posisi Head dan Tail sama-sama bisa berubah. Ketika data paling depan dihapus, Head akan berpindah ke posisi berikutnya. Jika tidak ada data di dalam Queue, nilai Head menjadi 0.

Penambahan data tetap dilakukan pada bagian setelah Tail. Cara ini lebih praktis karena tidak perlu menggeser semua elemen setiap kali melakukan penghapusan. Namun, terdapat kemungkinan muncul kondisi yang disebut **Queue penuh semu**, yaitu ketika Tail sudah berada di indeks terakhir tabel, padahal masih terdapat ruang kosong di bagian depan.

Untuk mengatasi masalah tersebut, elemen dapat digeser kembali ke bagian depan ketika posisi Tail sudah mencapai batas maksimal tabel.

**C. Alternatif 3 (Circular Buffer)**

Alternatif ketiga menggunakan konsep melingkar atau biasa disebut Circular Buffer. Pada metode ini, posisi Head dan Tail tidak harus terus bergerak ke satu arah, tetapi bisa kembali ke indeks awal ketika sudah mencapai batas akhir tabel.

Contohnya, ketika Tail sudah berada di indeks terakhir, penambahan data berikutnya akan kembali ke indeks 1 jika masih tersedia ruang. Dengan cara ini, ruang kosong pada bagian awal tabel tetap bisa digunakan tanpa harus menggeser elemen yang sudah ada.

Metode Circular Buffer lebih efisien dibandingkan alternatif sebelumnya karena penggunaan ruang pada array bisa lebih maksimal. Selain menggunakan Tail, jumlah elemen juga dapat disimpan menggunakan variabel **COUNT**. Dengan adanya COUNT, banyaknya data di dalam Queue bisa diketahui secara langsung, sedangkan posisi Tail dapat dihitung ketika diperlukan.

### **8.4.2 Primitif-Primitif dalam Queue (Representasi Tabel)**

Pada Queue yang menggunakan array, fungsi-fungsi dasarnya disimpan dalam ADT `queue.h`. Di dalamnya terdapat beberapa operasi untuk mengatur isi antrean, mulai dari membuat Queue dalam keadaan kosong, memeriksa apakah Queue kosong atau sudah penuh, hingga menambahkan dan mengambil data.

Operasi yang digunakan antara lain `enqueue` untuk memasukkan elemen baru, `dequeue` untuk mengeluarkan elemen dari antrean, serta fungsi untuk menampilkan informasi atau isi Queue. Semua operasi tersebut digunakan agar proses pengelolaan data dapat berjalan sesuai aturan FIFO.



## **Guided 1**

### **1. Queue.h**

```C++
/* File : queue.h
   Contoh ADT queue dengan representasi fisik pointer
   Representasi address dengan pointer
   Tipe info adalah integer */

#ifndef QUEUE_H_INCLUDE
#define QUEUE_H_INCLUDE

#include <iostream>
#define Nil NULL

typedef int infotype;
typedef struct elmQ *address;

struct elmQ {
    infotype info;
    address next;
};

/* Deklarasi tipe data queue, terdiri dari head dan tail, 
   queue kosong jika head = Nil */
struct queue {
    address head;
    address tail;
};

/* Prototype */

/********* Pengecekan apakah queue kosong ***********/
bool isEmpty(queue Q);
/* Mengembalikan nilai true jika queue kosong */

/********* Pembuatan queue kosong *********/
void CreateQueue(queue &Q);
/* I.S. sembarang
   F.S. terbentuk queue kosong */

/********* Manajemen memori *********/
address alokasi(infotype X);
/* Mengirimkan address dari alokasi elemen
   Jika alokasi berhasil, maka nilai address tidak Nil
   dan jika gagal, nilai address Nil */

void dealokasi(address P);
/* I.S. P terdefinisi
   F.S. memori yang digunakan P dikembalikan ke sistem */

/********* Pencarian sebuah elemen list *********/
address findElm(queue Q, infotype X);
/* Mencari apakah ada elemen queue dengan P->info = X
   Jika ada, mengembalikan address elemen tsb, dan Nil jika sebaliknya */

bool fFindElm(queue Q, address P);
/* Mencari apakah ada elemen queue dengan alamat P
   Mengembalikan true jika ada dan false jika tidak ada */

/********* Penambahan elemen **********/
void insert(queue &Q, address P);
/* I.S. sembarang, P sudah dialokasikan
   F.S. menempatkan elemen beralamat P pada akhir queue */

/********* Penghapusan sebuah elemen **********/
void del(queue &Q, address &P);
/* I.S. queue tidak kosong
   F.S. P menunjuk elemen pertama queue, head dari queue menunjuk pada 
        next elemen head yang lama. Queue mungkin menjadi kosong */

/********* Proses semua elemen queue **********/
void printInfo(queue Q);
/* I.S. queue mungkin tidak kosong
   F.S. jika queue tidak kosong, maka menampilkan semua info yang ada pada queue */

int nbList(queue Q);
/* Mengembalikan jumlah elemen pada queue */

void delAll(queue &Q);
/* Menghapus semua elemen pada queue dan semua elemen di-dealokasi */

#endif

```
File queue.h tersebut merupakan file header yang mendeklarasikan Abstract Data Type (ADT) Queue dengan representasi pointer (linked list) dan tipe data integer. Di dalamnya didefinisikan struktur elmQ sebagai node yang menyimpan info dan pointer next, tipe address sebagai pointer ke node tersebut, serta struktur queue yang terdiri dari head (elemen depan) dan tail (elemen belakang), di mana queue dianggap kosong jika head bernilai Nil. File ini juga memuat prototipe fungsi-fungsi dasar queue, yaitu pengecekan kosong (isEmpty), pembuatan queue kosong (CreateQueue), manajemen memori (alokasi dan dealokasi), pencarian elemen (findElm dan fFindElm), penambahan elemen di akhir (insert), pengambilan elemen di depan (del), serta fungsi untuk menampilkan seluruh info (printInfo), menghitung jumlah elemen (nbList), dan menghapus seluruh elemen beserta dealokasinya (delAll).


### **2. Queue.cpp**

```C++
#include "queue.h"
using namespace std;

bool isEmpty(queue Q) {
    return (Q.head == Nil);
}

void CreateQueue(queue &Q) {
    Q.head = Nil;
    Q.tail = Nil;
}

address alokasi(infotype X) {
    address P = new (nothrow) elmQ;
    if (P != Nil) {
        P->info = X;
        P->next = Nil;
    }
    return P;
}

void dealokasi(address P) {
    delete P;
}

address findElm(queue Q, infotype X) {
    address P = Q.head;
    while (P != Nil) {
        if (P->info == X) {
            return P;
        }
        P = P->next;
    }
    return Nil;
}

bool fFindElm(queue Q, address P) {
    address R = Q.head;
    while (R != Nil) {
        if (R == P) {
            return true;
        }
        R = R->next;
    }
    return false;
}

void insert(queue &Q, address P) {
    if (P != Nil) {
        if (isEmpty(Q)) {
            Q.head = P;
            Q.tail = P;
        } else {
            (Q.tail)->next = P;
            Q.tail = P;
        }
    }
}

void del(queue &Q, address &P) {
    if (!isEmpty(Q)) {
        P = Q.head;
        if (Q.head == Q.tail) {
            Q.head = Nil;
            Q.tail = Nil;
        } else {
            Q.head = P->next;
        }
        P->next = Nil;
    } else {
        P = Nil;
    }
}

void printInfo(queue Q) {
    if (isEmpty(Q)) {
        cout << "Queue kosong" << endl;
    } else {
        address P = Q.head;
        while (P != Nil) {
            cout << P->info << " ";
            P = P->next;
        }
        cout << endl;
    }
}

int nbList(queue Q) {
    int jumlah = 0;
    address P = Q.head;
    while (P != Nil) {
        jumlah++;
        P = P->next;
    }
    return jumlah;
}

void delAll(queue &Q) {
    address P;
    while (!isEmpty(Q)) {
        del(Q, P);
        dealokasi(P);
    }
}

```
File queue.cpp tersebut merupakan implementasi dari prototipe yang dideklarasikan di queue.h, berisi definisi fungsi-fungsi ADT Queue dengan representasi pointer. Fungsi isEmpty mengecek apakah head bernilai Nil. CreateQueue menginisialisasi queue kosong dengan head dan tail bernilai Nil. alokasi membuat node baru menggunakan new (nothrow) dan mengisi info serta next, sedangkan dealokasi menghapus node dari memori. findElm mencari elemen berdasarkan nilai info dan mengembalikan address-nya, sementara fFindElm memeriksa keberadaan elemen berdasarkan address tertentu. insert menambahkan elemen di belakang (tail), dengan penanganan khusus jika queue masih kosong. del mengambil elemen depan (head) ke variabel P, menangani kasus queue berisi satu elemen maupun lebih, dan mengembalikan Nil jika queue kosong. printInfo menampilkan seluruh info elemen atau pesan "Queue kosong". nbList menghitung jumlah elemen, dan delAll menghapus seluruh elemen satu per satu sekaligus mendealokasinya hingga queue kosong.

### **3. Main.cpp**

```C++
#include <iostream>
#include "queue.h"
using namespace std;

int main() {
    queue Q;
    address P;

    CreateQueue(Q);
    cout << "IsEmpty : " << isEmpty(Q) << endl;
    printInfo(Q);

    insert(Q, alokasi(5));
    insert(Q, alokasi(2));
    insert(Q, alokasi(7));
    cout << "Setelah insert 5, 2, 7" << endl;
    printInfo(Q);
    cout << "nbList : " << nbList(Q) << endl;

    P = findElm(Q, 2);
    if (P != Nil) {
        cout << "findElm(2) ketemu, info = " << P->info << endl;
        cout << "fFindElm : " << fFindElm(Q, P) << endl;
    }
    if (findElm(Q, 9) == Nil) {
        cout << "findElm(9) tidak ketemu" << endl;
    }

    del(Q, P);
    cout << "Setelah delete, Elemen yang keluar = " << P->info << endl;
    dealokasi(P);
    printInfo(Q);

    delAll(Q);
    cout << "Setelah delAll" << endl;
    printInfo(Q);
    cout << "IsEmpty : " << isEmpty(Q) << endl;

    return 0;
}

```
File main.cpp tersebut merupakan program utama yang menguji seluruh fungsi ADT Queue yang telah diimplementasikan. Program dimulai dengan mendeklarasikan variabel Q bertipe queue dan P bertipe address, lalu memanggil CreateQueue(Q) untuk membentuk queue kosong. Selanjutnya program menampilkan status isEmpty dan isi queue melalui printInfo. Kemudian tiga elemen dengan nilai 5, 2, dan 7 disisipkan menggunakan insert dan alokasi, lalu ditampilkan isi queue beserta jumlah elemennya melalui nbList. Program kemudian menguji fungsi pencarian: findElm(Q, 2) untuk mencari elemen bernilai 2 dan menampilkan info serta hasil fFindElm, lalu findElm(Q, 9) untuk memastikan elemen bernilai 9 tidak ditemukan. Setelah itu, del(Q, P) dipanggil untuk mengambil elemen depan, menampilkan nilai elemen yang keluar, lalu dealokasi(P) membebaskan memori elemen tersebut, dan printInfo menampilkan sisa queue. Terakhir, delAll(Q) menghapus seluruh elemen, dilanjutkan pengecekan printInfo dan isEmpty untuk memastikan queue benar-benar kosong.

## **Guided 2**

### **1. Queue.h**

```C++
#ifndef QUEUE_H
#define QUEUE_H

#include <iostream>
using namespace std;

const int MAKSIMAL = 5;

struct queue {
    string nama[MAKSIMAL];
    int head;
    int tail;
};

bool isFull(queue Q);
bool isEmpty(queue Q);
void CreateQueue(queue &Q);
void enQueue(queue &Q, string nama);
void deQueue(queue &Q);
void viewQueue(queue Q);

#endif
```
File `queue.h` tersebut merupakan file header yang mendeklarasikan ADT Queue dengan representasi **tabel (array)** menggunakan tipe data `string` sebagai isi elemennya. Di dalamnya didefinisikan konstanta `MAKSIMAL = 5` yang membatasi kapasitas maksimum queue, serta struktur `queue` yang berisi array `nama` berukuran 5 untuk menyimpan data, `head` sebagai indeks elemen depan, dan `tail` sebagai indeks elemen belakang. File ini juga memuat prototipe fungsi-fungsi dasar queue, yaitu `isFull` untuk mengecek apakah queue penuh, `isEmpty` untuk mengecek apakah queue kosong, `CreateQueue` untuk membentuk queue kosong, `enQueue` untuk menambahkan elemen di belakang, `deQueue` untuk mengambil elemen di depan, dan `viewQueue` untuk menampilkan seluruh isi queue.

### **2. Queue.cpp**

```C++
#include "queue.h"
#include <iostream>

using namespace std;

// NOTE : 
// Implementasi 1 = head diam, tail bergerak (Queue Linear Statis, kerana head nya tetap diam)
// Implementasi 2 = head bergerak, tail bergerak (Queue Linear Dinamis, karena head & tail nya sama-sama bergerak)
// Implementasi 3 = head dan tail berputar (Queue Circular, karena jika udh mentok tapi masih ada space, diputar sehingga tail bisa ada didepan head)

bool isEmpty(queue Q){
    if(Q.head == -1 && Q.tail == -1){
        return true;
    } else {
        return false;
    }
}

//isFull implmenetasi 1 & 2
bool isFull(queue Q){
    if(Q.tail == MAKSIMAL - 1){
        return true;
    } else {
        return false;
    }
}

// //isFull implementasi 3
// bool isFull(queue Q){
//     if((Q.tail + 1) % MAKSIMAL == Q.head){
//         return true;
//     } else {
//         return false;
//     }
// }

void CreateQueue(queue &Q){ //terbentuk queue dengan head = -1 dan tail = -1 
    Q.head = -1;
    Q.tail = -1;
}
 

//enqueue implementasi 1 & 2
void enQueue(queue &Q, string nama){
    if(isFull(Q) == true){
        cout << "Queue sudah penuh!" << endl;
    } else {
        if(isEmpty(Q) == true){
            Q.head = Q.tail = 0;
        } else {
            Q.tail++;
        }
        Q.nama[Q.tail] = nama;
        cout << "nama " << nama << " berhasil ditambahkan kedalam queue!" << endl;
    }
}

// //enQueue implementasi 3
// void enQueue(queue &Q, string nama){
//     if(isFull(Q) == true){
//         cout << "Queue sudah penuh!" << endl;
//     } else {
//         if(isEmpty(Q) == true){
//             Q.head = Q.tail = 0;
//         } else {
//             Q.tail = (Q.tail + 1) % MAKSIMAL; // bergerak melingkar
//         }
//         Q.nama[Q.tail] = nama;
//         cout << "nama " << nama << " berhasil ditambahkan kedalam queue!" << endl;
//     }
// }

//dequeue implementasi 1
void deQueue(queue &Q){
    if(isEmpty(Q) == true){
        cout << "Queue kosong!" << endl;
    } else {
        cout << "Mengahapus data " << Q.nama[Q.head] << "..." << endl;
        for(int i = 0; i < Q.tail; i++){
            Q.nama[i] =  Q.nama[i+1];
        }
        Q.tail--;
        if(Q.tail < 0){ //kalo semua isi queue nya udh dikelaurin, set head & tail ke -1
            Q.head = -1;
            Q.tail = -1;
        }
    }
}

// //dequeue implementasi 2
// void deQueue(queue &Q){
//     if(isEmpty(Q) == true){
//         cout << "Queue kosong!" << endl;
//     } else {
//         cout << "Mengahapus data " << Q.nama[Q.head] << "..." << endl;
//         Q.head++;
//         if(Q.head > Q.tail){ //kalo elemennya udh abis (head akan lebih 1 dari tail), maka reset ulang head & tail ke -1
//             Q.head = -1;
//             Q.tail = -1;
//         }
//     }
// }

// //deQueue implementasi 3
// void deQueue(queue &Q){
//     if(isEmpty(Q) == true){
//         cout << "Queue kosong!" << endl;
//     } else {
//         cout << "Mengahapus data " << Q.nama[Q.head] << "..." << endl;
//         if(Q.head == Q.tail){ //kalo elemennya tinggal 1, langsungkan saja head & tail nya reset ke -1
//             Q.head = -1;
//             Q.tail = -1;
//         } else {
//             Q.head = (Q.head + 1) % MAKSIMAL; // bergerak melingkar
//         }
//     }
// }

//viewQueue implementasi 1 & 2
void viewQueue(queue Q){
    if(isEmpty(Q) == true){
        cout << "Queue kosong!" << endl;
    } else {
        for(int i = Q.head; i <= Q.tail; i++){
            cout << i -  Q.head + 1 << ". " << Q.nama[i] << endl;
        }
    }
    cout << endl;
}

// //viewQueue implementasi 3
// void viewQueue(queue Q){
//     if(isEmpty(Q) == true){
//         cout << "Queue kosong!" << endl;
//     } else {
//         int i = Q.head;
//         int count = 1;
//         while(true){
//             cout << count << ". " << Q.nama[i] << endl;
//             if(i == Q.tail){
//                 break;
//             }
//             i = (i + 1) % MAKSIMAL;
//             count++;
//         }   
//     }
// }
```
File `queue.cpp` tersebut merupakan implementasi ADT Queue dengan representasi tabel (array) yang menyediakan tiga alternatif mekanisme, di mana kode aktif menggunakan **Implementasi 1 (head diam, tail bergerak)**. Fungsi `isEmpty` mengecek queue kosong dengan kondisi `head == -1` dan `tail == -1`, sedangkan `isFull` mengecek apakah `tail` sudah mencapai `MAKSIMAL - 1`. `CreateQueue` menginisialisasi `head` dan `tail` menjadi -1. `enQueue` menambahkan elemen di belakang: jika queue kosong, `head` dan `tail` diset 0; jika tidak, `tail` bertambah, lalu data disimpan pada indeks `tail`. `deQueue` mengambil elemen depan dengan menggeser seluruh elemen satu langkah ke kiri (dari indeks 0 hingga `tail`), lalu `tail` berkurang; jika `tail` menjadi negatif, `head` dan `tail` di-reset ke -1. `viewQueue` menampilkan seluruh elemen dari `head` hingga `tail` dengan penomoran urut. Kode juga menyertakan versi komentar untuk Implementasi 2 (head dan tail bergerak) dan Implementasi 3 (circular buffer), yang dapat diaktifkan dengan menukar bagian kode yang dikomentari.

### **3. Main.cpp**

```C++
#include "queue.h"
#include <iostream>

using namespace std;

int main(){
    queue Q;

    CreateQueue(Q);
    enQueue(Q, "Dimas");
    enQueue(Q, "Arvin");
    enQueue(Q, "Rizal");
    enQueue(Q, "Hafizh");
    enQueue(Q, "Fathur");
    enQueue(Q, "Daffa");
    cout << endl;

    cout << "--- Isi Queue Setelah enQueue ---" << endl;
    viewQueue(Q);
    cout << endl;

    deQueue(Q);
    deQueue(Q);
    deQueue(Q);
    deQueue(Q);
    // deQueue(Q);
    // deQueue(Q);
    cout << endl;

    cout << "--- Isi Queue Setelah deQueue ---" << endl;
    viewQueue(Q);

    return 0;
}
```
File `main.cpp` tersebut merupakan program utama untuk menguji ADT Queue representasi tabel yang telah diimplementasikan. Program dimulai dengan mendeklarasikan variabel `Q` bertipe `queue` dan memanggil `CreateQueue(Q)` untuk membentuk queue kosong. Selanjutnya, lima nama (Dimas, Arvin, Rizal, Hafizh, Fathur) dimasukkan melalui `enQueue`, dan percobaan keenam dengan nama "Daffa" akan gagal karena kapasitas maksimum (`MAKSIMAL = 5`) telah tercapai, sehingga muncul pesan "Queue sudah penuh". Setelah itu, `viewQueue` menampilkan seluruh isi queue. Program kemudian memanggil `deQueue` sebanyak empat kali untuk mengeluarkan empat elemen terdepan, dan `viewQueue` kembali menampilkan sisa queue. Dua baris `deQueue` terakhir dikomentari, sehingga tidak dieksekusi. Program ini menguji mekanisme **Implementasi 1** (head diam, tail bergerak), di mana setiap `deQueue` menggeser seluruh elemen ke kiri dan mengurangi `tail`.

## **Unguided**

### **1. Buatlah ADT Queue menggunakan ARRAY sebagai berikut di dalam file “queue.h”:** 
Buatlah implementasi ADT Queue pada file “queue.cpp” dengan menerapkan mekanisme 
queue Alternatif 1 (head diam, tail bergerak).

```C++
// queue.h
#ifndef QUEUE_H
#define QUEUE_H

#include <iostream>
using namespace std;

#define MAX_SIZE 5

typedef int infotype;

struct Queue {
    infotype info[MAX_SIZE];
    int head;
    int tail;
};

void CreateQueue(Queue &Q);
bool isEmptyQueue(Queue Q);
bool isFullQueue(Queue Q);
void enqueue(Queue &Q, infotype x);
infotype dequeue(Queue &Q);
void printInfo(Queue Q);

#endif
```
```C++
// queue.cpp
#include "queue.h"

void CreateQueue(Queue &Q) {
    Q.head = -1;
    Q.tail = -1;
}

bool isEmptyQueue(Queue Q) {
    return (Q.head == -1 && Q.tail == -1);
}

bool isFullQueue(Queue Q) {
    return (Q.tail == MAX_SIZE - 1);
}

void enqueue(Queue &Q, infotype x) {
    if (isFullQueue(Q)) {
        cout << "Queue Penuh!" << endl;
    } else {
        if (isEmptyQueue(Q)) {
            Q.head = 0;
            Q.tail = 0;
        } else {
            Q.tail++;
        }
        Q.info[Q.tail] = x;
    }
}

infotype dequeue(Queue &Q) {
    infotype x;
    if (isEmptyQueue(Q)) {
        cout << "Queue Kosong!" << endl;
        return -1;
    } else {
        x = Q.info[Q.head];
        
        if (Q.head == Q.tail) {
            Q.head = -1;
            Q.tail = -1;
        } else {
            for (int i = Q.head; i < Q.tail; i++) {
                Q.info[i] = Q.info[i + 1];
            }
            Q.tail--;
        }
        return x;
    }
}

void printInfo(Queue Q) {
    cout << Q.head << " - " << Q.tail << " \t | ";
    if (isEmptyQueue(Q)) {
        cout << "empty queue";
    } else {
        for (int i = Q.head; i <= Q.tail; i++) {
            cout << Q.info[i] << " ";
        }
    }
    cout << endl;
}
```
```C++
// main.cpp
#include <iostream>
#include "queue.h"
using namespace std;

int main() {
    cout << "Hello World" << endl;
    Queue Q;
    CreateQueue(Q);

    cout << "------------------" << endl;
    cout << " H - T \t | Queue Info" << endl;
    cout << "------------------" << endl;
    printInfo(Q);

    enqueue(Q, 5); printInfo(Q);
    enqueue(Q, 2); printInfo(Q);
    enqueue(Q, 7); printInfo(Q);
    
    dequeue(Q);    printInfo(Q);
    dequeue(Q);    printInfo(Q);
    
    enqueue(Q, 4); printInfo(Q);
    
    dequeue(Q);    printInfo(Q);
    dequeue(Q);    printInfo(Q);

    return 0;
}
```

### **Output Unguided 1 :**

##### **Output 1**

![Output-8-1.png](img/Output-8-1.png)

Berdasarkan hasil pengerjaan Soal Nomor 1, program Queue berhasil dibuat menggunakan Array dengan menerapkan metode Alternatif 1. Pada metode ini, posisi `Head` berada di indeks 0 selama masih ada data di dalam antrean, sedangkan `Tail` menunjukkan posisi elemen terakhir. Ketika data paling depan dihapus, elemen lainnya akan digeser ke kiri agar susunan antrean tetap berurutan.

**Alur Kode:**

- **`queue.h`**: Berisi deklarasi struktur Queue menggunakan Array dengan kapasitas maksimal 5 elemen. Di dalamnya juga terdapat variabel `head`, `tail`, dan beberapa fungsi yang dibutuhkan untuk menjalankan Queue.

- **`queue.cpp`**: Berisi implementasi dari fungsi-fungsi Queue. Fungsi `enqueue` digunakan untuk memasukkan data ke bagian belakang antrean. Fungsi `dequeue` digunakan untuk mengambil data paling depan, kemudian menggeser elemen yang masih tersisa ke kiri. Sedangkan `printInfo` digunakan untuk menampilkan posisi Head, Tail, dan isi antrean.

- **`main.cpp`**: Merupakan program utama yang digunakan untuk menjalankan dan menguji operasi Queue. Percobaan dimulai dengan memasukkan data 5, 2, dan 7, kemudian menghapus beberapa data dan memasukkan kembali data 4. Setiap perubahan ditampilkan untuk melihat hasil dari masing-masing operasi.

Dari hasil percobaan tersebut, dapat dilihat bahwa data yang pertama dimasukkan akan menjadi data pertama yang dihapus. Setelah seluruh elemen dikeluarkan, nilai `Head` dan `Tail` kembali menjadi -1 yang menandakan bahwa antrean sudah kosong. Dengan demikian, program Queue yang dibuat sudah berjalan sesuai dengan prinsip FIFO (First In First Out).


### **2. Buatlah implementasi ADT Queue pada file “queue.cpp” dengan menerapkan mekanisme** 
queue Alternatif 2 (head bergerak, tail bergerak).

```C++
// queue.h
#ifndef QUEUE_H
#define QUEUE_H

#include <iostream>
using namespace std;

#define MAX_SIZE 5

typedef int infotype;

struct Queue {
    infotype info[MAX_SIZE];
    int head;
    int tail;
};

void CreateQueue(Queue &Q);
bool isEmptyQueue(Queue Q);
bool isFullQueue(Queue Q);
void enqueue(Queue &Q, infotype x);
infotype dequeue(Queue &Q);
void printInfo(Queue Q);

#endif
```
```C++
// queue.cpp
#include "queue.h"

void CreateQueue(Queue &Q) {
    Q.head = -1;
    Q.tail = -1;
}

bool isEmptyQueue(Queue Q) {
    return (Q.head == -1);
}

bool isFullQueue(Queue Q) {
    return (Q.tail == MAX_SIZE - 1);
}

void enqueue(Queue &Q, infotype x) {
    if (isFullQueue(Q)) {
        if (Q.head > 0) {
            int count = Q.tail - Q.head + 1;
            for (int i = 0; i < count; i++) {
                Q.info[i] = Q.info[Q.head + i];
            }
            Q.head = 0;
            Q.tail = count - 1;
        } else {
            cout << "Queue Penuh!" << endl;
            return;
        }
    }

    if (isEmptyQueue(Q)) {
        Q.head = 0;
        Q.tail = 0;
    } else {
        Q.tail++;
    }
    Q.info[Q.tail] = x;
}

infotype dequeue(Queue &Q) {
    if (isEmptyQueue(Q)) {
        cout << "Queue Kosong!" << endl;
        return -1;
    }
    
    infotype x = Q.info[Q.head];
    
    if (Q.head == Q.tail) {
        Q.head = -1;
        Q.tail = -1;
    } else {
        Q.head++;
    }
    return x;
}

void printInfo(Queue Q) {
    cout << Q.head << " - " << Q.tail << " \t | ";
    if (isEmptyQueue(Q)) {
        cout << "empty queue";
    } else {
        for (int i = Q.head; i <= Q.tail; i++) {
            cout << Q.info[i] << " ";
        }
    }
    cout << endl;
}
```
```C++
// main.cpp
#include <iostream>
#include "queue.h"
using namespace std;

int main() {
    cout << "Hello World" << endl;
    Queue Q;
    CreateQueue(Q);

    cout << "------------------" << endl;
    cout << " H - T \t | Queue Info" << endl;
    cout << "------------------" << endl;
    printInfo(Q);

    enqueue(Q, 5); printInfo(Q);
    enqueue(Q, 2); printInfo(Q);
    enqueue(Q, 7); printInfo(Q);
    
    dequeue(Q);    printInfo(Q);
    
    enqueue(Q, 4); printInfo(Q);
    
    dequeue(Q);    printInfo(Q);
    dequeue(Q);    printInfo(Q);

    return 0;
}
```

### **Output Unguided 2 :**

##### **Output 1**

![Output-8-2.png](img/Output-8-2.png)

Berdasarkan hasil percobaan, program Queue yang dibuat menggunakan Array dengan metode Alternatif 2 berhasil dijalankan. Pada metode ini, posisi `Head` dan `Tail` dapat berubah sesuai operasi yang dilakukan. Ketika data paling depan dihapus, posisi `Head` akan berpindah ke elemen berikutnya tanpa harus memindahkan data lainnya.

**Alur Kode:**

- **`queue.h`**: Berisi deklarasi struktur Queue menggunakan Array dengan kapasitas 5 elemen. Di dalamnya terdapat variabel `info`, `head`, dan `tail`, serta fungsi-fungsi yang digunakan dalam program.

- **`queue.cpp`**: Berisi implementasi dari setiap operasi Queue.
  - `enqueue`: Digunakan untuk memasukkan data baru ke bagian belakang antrean dengan menaikkan nilai `tail`. Jika posisi Tail sudah mencapai batas array dan masih ada ruang kosong di depan, elemen yang tersisa akan dipindahkan ke indeks awal.
  - `dequeue`: Digunakan untuk mengambil data paling depan dengan menaikkan posisi `head`. Jika semua data sudah dihapus, nilai Head dan Tail akan dikembalikan menjadi -1.
  - `printInfo`: Digunakan untuk menampilkan posisi Head, Tail, dan data yang masih tersimpan di dalam antrean.

- **`main.cpp`**: Digunakan untuk menjalankan percobaan Queue dengan beberapa operasi penambahan dan penghapusan data. Program dimulai dengan memasukkan angka 5, 2, dan 7. Setelah itu, angka 5 dihapus dan angka 4 dimasukkan ke dalam antrean. Selanjutnya dilakukan penghapusan angka 2 dan 7 sehingga tersisa angka 4.

Dari hasil yang ditampilkan, posisi Head dan Tail mengalami perubahan setiap kali operasi dilakukan. Data yang keluar tetap mengikuti urutan pertama masuk, sehingga program sudah menerapkan prinsip FIFO (First In First Out) dengan benar.

### 3. **Buatlah implementasi ADT Queue pada file “queue.cpp” dengan menerapkan mekanisme**
queue Alternatif 3 (head dan tail berputar).

```C++
// queue.h
#ifndef QUEUE_H
#define QUEUE_H

#include <iostream>
using namespace std;

#define MAX_SIZE 5

typedef int infotype;

struct Queue {
    infotype info[MAX_SIZE];
    int head;
    int tail;
};

void CreateQueue(Queue &Q);
bool isEmptyQueue(Queue Q);
bool isFullQueue(Queue Q);
void enqueue(Queue &Q, infotype x);
infotype dequeue(Queue &Q);
void printInfo(Queue Q);

#endif
```
```C++
// queue.cpp
#include "queue.h"

void CreateQueue(Queue &Q) {
    Q.head = -1;
    Q.tail = -1;
}

bool isEmptyQueue(Queue Q) {
    return (Q.head == -1);
}

bool isFullQueue(Queue Q) {
    return ((Q.tail + 1) % MAX_SIZE == Q.head);
}

void enqueue(Queue &Q, infotype x) {
    if (isFullQueue(Q)) {
        cout << "Queue Penuh!" << endl;
    } else {
        if (isEmptyQueue(Q)) {
            Q.head = 0;
            Q.tail = 0;
        } else {
            Q.tail = (Q.tail + 1) % MAX_SIZE;
        }
        Q.info[Q.tail] = x;
    }
}

infotype dequeue(Queue &Q) {
    if (isEmptyQueue(Q)) {
        cout << "Queue Kosong!" << endl;
        return -1;
    }
    
    infotype x = Q.info[Q.head];
    
    if (Q.head == Q.tail) {
        Q.head = -1;
        Q.tail = -1;
    } else {
        Q.head = (Q.head + 1) % MAX_SIZE;
    }
    return x;
}

void printInfo(Queue Q) {
    cout << Q.head << " - " << Q.tail << " \t | ";
    if (isEmptyQueue(Q)) {
        cout << "empty queue";
    } else {
        int i = Q.head;
        while (true) {
            cout << Q.info[i] << " ";
            if (i == Q.tail) break;
            i = (i + 1) % MAX_SIZE;
        }
    }
    cout << endl;
}
```
```C++
// main.cpp
#include <iostream>
#include "queue.h"
using namespace std;

int main() {
    cout << "Hello World" << endl;
    Queue Q;
    CreateQueue(Q);

    cout << "------------------" << endl;
    cout << " H - T \t | Queue Info" << endl;
    cout << "------------------" << endl;
    printInfo(Q);

    enqueue(Q, 5); printInfo(Q);
    enqueue(Q, 2); printInfo(Q);
    enqueue(Q, 7); printInfo(Q);
    
    dequeue(Q);    printInfo(Q);
    
    enqueue(Q, 4); printInfo(Q);
    
    dequeue(Q);    printInfo(Q);
    dequeue(Q);    printInfo(Q);

    return 0;
}
```
### **Output Unguided 3 :**

##### **Output 1**

![Output-8-3.png](img/Output-8-3.png)

Pada soal nomor 3, Queue dibuat menggunakan Array dengan metode Alternatif 3 atau Circular Buffer. Metode ini menggunakan sistem melingkar, sehingga posisi `Head` dan `Tail` bisa kembali ke indeks awal ketika sudah mencapai batas akhir Array. Dengan cara ini, ruang kosong yang sebelumnya ditinggalkan oleh data yang sudah dihapus masih bisa digunakan kembali tanpa perlu menggeser elemen lainnya.

**Alur Kode:**

- **`queue.h`**: Berisi deklarasi struktur Queue yang menggunakan Array dengan ukuran maksimal 5 elemen. Selain itu, terdapat variabel `head` dan `tail` serta deklarasi fungsi yang digunakan untuk mengatur antrean.

- **`queue.cpp`**: Berisi implementasi dari operasi Queue.
  - `enqueue`: Digunakan untuk memasukkan data baru ke dalam antrean. Posisi `tail` akan bertambah menggunakan rumus modulo agar bisa kembali ke indeks 0 ketika mencapai batas akhir Array.
  - `dequeue`: Digunakan untuk mengambil data paling depan. Setelah data diambil, posisi `head` akan berpindah ke elemen berikutnya dan dapat kembali ke indeks awal jika sudah mencapai batas Array.
  - `isFullQueue`: Berfungsi untuk memeriksa apakah antrean sudah penuh dengan melihat posisi setelah `tail`. Jika posisi tersebut sama dengan `head`, berarti Queue sudah tidak bisa menerima data baru.
  - `printInfo`: Digunakan untuk menampilkan posisi Head, Tail, dan seluruh isi antrean dengan mengikuti urutan melingkar.

- **`main.cpp`**: Merupakan program utama untuk menjalankan dan menguji operasi Queue. Percobaan dilakukan dengan memasukkan angka 5, 2, dan 7, kemudian menghapus angka 5 dan menambahkan angka 4. Setelah itu, dilakukan penghapusan kembali sampai hanya tersisa angka 4 di dalam antrean.

Dari hasil percobaan, penambahan dan penghapusan data berjalan sesuai dengan prinsip FIFO (First In First Out). Berbeda dengan metode sebelumnya, pada Alternatif 3 elemen tidak perlu digeser ketika terjadi penghapusan karena posisi Head dan Tail sudah diatur menggunakan sistem melingkar.

## **Kesimpulan**

Berdasarkan praktikum Modul 8 tentang Queue (Antrean), dapat diambil beberapa kesimpulan sebagai berikut:

1. **Pengertian Queue:**
   Queue merupakan struktur data yang menggunakan aturan FIFO (First In First Out), yaitu data yang dimasukkan terlebih dahulu akan dikeluarkan terlebih dahulu. Dalam Queue terdapat dua operasi utama, yaitu `enqueue` untuk menambahkan data pada bagian belakang (`tail`) dan `dequeue` untuk mengambil data dari bagian depan (`head`).

2. **Queue Menggunakan Linked List:**
   Pada implementasi menggunakan Linked List, penyimpanan data dilakukan dengan bantuan pointer. Cara ini lebih fleksibel karena jumlah elemen dapat bertambah sesuai kebutuhan memori. Penambahan data dilakukan melalui bagian `tail`, sedangkan penghapusan dilakukan melalui bagian `head`. Pengelolaan memori dilakukan menggunakan fungsi `alokasi` dan `dealokasi`.

3. **Queue Menggunakan Array:**
   Pada implementasi menggunakan Array, jumlah data yang dapat disimpan sudah ditentukan berdasarkan kapasitas array. Dalam praktikum ini terdapat tiga metode yang dipelajari, yaitu:

   - **Alternatif 1 (Head Diam, Tail Bergerak):** Pada metode ini, posisi `head` tetap berada di indeks 0. Jika dilakukan penghapusan data, elemen yang masih tersisa harus digeser ke kiri. Cara ini cukup sederhana, tetapi membutuhkan proses tambahan karena harus memindahkan elemen setiap kali terjadi penghapusan.

   - **Alternatif 2 (Head Bergerak, Tail Bergerak):** Pada metode ini, posisi `head` dan `tail` dapat berubah. Ketika data dihapus, `head` akan berpindah ke posisi berikutnya tanpa menggeser elemen lainnya. Namun, metode ini bisa mengalami kondisi penuh semu ketika `tail` sudah mencapai batas akhir array. Untuk mengatasinya, dilakukan kompaksi dengan memindahkan elemen yang masih ada ke bagian depan array.

   - **Alternatif 3 (Circular Buffer):** Metode ini menggunakan sistem melingkar, sehingga posisi `head` dan `tail` dapat kembali ke indeks 0 setelah mencapai batas akhir array. Perpindahan posisi dilakukan menggunakan operasi modulo (`%`). Dengan metode ini, ruang kosong dapat digunakan kembali tanpa perlu menggeser elemen seperti pada dua metode sebelumnya.

4. **Penerapan Queue:**
   Penggunaan metode Queue dapat disesuaikan dengan kebutuhan program. Linked List cocok digunakan ketika jumlah data dapat berubah-ubah, sedangkan Array bisa digunakan jika kapasitas penyimpanan sudah ditentukan. Dari ketiga metode Array yang dipraktikkan, Circular Buffer lebih praktis dalam penggunaan ruang karena elemen tidak perlu dipindahkan setiap kali terjadi penghapusan data.

## Referensi

[1] Triase. (2020). *Diktat Edisi Revisi: STRUKTUR DATA*. Medan: Universitas Islam Negeri Sumatera Utara Medan.

[2] Indahyati, Uce., & Rahmawati Yunianita. (2020). *Buku Ajar Algoritma dan Pemrograman dalam Bahasa C++*. Sidoarjo: Umsida Press. Diakses pada 10 Maret 2024 melalui https://doi.org/10.21070/2020/978-623-6833-67-4.

[3] Malik, D. S. (2018). *C++ Programming: From Problem Analysis to Program Design* (8th ed.). Boston: Cengage Learning.

[4] Karumanchi, N. (2016). *Data Structures and Algorithms Made Easy: Data Structures and Algorithmic Puzzles* (5th ed.). CareerMonk Publications.

[5] Modul Praktikum Struktur Data. (2024). *Modul 8: QUEUE (Antrean)*. Program Studi Informatika, Fakultas Informatika, Universitas Telkom.
