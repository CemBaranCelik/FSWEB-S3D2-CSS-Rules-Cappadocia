# Gün Projesi: CSS Rules Kapadokya

## Proje Tanımı

Kapadokya temalı bir web sitesinin birebir kopyasını oluşturmanız isteniyor. Size verilen [ekran görüntüsünü](https://materials.cdn.workintech.com.tr/projects/fullstack/css-rules-cappadocia/design/screenshot.jpg) referans alarak, HTML ve CSS kullanarak aynı tasarımı yapmanız gerekiyor.

## Teknik Gereksinimler

**1. Dosya Yapısı:**

- [Referans görseli](https://materials.cdn.workintech.com.tr/projects/fullstack/css-rules-cappadocia/design/screenshot.jpg)
- Proje görselleri:
  - [header_img.jpg](https://materials.cdn.workintech.com.tr/projects/fullstack/css-rules-cappadocia/assets/header_img.jpg)
  - [footer_img.jpg](https://materials.cdn.workintech.com.tr/projects/fullstack/css-rules-cappadocia/assets/footer_img.jpg)
  - [hot-air-balloon.svg](https://materials.cdn.workintech.com.tr/projects/fullstack/css-rules-cappadocia/assets/hot-air-balloon.svg)
  - [atv.svg](https://materials.cdn.workintech.com.tr/projects/fullstack/css-rules-cappadocia/assets/atv.svg)
- index.html (HTML dosyası)
- index.css (CSS dosyası)

**2. Yapılacaklar:**

- HTML yapısını oluştur
  - Header (üst kısım)
  - Ana içerik
  - Görsel galerisi
  - Footer (alt kısım)
- CSS stillerini uygula
- Görselleri doğru konumlandır
- Renk ve tipografiyi tasarıma uygun ayarla

## Kontrol Listesi

- [ ] Tasarım görseli incelendi mi?
- [ ] HTML yapısı oluşturuldu mu?
- [ ] Tüm görseller assets/ klasöründen doğru şekilde çağrıldı mı?
- [ ] CSS özellikleri uygulandı mı?
  - Renkler
  - Yazı tipleri
  - Boşluklar
  - Hizalamalar
- [ ] Tasarımla birebir uyumlu mu?
- [ ] Farklı ekranlarda test edildi mi?

## İpuçları

**1. HTML/CSS Kaynakları:**

- MDN Web Docs (developer.mozilla.org)
- W3Schools (w3schools.com)
- CSS-Tricks (css-tricks.com)

**2. Önemli CSS Özellikleri:**

```css
/* Sık kullanacağın özellikler */
.element {
  display: flex;
  margin: 20px;
  padding: 10px;
  background-color: #color;
  font-family: 'font-name';
}
```

**3. Adım Adım İlerleme:**

- Önce sayfanın iskeletini oluştur
- Sonra bölüm bölüm CSS uygula
- Her bölümü bitirdikçe tasarımla karşılaştır
- Responsive tasarım için media query'leri en son ekle

**4. Takıldığında:**

- Browser'ın geliştirici araçlarını kullan (F12)
- Renk seçimi için ColorZilla eklentisini kullanabilirsin
- Ölçüler için PerfectPixel eklentisini deneyebilirsin
- Yazı tiplerini WhatFont eklentisi ile belirleyebilirsin

**NOT:** Projeyi bölümlere ayırarak çalışman, hata yapma riskini azaltır ve düzeltmeleri kolaylaştırır. Her bölümü bitirdikten sonra mutlaka kontrol listesinden işaretle ve tasarımla karşılaştır.

## Önemli Notlar

- Proje dizinindeki `user.json` dosyasını bulun ve `user_id` alanını NextGen proje ekranında görünen kendi `user_id` değeriniz ile güncelleyin.
- Geliştirme sırasında testleri izlemek için `npm test` komutunu kullanın.
- Testleri çalıştırıp skoru NextGen'e kaydetmek için `npm run sendresults` komutunu kullanın.
