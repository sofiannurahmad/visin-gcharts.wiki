## Visualisasi Data
merupakan representasi visual dan teknik interaksi dengan memanfaatkan indera penglihatan manusia yang diolah dalam pikiran sehingga memungkinkan pengguna dapat melihat, menjelajahi, dan memahami sejumlah besar informasi sekaligus.Visualisasi informasi membantu pengguna untuk memperoleh pengetahuan melalui berbagai macam variabel data yang disajikan dalam bentuk grafis.

## Hasil dari olah Visualisasi Data menggunakan CI, Uikit, & GoogleCharts
![](https://github.com/sofiannurahmad/visin-gcharts/blob/master/1.PNG)

Hasil diatas menggunakan beberapa framework yaitu CodeIniter, Uikit, dan GoogleCharts. dalam pembuatan layout menggunakan Uikit sangat mempermudah karena cara kerja nya hampir seperti menggunakan Bootstraps.

## Catatan Catatan Penting 
**1. CodeIgniter**
Mengatur bagian **Config, Autoload, dan Routes nya**. selanjutnya adalah membuat file **Controller** dan **Views** nya.

**2. Uikit Framework**
Membuat folder dengan nama **vendor** dalam CI yang kemudian memasukan file Uikit nya didalam nya. File Uikir berisi file **CSS dan JS** dimana untuk seting layout page nya.
![](https://github.com/sofiannurahmad/visin-gcharts/blob/master/2.PNG)
***
![](https://github.com/sofiannurahmad/visin-gcharts/blob/master/3.PNG)

**3. JSON file**
Membuat folder Assets dalam CI kemudian meletakan file JSON kedalam assets.
![](https://github.com/sofiannurahmad/visin-gcharts/blob/master/4.PNG)

**4. Menampilkan Hasil dari visualisasi**
setelah data yang berada dalam JSON terpanggil maka selanjutnya yaitu memvisualisasikannya menjadi dalam bentuk grafik dengan cara mengupdate file Controller dan Views nya.
### Controller
***
Untuk setiap data yang diambil berdasarkan kategori yang ditentukan maka perlu dibuat fungsi dalam Controller nya
![](https://github.com/sofiannurahmad/visin-gcharts/blob/master/5.PNG)
***
![](https://github.com/sofiannurahmad/visin-gcharts/blob/master/6.PNG)

### Views
***
Update Views untuk menampilkan output yang telah di setting dalam Controller
![](https://github.com/sofiannurahmad/visin-gcharts/blob/master/7.PNG)
***
![](https://github.com/sofiannurahmad/visin-gcharts/blob/master/8.PNG)
***
![](https://github.com/sofiannurahmad/visin-gcharts/blob/master/9.PNG)
