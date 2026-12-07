# <h1 align="center">Laporan Praktikum Modul 10 TREE (Bagian Pertama)</h1>
<p align="center">Khairil Ikhsan Hasibuan - 109082500174</p>

## Dasar Teori
# TREE (Bagian Pertama)

### 10.1 Pengertian Rekursif

Rekursif merupakan teknik dalam pemrograman ketika sebuah fungsi atau subprogram memanggil dirinya sendiri untuk menyelesaikan suatu permasalahan. Proses tersebut akan terus dilakukan selama kondisi yang ditentukan masih terpenuhi. Konsep rekursif juga memiliki hubungan dengan induksi matematika karena keduanya menggunakan proses penyelesaian secara bertahap.

**Keuntungan Penggunaan Subprogram**

| Istilah | Penjelasan |
|---|---|
| **Readability** | Membuat kode program lebih mudah dibaca dan dipahami. |
| **Modularity** | Membagi program yang kompleks menjadi beberapa bagian kecil sesuai fungsinya agar lebih mudah diperiksa dan diperbaiki. |
| **Reusability** | Memungkinkan subprogram digunakan kembali tanpa harus menulis kode yang sama berulang kali. |

##

### 10.2 Kriteria Rekursif

Rekursif harus memiliki kondisi yang jelas agar proses pemanggilan fungsi tidak berjalan terus-menerus. Terdapat dua bagian penting yang harus ada dalam rekursif, yaitu:

**Kriteria Rekursif**

| Kriteria | Penjelasan |
|---|---|
| **Base Case** | Kondisi yang digunakan untuk menghentikan proses pemanggilan fungsi secara berulang. |
| **Recursive Case** | Bagian ketika fungsi memanggil dirinya sendiri dengan parameter yang telah diperbarui sampai kondisi berhenti tercapai. |

Kedua bagian tersebut harus diterapkan dengan benar agar proses rekursif dapat berjalan sesuai dengan tujuan yang diinginkan.

##

### 10.3 Kekurangan Rekursif

Selain memiliki kelebihan dalam menyederhanakan penulisan kode, penggunaan rekursif juga mempunyai beberapa kekurangan, yaitu:

1. Membutuhkan penggunaan memori yang lebih besar karena setiap pemanggilan fungsi harus menyimpan data seperti variabel lokal dan *activation record*.
2. Waktu eksekusi program bisa menjadi lebih lama karena sistem harus mengelola setiap proses pemanggilan fungsi, termasuk ketika fungsi mulai dijalankan dan mengembalikan hasilnya.

##

### 10.4 Pengertian Tree

Tree merupakan salah satu struktur data non-linier (*non-linear data structure*). Tree memiliki bentuk seperti pohon yang terdiri dari beberapa simpul (*node*) yang saling terhubung. Secara konsep, Tree dapat digambarkan sebagai graf terhubung yang tidak memiliki sirkuit atau siklus.

Beberapa karakteristik yang dimiliki oleh Tree adalah sebagai berikut:

1. Tree dapat berada dalam kondisi kosong (*empty tree*).
2. Memiliki satu simpul utama yang tidak mempunyai pendahulu, yaitu akar (*root*).
3. Setiap simpul selain root hanya memiliki satu simpul pendahulu yang disebut *parent*.

Dalam struktur Tree terdapat beberapa istilah yang perlu dipahami, yaitu:

| Istilah | Penjelasan |
|---|---|
| **Parent dan Child** | Parent merupakan simpul yang berada di atas, sedangkan Child adalah simpul yang menjadi turunannya. |
| **Path** | Urutan simpul yang dilalui untuk menghubungkan satu simpul dengan simpul lainnya. |
| **Sibling** | Kumpulan simpul yang memiliki parent atau orang tua yang sama. |
| **Degree** | Jumlah anak yang dimiliki oleh suatu simpul. Derajat Tree ditentukan berdasarkan jumlah anak terbanyak dari seluruh simpulnya. |
| **Leaf** | Simpul yang tidak memiliki anak atau memiliki derajat nol. |
| **Internal Nodes** | Simpul yang mempunyai setidaknya satu anak. |
| **Height / Depth** | Height menunjukkan panjang maksimum dari jalur pada Tree, sedangkan Depth menunjukkan jarak suatu simpul dari root. |

##

### 10.5 Jenis-Jenis Tree

Tree memiliki beberapa jenis dengan karakteristik dan aturan yang berbeda. Berikut beberapa jenis Tree yang umum digunakan:

1. **Ordered Tree:** Jenis Tree yang memperhatikan urutan posisi setiap anak pada suatu simpul. Jadi, perubahan urutan anak dapat menghasilkan struktur Tree yang berbeda.

