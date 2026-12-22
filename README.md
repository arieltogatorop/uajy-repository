# Sistem Monitoring dan Kontrol Virtual Pabrik Kelapa Sawit

Proyek akhir Teknologi IoT — Node-RED, MQTT Mosquitto, Apache Kafka, dan InfluxDB 1.8.10.

## 1. Ringkasan

Prototipe mensimulasikan enam perangkat sensor:
- `temp-01`, `temp-02` — suhu sterilizer (°C)
- `pressure-01`, `pressure-02` — tekanan sterilizer (bar)
- `weight-01`, `weight-02` — berat TBS conveyor (kg)

Data mengalir melalui MQTT, Kafka, InfluxDB, lalu ditampilkan di Node-RED Dashboard. Sistem juga menyediakan dua aktuator virtual: `STEAM-VALVE-001` dan `COOLING-FAN-001`.

## 2. Arsitektur

`Node-RED Simulator → Mosquitto MQTT → Node-RED Kafka Producer → Kafka pks-sensor-raw → Kafka Consumer → InfluxDB pks_raw → Node-RED Dashboard`

Jalur aktuator terpisah:
`Dashboard/Auto Rule → MQTT pks/cmd/# → Process Virtual Actuator → MQTT pks/status/# + Dashboard Table`

## 3. Konfigurasi utama

| Komponen | Nilai |
|---|---|
| MQTT broker | `localhost:1883` |
| Kafka broker | `localhost:9092` |
| Kafka topic | `pks-sensor-raw` |
| Kafka partitions | 3 |
| Kafka consumer group | `pks-influx-consumer` |
| InfluxDB | 1.8.10, `localhost:8086` |
| InfluxDB database | `pks_raw` |
| Measurement | `sensor_reading` |
| Retention policy | `seven_days` |
| Dashboard | `http://localhost:1880/dashboard` |

> Sesuaikan alamat, port, nama service, dan path executable jika berbeda pada komputer yang menjalankan proyek.

## 4. Topik MQTT dan payload

Topik sensor:
- `pks/sterilizer/temp-01/suhu`
- `pks/sterilizer/temp-02/suhu`
- `pks/sterilizer/pressure-01/tekanan`
- `pks/sterilizer/pressure-02/tekanan`
- `pks/conveyor/weight-01/berat_tbs`
- `pks/conveyor/weight-02/berat_tbs`

Contoh payload:
```json
{
  "device_id": "temp-01",
  "sensor_type": "suhu",
  "value": 128.5,
  "unit": "C",
  "timestamp": "2026-12-22T10:00:00.000Z"
}
```

Topik command dan status:
- `pks/cmd/STEAM-VALVE-001`
- `pks/cmd/COOLING-FAN-001`
- `pks/status/STEAM-VALVE-001`
- `pks/status/COOLING-FAN-001`

QoS yang digunakan: 1. QoS 1 memberi pengiriman setidaknya sekali; aplikasi tetap perlu menangani kemungkinan pesan duplikat.

## 5. Persiapan pertama kali (bukan startup harian)

1. Instal dan verifikasi Node.js/Node-RED, Mosquitto, Apache Kafka, dan InfluxDB 1.8.10.
2. Pastikan Kafka dikonfigurasi untuk broker lokal `localhost:9092` dan ZooKeeper `localhost:2181` (jika instalasi Kafka memakai ZooKeeper).
3. Buat topic Kafka satu kali:
   ```bat
   cd /d C:\Kafka
   .\bin\windows\kafka-topics.bat --create --topic pks-sensor-raw --bootstrap-server localhost:9092 --partitions 3 --replication-factor 1
   ```
   Jika topic sudah ada, periksa dengan `--describe` dan jangan membuat ulang.
4. Buat database InfluxDB 1.8 satu kali:
   ```sql
   CREATE DATABASE pks_raw;
   CREATE RETENTION POLICY seven_days ON pks_raw DURATION 7d REPLICATION 1 DEFAULT;
   ```
   Jalankan pada CLI `influx` dan sesuaikan jika database/retention policy sudah tersedia.
5. Impor `flows.json` ke Node-RED dan pastikan konfigurasi broker, node Kafka, InfluxDB, dan Dashboard telah disesuaikan.
6. Simpan skrip simulator dan konfigurasi proyek di repositori. Jangan sertakan file credential atau password.

## 6. Menjalankan sistem — maksimal 5 layanan/perintah

Jalankan masing-masing pada terminal terpisah atau sebagai Windows Service.

**Terminal 1 — ZooKeeper**
```bat
cd /d C:\Kafka
.\bin\windows\zookeeper-server-start.bat .\config\zookeeper.properties
```

**Terminal 2 — Kafka**
```bat
cd /d C:\Kafka
.\bin\windows\kafka-server-start.bat .\config\server.properties
```

**Terminal 3 — Mosquitto**
```bat
mosquitto -v
```

**Terminal 4 — InfluxDB 1.8.10**
```bat
influxd.exe
```
Jika InfluxDB telah terpasang sebagai Windows Service, jalankan service tersebut melalui Services atau perintah `Start-Service` sesuai nama service aktual. Jangan menjalankan instance kedua pada port 8086.

**Terminal 5 — Node-RED**
```bat
node-red
```

Setelah lima layanan aktif:
1. Buka `http://localhost:1880`.
2. Impor atau buka flow, lalu klik **Deploy**.
3. Buka dashboard `http://localhost:1880/dashboard`.
4. Pastikan simulator aktif dan data sensor masuk ke Kafka serta InfluxDB.

## 7. Mode aktuator virtual

- MANUAL: dashboard mengirim ON/OFF melalui MQTT.
- AUTO: jika salah satu suhu >135 °C, Steam Valve OFF dan Cooling Fan ON.
- AUTO kembali normal ketika kedua suhu ≤132 °C: Steam Valve ON dan Cooling Fan OFF.
