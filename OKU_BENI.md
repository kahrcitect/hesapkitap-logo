# HesapKitap logo kiti · v01 · 28.11.2026

**Fikir:** Göz kırpan bir fiş, ağzı kırmızı bir eksi: hesap sende kaldı. Fiş uygulamanın işini, kırmızı eksi borcu söylüyor; göz kırpması işi kavgadan şakaya çeviriyor. Yazıda `i`'nin noktası da aynı kırmızı eksi.

## Hangisini nerede kullanmalı
- **Uygulama ikonu:** `02_Ikonlar/` (Android, iOS, web hepsi burada; Android için `02_Ikonlar/android/OKU_BENI.txt`)
- **Uygulama içi başlık / açılış ekranı:** `01_Logo/HK_yatay_renkli.svg` (açık zemin) ya da `HK_yatay_ters.svg` (teal zemin)
- **Sunum, Word, sosyal medya:** `03_PNG/`
- **Kurallar:** `HK_Kullanim_Kilavuzu.pdf` (tek sayfa)

## Renkler
Teal `#0F766E` · Borç kırmızısı `#E8003F` · Mürekkep `#101828` · Kâğıt `#FFFFFF`. Uygulamanın mevcut renkleri, ekran görüntüsünden ölçüldü.
Kırmızı yalnız beyaz üstünde (kırmızı/teal kontrastı 1,17:1).

## Yapılan testler
- 16 / 32 / 48 px piksel testi: fiş, iki göz ve kırmızı ağız okunuyor. 32 px ve altı için 3 dişli sade çizim (`favicon.svg`, `HK_ikon_kucuk.svg`).
- Tek renk: yüzün üç parçası da gerçek delik (`fill-rule="evenodd"`), siyah / beyaz / teal baskıda kaybolmuyor.
- `svg_audit`: sembol dosyaları 100/100. Yatay logodaki uyarılar beklenen şeyler: karo üstündeki beyaz fiş bilerek konuldu, nokta sayısı ise yazının harf eğrilerinden geliyor.
- Kontrast (WCAG): beyaz/teal 5,47:1 · kırmızı/beyaz 4,66:1 · mürekkep/beyaz 17,75:1.

## Açık işler
- Efe'nin onayı ve ikonun uygulamaya yerleştirilmesi.
- Marka/mağaza adı araştırması yapılmadı (Play Store / App Store'da aynı ad, Türk Patent kaydı).
- CMYK değerleri Windows RSWOP profiliyle çevrildi (yaklaşık). Pantone seçilmedi; baskı gerekirse matbaada kartelayla eşleştirilmeli.
- İstenirse: yüz ifadeleri seti (ödeşik = gülümseyen, alacaklı, borçlu = göz kırpan) uygulama içi durum ikonları olarak.

Üretim betikleri: `Calisma/kit/kit.py` (`python kit.py --png`), `kilavuz.py`, `sunum/spec.json`.