2. **Binary Tree:** Struktur Tree yang setiap simpulnya hanya diperbolehkan memiliki paling banyak dua anak, yaitu anak kiri (*left child*) dan anak kanan (*right child*).

   Beberapa jenis pengembangan dari Binary Tree antara lain:

   - **Complete Binary Tree:** Binary Tree yang setiap levelnya terisi penuh, kecuali level paling bawah yang pengisiannya dimulai dari posisi paling kiri.
   - **Extended Binary Tree (2-Tree):** Binary Tree yang setiap simpulnya hanya memiliki dua kemungkinan, yaitu tidak mempunyai anak sama sekali atau mempunyai tepat dua anak.
   - **Binary Search Tree (BST):** Binary Tree yang memiliki aturan pengurutan nilai, yaitu nilai pada subtree kiri harus lebih kecil dari parent, sedangkan nilai pada subtree kanan harus lebih besar dari parent.
   - **AVL Tree:** Jenis Binary Search Tree yang menjaga keseimbangan tinggi antara subtree kiri dan subtree kanan agar selisihnya tidak lebih dari satu.
   - **Heap Tree:** Complete Binary Tree yang memiliki aturan berdasarkan nilai parent dan anaknya. Heap terbagi menjadi dua jenis, yaitu Minimum Heap yang memiliki nilai parent lebih kecil dari anak-anaknya dan Maximum Heap yang memiliki nilai parent lebih besar dari anak-anaknya.

##

### 10.6 Operasi-Operasi dalam Binary Search Tree (BST)

Binary Search Tree memiliki beberapa operasi dasar yang digunakan untuk mengelola data di dalamnya. Operasi tersebut meliputi:

| Operasi | Penjelasan |
|---|---|
| **Insert** | Proses memasukkan data baru ke dalam BST dengan membandingkan nilainya terhadap root. Jika lebih kecil, data ditempatkan pada subtree kiri, sedangkan jika lebih besar ditempatkan pada subtree kanan. |
| **Update** | Operasi untuk mengubah nilai suatu simpul. Perubahan harus tetap memperhatikan aturan BST agar urutan data tidak mengalami kesalahan. |
| **Search** | Proses mencari data dengan memulai penelusuran dari root. Jika nilai yang dicari lebih kecil, pencarian dilanjutkan ke kiri. Jika lebih besar, pencarian diarahkan ke kanan hingga data ditemukan atau mencapai `NULL`. |
| **Delete** | Operasi untuk menghapus simpul dalam BST. Prosesnya dibedakan menjadi tiga kondisi, yaitu simpul tanpa anak (*leaf*), simpul dengan satu anak, dan simpul dengan dua anak. |
| **Most-Left** | Simpul yang berada paling kiri dalam BST dan memiliki nilai paling kecil. |
| **Most-Right** | Simpul yang berada paling kanan dalam BST dan memiliki nilai paling besar. |

Pada operasi **Delete**, terdapat tiga kondisi penghapusan yang perlu diperhatikan:

1. Jika simpul tidak memiliki anak (*leaf*), simpul dapat langsung dihapus.
2. Jika simpul memiliki satu anak, posisi simpul yang dihapus digantikan oleh anaknya.
3. Jika simpul memiliki dua anak, posisinya dapat digantikan dengan nilai terbesar dari subtree kiri atau nilai terkecil dari subtree kanan.

##

### 10.7 Traversal pada Binary Tree

Traversal merupakan proses mengunjungi setiap simpul (*node*) yang berada di dalam Binary Tree. Proses ini biasanya dilakukan secara rekursif dan memiliki tiga jenis metode utama, yaitu:

| Jenis Traversal | Urutan Penelusuran | Penjelasan |
|---|---|---|
| **Pre-order** | Root → Left → Right | Mengunjungi root terlebih dahulu, kemudian menelusuri subtree kiri dan dilanjutkan ke subtree kanan. |
| **In-order** | Left → Root → Right | Menelusuri subtree kiri terlebih dahulu, kemudian mengunjungi root dan dilanjutkan ke subtree kanan. |
| **Post-order** | Left → Right → Root | Menelusuri subtree kiri, kemudian subtree kanan, dan root dikunjungi pada bagian terakhir. |



## Guided 1

### 1. rekursif.h

```C++
#ifndef REKURSIF_H
#define REKURSIF_H


//Deklarasi fungsi rekursif pangkat 2.
int pangkat_2(int x);

#endif

```

File `rekursif.h` berisi deklarasi fungsi `pangkat_2(int x)` yang nantinya digunakan untuk menghitung hasil perpangkatan 2 dengan nilai `x`, pada file ini juga terdapat *include guard* (`#ifndef`, `#define`, dan `#endif`) yang berfungsi agar deklarasi tidak dimasukkan lebih dari satu kali ketika file header dipanggil dalam proses kompilasi.


### 2. rekursif.cpp

```C++
#include "rekursif.h"

//implementasi fungsi rekursif pangkat 2
int pangkat_2(int x) {

    //kondisi khusus (base case)
    if (x== 0) {
        return 1;
    }
    //pemanggilan fungsi itu sendiri (recursive case)
    else {
        return 2 * pangkat_2(x-1);
    }
}

```
File `rekursif.cpp` berisi implementasi fungsi `pangkat_2(int x)` untuk menghitung perpangkatan 2 menggunakan metode rekursi, fungsi ini akan memanggil dirinya sendiri dengan nilai `x` yang dikurangi satu, kemudian mengalikan hasilnya dengan 2, proses tersebut terus berjalan sampai nilai `x` mencapai 0 sebagai *base case*, sehingga fungsi mengembalikan nilai 1 dan menghentikan pemanggilan rekursif.

