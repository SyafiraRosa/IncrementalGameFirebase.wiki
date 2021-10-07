# Content version history
***
| Time | Ver | Author || Changes |
| ------ | ------ |------  |------  |
| 11-9-2021 | 0.0 |Syafira  |Incremental Game Basic  |
| 3-10-2021 | 0.1 |Syafira  |Penambahan fitur :  Local Load dan Cloud Load  |<br>

# Introduction
***
Incremental Game merupakan game idle sederhana yang mengharuskan pemainnya untuk melakukan tindakan  seperti meng-klik atau tap layar berulang kali. Sesuai dengan namanya, game ini mengimplementasikan sistem increment (atau perkembangan) dalam bentuk matematik pada score dan level tiap pemain meng-klik atau tap pada layar. Game ini juga mengimplementasikan sistem Auto Collect dan  konsep singleton dalam Object-Oriented Programming (OOP).

## Purpose & Objective
***
Incremental Game ditargetkan untuk pemain yang menyukai tipikal game idle, terutama penggemar game-game ringan karena tidak membutuhkan waktu dan tenaga yang cukup banyak dalam memainkannya. Pemain dapat memainkan game ini baik di waktu luang maupun waktu sibuknya.
Target utama dalam game ini adalah untuk memperoleh score sebanyak-banyaknya dan mencapai level setinggi-tingginya. Pemain hanya tinggal meng-klik atau tap pada layar dan jika koin sudah mencukupi, player dapat upgrade levelnya sehingga bisa memperoleh koin lebih banyak dalam satu kali tap.

## Project Scope
***
Pada game ini akan diimplementasikan fitur-fitur berikut:
* Sistem Increment pada score dan level dalam game
* Tap Pada screen
* Upgrade level
* Load Local
* Load Cloud

# Technical Overview
***
## Target System Requirements
***
**Platform/OS:** Android 4.1 API level 16
* RAM: 512 MB

## Tools Used
***
| Users | Tool | Use |
| ------ | ------ |------  |
| Prog | Java SDK |jdk_v1.8.0 dan jre_v1.8.0|
| Prog | Unity |Ver 2018.3.3f1  |
| Prog | Firebase |-  |
| Prog | Visual Studio 2019 | Version 16.9.3  |<br>

## Engines & Middleware
***
Game ini akan dibuat menggunakan Unity2D game engine. Menggunakan Singleton untuk mempermudah pengerjaan. Selain itu juga menggunakan Firebase untuk database atau storage.

## File Format
***
| File type | Extension | Description |
| ------ | ------ |------  |
| Sprite | .png |Gambar yang digunakan dalam game  |
| Audio | .mp3 |Music atau SFX yang digunakan dalam game  |
| Code Script | .cs | Script game dalam Unity  |<br>

## Technical Code
***
### Technical specification
| Type | Description |
| ------ | ------ |
| Game Platform | Android Mobile |
| Programming Language | C# |<br>

# Technical Feature
***
## Tap to Collect Gold
***
Setiap pemain meng-klik atau tap pada layar, maka score/gold bertambah sesuai dengan jumlah yang bisa didapatkan per level nya.

### Implementation 1 - Tap Area
Membuat game object Tap Area. Game object ini mencakup semua area yang dapat di tap oleh player untuk mendapatkan gold.

### Selected Implementation
Karena hanya satu implementasi maka menggunakan Implementasi 1.

## Auto Collect Gold
***
Koin akan selalu bertambah secara otomatis per detiknya tanpa harus tap pada layar. Jumlah koin yang ditambahkan sesuai dengan levelnya yaitu 10% dari output gold normal (saat klik atau tap).

### Implementation 1 - Game Manager
Dalam Class Game Manager terdapat function auto collect. Dalam function tersebut dideklarasikan untuk menghitung jumlah gold yang didapat, lalu ditambahkan ke property total gold pada game manager.

### Selected Implementation
Karena hanya satu implementasi maka menggunakan Implementasi 1.

## Unlock Resource (Level)
***
Pemain dapat unlock resource ketika coin yang didapat sudah memenuhi kualifikasi dari Resource (level) yang ingin di unlock.

### Implementation 1 - Active / Non Active Game Object Resource
Setiap resource unlock cost merupakan game object sehingga ketika game object tersebut active maka resource yang mewakili game object resource unlock cost tersebut akan ter-unlock.

### Selected Implementation
Karena hanya satu implementasi maka menggunakan Implementasi 1.

## Load from Local
***
Game akan disimpan di penyimpanan local dan dapat di load ketika ingin bermain kembali.

### Implementation 1 - Player Prefs
Data di load menggunakan PlayerPrefs. Data ini disimpan dan di load dalam bentuk JSON, dan nanti disimpan dalam class UserProgressData.

### Selected Implementation
Karena hanya satu implementasi maka menggunakan Implementasi 1.

## Load from Cloud
***
Game akan disimpan di penyimpanan cloud dan dapat di load ketika ingin bermain kembali.

### Implementation 1 - Firebase
Membuat firebase, lalu data dikirim dalam bentuk JSON. Data ini disimpan dalam class UserProgressData.

### Selected Implementation
Karena hanya satu implementasi maka menggunakan Implementasi 1.

# Technical Design
***
## Class Diagram
![](https://drive.google.com/file/d/1kUclSa1NVlOBCSopKZABjlPzMR8XZxa9/view?usp=sharing)

## Activity Diagram
***
![](https://drive.google.com/file/d/1WS9xG44MI9MM91px07jJczQ2hCnN845H/view?usp=sharing)

# Administrative Data
***
| Item | Value | Note |
| ------ | ------ |------  |
| Firebase | firarosa966@gmail.com |Akun Google Firebase  |
| Project ID | incremental-game-a9b78 |Id Project  |
| Project Number | 461672012042 | Nomor Project  |<br>

# Reusable Codes
***
* GameManager.cs, untuk mengontrol jalannya Game mulai dari button, audio, upgrade resource.
* AchievementController.cs, untuk mengontrol jalannya achievement. Seperti pop up achievement, audio, upgrade resource.
* TapText.cs, untuk mengatur munculnya teks jumlah koin yang bertambah saat layar di klik atau tap.
* ResourceController.cs, untuk mengatur prefabs, gold info, dan auto collect.
* AnalyticsManager.cs, untuk menghubungkan firebase dengan game terutama dalam hal menganalisa pemain yang masuk di game.

## Modul
***
### Description
Modul ini digunakan untuk mendeskripsikan Incremental Game Firebase yang saya buat.