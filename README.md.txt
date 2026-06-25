# Perbandingan CNN From Scratch dan Transfer Learning MobileNetV2 untuk Klasifikasi Citra Kucing dan Anjing

## Deskripsi Proyek

Proyek ini merupakan tugas mata kuliah Pembelajaran Mesin yang bertujuan untuk membandingkan performa metode Convolutional Neural Network (CNN) From Scratch dan Transfer Learning menggunakan MobileNetV2 dalam melakukan klasifikasi citra kucing dan anjing.

## Dataset

### CIFAR-10
Link Dataset:
https://www.cs.toronto.edu/~kriz/cifar.html

### Microsoft Cats vs Dogs Dataset
Link Dataset:
https://www.kaggle.com/datasets/shaunthesheep/microsoft-catsvsdogs-dataset

Dataset yang digunakan adalah CIFAR-10 dengan mengambil dua kelas:

* Cat (Kucing)
* Dog (Anjing)

Jumlah data setelah filtering:

* Training: 10.000 gambar
* Testing: 2.000 gambar

### Transfer Learning

Dataset yang digunakan adalah Microsoft Cats vs Dogs Dataset.

Jumlah data:

* 100 gambar Cat
* 100 gambar Dog

Total: 200 gambar

## Metode

### CNN From Scratch

Arsitektur CNN terdiri dari:

* Conv2D
* MaxPooling2D
* Flatten
* Dense
* Dropout
* Output Sigmoid

### Transfer Learning

Model menggunakan MobileNetV2 pretrained pada ImageNet sebagai feature extractor dan classifier tambahan untuk klasifikasi biner.

## Hasil Eksperimen

| Model                         | Accuracy |
| ----------------------------- | -------- |
| CNN From Scratch              | 75.45%   |
| Transfer Learning MobileNetV2 | 100%     |

## Struktur Repository

operasi-dasar-sinyal-citra/

├── notebook/

│   └── operasi_sinyal_citra.ipynb

├── images/

├── report/

│   └── laporan.pdf

├── README.md

└── requirements.txt

## Author

Alan Sutrisno Putra

Program Studi Teknik Informatika

Universitas Darussalam Gontor