### 3. Main.cpp

```C++
#include <iostream>
#include "rekursif.h"

using namespace std;

int main() {
    int x;

    cout << "Menghitung pangkat 2 secara rekursif" << endl;
    cout << "Masukkan nilai x : ";
    cin >> x;

    if (x < 0) {
        cout << "Nilai x harus lebih besar atau sama dengan 0 " << endl;
    } else {
        cout << "2" << x << "=" << pangkat_2(x) << endl;
    }


    return 0;
}

```
File `main.cpp` merupakan bagian utama program yang digunakan untuk menjalankan proses perhitungan, program akan meminta pengguna memasukkan nilai `x`, kemudian memeriksa apakah nilai tersebut memenuhi syarat, yaitu tidak boleh kurang dari 0. Jika nilainya negatif, program akan menampilkan pesan peringatan, namun, jika nilainya valid, program akan memanggil fungsi `pangkat_2(x)` untuk menghitung dan menampilkan hasil dari perpangkatan 2.

## Guided 2

### 1. bst.h

```C++
#ifndef BST_H
#define BST_H
#define Nil NULL
#include <iostream>
using namespace std;

typedef struct BST *node;

struct BST
{
    int angka;
    node left, right;
};

typedef node BinTree;

bool isEmpty(BinTree tree);
void createTree(BinTree &tree);
node alokasi(int angka);
void dealokasi(node nodeHapus);

void insertNode(BinTree &tree, node nodeBaru);
void searchByData(BinTree tree, int angka);
void preOrder(BinTree tree);
void inOrder(BinTree tree);
void postOrder(BinTree tree);

bool deleteNode(BinTree &tree, int angka);
node mostRight(BinTree tree);
node mostLeft(BinTree tree);
void deleteTree(BinTree &tree);
int size(BinTree tree);
int height(BinTree tree);
#endif

```
File `bst.h` digunakan untuk mendefinisikan struktur data *Binary Search Tree* (BST). Di dalamnya terdapat struktur `BST` yang memiliki variabel `angka` untuk menyimpan data serta pointer `left` dan `right` yang menghubungkan setiap node, file ini juga mendefinisikan tipe data `node` dan `BinTree`, serta berisi deklarasi fungsi-fungsi yang dibutuhkan untuk mengelola BST, seperti membuat pohon, menambahkan dan mencari data, melakukan traversal, menghapus node, serta menghitung jumlah dan tinggi pohon.

### 2. bst.cpp

