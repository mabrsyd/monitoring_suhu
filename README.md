# monitoring_suhu

Proyek sederhana monitoring suhu dan kelembapan menggunakan **Arduino Uno** dan sensor **DHT11**.

## Deskripsi
Alat ini membaca data suhu (derajat Celcius) dan kelembapan udara (%) dari sensor DHT11, lalu menampilkannya ke Serial Monitor.

## Perangkat
- Arduino Uno
- Sensor DHT11
- Kabel jumper

## Konfigurasi pada Kode
- Library: `DHT.h`
- Pin data DHT11: `7`
- Tipe sensor: `DHT11`
- Baud rate Serial: `9600`
- Interval pembacaan: `2000 ms` (2 detik)

## Alur Program
1. Inisialisasi Serial dan sensor DHT11 pada fungsi `setup()`.
2. Pada fungsi `loop()`, program membaca:
   - Kelembapan dengan `dht.readHumidity()`
   - Suhu dengan `dht.readTemperature()`
3. Jika pembacaan gagal (`NaN`), tampilkan pesan error.
4. Jika berhasil, tampilkan nilai kelembapan dan suhu ke Serial Monitor.
5. Tunggu 2 detik, lalu ulangi pembacaan.

## Cara Menjalankan
1. Buka file `monitoring_suhu_dht11.ino` di Arduino IDE.
2. Pastikan library DHT sudah terpasang.
3. Pilih board **Arduino Uno** dan port yang sesuai.
4. Upload kode ke board.
5. Buka Serial Monitor dengan baud rate `9600`.

## Catatan
Proyek ini fokus pada deteksi suhu berbasis DHT11 dan Arduino Uno untuk kebutuhan monitoring sederhana.
