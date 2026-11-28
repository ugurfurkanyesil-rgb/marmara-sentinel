# Marmara Sentinel

**IBM x Kodluyoruz · Yeşil Teknoloji ve Sürdürülebilirlik Hackathonu · Konu 8: Deniz ve Okyanusların Korunması**

Kıyıdaki kanalizasyon pompa istasyonları sağanak yağışta yetişemiyor ve ham atıksuyu denize taşırıyor. Marmara Sentinel, istasyonda zaten bulunan pompanın ve seviye ölçerin verisini yapay zekâyla okuyor:

- **Ölçer:** Kuyunun dolma hızından istasyona gelen atıksuyu yeni sayaç takmadan hesaplar.
- **Önler:** Hava tahmininde sağanak görünce kuyuyu önceden boşaltır; yağmur geldiğinde atıksu denize değil arıtmaya gider.
- **Ayırır:** Normal günden sapmaları sınıflandırır: yağmur suyu, borulara sızan yeraltı suyu, gece yapılan kaçak deşarj şüphesi.
- **Bildirir:** Belediyeye günlük rapor, halka "bugün denize girilir mi?" bilgisi.

> Bu repo bir **hackathon proje fikri ve tarayıcı simülasyonudur**. Sayıların hepsi simülasyondan gelir, gerçek istasyon ölçümü değildir.

## Demo

`site/index.html` tarayıcıda doğrudan açılır. GitHub Pages açıksa `.github/workflows/pages.yml` `site/` klasörünü yayınlar (Settings → Pages → Source: GitHub Actions).

Aynı sağanaklı gün iki kez oynatılır:

| | Sentinel kapalı | Sentinel açık |
|---|---|---|
| Denize giden ham atıksu | 103 m³ | 0 m³ |
| Taşma süresi | 47 dk | 0 dk |
| Gece kaçak deşarj | fark edilmedi | 5 darbe tespit edildi |
| Yeraltı suyu sızıntısı | fark edilmedi | ~15 m³/saat |

Simülasyon: 200 m³ kuyu, 300 m³/saat pompa, 14:45–17:15 sağanak, 02:00–03:30 kaçak deşarj darbeleri. Daha büyük bir sağanakta (tepe 420 m³/saat ek giriş) taşma 129 m³'ten 14 m³'e düşüyor, sıfırlanmıyor: yöntem taşmayı **azaltır**, her sağanakta tamamen önlemez.

## Nasıl çalışır

Pompa dururken kuyu yalnızca gelen atıksuyla dolar; pompa çalışırken pompa debisi eksi gelen akış kadar boşalır:

```
gelen akış ≈ ΔV / Δt + (pompa çalışıyorsa) Q_pompa
```

Bu akış, öğrenilmiş "normal gün" eğrisiyle (sabah ve akşam zirvesi) karşılaştırılır. Gece boyu süren sabit fazlalık yeraltı suyu sızıntısını, yağmursuz saatlerde kısa ve düzenli darbeler kaçak deşarj şüphesini gösterir.

## Durum ve dürüst notlar

- Yağış tahminine göre istasyon boşaltma ve kuyu seviyesinden akış hesaplama dünyada bilinen yöntemler (ör. Berlin OPTIMA, Grundfos Dynamic Sewer Control, pompa istasyonu debimetre patentleri). Bu proje onları Marmara ve müsilaj sorununa uygulayan bir fikir çalışmasıdır.
- Kaçak deşarjı yalnız akıştan ayırmak kanıtlanmamıştır; ticari sistemler (ör. Kando) su kalitesi sensörü kullanır.
- Gerçek veri yok; pilot için İSKİ gibi bir su idaresiyle çalışmak gerekir.

## Belgeler

- [`docs/Marmara_Sentinel_Proje_Sablonu.pdf`](docs/Marmara_Sentinel_Proje_Sablonu.pdf): hackathon proje şablonu

## Kaynaklar

- [Ensonhaber / AA: Marmara'da müsilajın en büyük nedenlerinden biri arıtılmamış sular](https://www.ensonhaber.com/marmara-denizinde-musilajin-en-buyuk-nedenlerinden-biri-aritilmamis-sular-h1531458)
- [Bianet: TMMOB Çevre Mühendisleri Odası müsilaj raporu](https://bianet.org/haber/deniz-salyasinin-nedeni-kirlilik-ve-sicaklik-244921)
- [Sözcü: Müsilaj bitmedi, ekosistem sinyal veriyor](https://www.sozcu.com.tr/musilaj-bitmedi-ekosistemin-sinyal-veriyor-wp7729395)
- [Fraunhofer FOKUS: OPTIMA, akıllı pompa istasyonu](https://www.fokus.fraunhofer.de/en/sqc/projects/optima.html)
- [Grundfos: Rheinfelden dinamik kanalizasyon kontrolü](https://www.grundfos.com/us/about-us/cases/dynamic-sewer-control-minimising-overflows-in-rheinfelden-switzerland)
- [US5597960A: Pump station flowmeter](https://patents.google.com/patent/US5597960)