```C++
#include "bst.h"
#include <iostream>

using namespace std;
// NOTE : parameter tree disini maksudnya merujuk ke node; baik itu node root atau node lain dari tree

bool isEmpty(BinTree tree)
{
    if (tree == Nil)
    {
        return true;
    }
    else
    {
        return false;
    }
}

void createTree(BinTree &tree)
{
    tree = Nil;
}

node alokasi(int angkaInput)
{
    node nodeBaru = new BST;
    nodeBaru->angka = angkaInput;
    nodeBaru->left = Nil;
    nodeBaru->right = Nil;
    return nodeBaru;
}

void dealokasi(node nodeHapus)
{
    delete nodeHapus;
}

void insertNode(BinTree &tree, node nodeBaru)
{
    if (tree == Nil)
    {
        tree = nodeBaru;
        cout << "Node " << nodeBaru->angka << " berhasil ditambahkan ke dalam tree!" << endl;
        return;
    }
    else if (nodeBaru->angka < tree->angka)
    {
        insertNode(tree->left, nodeBaru);
    }
    else if (nodeBaru->angka > tree->angka)
    {
        insertNode(tree->right, nodeBaru);
    }
}

void searchByData(BinTree tree, int angkaCari)
{
    if (isEmpty(tree) == true)
    {
        cout << "Tree kosong!" << endl;
    }
    else
    {
        node nodeBantu = tree;
        node parent = Nil;
        bool ketemu = false;
        while (nodeBantu != Nil)
        {
            if (angkaCari < nodeBantu->angka)
            {
                parent = nodeBantu;
                nodeBantu = nodeBantu->left;
            }
            else if (angkaCari > nodeBantu->angka)
            {
                parent = nodeBantu;
                nodeBantu = nodeBantu->right;
            }
            else if (angkaCari == nodeBantu->angka)
            {
                ketemu = true;
                break;
            }
        }
        if (ketemu == false)
        {
            cout << "Data tidak ditemukan" << endl;
        }
        else if (ketemu == true)
        {
            cout << "Data ditemukan didalam tree!" << endl;
            cout << "Data Angka : " << nodeBantu->angka << endl;

            // menampilkan parentnya & pengecekan sibling
            node sibling = Nil;
            if (parent != Nil)
            {
                cout << "Parent : " << parent->angka << endl;
                if (parent->left == nodeBantu)
                {
                    sibling = parent->right;
                }
                else if (parent->right == nodeBantu)
                {
                    sibling = parent->left;
                }
            }
            else
            {
                cout << "Parent : - (node root)" << endl;
            }

            // menampilkan siblingnya
            if (sibling != Nil)
            {
                cout << "Sibling : " << sibling->angka << endl;
            }
            else
            {
                cout << "Sibling : - " << endl;
            }

            // menampilkan childnya
            if (nodeBantu->left != Nil)
            {
                cout << "Child kiri : " << nodeBantu->left->angka << endl;
            }
            else if (nodeBantu->left == Nil)
            {
                cout << "Child kiri : -" << endl;
            }
            if (nodeBantu->right != Nil)
            {
                cout << "Child kanan : " << nodeBantu->right->angka << endl;
            }
            else if (nodeBantu->right == Nil)
            {
                cout << "Child kanan : -" << endl;
            }
        }
    }
}

void preOrder(BinTree tree)
{ // tengah - kiri - kanan atau root - child kiri - child kanan
    if (tree == Nil)
    {
        return;
    }
    cout << tree->angka << " - ";
    preOrder(tree->left);
    preOrder(tree->right);
}

void inOrder(BinTree tree)
{ // kiri - tengah - kanan atau child kiri - root - child kanan
    if (tree == Nil)
    {
        return;
    }
    inOrder(tree->left);
    cout << tree->angka << " - ";
    inOrder(tree->right);
}

void postOrder(BinTree tree)
{ // kiri - kanan - tengah atau child kiri - child kanan - root
    if (tree == Nil)
    {
        return;
    }
    postOrder(tree->left);
    postOrder(tree->right);
    cout << tree->angka << " - ";
}

bool deleteNode(BinTree &tree, int angka)
{
    if (tree == Nil)
    {
        return false; // data tidak ditemukan di subtree ini
    }
    else
    {
        if (angka < tree->angka)
        {
            return deleteNode(tree->left, angka);
        }
        else if (angka > tree->angka)
        {
            return deleteNode(tree->right, angka);
        }
        else
        {
            // jika node yang mau dihapus ditemukan
            // Case 1 : node yang mau dihapus adalah leaf
            if (tree->left == Nil && tree->right == Nil)
            {
                node tmp = tree;
                tree = Nil;
                dealokasi(tmp);
            }
            // Case 2 : node yang mau dihapus hanya punya right child
            else if (tree->left == Nil)
            {
                node tmp = tree;
                tree = tree->right;
                dealokasi(tmp);
            }
            // Case 3 : node yang mau dihapus hanya punya left child
            else if (tree->right == Nil)
            {
                node tmp = tree;
                tree = tree->left;
                dealokasi(tmp);
            }
            // Case 4 : jika node yang mau dihapus punya dua child, maka ambil mostleft dari subtree kanan untuk menggantikan node yang mau dihapus
            else
            {
                // mostleft dari subtree kanan = node successor (node penerus)
                node successor = mostLeft(tree->right);
                // salin data successor ke node saat ini
                tree->angka = successor->angka;
                // hapus successor pada subtree kanan
                return deleteNode(tree->right, successor->angka);
            }
            return true; // berhasil dihapus
        }
    }
}

node mostRight(BinTree tree)
{
    while (tree->right != Nil)
    {
        tree = tree->right;
    }
    return tree;
}

node mostLeft(BinTree tree)
{
    while (tree->left != Nil)
    {
        tree = tree->left;
    }
    return tree;
}

void deleteTree(BinTree &tree)
{
    if (tree == Nil)
    {
        return;
    }
    else
    {
        deleteTree(tree->left);
        deleteTree(tree->right);
        dealokasi(tree);
        tree = Nil;
    }
}

int size(BinTree tree)
{ // mengembalikan jumlah semua node
    if (isEmpty(tree) == true)
    {
        return 0;
    }
    else
    {
        return 1 + size(tree->left) + size(tree->right);
    }
    cout << endl;
}

int height(BinTree tree)
{ // mengembalikan jumlah level tree
    if (isEmpty(tree) == true)
    {
        return -1; // tree kosong jika height = -1
    }
    else
    {
        int hl = height(tree->left);
        int hr = height(tree->right);
        int maxHeight;
        if (hl > hr)
        {
            maxHeight = hl;
        }
        else
        {
            maxHeight = hr;
        }
        return 1 + maxHeight;
    }
    cout << endl;
}

```
File `bst.cpp` berisi implementasi dari fungsi-fungsi yang sebelumnya sudah dideklarasikan pada `bst.h`. Operasi di dalamnya mencakup pembuatan tree, alokasi dan penghapusan memori node, serta penambahan data berdasarkan aturan Binary Search Tree. Selain itu, terdapat fungsi pencarian yang dapat menampilkan informasi node seperti parent, sibling, dan child, file ini juga mengatur proses traversal menggunakan metode Pre-order, In-order, dan Post-order, serta penghapusan node berdasarkan kondisinya, baik tanpa child, memiliki satu child, maupun dua child. Fungsi lainnya digunakan untuk mencari node dengan nilai terkecil dan terbesar, menghapus seluruh isi tree, serta menghitung jumlah node dan tinggi tree.

