# Bankacılık Sistemi

SQL ile tasarlanmış ilişkisel veritabanı altyapısı ve Power BI ile görselleştirilen uçtan uca bir bankacılık sistemi projesi.

---

## Özellikler

- **İlişkisel Veritabanı** — Müşteri, hesap, işlem ve şube tablolarından oluşan SQL şeması
- **Veritabanı Diyagramı** — Tablolar arası ilişkileri gösteren sistem diyagramı
- **Power BI Dashboardu** — Hesap bakiyeleri, işlem hacimleri ve müşteri analizleri
- **Dokümantasyon** — Proje kapsamını ve veritabanı yapısını açıklayan Word belgesi

---

## Ekran Görüntüleri

![Ekran 1](Ekran%20görüntüsü%202026-01-04%20220039.png)

![Ekran 2](Ekran%20görüntüsü%202026-01-04%20220306.png)

![Ekran 3](Ekran%20görüntüsü%202026-01-04%20221127.png)

![Ekran 4](Ekran%20görüntüsü%202026-01-04%20230940.png)

---

## Sistem Diyagramı

![Sistem Diyagramı](BankacılıkSistemiDiyagramı.png)

---

## Teknolojiler

| Teknoloji | Kullanım Amacı |
|-----------|----------------|
| SQL | Veritabanı tasarımı ve sorgular |
| Power BI | Dashboard ve görselleştirme |
| Word | Proje dokümantasyonu |

---

## Kullanım

### 1. Veritabanını Kur

`script.sql` dosyasını SQL Server Management Studio veya tercih ettiğiniz SQL istemcisinde çalıştırın. Tablolar, ilişkiler ve örnek veriler otomatik olarak oluşturulacaktır.

### 2. Power BI'ı Aç

`BankacilikSistemi.pbix` dosyasını Power BI Desktop ile açın. Veri kaynağını kendi veritabanı bağlantınıza yönlendirin.

### 3. Belgeleri İncele

`Bankacılık Sistemi.docx` dosyasında proje kapsamı, veri modeli ve sistem gereksinimleri açıklanmaktadır.

---

## Veritabanı Yapısı

Proje aşağıdaki temel tablolardan oluşmaktadır:

| Tablo | İçerik |
|-------|--------|
| Müşteriler | Kimlik, ad, iletişim bilgileri |
| Hesaplar | Hesap no, tür, bakiye, açılış tarihi |
| İşlemler | Para yatırma, çekme, transfer kayıtları |
| Şubeler | Şube adı, konum bilgileri |
| Krediler | Kredi tutarı, faiz oranı, vade |

---

## Proje Yapısı

```
BankacilikSistemi/
├── script.sql                        # Veritabanı SQL scripti
├── BankacilikSistemi.pbix            # Power BI dashboard
├── BankacılıkSistemiDiyagramı.png   # Veritabanı ilişki diyagramı
└── Bankacılık Sistemi.docx           # Proje dokümantasyonu
```

---

## Lisans

MIT License
