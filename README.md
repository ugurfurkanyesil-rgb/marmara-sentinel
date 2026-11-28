<p align="center">
  <a href="https://ugurfurkanyesil-rgb.github.io/marmara-sentinel/"><img src="docs/banner.svg" alt="Marmara Sentinel: kıyı pompa istasyonlarında taşmayı ölçen ve azaltan yapay zekâ" width="100%"></a>
</p>

<p align="center">
  <a href="https://ugurfurkanyesil-rgb.github.io/marmara-sentinel/"><img alt="Canlı demo" src="https://img.shields.io/badge/canl%C4%B1%20demo-a%C3%A7-22b8c9?style=for-the-badge"></a>
  <a href="docs/Marmara_Sentinel_Proje_Sablonu.pdf"><img alt="Proje şablonu PDF" src="https://img.shields.io/badge/proje%20%C5%9Fablonu-PDF-fb8c4c?style=for-the-badge"></a>
</p>

<p align="center">
  <img alt="IBM x Kodluyoruz Hackathon 2026" src="https://img.shields.io/badge/IBM%20x%20Kodluyoruz-Hackathon%202026-0d6c84">
  <img alt="Konu 8: Deniz kirliliği" src="https://img.shields.io/badge/konu%208-deniz%20kirlili%C4%9Fi-22b8c9">
  <img alt="Durum: fikir ve simülasyon" src="https://img.shields.io/badge/durum-fikir%20%2B%20sim%C3%BClasyon-fb8c4c">
  <a href="https://github.com/ugurfurkanyesil-rgb/marmara-sentinel/actions/workflows/pages.yml"><img alt="Pages" src="https://github.com/ugurfurkanyesil-rgb/marmara-sentinel/actions/workflows/pages.yml/badge.svg"></a>
  <a href="LICENSE"><img alt="Lisans: MIT" src="https://img.shields.io/badge/lisans-MIT-5a6b7a"></a>
</p>

Marmara'da müsilajın en büyük nedenlerinden biri arıtılmadan denize giden atıksu. Kıyıdaki kanalizasyon pompa istasyonları sağanakta yetişemiyor ve ham atıksuyu denize taşırıyor. **Marmara Sentinel**, istasyonda zaten bulunan pompanın ve seviye ölçerin verisini yapay zekâyla okuyarak taşmayı yağmurdan önce azaltır, kaçak deşarjları ve boru sızıntılarını bulur.

> **Not:** Bu repo IBM x Kodluyoruz Yeşil Teknoloji ve Sürdürülebilirlik Hackathonu için hazırlanmış bir proje fikri ve tarayıcı simülasyonudur. Sayıların hepsi simülasyondan gelir, gerçek istasyon ölçümü değildir.

## İçindekiler