### 3. Main.cpp

```C++
#include <iostream>
#include "bst.h"

using namespace std;

int main()
{
    BinTree tree;
    createTree(tree);

    int pilih, angka;

    do
    {
        cout << "========= MENU BST =========" << endl;
        cout << "1. Insert Node" << endl;
        cout << "2. Delete Node" << endl;
        cout << "3. Search Data" << endl;
        cout << "4. Tampilkan PreOrder" << endl;
        cout << "5. Tampilkan InOrder" << endl;
        cout << "6. Tampilkan PostOrder" << endl;
        cout << "7. Size Tree (jumlah node)" << endl;
        cout << "8. Height Tree (tinggi level)" << endl;
        cout << "9. Tampilkan mostright" << endl;
        cout << "10. Tampilkan mostleft" << endl;
        cout << "11. Delete Seluruh Tree" << endl;
        cout << "0. Keluar" << endl;
        cout << "pilihan anda : ";
        cin >> pilih;
        cout << endl;

        switch (pilih)
        {
        case 1:
            cout << "Masukkan angka: ";
            cin >> angka;
            insertNode(tree, alokasi(angka));
            cout << endl;
            break;

        case 2:
            if (isEmpty(tree) == true)
            {
                cout << "Tree kosong!" << endl;
            }
            else
            {
                cout << "Masukkan angka yang ingin dihapus: ";
                cin >> angka;
                if (deleteNode(tree, angka))
                {
                    cout << "Data " << angka << " berhasil dihapus!" << endl;
                }
                else
                {
                    cout << "Data " << angka << " tidak ditemukan!" << endl;
                }
            }
            cout << endl;
            break;

        case 3:
            if (isEmpty(tree) == true)
            {
                cout << "Tree kosong!" << endl;
            }
            else
            {
                cout << "Masukkan angka yang ingin dicari: ";
                cin >> angka;
                searchByData(tree, angka);
            }
            cout << endl;
            break;

        case 4:
            if (isEmpty(tree) == true)
            {
                cout << "Tree kosong!" << endl;
            }
            else
            {
                cout << "PreOrder : ";
                preOrder(tree);
                cout << endl;
            }
            cout << endl;
            break;

        case 5:
            if (isEmpty(tree) == true)
            {
                cout << "Tree kosong!" << endl;
            }
            else
            {
                cout << "InOrder : ";
                inOrder(tree);
                cout << endl;
            }
            cout << endl;
            break;

        case 6:
            if (isEmpty(tree) == true)
            {
                cout << "Tree kosong!" << endl;
            }
            else
            {
                cout << "PostOrder : ";
                postOrder(tree);
                cout << endl;
            }
            cout << endl;
            break;

        case 7:
            cout << "Size Tree = " << size(tree) << endl;
            cout << endl;
            break;

        case 8:
            cout << "Height Tree = " << height(tree) << endl;
            cout << endl;
            break;

        case 9:
            if (isEmpty(tree) == true)
            {
                cout << "Tree kosong!" << endl;
                cout << endl;
            }
            else
            {
                cout << "Mostright : " << mostRight(tree)->angka << endl;
                cout << endl;
            }
            break;

        case 10:
            if (isEmpty(tree) == true)
            {
                cout << "Tree kosong!" << endl;
                cout << endl;
            }
            else
            {
                cout << "Mostleft : " << mostLeft(tree)->angka << endl;
                cout << endl;
            }
            break;

        case 11:
            if (isEmpty(tree) == true)
            {
                cout << "Tree kosong!" << endl;
            }
            else
            {
                deleteTree(tree);
                cout << "Seluruh tree berhasil dihapus!" << endl;
            }
            cout << endl;
            break;

        case 0:
            cout << "Keluar dari program..." << endl;
            break;

        default:
            cout << "Pilihan tidak valid!" << endl;
            break;
        }

    } while (pilih != 0);

    return 0;
}

```
File `main.cpp` berfungsi sebagai program utama untuk menjalankan dan menguji berbagai operasi pada Binary Search Tree melalui menu yang ditampilkan di terminal. Pengguna dapat memilih operasi yang ingin dilakukan, seperti menambahkan, menghapus, dan mencari node, menampilkan hasil traversal, menghitung jumlah node dan tinggi tree, serta mencari nilai terkecil dan terbesar. Program menggunakan perulangan `do-while` agar menu terus ditampilkan selama pengguna belum memilih keluar, sedangkan `switch-case` digunakan untuk menjalankan operasi sesuai pilihan. Selain itu, terdapat pengecekan kondisi tree kosong sebelum beberapa operasi dijalankan agar program dapat memberikan informasi yang sesuai.

##

### Unguided 

