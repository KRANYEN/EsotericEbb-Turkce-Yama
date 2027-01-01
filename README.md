# Esoteric Ebb — Türkçe Yama (Topluluk Çevirisi)

![Esoteric Ebb Türkçe Yama](docs/kapak.jpg)

Esoteric Ebb için **ücretsiz ve resmî olmayan** Türkçe hayran çevirisi. Diyaloglar, anlatı, görevler, eşyalar, büyüler, yetenekler, sözlükçe ve arayüz Türkçedir. Oyunun 1.3 sürümüyle gelen yerel dil sistemini kullanır; oyunun hiçbir dosyasını değiştirmez.

> Unofficial, free Turkish fan translation for Esoteric Ebb (1.3 localization beta). English summary at the bottom.

**Güncel sürüm:** v1.1 · [İndir (Releases)](../../releases/latest)

<p align="center">
  <img src="docs/gorseller/04-Bayan-Nearly-Siir.jpg" width="49%" alt="Bayan Nearly'nin şiiri">
  <img src="docs/gorseller/08-Gorevler-Tolstad-Ejderhasi.jpg" width="49%" alt="Görev günlüğü">
</p>

| | |
|---|---|
| Uyumlu oyun sürümü | Steam, **1.3 "localization" beta dalı** (v1.3.8l, yapı: 27816357) |
| Kapsam | Oyunun tamamı (~82.000 metin girdisi); yalnızca özel adlar ve kaynakta zaten yabancı dilde olan satırlar özgün bırakıldı |
| Steam Deck | Test edildi, sorunsuz çalışıyor |
| Normal sürüm / 1.2.x | Çalışmaz |

## Kurulum

1. **Beta dalını seçin:** Steam Kütüphanesi → Esoteric Ebb'e sağ tık → Özellikler → Beta Sürümleri → `localization`.
2. [Releases](../../releases/latest) sayfasından `EsotericEbb-Turkce-Yama-v1.1.zip` dosyasını indirin.
3. Arşivdeki `Turkish` klasörünü şuraya kopyalayın:
   ```
   ...\Steam\steamapps\common\Esoteric Ebb\Esoteric Ebb_Data\StreamingAssets\Localization\
   ```
   Klasörü bulmak için: Steam → Esoteric Ebb'e sağ tık → Yönet → Yerel dosyalara göz at.
   `Turkish` klasörü `Official` ve `Template` klasörlerinin **yanında** durmalı.
4. Oyunda: **Seçenekler → Dil → Türkçe** (ilk açılışta menü İngilizcedir: **Options → Language**; V / B tuşlarıyla da değiştirilebilir).

**Steam Deck:** Masaüstü Modu'nda aynı klasöre kopyalayın. Dahili depolamada yol şudur:
`/home/deck/.local/share/Steam/steamapps/common/Esoteric Ebb/Esoteric Ebb_Data/StreamingAssets/Localization/`
`.local` gizli bir klasördür; Dolphin'de Ctrl+H ile görünür. Klasör adı tam olarak `Turkish` olmalı. Ayrıntılar arşivdeki `BENIOKU.txt` dosyasında.

**Steam Deck'te büyük harfli yazılar noktasızsa ("HERHANGI BIR DÜĞMEYE BAS", "DIL", "METIN"):** Oyun büyük harfe çevirirken sistemin bölge ayarını kullanır; SteamOS'un dili ise genellikle İngilizcedir. Steam → Esoteric Ebb → Özellikler → Genel → Başlatma Seçenekleri'ne şunu yazın:

```
HOST_LC_ALL=tr_TR.UTF-8 %command%
```

Geri almak için satırı silin.

## Kaldırma ve güncelleme

- **Kaldırma:** `Localization` klasöründeki `Turkish` klasörünü silin.
- **Güncelleme:** Eski `Turkish` klasörünü silip yenisini kopyalayın.
- Oyun güncellenip yeni metin eklerse, yama güncellenene kadar o satırlar İngilizce görünür.

## Bilinen durumlar