- [Demo](#demo)
- [Problem](#problem)
- [Çözüm](#çözüm)
- [Nasıl çalışır](#nasıl-çalışır)
- [Simülasyon sonuçları](#simülasyon-sonuçları)
- [Özgünlük ve sınırlar](#özgünlük-ve-sınırlar)
- [Proje yapısı](#proje-yapısı)
- [Yol haritası](#yol-haritası)
- [İlgili proje](#ilgili-proje)
- [Kaynaklar](#kaynaklar)

## Demo

**[ugurfurkanyesil-rgb.github.io/marmara-sentinel](https://ugurfurkanyesil-rgb.github.io/marmara-sentinel/)**

<p align="center"><a href="https://ugurfurkanyesil-rgb.github.io/marmara-sentinel/"><img src="docs/demo.png" alt="Demo: kıyı şehri kesiti, pompa istasyonu kuyusu ve gelen atıksu grafiği" width="100%"></a></p>

Aynı sağanaklı gün iki kez oynatılır: **Sentinel kapalı** (bugünkü durum) ve **Sentinel açık**. Kurulum gerekmez; `site/index.html` herhangi bir tarayıcıda açılır.

## Problem

- Müsilajın iki temel nedeni arıtma eksikliğinden gelen organik kirlilik ve ısınan deniz ([TMMOB Çevre Mühendisleri Odası](https://bianet.org/haber/deniz-salyasinin-nedeni-kirlilik-ve-sicaklik-244921)).
- Marmara'ya verilen suyun yaklaşık yarısı arıtılmamış ([Türk Deniz Araştırmaları Vakfı, AA](https://www.ensonhaber.com/marmara-denizinde-musilajin-en-buyuk-nedenlerinden-biri-aritilmamis-sular-h1531458)).
- Kirlilik yükü azalmadıkça müsilaj geri gelebilir ([Prof. Dr. Mustafa Sarı](https://www.sozcu.com.tr/musilaj-bitmedi-ekosistemin-sinyal-veriyor-wp7729395)).

Kıyı pompa istasyonlarındaki sağanak taşmaları bu yükün kaynaklarından biridir. Bu taşmaların ne zaman ve ne kadar olduğu çoğu istasyonda ölçülmüyor *(varsayım, su idareleriyle doğrulanacak)*.

## Çözüm

| İşlev | Ne yapar |
|---|---|
| **Ölçer** | Kuyunun dolma hızından istasyona gelen atıksuyu yeni sayaç takmadan hesaplar |
| **Önler** | Hava tahmininde sağanak görünce kuyuyu önceden boşaltır |
| **Ayırır** | Normalden sapmayı sınıflandırır: yağmur suyu, borulara sızan yeraltı suyu, gece kaçak deşarj şüphesi |
| **Bildirir** | Belediyeye günlük rapor, halka "bugün denize girilir mi?" bilgisi |

## Nasıl çalışır

Pompa dururken kuyu yalnızca gelen atıksuyla dolar; pompa çalışırken pompa debisi eksi gelen akış kadar boşalır:

```
Q_gelen ≈ ΔV / Δt + Q_pompa · [pompa çalışıyor]
```

1. **Normal günü öğren:** Şehrin günlük atıksu ritmi (sabah ve akşam zirveleri) geçmiş günlerden öğrenilir.
2. **Sapmayı ayır:** Gece boyu süren sabit fazlalık yeraltı suyu sızıntısını, yağmursuz saatlerde kısa ve düzenli darbeler kaçak deşarj şüphesini gösterir.
3. **Önden davran:** Sağanak tahmin edildiğinde kuyu güvenli seviyeye indirilir; yağmur geldiğinde kuyuda yer olur.
4. **Emniyet:** Mevcut şamandıra kontrolü yerinde kalır; Sentinel devre dışı kalırsa istasyon bugünkü gibi çalışır.

## Simülasyon sonuçları

Senaryo: 200 m³ kuyu, 300 m³/saat pompa, 14:45–17:15 sağanak, 02:00–03:30 kaçak deşarj darbeleri.

| | Sentinel kapalı | Sentinel açık |
|---|---:|---:|
| Denize giden ham atıksu | 103 m³ | **0 m³** |
| Taşma süresi | 47 dk | **0 dk** |
| Gece kaçak deşarj | fark edilmedi | **5 darbe tespit edildi** |
| Yeraltı suyu sızıntısı | fark edilmedi | **~15 m³/saat** |

Daha büyük bir sağanakta taşma 129 m³'ten 14 m³'e düşer, sıfırlanmaz: yöntem taşmayı her zaman tamamen önlemez, **azaltır**.

## Özgünlük ve sınırlar

- Yağış tahminine göre istasyon boşaltma ([Berlin OPTIMA](https://www.fokus.fraunhofer.de/en/sqc/projects/optima.html), [Grundfos Dynamic Sewer Control](https://www.grundfos.com/us/about-us/cases/dynamic-sewer-control-minimising-overflows-in-rheinfelden-switzerland)) ve kuyu seviyesinden akış hesaplama ([US5597960A](https://patents.google.com/patent/US5597960)) dünyada bilinen yöntemlerdir. Bu proje onları Marmara ve müsilaj sorununa uygulayan bir fikir çalışmasıdır.
- Kaçak deşarjı yalnız akıştan ayırmak kanıtlanmamıştır; ticari sistemler su kalitesi sensörü kullanır.
- Projenin yeni kısmı deniz tarafıdır: **[Filtre Haritası](https://github.com/ugurfurkanyesil-rgb/filtre-haritasi)**.

## Proje yapısı

```
marmara-sentinel/
├── site/index.html                       # Tek dosyalık interaktif demo (HTML/CSS/JS)
├── docs/
│   ├── Marmara_Sentinel_Proje_Sablonu.pdf # Hackathon proje şablonu
│   ├── banner.svg
│   └── demo.png
└── .github/workflows/pages.yml           # site/ klasörünü GitHub Pages'e yayınlar
```

## Yol haritası

- [x] Tarayıcı simülasyonu ve demo
- [x] Hackathon proje şablonu
- [ ] Gerçek istasyon verisiyle (SCADA) doğrulama: pilot için bir su idaresiyle iş birliği
- [ ] Meteoroloji tahmin servisine bağlantı
- [ ] Birden çok istasyonun birlikte yönetimi
- [ ] Filtre Haritası ile kara–deniz eşleştirmesi

## İlgili proje

**[Filtre Haritası](https://github.com/ugurfurkanyesil-rgb/filtre-haritasi)**: Vapurların soğutma filtrelerinden canlı müsilaj haritası. Marmara Sentinel kara tarafını, Filtre Haritası deniz tarafını izler.

## Kaynaklar

- [Ensonhaber / AA: Marmara'da müsilajın en büyük nedenlerinden biri arıtılmamış sular](https://www.ensonhaber.com/marmara-denizinde-musilajin-en-buyuk-nedenlerinden-biri-aritilmamis-sular-h1531458)
- [Bianet: TMMOB Çevre Mühendisleri Odası müsilaj raporu](https://bianet.org/haber/deniz-salyasinin-nedeni-kirlilik-ve-sicaklik-244921)
- [Sözcü: Müsilaj bitmedi, ekosistem sinyal veriyor](https://www.sozcu.com.tr/musilaj-bitmedi-ekosistemin-sinyal-veriyor-wp7729395)
- [Fraunhofer FOKUS: OPTIMA, akıllı pompa istasyonu](https://www.fokus.fraunhofer.de/en/sqc/projects/optima.html)
- [Grundfos: Rheinfelden dinamik kanalizasyon kontrolü](https://www.grundfos.com/us/about-us/cases/dynamic-sewer-control-minimising-overflows-in-rheinfelden-switzerland)
- [US5597960A: Pump station flowmeter](https://patents.google.com/patent/US5597960)

## Lisans

[MIT](LICENSE)
