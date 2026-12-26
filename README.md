# Depo QR Stok Kartı & Düşüm (GitHub Pages)

`KUTUPHANE-ERS_QR_Hazir.xlsx` dosyasından oluşturulan GitHub uyumlu depo paketidir.

## İçerik
- `kart-04.html` — QR ile açılan mobil uyumlu stok kartı ve Netsis CSV düşüm arayüzü
- `stok_verisi.json` — Tüm stok kodları, adları ve görsel yolları (`374` tekil stok)
- `stok_listesi.csv` — Sürüm kontrolü (diff/merge) için `;` ayraçlı stok listesi
- `gorseller/` — Optimize edilmiş ürün görselleri (`gorseller/<STOK_KODU>.jpg`)

## Notlar
- Kaynak Excel dosyasında `MEN01-40X40-02` kodu iki satırda tekrarlanıyordu; JSON/CSV çıktısında tekilleştirildi.
- `kart-04.html` içindeki Kaspersky enjeksiyon betiği temizlendi ve büyük base64 blokları yerine `stok_verisi.json` kullanıldı.