### 1.Buatlah ADT Binary Search Tree menggunakan Linked list sebagai berikut di dalam file
“bstree.h”:
Buatlah implementasi ADT Binary Search Tree pada file “bstree.cpp” dan cobalah hasil 
implementasi ADT pada file “main.cpp"
### 2. Buatlah fungsi untuk menghitung jumlah node dengan fungsi berikut.

```
➢ fungsi hitungJumlahNode( root:address ) : integer
/* fungsi mengembalikan integer banyak node yang ada di dalam BST*/
➢ fungsi hitungTotalInfo( root:address, start:integer ) : integer
/* fungsi mengembalikan jumlah (total) info dari node-node yang ada di dalam BST*/
➢ fungsi hitungKedalaman( root:address, start:integer ) : integer.
```

### 3. Print tree secara pre-order dan post-order.

##

### - bstree.h
```C++
#ifndef BSTREE_H
#define BSTREE_H

#include <iostream>
using namespace std;

#define Nil NULL

typedef int infotype;
typedef struct Node *address;

struct Node {
    infotype info;
    address left, right;
};

// Latihan 1
address alokasi(infotype x);
void insertNode(address &root, infotype x);
address findNode(infotype x, address root);
void printInorder(address root);
void InOrder(address root);

// Latihan 2
int hitungJumlahNode(address root);
int hitungTotalInfo(address root, int start);
int hitungKedalaman(address root, int start);
int hitungNode(address root);
int hitungTotal(address root);

// Latihan 3
void printPreorder(address root);
void printPostorder(address root);

#endif
```
### - bstree.cpp
```C++
#include "bstree.h"

// ================= LATIHAN 1 =================
address alokasi(infotype x) {
    address p = new Node;
    p->info = x;
    p->left = Nil;
    p->right = Nil;
    return p;
}

void insertNode(address &root, infotype x) {
    if (root == Nil) {
        root = alokasi(x);
        return;
    }
    if (x < root->info)
        insertNode(root->left, x);
    else if (x > root->info)
        insertNode(root->right, x);
}

address findNode(infotype x, address root) {
    address cur = root;
    while (cur != Nil && cur->info != x) {
        cur = (x < cur->info) ? cur->left : cur->right;
    }
    return cur;
}

void printInorder(address root) {
    if (root == Nil) return;
    printInorder(root->left);
    cout << root->info << " - ";
    printInorder(root->right);
}

void InOrder(address root) {
    printInorder(root);
}

// ================= LATIHAN 2 =================
int hitungJumlahNode(address root) {
    if (root == Nil) return 0;
    return hitungJumlahNode(root->left) + hitungJumlahNode(root->right) + 1;
}

int hitungTotalInfo(address root, int start) {
    if (root == Nil) return start;
    int sementara = hitungTotalInfo(root->left, start + root->info);
    return hitungTotalInfo(root->right, sementara);
}

int hitungKedalaman(address root, int start) {
    if (root == Nil) return start;
    int kiri  = hitungKedalaman(root->left,  start + 1);
    int kanan = hitungKedalaman(root->right, start + 1);
    return (kiri >= kanan) ? kiri : kanan;
}

int hitungNode(address root) {
    return hitungJumlahNode(root);
}

int hitungTotal(address root) {
    return hitungTotalInfo(root, 0);
}

// ================= LATIHAN 3 =================
void printPreorder(address root) {
    if (root == Nil) return;
    cout << root->info << " - ";
    printPreorder(root->left);
    printPreorder(root->right);
}

void printPostorder(address root) {
    if (root == Nil) return;
    printPostorder(root->left);
    printPostorder(root->right);
    cout << root->info << " - ";
}
```
### - main.cpp
```C++
#include <iostream>
#include "bstree.h"
using namespace std;

int main() {
    cout << "Hello world!" << endl;

    // ---- Latihan 1 ----
    cout << "\n--- Latihan 1 ---" << endl;
    address root = Nil;
    insertNode(root,1);
    insertNode(root,2);
    insertNode(root,6);
    insertNode(root,4);
    insertNode(root,5);
    insertNode(root,3);
    insertNode(root,6);
    insertNode(root,7);
    InOrder(root);

    // ---- Latihan 2 ----
    cout << "\n--- Latihan 2 ---" << endl;
    address root2 = Nil;
    insertNode(root2,1);
    insertNode(root2,2);
    insertNode(root2,6);
    insertNode(root2,4);
    insertNode(root2,5);
    insertNode(root2,3);
    insertNode(root2,6);
    insertNode(root2,7);
    InOrder(root2);
    cout<<"\n";
    cout<<"kedalaman : "<<hitungKedalaman(root2,0)<<endl;
    cout<<"jumlah Node : "<<hitungNode(root2)<<endl;
    cout<<"total : "<<hitungTotal(root2)<<endl;


    // ---- Latihan 3 ----
    cout << "\n--- Latihan 3 ---" << endl;
    address root3 = Nil;
    insertNode(root3, 6);
    insertNode(root3, 4);
    insertNode(root3, 7);
    insertNode(root3, 2);
    insertNode(root3, 5);
    insertNode(root3, 1);
    insertNode(root3, 3);
    cout << "Pre-order  : ";
    printPreorder(root3);
    cout << endl;
    cout << "In-order   : ";
    printInorder(root3);
    cout << endl;
    cout << "Post-order : ";
    printPostorder(root3);
    cout << endl;
    return 0;
}
```

