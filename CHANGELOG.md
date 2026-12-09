# Değişiklik günlüğü

## v2.4 · Aralık 2026

Yenilikler
- **Güzellik dökümü:** Üst çubukta Güzellik değerine dokununca (ya da Enter) çeşit / uyum / simetri / süs puanlarını, sonraki yıldıza kalan puanı ve en zayıf parça için ipucunu gösteren kart açılır. Puan hesabı değişmez.
- **Bazarda fiyat yönü:** Piyasa listesinde her çeşidin yanında önceki güne göre ▲ / ▼ / – görünür (eski kayıtlarda ilk gün sonuna kadar gizli). Çılgınlığın ne zaman çökeceği gösterilmez.
- **Kalıcı don rozeti:** Don uyarısının ertesi günü ekranda ❄ rozeti kalır; bildirimi kaçıran oyuncu da genç soğanlarını koruyabilir.

Değişmeyenler: oyun dengesi, puanlama, simülasyon zarları (`rnd`), melezleme/fiyat olasılıkları ve mevcut localStorage anahtarları. Fiyat yönü için kayda yalnızca `mprev` yan alanı eklenir (zar kullanmaz).

## v2.3 · Aralık 2026

Yenilikler
- **Bahçıvan Defteri:** 11 başarım (ilk hasat, 100 lale, ilk melez, 25 melez, 10/20 çeşit, nadir lale, 50 çiçek satışı, 3 yıldız, Sultan’ın şenliği, günün bahçesi) ve yaşam boyu istatistikler. “Yenilikler” penceresinde listelenir, ana menüde 🏅 sayacı görünür. Kayıt anahtarı `arena.lale-bahcesi.ach`; oyun kaydına dokunmaz.
- **Kutlama kartı:** Yeni çeşit keşfinde ve başarım açılınca ekranda kart, melodi ve (açıksa) titreşim; hareketi azalt açıkken yaprak/ölçek animasyonu kapanır.
- **Hasat kombosu:** 2,2 sn içinde art arda hasatta nota gamda yükselir; 3, 6, 10, 15, 25. hasatta “Kombo ×N” bildirimi çıkar.

Değişmeyenler: oyun dengesi, puanlama, simülasyon zarları (`rnd`), bulmaca/melezleme olasılıkları ve mevcut localStorage anahtarları. `?auto`, `?sim` ve sessiz kipte yeni kayıt/efekt yok.

## v2.2 · Aralık 2026

Yenilikler
- **Mobil kamera ve yakınlaştırma:** Dikey telefon ekranlarında pinch-to-zoom ile yakınlaştırma serbest bırakıldı; iki parmakla döndürme jesti, fare sağ tuşla sürükleyerek döndürme ve ekranda ↺/↻ kamera döndürme düğmeleri eklendi.
- **Katalog filtreleri:** Katalog ekranına Tümü / Keşfedilen / Kilitli / Nadir filtreleri eklendi.
- **Bazar iyileştirmeleri:** Kesik çiçekler çeşide göre tek tek de satılabiliyor; birden fazla bulunan soğanlar için tek tıkla toplu satış düğmesi eklendi.
- **Ana menü hızlı kontrolleri:** Ana menüye hızlı ses ve dil (TR/EN) düğmeleri eklendi; yatay telefon ekranları için kompakt düzen eklendi.

Düzeltmeler
- Sonsuz bahçe moduna geçildiğinde gün sayacı sıfırlanmıyordu (31/30 görünüp hemen yeni şenlik açıyordu); artık 1. günden başlıyor.
- Melez çeşit adları artık renk, şekil ve desen ayrımıyla benzersiz gösteriliyor; paketten gelen bir çeşidin sonradan melezlenince adının değişmesi giderildi.
- Katalogda kilitli nadir lale silüetlerinin üzerine gelindiğinde gizli çeşidin adı artık sızmıyor.
- 4. mevsim şenliğindeki ileri düğmesi “Yıldız” yerine “Sonuçlar” (EN: “Results”) olarak düzeltildi.
- Portal derlemelerinde “Başka oyun” ve “Diğer oyunlar” çapraz tanıtım bağlantıları gizleniyor.
- `?auto` / sessiz çalışma kipinde yerel kayıt (`save`), en iyi skor (`best`) ve şenlik defteri (`ledger`) artık ezilmiyor.
- Teras yeniden kurulurken oluşan GPU geometri sızıntısı giderildi; sessizken Web Audio nota üretimi durduruldu; parsel paneli kaydırma/odak sıfırlanması ve araç çubuğu yeniden çizimi düzeltildi; kayıt verisinden DOM’a yazılan skor/defter alanları güvenli biçimde doğrulanıyor.

Değişmeyenler: oyun dengesi, puanlama, bulmaca/melezleme olasılıkları ve mevcut localStorage anahtarları.

## v2.1 · Kasım 2026

Yenilikler
- **Şenlik defteri:** Bitirdiğiniz oyunların en iyi 5 skoru (puan, yıldız, çeşit sayısı, tarih) bu cihazda saklanır. Kayıt anahtarı `arena.lale-bahcesi.ledger`; mevcut kayıtlar ve en iyi skor etkilenmez.
- **Sürüm etiketi ve Yenilikler penceresi:** Ana menüde “v2.1 · Kasım 2026 · Yenilikler” düğmesi; pencerede defter ve bu güncellemenin maddeleri (Türkçe ve İngilizce).
- **Diğer oyunlar:** Ana menüye oyun merkezine (https://furkiozknn.github.io/) giden bağlantı eklendi.

Düzeltmeler
- Yeni bir şenlik rekoru, kayıtlı en yüksek çeşit sayısını siliyordu; artık korunuyor.
- Alt satırdaki “furkiozknn.github.io” bağlantısı GitHub profiline gidiyordu; artık oyun merkezine gidiyor.
- Sayfa açıklaması (description ve Open Graph) Türkçe arayüzle uyumlu hale getirildi.

Değişmeyenler: oyun adresi, dosya yolları, mevcut localStorage anahtarları (`settings`, `save`, `best`) ve oynanış.

## v2.0.0

Önceki sürüm (arena-core v2, günlük meydan okuma, erişilebilirlik paneli, portal uyumu). Ayrıntı için git geçmişine bakın.
