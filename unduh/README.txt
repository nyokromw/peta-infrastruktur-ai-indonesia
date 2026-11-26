PAKET DATA PEMETAAN INFRASTRUKTUR AI / LOKASI DATA CENTER INDONESIA
Disusun 26 November 2026. Format: GeoJSON (vektor) dan GeoTIFF (raster), sistem koordinat WGS84 (EPSG:4326).
Buka dengan QGIS (gratis): seret file ke jendela peta.

VEKTOR (folder vektor/)
  01_data_center_peeringdb.geojson  (202 fitur)
  02_kampus_dc_ai_riset.geojson  (35 fitur)
  03_internet_exchange.geojson  (69 fitur)
  04_kabel_laut.geojson  (115 fitur)
  05_titik_landing_kabel.geojson  (146 fitur)
  06_kecepatan_internet_tetap_ookla.geojson  (10477 fitur)
  07_kecepatan_internet_seluler_ookla.geojson  (9881 fitur)
  08_transmisi_500kv_skematik.geojson  (52 fitur)
  09_pembangkit_utama.geojson  (9 fitur)
  10_kek.geojson  (12 fitur)
  11_bandara.geojson  (244 fitur)
  12_sesar_aktif.geojson  (1415 fitur)

RASTER (folder raster/), grid 0,02 derajat (~2,2 km) kecuali WorldPop (1 km)
  bahaya_banjir/gempa/longsor/tsunami/likuefaksi_inarisk.tif  indeks 0-1 (<0,333 rendah; 0,333-0,666 sedang; >0,666 tinggi)
  elevasi_copernicus_m.tif                                     meter
  tutupan_lahan_esa_worldcover2021.tif                         10 pohon,20 semak,30 rumput,40 pertanian,50 terbangun,60 terbuka,80 air,90 lahan basah,95 mangrove
  kepadatan_penduduk_worldpop2020_1km.tif                      jiwa per km2

SUMBER DAN LISENSI (wajib dikutip)
  01, 03   PeeringDB, https://www.peeringdb.com (data diisi sendiri oleh operator; cek tanggal update)
  02       Riset berita/laporan 2026; tiap fitur punya kolom 'sumber'. Koordinat PERKIRAAN tingkat kawasan.
  04, 05   TeleGeography Submarine Cable Map, https://www.submarinecablemap.com (CC BY-SA 4.0)
  06, 07   Ookla Speedtest Open Data Q4 2025, https://registry.opendata.aws/speedtest-global-performance/
           Lisensi CC BY-NC-SA 4.0 (NON-KOMERSIAL). Diagregasi ke sel 0,1 derajat (rata-rata berbobot jumlah tes).
  08, 09   Skema dibuat untuk ilustrasi dari pengetahuan umum jaringan 500 kV Jawa-Bali. BUKAN data resmi PLN.
           Data resmi: Geoportal ESDM One Map (https://geoportal.esdm.go.id) dan RUPTL PLN 2025-2034.
  10, 11   Layanan GIS BNPB, https://gis.bnpb.go.id/server/rest/services (KEK = data lama, 12 kawasan)
  12       Patahan aktif PVMBG dan PuSGeN 2024, via layanan GIS BNPB (inarisk/Faults_new)
  bahaya_* InaRISK BNPB, https://inarisk.bnpb.go.id (indeks bahaya nasional, diekspor ulang ke 0,02 derajat)
  elevasi  Copernicus DEM GLO-90 (c) DLR/Airbus, disediakan oleh ESA; https://registry.opendata.aws/copernicus-dem/
  tutupan  ESA WorldCover 2021 v200 (CC BY 4.0), https://esa-worldcover.org
  penduduk WorldPop 2020 (CC BY 4.0), https://hub.worldpop.org

CATATAN UNTUK ANALISIS
  - Resolusi 2 km cocok untuk skala nasional/provinsi, BUKAN untuk analisis tapak. Untuk tapak, unduh data resolusi penuh dari sumber aslinya.
  - Lereng sebaiknya dihitung sendiri dari DEM resolusi penuh (Copernicus 30 m).
  - Belum termasuk: zonasi RTRW/RDTR (GISTARU ATR/BPN), tanah (BBSDLP), irigasi (PUPR), air (BBWS/WRI Aqueduct),
    potensi surya/angin (Global Solar/Wind Atlas), rute transmisi resmi PLN, fiber darat operator.