##

### Output Unguided 1 :

##### Output 1
![Output1.png](img/Output1.png)

Program ini dibuat untuk menerapkan struktur data Binary Search Tree (BST) secara modular menggunakan tiga file, yaitu file header, file implementasi, dan program utama. Program ini digunakan untuk mengerjakan Latihan 1 sampai 3.

### 1. bstree.h

File header yang berisi definisi tipe data dan deklarasi prototipe fungsi.

| Komponen | Keterangan |
|---|---|
| `infotype` | Tipe data isi node, yaitu `int` |
| `address` | Pointer ke `Node` |
| `Node` | Struktur node dengan field `info`, `left`, dan `right` |
| `Nil` | Konstanta pengganti `NULL` |
| Prototipe Latihan 1 | `alokasi`, `insertNode`, `findNode`, `printInorder`, `InOrder` |
| Prototipe Latihan 2 | `hitungJumlahNode`, `hitungTotalInfo`, `hitungKedalaman`, serta wrapper `hitungNode` dan `hitungTotal` |
| Prototipe Latihan 3 | `printPreorder`, `printPostorder` |

### 2. bstree.cpp

File implementasi dari seluruh fungsi yang dideklarasikan pada header.

| Latihan | Fungsi | Cara Kerja |
|---|---|---|
| 1 | `alokasi` | Membuat node baru dengan `left` dan `right` bernilai `Nil` |
| 1 | `insertNode` | Menyisipkan data secara rekursif: nilai lebih kecil ke subtree kiri, nilai lebih besar ke subtree kanan, nilai yang sama diabaikan (tidak ada duplikat) |
| 1 | `findNode` | Mencari data secara iteratif dengan menelusuri pointer dari root, mengembalikan address node atau `Nil` jika tidak ditemukan |
| 1 | `printInorder` / `InOrder` | Menampilkan node dengan urutan Left, Root, Right. `InOrder` adalah wrapper dari `printInorder` |
| 2 | `hitungJumlahNode` | Menghitung banyak node: 1 + jumlah node kiri + jumlah node kanan |
| 2 | `hitungTotalInfo` | Menjumlahkan seluruh nilai `info`, dengan parameter `start` sebagai akumulator |
| 2 | `hitungKedalaman` | Mengembalikan kedalaman maksimal pohon, dengan `start` sebagai level awal |
| 2 | `hitungNode` / `hitungTotal` | Wrapper yang memanggil `hitungJumlahNode` dan `hitungTotalInfo(root, 0)` |
| 3 | `printPreorder` | Menampilkan node dengan urutan Root, Left, Right |
| 3 | `printPostorder` | Menampilkan node dengan urutan Left, Right, Root |

### 3. main.cpp

Program utama yang menguji fungsi dalam tiga bagian, masing-masing dengan tree sendiri.

| Latihan | Data yang Dimasukkan | Fungsi yang Diuji | Hasil Output |
|---|---|---|---|
| 1 | 1, 2, 6, 4, 5, 3, 6, 7 | `insertNode`, `InOrder` | `1 - 2 - 3 - 4 - 5 - 6 - 7 -` (angka 6 yang kedua tidak disimpan karena sudah ada) |
| 2 | 1, 2, 6, 4, 5, 3, 6, 7 | `InOrder`, `hitungKedalaman`, `hitungNode`, `hitungTotal` | In-order `1 - 2 - 3 - 4 - 5 - 6 - 7 -`, kedalaman = 5, jumlah node = 7, total = 28 |
| 3 | 6, 4, 7, 2, 5, 1, 3 | `printPreorder`, `printInorder`, `printPostorder` | Pre-order `6 - 4 - 2 - 1 - 3 - 5 - 7 -`, In-order `1 - 2 - 3 - 4 - 5 - 6 - 7 -`, Post-order `1 - 3 - 2 - 5 - 4 - 7 - 6 -` |

##

## Kesimpulan

Berdasarkan praktikum Modul 10 mengenai fungsi rekursif dan struktur data *Tree* (*Binary Search Tree*), dapat disimpulkan beberapa hal sebagai berikut:

1. **Konsep dan Implementasi Rekursif:** Fungsi rekursif bekerja dengan cara memanggil dirinya sendiri untuk menyelesaikan masalah yang memiliki pola berulang. Agar tidak terjadi pemanggilan tanpa henti (*infinite loop*), fungsi rekursif wajib memiliki **kondisi berhenti (*base case*)** dan **pemanggilan diri sendiri (*recursive case*)** dengan parameter yang mendekati kondisi berhenti, seperti pada perhitungan perpangkatan $2^x$ maupun penelusuran simpul pada pohon.

