# Struktur Data Stack (Tumpukan)

**Stack (Tumpukan)** adalah struktur data linear yang beroperasi berdasarkan prinsip **LIFO (*Last In, First Out*)**. Prinsip ini berarti elemen data yang terakhir kali dimasukkan ke dalam tumpukan akan menjadi elemen yang pertama kali dikeluarkan.

Bayangkan tumpukan piring di restoran; Anda hanya bisa menambahkan piring baru di bagian paling atas, dan jika Anda ingin mengambil piring, Anda juga harus mengambilnya dari bagian paling atas.



## 📌 Operasi Dasar pada Stack
1. **Push:** Menambahkan elemen baru ke posisi teratas (*Top*) dari Stack.
2. **Pop:** Menghapus dan mengembalikan elemen dari posisi teratas Stack.
3. **Peek / Top:** Melihat elemen yang berada di posisi paling atas tanpa menghapusnya.
4. **isEmpty:** Memeriksa apakah Stack dalam keadaan kosong.
5. **isFull:** Memeriksa apakah Stack sudah penuh (biasanya berlaku pada implementasi berbasis Array statis).

---

## 💻 1. Implementasi Stack Menggunakan Array (C++)

Implementasi menggunakan Array sangat mudah dipahami, namun memiliki batasan kapasitas maksimum yang tetap (*fixed size*).

```cpp
#include <iostream>
using namespace std;

#define MAX 5 // Menentukan batas maksimal elemen stack

class StackArray {
private:
    int top;
    int arr[MAX];

public:
    // Konstruktor
    StackArray() {
        top = -1; // Menandakan stack kosong
    }

    bool isFull() {
        return top == MAX - 1;
    }

    bool isEmpty() {
        return top == -1;
    }

    void push(int value) {
        if (isFull()) {
            cout << "Stack Overflow! Tidak bisa menambahkan " << value << endl;
            return;
        }
        top++;
        arr[top] = value;
        cout << value << " ditambahkan ke dalam Stack (Array)." << endl;
    }

    void pop() {
        if (isEmpty()) {
            cout << "Stack Underflow! Stack kosong." << endl;
            return;
        }
        cout << arr[top] << " dihapus dari Stack (Array)." << endl;
        top--;
    }

    void peek() {
        if (isEmpty()) {
            cout << "Stack kosong." << endl;
            return;
        }
        cout << "Elemen teratas saat ini: " << arr[top] << endl;
    }
};

int main() {
    StackArray stackArr;
    
    cout << "=== STACK BERBASIS ARRAY ===" << endl;
    stackArr.push(10);
    stackArr.push(20);
    stackArr.push(30);
    
    stackArr.peek();
    
    stackArr.pop();
    stackArr.peek();
    
    return 0;
}
```

```
=== STACK BERBASIS ARRAY ===
10 ditambahkan ke dalam Stack (Array).
20 ditambahkan ke dalam Stack (Array).
30 ditambahkan ke dalam Stack (Array).
Elemen teratas saat ini: 30
30 dihapus dari Stack (Array).
Elemen teratas saat ini: 20
```

---

## 💻 2. Implementasi Stack Menggunakan Linked List (C++)

Implementasi menggunakan Linked List bersifat dinamis. Stack bisa terus bertambah atau menyusut ukurannya sesuai dengan ketersediaan memori, sehingga tidak ada masalah *Stack Overflow* karena batas kapasitas tetap.

```cpp
#include <iostream>
using namespace std;

// Struktur untuk Node
struct Node {
    int data;
    Node* next;
};

class StackLinkedList {
private:
    Node* top;

public:
    // Konstruktor
    StackLinkedList() {
        top = NULL;
    }

    bool isEmpty() {
        return top == NULL;
    }

    void push(int value) {
        Node* newNode = new Node();
        newNode->data = value;
        newNode->next = top; // Node baru menunjuk ke top lama
        top = newNode;       // Top sekarang adalah node baru
        cout << value << " ditambahkan ke dalam Stack (Linked List)." << endl;
    }

    void pop() {
        if (isEmpty()) {
            cout << "Stack Underflow! Stack kosong." << endl;
            return;
        }
        Node* temp = top;
        cout << top->data << " dihapus dari Stack (Linked List)." << endl;
        top = top->next; // Pindahkan top ke node di bawahnya
        delete temp;     // Bebaskan memori node yang dihapus
    }

    void peek() {
        if (isEmpty()) {
            cout << "Stack kosong." << endl;
            return;
        }
        cout << "Elemen teratas saat ini: " << top->data << endl;
    }
};

int main() {
    StackLinkedList stackLL;
    
    cout << "\n=== STACK BERBASIS LINKED LIST ===" << endl;
    stackLL.push(100);
    stackLL.push(200);
    stackLL.push(300);
    
    stackLL.peek();
    
    stackLL.pop();
    stackLL.peek();
    
    return 0;
}
```
```
=== STACK BERBASIS LINKED LIST ===
100 ditambahkan ke dalam Stack (Linked List).
200 ditambahkan ke dalam Stack (Linked List).
300 ditambahkan ke dalam Stack (Linked List).
Elemen teratas saat ini: 300
300 dihapus dari Stack (Linked List).
Elemen teratas saat ini: 200
```
---

## 🚀 Pengaplikasian Stack di Dunia Nyata

Konsep Stack (*LIFO*) sangat fundamental dalam ilmu komputer dan banyak digunakan secara *backend* oleh sistem, antara lain:

1. **Fitur *Undo/Redo*:** Pada aplikasi seperti Microsoft Word atau Photoshop, setiap tindakan yang Anda lakukan disimpan di dalam Stack. Saat Anda menekan `Ctrl+Z` (Undo), aplikasi akan melakukan `Pop` dari Stack untuk mengembalikan status sebelumnya.
2. **Riwayat (*History*) Web Browser:** Tombol *Back* pada browser menggunakan Stack. URL halaman yang sedang Anda kunjungi di-*push* ke dalam Stack. Jika Anda klik *Back*, halaman terakhir akan di-*pop* dan ditampilkan kembali.
3. **Eksekusi Fungsi (*Call Stack*):** Sistem operasi dan bahasa pemrograman menggunakan Stack untuk mengelola pemanggilan fungsi. Saat sebuah fungsi dipanggil, sistem menyimpannya ke dalam memori Stack. Setelah fungsi selesai dieksekusi, sistem akan melakukan *pop* untuk kembali ke fungsi pemanggilnya.
4. **Pemeriksaan Tanda Kurung (*Parentheses Checking*):** Stack digunakan oleh *compiler* (seperti C++ atau Java) untuk mengecek apakah setiap kurung buka `(`, `{`, `[` memiliki kurung tutup `)`, `}`, `]` pasangannya yang sesuai.
5. **Algoritma Pencarian & Penelusuran:** Struktur data ini adalah tulang punggung dari algoritma *Depth First Search* (DFS) pada penelusuran graf atau penyelesaian labirin (*maze solving*).
6. **Parsing Ekspresi Matematika:** Seperti yang dijelaskan pada konversi notasi *Infix* ke *Postfix* atau *Prefix*, kalkulator memanfaatkan Stack untuk mengelola urutan prioritas operator.
