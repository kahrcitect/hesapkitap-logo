# HesapKitap — logo kiti

![HesapKitap](03_PNG/HK_yatay_renkli_2400.png)

Göz kırpan bir fiş, ağzı kırmızı bir eksi: hesap sende kaldı.
Hesap Kitap uygulamasının logo ve ikon dosyaları. Kurallar tek sayfada: [`HK_Kullanim_Kilavuzu.pdf`](HK_Kullanim_Kilavuzu.pdf).

## Uygulamaya ikon koymak

**Android (uyarlanabilir ikon)** — Android Studio → *New → Image Asset*
- Foreground: [`02_Ikonlar/android/HK_android_on_plan.svg`](02_Ikonlar/android/HK_android_on_plan.svg)
- Background: düz renk `#0F766E`
- Monochrome (Android 13 temalı ikon): [`02_Ikonlar/android/HK_android_monokrom.svg`](02_Ikonlar/android/HK_android_monokrom.svg)
- Play Store: [`02_Ikonlar/png/HK_play_store_512.png`](02_Ikonlar/png/HK_play_store_512.png)

**iOS** — App Store / Xcode için [`02_Ikonlar/png/HK_app_store_1024.png`](02_Ikonlar/png/HK_app_store_1024.png) (köşesiz, iOS kendisi yuvarlar).

**Web / PWA** — `02_Ikonlar/web/` içindekileri sitenin köküne koy, `<head>`'e şunu ekle:

```html
<link rel="icon" href="/favicon.ico" sizes="48x48">
<link rel="icon" href="/favicon.svg" type="image/svg+xml">
<link rel="apple-touch-icon" href="/apple-touch-icon.png">
<link rel="manifest" href="/site.webmanifest">
<meta name="theme-color" content="#0F766E">
```

**Uygulama içi başlık / açılış ekranı** — açık zeminde [`01_Logo/HK_yatay_renkli.svg`](01_Logo/HK_yatay_renkli.svg), teal zeminde [`01_Logo/HK_yatay_ters.svg`](01_Logo/HK_yatay_ters.svg).

## Klasörler

| Klasör | İçinde |
|---|---|
| `01_Logo/` | SVG ana dosyalar: sembol, yatay, dikey, yalnız yazı × renkli / ters / siyah / beyaz / teal |
| `02_Ikonlar/` | app ikonu PNG (1024…48 px), App Store, Play Store, Android katmanları, favicon, web manifest |
| `03_PNG/` | saydam PNG'ler (sunum, sosyal medya) |
| `04_Sunum/` | mockup'lı sunum panosu (`HK_sunum.html`, sayfalar PNG) |
| `05_Font/` | Rubik lisansı (SIL OFL 1.1) |

## Renkler

| Ad | HEX | Kullanım |
|---|---|---|
| Teal | `#0F766E` | ana renk, ikon zemini |
| Borç kırmızısı | `#E8003F` | yalnız vurgu: ağız ve i'nin noktası, **hep beyaz üstünde** |
| Mürekkep | `#101828` | yazı |
| Kâğıt | `#FFFFFF` | fiş, zemin |

Kırmızıyı teal üstüne koyma (kontrast 1,17:1, görünmüyor).

## Notlar
- 32 px ve altında sade çizimi kullan: `02_Ikonlar/favicon.svg`, `01_Logo/HK_ikon_kucuk.svg`.
- Logo yazısı Rubik Bold'dan eğriye çevrildi; logoyu klavyeyle yeniden yazma, dosyayı kullan.
- Ayrıntılar: [`OKU_BENI.md`](OKU_BENI.md).
