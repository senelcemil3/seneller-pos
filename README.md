# Şeneller POS — Barkodlu Satış, Stok, Saha Montaj ve AI PDF Sistemi

**Şeneller Spot Group** için geliştirilmiş; tezgâh barkodlu hızlı satış (POS), saha montaj & servis takibi, stok/Excel yönetimi, müşteri & toptancı cari takibi ve yapay zekâ destekli PDF malzeme listesi dönüştürücü modüllerini tek çatı altında toplayan web ve mobil (PWA) uygulamasıdır.

---

## Özellikler

- **Hızlı Satış (POS) & Çoklu Sepet:** Barkod okuyucu ve telefon kamerası desteği, Fiş 1–4 arası çoklu sepet sekmeleri, nakit / kart / havale / veresiye ve parçalı ödeme.
- **Saha Montaj & Servis Takibi:** Hangi müşteriye, hangi adrese, ne zaman ve hangi personel tarafından hangi malzemelerin kullanıldığını kalem kalem kaydetme.
- **Stok & Excel Yönetimi:** Toplu Excel içe/dışa aktarım, model kodu eşleştirme, Dolar kuru + kâr marjı ile toplu fiyatlandırma ve mobil barkodlu hızlı sayım.
- **AI PDF Dönüştürücü:** Müşterilere verilen PDF teklif veya faturaları okuyup stok kartlarıyla eşleştirerek tek tıkla montaj/satış formuna dönüştürme.
- **Cari & Finans Raporları:** Müşteri/toptancı bakiye takibi, kasa hareketleri, personel performansı ve kâr/zarar analizleri.
- **Rol & Yetki Yönetimi:** Patron ve saha/kasa personeli için maliyet görme, rapor görme, stok düzenleme ve silme yetki kontrolü.
- **7/24 Bulut & Mobil Erişim (PWA):** Render.com / PythonAnywhere uyumluluğu ve telefona uygulama olarak kurulabilme desteği.

---

## Kullanılan Teknolojiler

- **Backend:** Python 3, Flask, Flask-SQLAlchemy, Werkzeug
- **Veritabanı:** SQLite (WAL modu + otomatik yedekleme) / PostgreSQL (`DATABASE_URL` desteği)
- **PDF & Barkod / QR:** PyMuPDF (`pymupdf`), `qrcode`, Pillow, `html5-qrcode`
- **Excel İşlemleri:** `openpyxl`
- **Frontend:** HTML5, CSS3, Bootstrap 5, Bootstrap Icons, JavaScript (PWA / Service Worker)
- **Sunucu & Dağıtım:** Waitress (Windows yerel), Gunicorn (Bulut / Linux), Render Blueprint (`render.yaml`)

---

## Nasıl Çalıştırılır?

### 1. Yerel Bilgisayarda Çalıştırma (Windows)

```bash
# 1. Depoyu klonlayın
git clone https://github.com/senelcemil3/seneller-pos.git
cd seneller-pos

# 2. Gerekli Python paketlerini yükleyin
pip install -r requirements.txt

# 3. Uygulamayı başlatın
python run.py
```

Alternatif olarak proje klasöründeki `BASLAT.bat` dosyasına çift tıklayarak da sunucuyu başlatabilirsiniz.

Tarayıcıdan giriş adresi:
- Bilgisayar: `http://127.0.0.1:5000`
- Varsayılan yönetici girişi: `admin` / `1234`

### 2. Bulut Sunucuda Çalıştırma (Render / Gunicorn)

```bash
gunicorn wsgi:app --bind 0.0.0.0:$PORT --workers 1 --threads 8 --timeout 120
```

İlk açılışta veritabanı tabloları, varsayılan kullanıcılar (`admin` / `eleman`) ve `app/seed_stok.json` içerisindeki stok kayıtları otomatik olarak oluşturulur.