- Karakter ve yer adları, kaynakta zaten başka dilde olan satırlar ve bazı kısa ünlemler bilinçli olarak özgün bırakıldı.
- Eski (1.2) kayıtlarda görev ekranındaki tarih İngilizce görünebilir ("1st Day, 8h…"). Bu metin kayıt dosyasında saklı olduğu için yama değiştiremez. 1.3'te oluşan görev güncellemeleri Türkçe görünür ("1. Gün, 11:26").
- Seçenekler'de "Aydınlık Mod" açılıp kapatıldığında sağdaki örnek kutular İngilizce görünebilir. Bu, oyunun kendi davranışıdır; menüyü kapatıp açmak düzeltir.

## Çeviri süreci (şeffaflık notu)

Bu çeviri **yapay zekâ destekli** bir süreçle hazırlandı ve insan gözetiminde yönetildi:

- **Çeviri:** Metnin tamamı büyük dil modelleriyle çevrildi. Önce terim sözlüğü (700'ü aşkın oyun terimi), karakter ses profilleri ve sen/siz hitap kuralları oluşturuldu.
- **Edebî redaksiyon:** Oyuncuya dönük metnin tamamı (yaklaşık 80.000 satır) İngilizceyle satır satır karşılaştırıldı; yaklaşık 8.200 satır düzeltildi, doğru satırlara dokunulmadı.
- **Kalite denetimi:** Her diyalog düzeltmesi bağımsız bir ikinci denetimden geçti. Biçim etiketleri, oyun değişkenleri, sayılar, zar değerleri ve terim tutarlılığı otomatik olarak doğrulandı.
- **Oyun içi test:** Menüler, envanter, karakter sayfası, büyü kitabı, görev ekranı, diyaloglar ve zar sonuçları Windows'ta ve Steam Deck'te kontrol edildi.

Oyun baştan sona insan tarafından oynanarak test edilmedi. Hata görürseniz lütfen bildirin.

## Hata bildirimi

[Issues → New issue → "Çeviri hatası"](../../issues/new/choose) formunu kullanın. Ekran görüntüsü, sahne ve konuşan karakter bilgisi düzeltmeyi çok hızlandırır.

## Ekran görüntüleri

Bütün görüntüler oyun içinden, Türkçe yama ile alınmıştır.

| | |
|---|---|
| ![Bayan Nearly'nin şiiri](docs/gorseller/04-Bayan-Nearly-Siir.jpg)<br>**Şiirler de Türkçede şiir** | ![Thalassos](docs/gorseller/01-Thalassos.jpg)<br>**Karakter sesleri korunarak çevrilen diyaloglar** |
| ![Arn](docs/gorseller/02-Arn.jpg)<br>**Yan karakterler ve görev diyalogları** | ![Viira](docs/gorseller/03-Viira-Ezoterik.jpg)<br>**Tutarlı terim sözlüğü** |
| ![Snell](docs/gorseller/05-Snell.jpg)<br>**Yol arkadaşlarının kendine özgü dili** | ![Yara İyileştirme](docs/gorseller/06-Yara-Iyilestirme.jpg)<br>**Büyüler ve oyun mekanikleri** |
| ![Envanter](docs/gorseller/07-Envanter-Jor-Kirigi.jpg)<br>**Eşyalar ve karakter sayfası** | ![Görevler](docs/gorseller/08-Gorevler-Tolstad-Ejderhasi.jpg)<br>**Görev günlüğü** |

## Depo içeriği

- `Turkish/`: oyunun okuduğu 12 CSV dosyası (yalnızca anahtar ve Türkçe sütun; oyunun İngilizce metni yoktur)
- `docs/`: kapak ve ekran görüntüleri
- `CHANGELOG.md`: sürüm notları

## Telif ve lisans

Esoteric Ebb ve tüm içeriği geliştiricisine aittir. Bu proje resmî değildir ve geliştiriciyle bağlantılı değildir. Ayrıntılar için [LICENSE.md](LICENSE.md) dosyasına bakın.

---

### English summary

Unofficial, free Turkish fan translation for **Esoteric Ebb**, built for the 1.3 **localization beta** (Steam beta branch `localization`, v1.3.8l, build 27816357). Copy the `Turkish` folder into `Esoteric Ebb_Data/StreamingAssets/Localization/` and select *Türkçe* in Options → Language. No game files are modified or included. Tested on Windows and Steam Deck.

Translated with AI assistance, followed by a full line-by-line literary edit against the English source, independent review of every dialogue edit, and automated checks for tags, variables, numbers and terminology. Not playtested end to end — bug reports are welcome via Issues.
