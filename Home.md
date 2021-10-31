# **Technical Design Document**
 > **Incremental Game (Firebase)**

# **Content Version History**

| **Time** | **Ver** | **Author** | **Changes** |
| ----- | ----- | ----- | ----- |
| 09-09-2021 | 0.0 | Endah Ambar Risti | Initial Document |
| 12-09-2021 | 0.1 | Endah Ambar Risti | Making Incremental Game |
| 28-09-2021 | 0.5 | Endah Ambar Risti | Fix Bug Incremental Game |
| 03-10-2021 | 1.0 | Endah Ambar Risti | Add Features: Local Save and Load User Progress |
| 05-10-2021 | 1.2 | Endah Ambar Risti | Implementation Firebase to Save and Load to Cloud |

# **1 Introduction**
Incremental Game merupakan idle game atau game casual dimana player bertujuan untuk mengupgrade setiap resource yang ada untuk selalu memajukan progress-nya. Cara bermain game ini adalah dengan cara tab-tab (klik) pada area sekitar koin dan koin  untuk menghasilkan gold yang memperkaya player. Di dalam game ini juga terdapat auto-collect yang akan menambah jumlah koin tanpa perlu tab maupun klik. 

## ***1.1 Purpose & Objective***
Incremental game ditujukan untuk me-refresh pikiran dikala lelah dan dapat menemani disaat bersantai. 

## ***1.2 Project Scope***
Game ini akan mengimplementasikan fitur-fitur berikut:

- Tap/Klik untuk menambah gold ( Tap to collect gold )
- Menambah gold secara otomatis sesuai modifiernya ( Auto Collect Gold )
- Membuka dan mengupgrade kemampuan pemain ( Unlock Resource )
- Pengimplementasian Achievement dalam Game
- Membuat dan mengimplementasikan penyimpanan cloud ( firebase ) dan local

# **2 Technical Overview**
## **2.1 Target System Requirements**
**Platform/OS**: Android 4.1 ‘Jelly Bean’ API Level 16
<br>**RAM**: 512MB

## ***2.2 Tools Used***
|**Users**|**Tool**|**Use**|
|-----|----|----|
|Programmer|Android SDK + OpenJDK|**1.8.0_152**|
|Programmer|Android NDK|**Android NDK r16b**|
|Programmer|Unity|**Ver 2018.3.3f1**|
|Programmer|Firebase|**8.3.0**|

## ***2.3 Engines & Middleware***
Game ini akan dibuat menggunakan Unity Engine ```(Unity2D)``` dan Firebase yang digunakan atau di implementasikan sebagai penyimpanan cloud ```(database)```

## ***2.4 File Format***
|**File Type**|**Extension**|**Description**|
|---|---|---|
|**Sprites**|.png|Image used in game|
|**Code Script**|.cs|Game script|
|**Audio (BGM)**|.mp3|Background music used in game|
|**Audio (SFX)**|.wav|Sound effects used in game|
|**Font**|.otf|Font effects used in game|

## ***2.5 Technical Code***
### **2.5.1 Technical Spesification**
|**Type**|**Description**|
|---|---|
|**Platform**|Android Mobile|
|**Programming Language**|C#|

# **3 Technical Feature**
## ***3.1 Fitur Auto Collect System***
```Player akan mendapatkan gold secara otomatis tanpa perlu tap koin setiap detik. Jumlah gold yang didapatkan per detik adalah 10% dari output gold normal (dengan tap koin)```
### **3.1.1 Solusi**
```Game manager akan mengeksekusi fungsi auto-collect setiap detik. Dalam fungsi tersebut dapat berisi menghitung jumlah gold yang didapat lalu ditambahkan ke property total gold pada game manager```
## **3.2 Tap to Collect Gold**
```Player dapat men-tap gambar atau icon koin pada layar untuk mendapatkan gold. Banyaknya gold yang didapat setiap tap adalah total output gold setiap resource yang sudah ter-unlock```
### **3.2.1. Implementation 1 – Tap Collect**
```Tap collect ditambahkan agar player dapat tap untuk menghasilkan poin/uang```
### **3.2.2. Implementation 2 – Tap Area**
```Tap area ditambahkan agar player dapat memainkannya hanya dengan tap pada area tertentu```
## **3.3 Unlock Resource**
```Ketika koin sudah mencukupi jumlah koin dari resource yang tersedia maka dapat membuka resource tersebut```
### **3.3.1. Implementation – Active/Deadactive Game Object**
```Setiap resource unlock cost merupakan game object sehingga ketika game object tersebut active maka resource yang mewakili game object resource unlock cost akan ter-unlock (terbuka)```
## **3.4. Save data local**
```Menyimpan data pada local dan melanjutkan permainan yang disimpan dilocal```
###  **3.4.1. Implementation – playerPrefs**
```Load data menggunakan PlayerPrefs. Data yang akan di load dalam bentuk JSON, maka kita perlu konversi ke class UserProgressData. Jika tidak didapatkan key datanya, maka perlu dibuatkan key baru dan load permainan baru```
## **Save data cloud**
```Menyimpan data permainan ke firebase dan me-load permainan yang tersimpan dalam firebase```
### **3.5.1. Implementation – FireBase**
```Dapatkan cloud storage-nya terlebih dahulu. Kemudian dapatkan datanya dalam bentuk JSON. Lalu konversi data JSON tersebut ke class UserProgressData. Jika berhasil mendapatkan file JSON, maka dapat meload scene permainannya. Jika tidak berhasil mendapatkan file JSON, maka load game dari local storage```
> ```! Penting : Harus terkoneksi ke internet !```

# **4 Technical Design**
## ***4.1 Class Diagram***
![class diagram](https://github.com/endahambarr/Diagram/blob/main/classDoagramRevisi.png)

## ***4.2 Activity Diagram***
![activity diagram](https://github.com/endahambarr/Diagram/blob/main/diagramActivityRevisi.png)

# **5 Administrative Data**
## ***5.1 Server***
|**Item**|**Value**|**Note**|
|-----|-----|-----|
|Host IP|134.209.105.175|EAR Server|
|Domain Name|EAR||
|Username|EAR27|```bukan asli```|
|Password|ear15|```bukan asli```|

## ***5.2 Firebase***
|**Item**|**Value**|**Note**|
|---|---|---|
|Firebase Account|ambarriris7@gmail.com|akun gmail|
|Username|Endah Ambar||
|Password|ear27|```bukan asli```|

## ***5.3 Other***
|**Item**|**Value**|**Note**|
|---|---|---|
|Google Store Account|ambarriris7@gmail.com|akun gmail|
|Username|EAR10|```bukan asli```|
|Password|ear27|```bukan asli```|

# **6 Reusable Codes**
- AchievementController.cs : Digunakan untuk mengatur achievement, menampilkan pop up notifikasi achievement, dan mengatur tipe-tipe achievement.
- ResourceController.cs : Digunakan untuk mengatur resource config, resource parent, resource prefab, tap text prefab, gold idon, gold info, dan auto collect info.
- TapText.cs : Digunakan untuk menampilkan teks ketika player meng-klik coin.
- AnalysisManager.cs : Digunakan untuk menganalisis game dan para player yang sedang online.
- DebuggerOnScene : Digunakan untuk menjalankan game pada android.

