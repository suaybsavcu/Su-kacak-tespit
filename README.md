# Su Kaçak Tespit

İçme suyu şebekesindeki **boru kaçaklarını** ve **olası kaçak su kullanımını**, su idaresinin kendi basınç ve debi ölçümlerinden bulmayı hedefleyen açık kaynak karar destek sistemi.

> **Durum: Planlama aşaması.** Bu repoda henüz çalışan kod yok. Aşağıdaki mimari, klasör yapısı ve eşikler hedeflenen tasarımı anlatır.
>
> Bu bağımsız bir projedir. DİSKİ veya başka bir kurumla resmî bağı yoktur.

## İçindekiler

- [Problem](#problem)
- [Sistem ne yapar?](#sistem-ne-yapar)
- [Temel kavramlar](#temel-kavramlar)
- [Nasıl çalışır?](#nasıl-çalışır)
- [Karar mantığı](#karar-mantığı)
- [Örnek hesap](#örnek-hesap)
- [Gereken veriler](#gereken-veriler)
- [Kurum verisi gelene kadar](#kurum-verisi-gelene-kadar)
- [Teknolojiler](#teknolojiler)
- [Klasör yapısı](#klasör-yapısı)
- [Yol haritası](#yol-haritası)
- [Başarı nasıl ölçülecek?](#başarı-nasıl-ölçülecek)
- [Sınırlar ve yanlış alarm kaynakları](#sınırlar-ve-yanlış-alarm-kaynakları)
- [Güvenlik ve gizlilik](#güvenlik-ve-gizlilik)
- [Kaynaklar](#kaynaklar)
- [Lisans](#lisans)

## Problem

Şebekeye verilen suyun bir kısmı faturaya hiç yansımıyor. Bir bölümü borulardan toprağa sızıyor, bir bölümü de ölçülmeden veya abonesiz kullanılıyor.

**Diyarbakır'da durum**

| Gösterge | Değer | Kaynak |
|---|---|---|
| Kayıp kaçak oranı, Diyarbakır | %49,80 | DİSKİ Faaliyet Raporu'ndan aktaran dergi, Ağustos 2026 [1] |
| Kayıp kaçak oranı, yalnızca kent merkezi | %34,64 | DİSKİ Genel Müdürü'nün açıklaması, Eylül 2023 [2] |
| Damga süresi geçmiş ama kullanılan sayaç | 132.105 adet | Sayıştay 2024 raporu, Bulgu 22 [3] |
| Sayaç takılmamış yerleşimlerdeki abone | 8.416 | Sayıştay 2024 raporu, Bulgu 3 [3] |

İlk iki oran farklı tarihlere ve farklı alanlara ait olduğu için birbiriyle doğrudan karşılaştırılmamalıdır.

**İlçelerde kayıp kaçak oranı** (Sayıştay 2024 raporu, Bulgu 17 [3])

| İlçe | Oran | İlçe | Oran |
|---|---|---|---|
| Hazro | %90,1 | Silvan | %76,3 |
| Kocaköy | %87,3 | Hani | %73,2 |
| Eğil | %82,4 | Kulp | %63,8 |
| Bismil | %77,4 | Dicle | %60,3 |

**Yasal hedef:** Büyükşehir ve il belediyelerinin su kaybını 2023'e kadar en fazla %30'a, 2028'e kadar en fazla %25'e indirmesi gerekiyor [4]. Karşılaştırma için İSKİ, İstanbul'daki oranı 2024 sonunda %18,63 olarak açıkladı [5].

## Sistem ne yapar?

1. Kurumun şebekedeki basınç sensörlerinden ve debimetrelerinden gelen ölçümleri okur.
2. Her bölge için "bu saatte normal değer nedir?" sorusunun cevabını geçmiş veriden öğrenir.
3. Anlık ölçümü normalle karşılaştırır ve sapmayı bulur.
4. Bölgeye giren suyu, bölgedeki hanelerin tüketimiyle karşılaştırır.
5. Sapmanın türünü tahmin eder: boru kaçağı, olası kaçak kullanım, planlı kesinti veya sensör arızası.
6. Ekibe bölge, önem derecesi ve gerekçesiyle birlikte uyarı gönderir.

**Yapmadıkları**

- Şebekeyi yönetmez. Vana açıp kapatmaz, pompaya komut göndermez.
- Kimseyi kaçak kullanımla suçlamaz. "Bu bölgede inceleme gerekli" der, kararı saha ekibi verir.
- Kaçağın tam yerini metre metre göstermez. Aranacak bölgeyi daraltır, nokta tespitini akustik dinleme cihazı olan ekip yapar.

## Temel kavramlar

| Kavram | Anlamı |
|---|---|
| **Basınç sensörü (manometre)** | Borunun içindeki su basıncını ölçer. Birimi bar veya mSS (metre su sütunu). |
| **Debimetre** | Borudan birim zamanda geçen su miktarını ölçer. Birimi m³/saat. |
| **SCADA** | Kurumun sahadaki cihazları merkezden izlediği ve yönettiği sistem. |
| **İzole alt bölge (DMA)** | Girişi debimetreyle ölçülen, sınırları vanalarla ayrılmış şebeke parçası. Genellikle 1.000–2.500 bağlantı içerir [6]. |
| **Minimum gece debisi (MGD)** | Tüketimin en düşük olduğu, genellikle 02:00–04:00 arasındaki giriş debisi [6]. |
| **Fiziki kayıp** | Borudan, bağlantıdan veya depodan sızan su. Bu projede "boru kaçağı". |
| **İdari kayıp** | Kullanılan ama ölçülmeyen su: izinsiz kullanım ve sayaç hataları. |
| **İzinli tüketim** | Faturalı kullanım ile park, itfaiye gibi izinli faturasız kullanımın toplamı. |

## Nasıl çalışır?

```mermaid
flowchart TD
    A[Basınç sensörleri] --> D[Veri alma]
    B[Debimetreler] --> D
    C[Bölge toplam tüketimi] --> D
    D --> E[Temizlik ve kalite kontrolü]
    E --> F[(Veritabanı)]
    F --> G[Normal değer modeli]
    F --> H[Su dengesi hesabı]
    G --> I[Karar motoru]
    H --> I
    I --> J[Uyarı ve gerekçe]
    J --> K[Web paneli]
    K --> L[Saha ekibi kontrolü]
    L -->|Sonuç: doğru veya yanlış alarm| F
```

Son adım önemli: Ekip sahada ne bulduğunu sisteme girer. Bu kayıtlar hem eşikleri ayarlamak hem de ileride makine öğrenmesi modelini eğitmek için kullanılır.

## Karar mantığı

### Neden tek ölçüm yetmez?

Basıncın düşmesi tek başına kaçak demek değildir; kesinti, kapalı vana veya pompa arızası da basıncı düşürür. Fazla su girişi de tek başına kaçak kullanım demek değildir; boru patladığında da bölgeye fazla su girer. Bu yüzden sistem **basınç, debi, saat ve tüketimi birlikte** değerlendirir.

Boru kaçağı ile kaçak kullanımı ayırmada en önemli ipucu zamandır:

- **Boru kaçağı** gece gündüz sürer. Herkes uyurken bile debi yüksek kalır.
- **Kaçak kullanım** çoğunlukla insan kullanımını izler. Gündüz ve akşam artar, gece azalır.

### Karar tablosu

| Giriş debisi | Basınç | Gece debisi | Giren su − tüketim | Sistemin yorumu | Önem |
|---|---|---|---|---|---|
| Aniden arttı | Düştü | Yükseldi | Arttı | Olası boru patlağı | Kırmızı |
| Yavaşça artıyor | Normal veya az düşük | Haftalardır yükseliyor | Artıyor | Olası gizli sızıntı | Turuncu |
| Gündüz yüksek | Normal | Normal | Sürekli yüksek | Olası kaçak kullanım veya sayaç sorunu | Turuncu |
| Düştü | Düştü | – | – | Kesinti, kapalı vana veya pompa arızası | Sarı |
| Normal | Yükseldi | Normal | Normal | Yüksek basınç, patlak riski | Sarı |
| Sabit, boş veya imkânsız değer | Sabit, boş veya imkânsız değer | – | – | Sensör veya iletişim arızası | Gri |

### Hesaplar

**1. Normal değer.** Aynı bölgenin, son 4 haftada aynı gün ve aynı saatteki ölçümlerinin ortancası:

```text
beklenen = ortanca(son 4 hafta, aynı gün, aynı saat)
```

**2. Sapma puanı.** Tek seferlik uç değerlerden az etkilenmesi için standart sapma yerine ortanca mutlak sapma (MAD) kullanılır:

```text
sapma = (ölçülen − beklenen) / (1,4826 × MAD)
```

**3. Net gece debisi.** Gece giren sudan, gece gerçekten kullanılan su çıkarılır. Kalan, boru kaçağının en güçlü göstergesidir [6]:

```text
net gece debisi = minimum gece debisi − meşru gece tüketimi
```

**4. Su kaybı.**

```text
su kaybı (m³) = bölgeye giren su − izinli tüketim
kayıp oranı (%) = su kaybı / bölgeye giren su × 100
```

**5. Tüketim verisi yoksa.** Hane sayısından yaklaşık bir değer hesaplanır. Bu yöntem daha az güvenilirdir ve panelde "tahmini" olarak işaretlenir:

```text
beklenen tüketim = hane sayısı × ortalama hane tüketimi
```

### Başlangıç eşikleri

Bu değerler ilk deneme için seçilmiş varsayımlardır. Her bölgenin kendi verisiyle yeniden ayarlanacaktır.

| Kural | Başlangıç eşiği |
|---|---|
| Ani sapma | Sapma puanı 3'ün üstünde ve en az 1 saat sürüyor |
| Gizli sızıntı | Net gece debisi normalin %20 üstünde ve 3 gece üst üste |
| Su dengesi uyarısı | Kayıp oranı %25'in üstünde (2028 yasal hedefi) |
| Sensör arızası | Değer 6 saat boyunca hiç değişmiyor veya veri gelmiyor |

## Örnek hesap

Aşağıdaki sayılar gerçek ölçüm değil, mantığı göstermek için seçilmiş örnek değerlerdir.

| Veri | Değer |
|---|---|
| Bölgedeki abone | 1.500 |
| Bölgeye giren su | 1.450 m³/gün |
| İzinli tüketim | 700 m³/gün |
| Minimum gece debisi | 30 m³/saat |
| Meşru gece tüketimi (gece debisinin %15'i varsayıldı) | 4,5 m³/saat |

1. **Toplam kayıp:** 1.450 − 700 = **750 m³/gün** (giren suyun %51,7'si)
2. **Net gece debisi:** 30 − 4,5 = **25,5 m³/saat**
3. **Boru kaçağı tahmini:** 25,5 × 24 = en fazla yaklaşık **612 m³/gün**
4. **Kalan fark:** 750 − 612 = en az yaklaşık **138 m³/gün** (kaçak kullanım, sayaç hatası, sayaçsız abone)

**Yorum:** Bu bölgede kaybın büyük kısmı borulardan geliyor. Önce kaçak arama ekibi gönderilmeli, sayaç ve abonelik kontrolü ikinci sırada yapılmalı.

> Gece basınç daha yüksek olduğu için kaçak da gece daha fazladır. Bu yüzden 612 m³ bir üst sınırdır.

**Sistemin üreteceği örnek uyarı**

```json
{
  "bolge": "ORNEK-01",
  "zaman": "2027-03-14T03:30:00+03:00",
  "tur": "olasi_boru_kacagi",
  "onem": "turuncu",
  "gerekce": [
    "Net gece debisi 3 gecedir normalin %20 üstünde",
    "Kayıp oranı %51,7"
  ],
  "tahmini_kayip_m3_gun": 612,
  "oneri": "Bölgede akustik kaçak araması yapılmalı"
}
```

## Gereken veriler

### Hangi veriyle ne yapılabilir?

Sistem eldeki veriye göre kademeli çalışacak şekilde tasarlanıyor.

| Eldeki veri | Yapılabilen |
|---|---|
| Bölge giriş debisi | Gece debisi analizi, boru kaçağı şüphesi |
| + Basınç | Patlak ile kesintiyi ayırma |
| + Bölge toplam tüketimi | Kayıp oranı, olası kaçak kullanım şüphesi |
| + Şebeke haritası ve vana bilgisi | Aranacak alanı daraltma |
| + Geçmiş arıza kayıtları | Model eğitimi ve doğruluk ölçümü |

### Veri biçimi

**`olcumler.csv`** – en az 15 dakikada bir ölçüm

| Alan | Örnek | Açıklama |
|---|---|---|
| `zaman` | `2027-03-14T03:30:00+03:00` | Saat dilimiyle birlikte |
| `bolge_id` | `ORNEK-01` | Bölge kodu |
| `sensor_id` | `DEB-001` | Cihaz kodu |
| `tip` | `debi` | `debi` veya `basinc` |
| `deger` | `30.0` | Ölçülen değer |
| `birim` | `m3/saat` | `m3/saat` veya `bar` |

**`bolgeler.csv`**

| Alan | Örnek | Açıklama |
|---|---|---|
| `bolge_id` | `ORNEK-01` | Bölge kodu |
| `abone_sayisi` | `1500` | Kayıtlı abone |
| `boru_uzunlugu_km` | `12.4` | Toplam boru uzunluğu |
| `min_basinc_bar` | `2.0` | Bölgede kabul edilen en düşük basınç |

**`tuketim.csv`**

| Alan | Örnek | Açıklama |
|---|---|---|
| `donem` | `2027-03` | Ay |
| `bolge_id` | `ORNEK-01` | Bölge kodu |
| `izinli_tuketim_m3` | `21700` | Bölgenin **toplam** tüketimi, kişi bazlı değil |

### Kurumdan veri alma yolları

En kolaydan zora doğru:

1. Geçmiş verinin CSV veya Excel olarak dışa aktarılması (pilot için yeterli)
2. SCADA geçmiş veritabanının salt okunur bir kopyasına bağlanma
3. Canlı veri akışı (OPC UA veya MQTT, yalnızca okuma yetkisiyle)

## Kurum verisi gelene kadar

Geliştirme, kaçakların yeri ve zamanı bilinen açık verilerle başlayacak. Böylece sistemin doğru bulup bulmadığı baştan ölçülebilecek.

| Kaynak | İçerik |
|---|---|
| [BattLeDIM](https://zenodo.org/record/4017658) | "L-Town" adlı sanal şehrin 2018 ve 2019 için 5 dakikalık basınç ve debi verisi |
| [LeakDB](https://zenodo.org/records/13985057) | Farklı şebekelerde çok sayıda yapay kaçak senaryosu (13,9 GB) |
| [WNTR](https://github.com/USEPA/WNTR) | Kendi şebekemizi ve kaçak senaryolarımızı simüle etmek için Python kütüphanesi |

Bu veriler simülasyondur. Burada alınan sonuç, Diyarbakır'da aynı başarının elde edileceği anlamına gelmez.

## Teknolojiler

| Katman | Planlanan araç |
|---|---|
| Dil | Python |
| Veri işleme | pandas, NumPy |
| Simülasyon | WNTR (EPANET tabanlı) |
| Tespit | Önce kural ve istatistik, sonra scikit-learn |
| Veritabanı | SQLite ile başlangıç, pilotta PostgreSQL |
| API | FastAPI |
| Panel | Streamlit |
| Test | pytest |

**Neden önce yapay zekâ değil?** Kural tabanlı sistem, uyarının nedenini açıkça söyler ve eğitim verisi istemez. Makine öğrenmesi ancak bu temel sistemden daha iyi sonuç verdiği ölçülürse eklenecek.

## Klasör yapısı

Planlanan yapı:

```text
Su-kacak-tespit/
├── README.md
├── LICENSE
├── requirements.txt
├── ayarlar/
│   └── esikler.yaml          # Bölgelere göre eşik değerleri
├── veri/
│   ├── ornek/                # Repoya eklenecek küçük örnek veri
│   └── ham/                  # Büyük veya gizli veri, Git'e eklenmez
├── su_kacak/
│   ├── veri_alma.py          # CSV, veritabanı ve canlı veri okuma
│   ├── temizlik.py           # Eksik ve hatalı ölçüm kontrolü
│   ├── normal_deger.py       # Beklenen değer ve sapma puanı
│   ├── gece_debisi.py        # Minimum ve net gece debisi
│   ├── su_dengesi.py         # Giren su ve tüketim karşılaştırması
│   ├── karar.py              # Karar tablosu ve önem derecesi
│   ├── uyari.py              # Uyarı metni ve kayıt
│   └── simulasyon.py         # WNTR ile test senaryoları
├── api/
│   └── main.py
├── panel/
│   └── app.py
├── testler/
└── belgeler/
    └── kurum_veri_talebi.md  # Kurumdan istenecek verilerin listesi
```

## Yol haritası

**Faz 0 – Hazırlık**
- [ ] README ve proje kapsamı
- [ ] Klasör yapısı ve `requirements.txt`
- [ ] Örnek veri dosyaları

**Faz 1 – Veri**
- [ ] BattLeDIM verisini okuma
- [ ] Eksik, donuk ve imkânsız ölçümleri yakalama
- [ ] WNTR ile küçük bir şebekede kaçak simülasyonu

**Faz 2 – Kural tabanlı tespit**
- [ ] Normal değer ve sapma puanı
- [ ] Gece debisi analizi
- [ ] Su dengesi hesabı
- [ ] Karar motoru ve testleri
- [ ] BattLeDIM üzerinde ilk başarı ölçümü

**Faz 3 – Panel**
- [ ] Bölge haritası ve renkli önem dereceleri
- [ ] Bölge detayında basınç ve debi grafikleri
- [ ] Uyarı listesi ve saha sonucu girişi

**Faz 4 – Makine öğrenmesi**
- [ ] Anomali tespit modeli
- [ ] Kural tabanlı sistemle karşılaştırma

**Faz 5 – Pilot**
- [ ] Kuruma demo ve veri talebi
- [ ] Tek bir izole bölgenin geçmiş verisiyle deneme
- [ ] Sonuçları bilinen arıza kayıtlarıyla karşılaştırma
- [ ] Canlı ve salt okunur deneme

## Başarı nasıl ölçülecek?

| Ölçüt | Sorduğu soru |
|---|---|
| Yakalama oranı | Gerçek kaçakların yüzde kaçı bulundu? |
| Yanlış alarm sayısı | Bölge başına haftada kaç boş uyarı üretildi? |
| Tespit süresi | Kaçak başladıktan kaç saat sonra uyarı geldi? |
| Kurtarılan su | Onarımdan sonra gece debisi kaç m³/saat düştü? |

Sonuçlar yalnızca iyi örneklerle değil, kaçırılan kaçaklar ve yanlış alarmlarla birlikte paylaşılacak.

## Sınırlar ve yanlış alarm kaynakları

- **Bölge izole değilse** su başka bölgeye geçebilir ve hesap yanlış çıkar.
- **Gece bahçe sulaması**, boru kaçağına çok benzer. Yaz aylarında eşikler ayrıca ayarlanmalıdır.
- **Çatı depoları** gece dolduğunda gece debisini yükseltir.
- **Gece çalışan iş yerleri** (fırın, hastane, fabrika) meşru gece tüketimini artırır.
- **Eski sayaçlar** az ölçebilir. Bu durumda aradaki fark kaçak kullanım değil, sayaç hatasıdır.
- **Bayram, sıcak hava dalgası ve göç** normal tüketim düzenini bozar.
- **Kayıt dışı haneler**, hane sayısından yapılan tahmini yanıltır.

## Güvenlik ve gizlilik

- Sistem kurum verisini **yalnızca okur**. SCADA'ya hiçbir komut göndermez.
- Analiz bölge düzeyinde yapılır. Abone adı, adresi veya kişi bazlı tüketim istenmez.
- Kişisel veri gerekirse 6698 sayılı KVKK kapsamında, kurumun onayı ve anonimleştirmeyle işlenir.
- Gerçek şebeke haritası, sensör konumu ve kurum verisi bu repoya **yüklenmez**. Su şebekesi kritik altyapıdır.
- Şifre ve bağlantı bilgileri `.env` dosyasında tutulur ve Git'e eklenmez.

## Kaynaklar

1. [Su ve Çevre Teknolojileri Dergisi, Sayı 217, Ağustos 2026](https://www.suvecevre.com/edergi/19/217/55/)
2. [Medyascope, DİSKİ su tasarrufu açıklaması, 7 Eylül 2023](https://medyascope.tv/2023/09/07/diski-1-ayda-669-bin-metrekup-su-tasarrufu-yapildi/)
3. [Sayıştay, DİSKİ 2024 Yılı Denetim Raporu, Ekim 2025](https://www.sayistay.gov.tr/reports/download/wPoAqA1oey-diyarbakir-su-ve-kanalizasyon-idaresi-genel-mudurlugu-diski)
4. [Tarım ve Orman Bakanlığı, Su Kayıplarının Azaltılmasına Yönelik İş Termin Planı Genelgesi](https://www.tarimorman.gov.tr/Duyuru/1461/Icme-Suyu-Sistemlerinde-Su-Kayiplarinin-Azaltilmasina-Yonelik-Is-Termin-Plani-Genelgesi-Yururluge-Girmistir)
5. [Sözcü, İSKİ kayıp kaçak oranı haberi](https://www.sozcu.com.tr/iski-acikladi-yuzde-18-63-e-dustu-p142067)
6. [Muhammetoğlu ve Muhammetoğlu, Su Kayıplarının Kontrolü El Kitabı, 2017](https://suverimliligi.gov.tr/wp-content/uploads/2023/06/Icme-Suyu-Temin-ve-Dagitim-Sistemlerindeki-Su-Kayiplarinin-Kontrolu-El-Kitabi.pdf)

## Lisans

Bu proje [MIT Lisansı](LICENSE) ile paylaşılmaktadır.

**Geliştirici:** Şuayb Savcu – [@suaybsavcu](https://github.com/suaybsavcu)
