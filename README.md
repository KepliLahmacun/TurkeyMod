# Şef'in Yolu — Atatürk Yaşıyor

Türkiye için alternatif tarih modu. 1938'de Atatürk ölmez; cumhuriyet daha sert,
daha otoriter bir yola girer ve dört ayrı geleceğe ayrılır.

* Oyun sürümü: **1.19.\*** (Operation Postern)
* Gerekli DLC: **Battle for the Bosporus** (vanilla Türkiye ağacı ve "Fading Father" zinciri için)
* Dil: içerik Türkçe, `localisation/english` altında (`l_english`)

## Kurulum

1. Mod klasörü hazır: `.../Hearts of Iron IV/mod/TurkeyMod`
2. Launcher'da **Şef'in Yolu** nu etkinleştir (yerel mod olarak görünür).
3. Yeni oyun → Türkiye.

## Akış

### 1. Atatürk'ü kurtar
Vanilla "Fading Father" sağlık krizi 1937-1938'de başlar. Kriz sırasında
**Cenevre Tedavisi** kararı (125 siyasi güç) çıkar. Bu kararı alırsan Atatürk
ölümden döner, `TUR_ataturk_saved` bayrağı set edilir ve odak ağacının altında
**Şef'in Yolu** dalı açılır.

Kararı almazsan vanilla akış işler ve Atatürk ölür; yeni dal kilitli kalır.

### 2. Ortak gövde (4 odak)
Şef'in Dönüşü → Yeni Altı Ok → Şef'in İradesi → Yol Ayrımı

### 3. Dört yol (birbirini dışlar)

| Yol | İçerik | Sonuç |
|---|---|---|
| **Demir Yumruk** | Korporatist meclis, polis devleti, Şef Anayasası | Atatürk `seflc_lik` ideolojisiyle tek adam olur |
| **Kızıl Elma** | Atsız'ı saraya çağır, Turan cemiyetleri, Kızıl Elma Ordusu | **Nihal Atsız** ülke lideri olur (`turanism`) |
| **Kızıl Anadolu** | Halk Cephesi, toprak reformu, Kızıl Ordu | Askeri darbe; **Şefik Hüsnü** lider olur, Atatürk tasfiye |
| **İnönü ile Uzlaşma** | Çok partili hayat, serbest seçim | **İsmet İnönü** cumhurbaşkanı, demokrasiye geçiş |

### 4. Dış politika (4 odak)
Hatay Meselesi → Misak-ı Milli, Boğazların Egemenliği → Mihver veya Müttefik

### 5. Yol olayları
Yol seçildikten sonra ilgili yol bayrağı set edilir ve yola özel bir olay zinciri
tetiklenir (savaş yoksa, 1939-1940 sonrası, tek seferlik):

| Yol | Olay | Karar noktası |
|---|---|---|
| Demir Yumruk | `sefin_yolu.16` — Direnis | Grevleri kır ya da taviz ver |
| Kızıl Elma | `sefin_yolu.17` — Moskova'nın Notası | Turan davasından vazgeçme ya da geri adım at |
| Kızıl Anadolu | `sefin_yolu.18` — Ağa İsyanı | Reformu sürdür ya da ağalarla uzlaş |
| İnönü ile Uzlaşma | `sefin_yolu.19` — İlk Seçim | Seçimleri serbest bırak ya da kontrol et |

### 6. Yol kararları
İlgili odak tamamlandıktan sonra "Şef'in Yolu" kararlar sekmesinde yola özel, tek seferlik bir karar açılır:

| Yol | Karar | Etki |
|---|---|---|
| Demir Yumruk | Muhalefeti Tasfiye Et | Savaş desteği ↑, istikrar ↓, komünist/demokratik popülerlik ↓ |
| Kızıl Elma | Orta Asya'ya Ajitasyon | Savaş desteği ↑, ordu tecrübesi, Kemalist popülerlik ↑ |
| Kızıl Anadolu | Köylüye Toprak Dağıt | İstikrar ↑, komünist popülerlik ↑ |
| İnönü | Muhalefetle Diyalog | İstikrar ↑, demokratik popülerlik ↑ |

## Hızlı test

Oyun içi konsolda:

```
event bftb_turkey.133     # sağlık krizini başlatır (Cenevre Tedavisi kararı çıkar)
```

Kararı aldıktan sonra (veya doğrudan):

```
event sefin_yolu.10       # Atatürk'ü kurtarır, Şef'in Yolu dalını açar
```

Yol olayları ilgili odak tamamlandıktan sonra tetiklenir (1939-1940 sonrası):

| Yol | Gerekli odak |
|---|---|
| Demir Yumruk → Direnis | `TUR_sy_polis_devleti` |
| Kızıl Elma → Moskova'nın Notası | `TUR_sy_turan_cemiyetleri` |
| Kızıl Anadolu → Ağa İsyanı | `TUR_sy_toprak_reformu` |
| İnönü → İlk Seçim | `TUR_sy_serbest_secim` |

## Yeni ideoloji

`kemalism` üst ideolojisi, üç alt akım:

* `seflc_lik` — Şeflik (Demir Yumruk)
* `turanism` — Turancılık (Kızıl Elma)
* `devletcilik` — Devletçilik

## Dosya yapısı

```
common/ideologies/00_ideologies.txt      vanilla + kemalism
common/national_focus/turkey.txt         vanilla ağacı + 27 yeni odak
common/ideas/TUR_sefin_yolu.txt          19 ulusal ruh
common/decisions/sefin_yolu_ataturk.txt  Cenevre Tedavisi (vanilla kategoriye eklenir)
common/decisions/sefin_yolu_decisions.txt
common/decisions/categories/sefin_yolu_categories.txt
events/sefin_yolu.txt                    sefin_yolu.10 - .19
localisation/english/sefin_yolu_l_english.yml
```

## Notlar

* Vanilla Türkiye ağacı **kopyalanıp** genişletildi (aynı dosya yolu vanilla'yı ezer).
  Bu yüzden oyun güncellenince `common/national_focus/turkey.txt` yeniden alınmalı.
* Vanilla kararları/olayları değiştirilmedi; yeni karar mevcut kategoriye eklendi.
* Bayraklar vanilla kozmetik bayrakları kullanır: `TUR_kemalist`, `TUR_democratic`,
  `TUR_communism`; Turan yolu için `TUR_fascism` bayrağı `TUR_turan` adıyla kopyalanmıştır.