2. **Struktur Data Tree dan Binary Search Tree (BST):** Berbeda dengan struktur data linier, *Tree* adalah struktur data non-linier yang tersusun secara hierarkis mulai dari satu akar (*root*) hingga daun (*leaf*). Pada **Binary Search Tree (BST)**, setiap simpul maksimal memiliki dua anak dengan aturan terurut: nilai pada *left child* selalu lebih kecil dari *parent*-nya, sedangkan nilai pada *right child* selalu lebih besar dari *parent*-nya.

3. **Operasi Dasar dan Traversal pada BST:** Penggunaan pendekatan rekursif membuat operasi pada BST seperti penyisipan data (`insertNode`), pencarian (`findNode`/`searchByData`), penghapusan simpul (`deleteNode`), serta perhitungan properti pohon (jumlah simpul, total nilai *info*, dan kedalaman maksimal) menjadi jauh lebih ringkas dan mudah dipahami. Selain itu, metode penelusuran (*traversal*) terbagi menjadi tiga urutan utama, yaitu **Pre-order** (*Root – Left – Right*), **In-order** (*Left – Root – Right* yang menghasilkan data terurut menaik pada BST), dan **Post-order** (*Left – Right – Root*).

4. **Efisiensi dan Modularitas Program:** Pemisahan program ke dalam file header (`*.h`), implementasi (`*.cpp`), dan program utama (`main.cpp`) meningkatkan keterbacaan serta memudahkan pengujian setiap fungsi. Meskipun rekursif menyederhanakan penulisan algoritma pada struktur data bercabang seperti *Tree*, penggunaannya tetap perlu memperhatikan batas kedalaman pemanggilan karena setiap pemanggilan fungsi memakan alokasi memori *activation record* tambahan.

### Kesimpulan

Berdasarkan praktikum Modul 10 tentang fungsi rekursif dan struktur data *Tree*, khususnya *Binary Search Tree* (BST), dapat disimpulkan beberapa hal berikut:

1. **Penerapan Fungsi Rekursif:** Rekursif merupakan teknik pemrograman yang memungkinkan sebuah fungsi memanggil dirinya sendiri untuk menyelesaikan suatu permasalahan. Dalam penerapannya, diperlukan *base case* sebagai kondisi berhenti dan *recursive case* sebagai proses pemanggilan fungsi kembali. Konsep ini diterapkan pada perhitungan perpangkatan \(2^x\), penambahan node, traversal, serta perhitungan berbagai properti pada BST.

2. **Pemahaman Struktur Data Tree dan BST:** *Tree* merupakan struktur data non-linier yang memiliki susunan hierarkis dengan root sebagai simpul utama. Salah satu penerapannya adalah *Binary Search Tree*, yaitu struktur pohon yang setiap node-nya memiliki maksimal dua anak. BST menerapkan aturan bahwa nilai pada subtree kiri lebih kecil dari parent, sedangkan nilai pada subtree kanan lebih besar dari parent.

3. **Penerapan Operasi pada BST:** Melalui praktikum ini, berbagai operasi BST dapat diterapkan, mulai dari membuat node, menyisipkan data, mencari nilai, menghapus node, hingga menghitung jumlah node, total nilai, dan kedalaman pohon. Selain itu, proses traversal dapat dilakukan menggunakan tiga metode, yaitu *Pre-order* (Root → Left → Right), *In-order* (Left → Root → Right), dan *Post-order* (Left → Right → Root). Metode *In-order* pada BST menghasilkan data yang tersusun dari nilai terkecil hingga terbesar.

4. **Modularitas dan Pengelolaan Program:** Pemisahan kode ke dalam file header (`.h`), implementasi (`.cpp`), dan program utama (`main.cpp`) membuat program lebih terstruktur serta memudahkan pengembangan dan pengujian setiap fungsi. Dari praktikum ini juga dapat dipahami bahwa penggunaan rekursif dapat menyederhanakan algoritma, tetapi tetap perlu memperhatikan penggunaan memori karena setiap pemanggilan fungsi membutuhkan *activation record* tambahan.

Secara keseluruhan, praktikum ini membantu memahami cara kerja rekursif dan penerapannya pada struktur data Tree, khususnya dalam mengelola data menggunakan Binary Search Tree.

## Referensi

[1] Triase. (2020). *Diktat Edisi Revisi: STRUKTUR DATA*. Medan: Universitas Islam Negeri Sumatera Utara Medan.

[2] Indahyati, Uce., & Rahmawati Yunianita. (2020). *Buku Ajar Algoritma dan Pemrograman dalam Bahasa C++*. Sidoarjo: Umsida Press. Diakses pada 10 Maret 2024 melalui https://doi.org/10.21070/2020/978-623-6833-67-4.

[3] Malik, D. S. (2018). *C++ Programming: From Problem Analysis to Program Design* (8th ed.). Boston: Cengage Learning.

[4] Karumanchi, N. (2016). *Data Structures and Algorithms Made Easy: Data Structures and Algorithmic Puzzles* (5th ed.). CareerMonk Publications.

[5] Modul Praktikum Struktur Data. (2024). *Modul 10: TREE (Bagian Pertama)*. Program Studi Informatika, Fakultas Informatika, Universitas Telkom.
