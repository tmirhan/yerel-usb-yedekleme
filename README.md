# Yerel USB Yedekleme

Bilgisayarınızdaki bir klasör ile USB bellekteki yedek klasörü karşılaştıran, **tamamen yerel çalışan** tek dosyalık bir araç. Hangi dosyanın güncel, değişmiş, USB'de olmadığı veya USB'de fazladan olduğunu gösterir.

> **Bu bir yedekleme veya senkronizasyon aracı değildir.** Hiçbir dosyayı kopyalamaz, silmez, taşımaz, yeniden adlandırmaz veya içeriğini değiştirmez. Yalnızca durum raporu üretir.

---

## Neden?

Zamanla USB belleğe elle yedek alan herkesin yaşadığı sorun: "Hangi dosyalar zaten USB'de? Hangileri bilgisayarda değişti? USB'de olup bilgisayarda artık olmayan ne var?" Bu araç bu soruları saniyeler içinde yanıtlar.

## Neler gösterir?

Her dosya için dört durumdan biri:

| Durum | Anlamı |
|---|---|
| **Güncel** | İki tarafta da var, içerik aynı |
| **Değişmiş** | İki tarafta da var, içerik farklı |
| **USB'de yok** | Bilgisayarda var, USB'de kopyası yok |
| **USB'de fazladan** | USB'de var, bilgisayarda artık yok |

Ek olarak okunamayan veya tarama sırasında değişen dosyalar **Hata** olarak işaretlenir.

## Özellikler

- **SHA-256 ile içerik karşılaştırması** — sadece isim veya boyut benzerliğine bakmaz, dosyanın içeriğini doğrular.
- **Alt klasör desteği** — iç içe klasörler korunur, aynı isimli dosyalar farklı yollarda birbirine karışmaz.
- **Türkçe karakter uyumu** — dosya ve klasör adlarında Türkçe karakterler sorun çıkarmaz.
- **Büyük dosya desteği** — 64 MB üzeri dosyalar parça parça (streaming) işlenir; belleği şişirmez.
- **İlerleme ve iptal** — tarama sırasında ilerleme gösterilir, istediğiniz an iptal edebilirsiniz.
- **Filtre ve arama** — duruma göre filtreleyin, dosya adı/yolu ile arayın, sütunlara göre sıralayın.
- **CSV raporu** — Türkçe Excel ile uyumlu, noktalı virgülle ayrılmış UTF-8 rapor.
- **Sıfır bağımlılık** — internet, CDN, harici kütüphane yok. Tek `index.html` dosyası.
- **Açık ve koyu tema** — sistem tercihine göre otomatik uyum sağlar.
- **Hızlı Mod** — 100 GB üzeri devasa klasörlerde sadece boyut ve tarih kontrolü yaparak saniyeler içinde sonuç verir.
- **Yüksek Performans** — Derin tarama (SHA-256) modunda 8 eşzamanlı okuma ile disk hızını maksimize eder.

## Gizlilik ve güvenlik

- Tarayıcı dışına **hiçbir veri çıkmaz**. Ağ bağlantısı kurulmaz.
- Telemetri, analiz, harici API yok.
- Klasörlere yalnızca **okuma** izni istenir (`mode: 'read'`).
- Kodda dosya yazma, silme veya taşıma çağrısı **bulunmaz** (`createWritable` yok).

## Tarayıcı desteği

[File System Access API](https://developer.mozilla.org/en-US/docs/Web/API/File_System_Access_API) gerektirir:

- ✅ **Google Chrome** (86+)
- ✅ **Microsoft Edge** (86+)
- ❌ Firefox, Safari (bu tarayıcılar henüz API'yi desteklemiyor)

## Kullanım

1. Depoyu indirin veya `index.html` dosyasını bilgisayarınıza kaydedin.
2. Dosyayı **Chrome veya Edge** ile açın.
3. **Kaynak klasörü seç** → bilgisayarınızdaki klasör.
4. **USB yedek klasörünü seç** → USB bellekteki yedek klasör.
5. **Karşılaştırmayı başlat**.
6. Sonuçları inceleyin. İsterseniz **Raporu CSV indir** ile dışa aktarın.
7. Dosyaları USB'ye elle siz kopyalayın — uygulama bunu yapmaz.

## Lisans

[MIT](LICENSE)
