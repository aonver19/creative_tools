# Organik pazarlama ve yaratıcı üretim

**28 Aralık 2026** · 7 kaynak · [15 araçlık katalog](./README.md) · [Filtrelenebilir CSV](./repositories.csv)

**Ana çıkarımım** — İzleyicinin ürünü hangi anda istemeye başladığını bul. Aynı görüntüyle iki farklı açılış dene. Daha çok kişiye ulaşan paylaşım ile daha çok kişiyi ürünü denemeye yönelten paylaşımı ayrı ayrı belirle. Seri üretime, ikinci sonucu tekrarlayabildiğinde geç.

[Kaynaklar](#kaynaklar) · [Benim çıkarımlarım](#dersler) · [Araç seçimi](#araclar) · [İlk deney](#deney) · [Ölçüm ve karar](#olcum)

<a id="kaynaklar"></a>

## 1. Bağlantılar ve okuma notları

| Kaynak | Ne öğrendik? | Nasıl kullanılır? |
|---|---|---|
| [ChatGPT paylaşımı](https://chatgpt.com/share/6b2aca71-80b8-83eb-a58d-356a40285b09) | Pazarlama üzerine paylaşılan ilk konuşma. İçerik ayrıca doğrulanamadı. | Başlangıç referansı olarak saklandı. |
| [Pedro Pérez · Organik uygulama pazarlaması](https://x.com/perezhatesai/status/2135359767216337176) | Aynı kampanyada en çok izlenen içerik ile en fazla indirme getirdiği tahmin edilen içerik farklıydı. | Başarılı örnekleri açılış, izleyicinin sorunu, ürünün göründüğü an ve sonuç bakımından karşılaştır. |
| [Carrera · 15 yaratıcı araç](https://x.com/0xcarrera/status/2137298976101552424) | Ekran kaydı, videoyu kodla üretme, etkileşimli reklam ve sayfa tasarımı ayrı ihtiyaçlar. | Önce hangi çıktıyı üretmek istediğine karar ver. Aşağıdaki tablodan yalnızca o işe yarayan araçları seç. |
| [Egor · TikTok’ta iki görsellik anlatım](https://x.com/hookmatters/status/2136858808030765206) | İlk görsel merak uyandırıyor. İkinci görsel sorunun karşılığını, ürün adını ve sonraki adımı bir araya getiriyor. | Düşük takipçili hesaplarda sıra dışı performans gösteren örnekleri incele. Başlık, görsel ve ürün bilgisi ayrı ayrı değiştirilebilsin. |
| [Atakan · Explainer Video](https://x.com/atakantech/status/2137481184187703400) | Kodla tanımlanan sahneler aynı görsel düzeni koruyarak değiştirilebiliyor. Yatay ve dikey sürümler üretilebiliyor. | Bir ürün özelliğini ya da süreci kısa bir animasyonla anlat. Önce tek sahneyi iki ekran oranında kontrol et. |
| [Vlad · İçerikler nasıl yayılıyor?](https://x.com/vladsvitanko/status/2137172933818876190) | Sekiz sayfalık rehber, ilk kareyi anlaşılır kılmayı, kaydetme veya paylaşma nedeni sunmayı ve yakın ilgi alanlarına ulaşmayı öneriyor. | Kısa bir rehber, tartışılabilir bir tasarım kararı ve ilk elden bir deneyi dönüşümlü paylaş. Sayısal eşikleri test edilecek varsayım olarak tut. |
| [Alperen Dalkılıç · 27 Aralık gönderisi](https://x.com/dalkilic_alper/status/2137222604985360793) | **İnceleme bekliyor.** Gönderinin içeriği doğrulanamadı. | Metin veya ekran görüntüsü elde edilince bu satıra bulguyu ve dayanağını ekle. |

### İddialar ne kadar güçlü?

- **Pérez’in karşılaştırması.** Yazar ilk paylaşım için 1.740.581 görüntülenme ve yaklaşık 91 indirme, ikincisi için 236.952 görüntülenme ve yaklaşık 107 indirme bildiriyor. Bu, 1.000 görüntülenmede sırasıyla yaklaşık **0,052 ve 0,452 indirme** demek. İkinci paylaşımın tahmini indirme oranı ilkinin 8,6 katı. Ancak indirmeleri uygulama trafiğindeki saatlik artışlardan tahmin etmiş. Hangi gönderinin hangi indirmeyi getirdiğini kesin olarak bilmiyoruz. [Kaynak](https://x.com/perezhatesai/status/2135359767216337176)
- **Egor’un sonuçları.** Başlıktaki 50 milyonun üzerindeki görüntülenme toplamı ile tek bir hesabın 30 günlük 11,4 milyon görüntülenmesi farklı kapsamları anlatıyor. Yazar bu dönem için 60 binin üzerinde indirme bildiriyor. Ekran görüntüsü izlenme sayılarını gösteriyor. İndirmelerin hangi paylaşımdan geldiği belirsiz. Bu örnekten yeni bir uygulamanın indirme tahminini çıkarmam. [Kaynak](https://x.com/hookmatters/status/2136858808030765206)
- **Vlad’ın algoritma yorumları.** [X’in teknik açıklamasında](https://github.com/xai-org/x-algorithm/blob/303c941ad2758d42e51c1224782d25782e9dcdb6/README.md) ve [puanlama kodunda](https://github.com/xai-org/x-algorithm/blob/303c941ad2758d42e51c1224782d25782e9dcdb6/xai-value-model/scoring.rs) yanıt, özel mesajla paylaşım, içerikte geçirilen süre ve olumsuz geri bildirim gibi sinyaller var. Ağırlıklar, izleyici bazında tahmin edilen davranışlara uygulanıyor. Bir sessize almanın kaç beğeniyi sildiği şeklinde bir hesap yapılamaz. İncelenen kodda yer imleri için ayrı bir puanlama terimi bulamadım. İlk 30–90 dakika ve %1 kaydetme oranı için de evrensel bir başarı eşiği doğrulanmıyor.
- **Platformlar arası fark.** [YouTube Shorts’un açıklaması](https://support.google.com/youtube/answer/11914225?co=YOUTUBE._YTVideoType%3Dshorts&hl=en) izlemeyi seçenlerin oranını, ortalama izlenme süresini ve videonun ortalama yüzde kaçının izlendiğini öne çıkarıyor. Bu nedenle içerikleri önce aynı platform ve format içinde karşılaştırırım.

<a id="dersler"></a>

## 2. Kaynakları birlikte okuyunca çıkardığım dersler

### İzleyicinin kendi hayatından bir anla başla

Bir odaklanma uygulaması için “Yeni ada düzenleme özelliği geldi” mevcut kullanıcıya anlamlı gelebilir. Uygulamayı hiç tanımayan bir öğrenciye ise “25 dakika çalıştın. Molanı nerede geçirmek isterdin?” diye sorarım. İlk görselde bu seçimi anlaşılır kılar, ikincide iki gerçek düzeni gösteririm. Böylece çalışma alışkanlığı ve sakin oyunlar aynı hikâyede buluşur.

### İçeriğin uzunluğunu izleyicinin yapacağı işe göre seç

Egor’un iki kartı ile Vlad’ın sekiz sayfası farklı amaçlara hizmet ediyor. İki ortam arasından seçim yapmak için iki kart yeterli. Ertesi gün uygulanacak bir çalışma planı için adımların tamamını içeren bir rehber daha kullanışlı olabilir. İlkinde kaç kişinin seçim yapıp ürünü merak ettiğini, ikincisinde kaç kişinin rehberi saklayıp sonraki adıma geçtiğini izlerim.

### Başarılı bir biçimi tekrar ederken neden çalıştığını da test et

Bir gönderi başarılı olduğunda üç yeni içerik hazırlarım. İkisinde aynı anlatım sırasını koruyup birinde açılışı, diğerinde örneği değiştiririm. Üçüncüde farklı bir fikir denerim. Aynı şablonun başarısı birkaç paylaşım boyunca geriliyorsa yeni bir görsel düzen veya anlatım biçimi denerim. Küçük bir hesapta izlenme sayısı takipçi sayısını çok aşmışsa gönderiyi örneklerime eklerim. Ardından aynı hesabın diğer paylaşımlarına bakarım. Bir kez çok izlenen biçimin başka konularda da çalışıp çalışmadığını böyle sınarım.

### Üretimde otomasyonu nereye koyarım?

Önce hedef kitlenin gerçek yorumlarından beşini okuyup hangi sorunu hangi kelimelerle anlattıklarını çıkarırım. Sonra tek bir taslak üzerinde başlık, görsel ve çağrı için değiştirilebilir alanlar tanımlarım. Böylece bütün görselleri yeniden tasarlamadan tek bir değişkeni sınayabilirim. Yayından önce telefonda okunabilirliği, anlatımdaki doğruluğu ve “Bunu kime, neden gönderirdim?” sorusunu kontrol ederim.

### Her paylaşımın ayrı bir işi olsun

| Amaç | İçerik örneği | İzlenecek sonuç |
|---|---|---|
| Keşfedilmek | Aynı çiftliğin yağmurlu ve güneşli iki görünümünü karşılaştır. | 1.000 görüntülenme başına paylaşım ve profil ziyareti |
| Kaydedilmek | Bir sınav akşamına sığan üç odak seansını ve molaları göster. | 1.000 görüntülenme başına kaydetme |
| Güven kazanmak | Aynı sahnenin iki tasarımını göster. Küçük ekranda hangisinin daha okunaklı olduğunu açıkla. | Gerekçeli yorumlar ve takipler |
| Ürüne yönlendirmek | Gerçek ekran kaydında tek bir işlemi baştan sona tamamla. Ürün adını sonuçla birlikte göster. | Bekleme listesi kaydı, ilk oturum veya sipariş |

**Başka projelere uyarlama.** Bir gıda markası için gerçek hasat görüntüsüyle başlayıp “Bu avokado bugün mü yenir, hafta sonu mu?” sorusunu yanıtlarım. Kaydetmeye ek olarak fiyat veya teslimat soran farklı kişi sayısını izlerim. Bir hikâye kanalında aynı anlatı için iki açılış karesi denerim. İzleyicilerin hangi açılıştan sonra hikâyeyi daha uzun süre izlediğini karşılaştırırım.

<a id="araclar"></a>

## 3. Üretim aracını seçme

Carrera’nın 15 projesi aşağıda yaptıkları işe göre gruplandı. Sürüm, lisans ve doğrudan indirme bağlantıları için [araç kataloğuna](./README.md) bak.

| İhtiyaç | Araçlar | Seçim gerekçesi |
|---|---|---|
| Ürün demosu ve seri video | [OpenScreen](https://github.com/getopenscreen/openscreen) · [HyperFrames](https://github.com/heygen-com/hyperframes) · [Remotion](https://github.com/remotion-dev/remotion) | Gerçek ekranı kaydet. Başlıkları ve altyazıyı değiştir. Çok sayıda dil veya ürün sürümü gerektiğinde veriden video üreten bir şablona geç. |
| Lansman ve görsel planlama | [Open Design](https://github.com/nexu-io/open-design) · [huashu-motion](https://github.com/alchaincyf/huashu-motion) | Sahne sırasını planla, taslakları karşılaştır ve düzeltmeyi ilgili kare üzerinde tarif et. |
| Üç boyutlu ürün ve karakter | [Three.js](https://github.com/mrdoob/three.js) · [MCP for Blender](https://github.com/ahujasid/mcp-for-blender) · [Humanoit](https://github.com/azakhary/humanoit) | Web sahnesi, Blender içinde tekrarlı işler ve karakter düzenleme için uygun aracı seç. |
| Etkileşimli anlatım | [OpenGame](https://github.com/nexu-io/opengame) · [Teardown](https://github.com/elvarofficial/teardown) | İzleyicinin bir seçimi deneyebileceği kısa reklam ya da bir mekanizmayı parçalarına ayıran açıklama hazırla. |
| Çizim ve hareket | [anidoodle](https://github.com/alexgreensh/anidoodle) · [Motion Design Skill](https://github.com/LottieFiles/motion-design-skill) · [Kubai Icons](https://github.com/kubai087/kubai-icons) | Çizim katmanı hazırla, hareket sırasını belirle, küçük boyutta okunabilen simgeler kullan. |
| Tanıtım sayfası | [Hallmark](https://github.com/Nutlope/hallmark) · [Impeccable](https://github.com/pbakaus/impeccable) | Sayfanın tasarımını kur. Sonra telefonda başlık, kontrast ve ana işlemin bulunabilirliğini denetle. |

**Lisans kontrolü.** [Remotion](https://www.remotion.dev/docs/license) için ekip büyüklüğü ve kullanılan sürüm, [Kubai Icons](https://github.com/kubai087/kubai-icons/blob/ec00ddb9570357c8dc6e28df3feccf4dc2569882/LICENSING.md) için kullanılan paket önem taşıyor. Üretime başlamadan önce yazılımın, örnek varlıkların ve harici hizmetlerin koşullarını ayrı ayrı kontrol et.

### Ek araç · [Explainer Video](https://github.com/doorlessai/explainer-video)

[Stil kataloğunda](https://github.com/doorlessai/explainer-video/blob/342e7a0d4ec2924d45d6bac742a09133706b5198/styles/INDEX.md) 133 şablon var. [Canlı galeriden](https://doorlessai.github.io/explainer-video/) bir görsel yön seçilebilir. Telefon içindeki uygulama tanıtımı için [mobil ürün demosu](https://github.com/doorlessai/explainer-video/blob/342e7a0d4ec2924d45d6bac742a09133706b5198/styles/iphone-spatial-reel/STYLE.md), Blender’dan gelen animasyonlu bir nesne için [GLB sahnesi](https://github.com/doorlessai/explainer-video/blob/342e7a0d4ec2924d45d6bac742a09133706b5198/styles/glb-3d-showcase/STYLE.md) iyi birer başlangıç.

- **İlk deneme.** 10 saniyelik bir sahneyi hem 16:9 hem 9:16 üret. Telefonda altyazıların ve ürünün aynı anda okunup okunmadığını kontrol et.
- **Maliyet.** Görüntüler yerel olarak kodla çizilebiliyor. [Kurulum ve üretim akışı](https://github.com/doorlessai/explainer-video/blob/342e7a0d4ec2924d45d6bac742a09133706b5198/skills/explainer-video/SKILL.md) yerel bağımlılıklar gerektiriyor. Kodlama aracının kotası ve işlem süresi de üretim maliyetine giriyor.
- **Ses.** [Seslendirme betiği](https://github.com/doorlessai/explainer-video/blob/342e7a0d4ec2924d45d6bac742a09133706b5198/core/audio/tts_align.py) özel ses adı kabul ediyor. Türkçe için `--voice tr-TR-EmelNeural` denenebilir. Varsayılan [edge-tts](https://github.com/rany2/edge-tts) hizmeti çevrimiçi çalışıyor. Yayından önce sesin gerçekten üretildiğini ve altyazıyla uyumunu dinleyerek kontrol et.

Bu notlar kaynak incelemesine dayanıyor. Yerel performans ve çıktı kalitesi ölçülmedi.

<a id="deney"></a>

## 4. İlk deney için hazır taslak

**Soru** — Molayı hayal ettiren bir açılış mı, doğrudan iki seçenek veren bir açılış mı daha çok kişiyi ürünü incelemeye yönlendirir?

| Öğe | A sürümü | B sürümü |
|---|---|---|
| İlk kart | “25 dakikan bitti. Şimdi nereye?” | “Okuma bahçesi mi, çiftlik mi?” |
| İkinci kart | İki gerçek oyun görüntüsü, ürün adı ve tek çağrı | Aynı görseller, aynı sıra, aynı çağrı |
| Sonraki adım | Profildeki tanıtımı gör | Profildeki tanıtımı gör |

Aynı sahneleri 15 saniyelik videoda da deneyebilirsin. İlk iki saniyede soruyu, sonraki on saniyede iki ortamı, son üç saniyede ürün adını ve sonraki adımı göster. Kartlar ve video için sonuçları ayrı tut. İki farklı tasarımı alternatif olarak göster. “1. gün ve 30. gün” anlatımını, aynı oyuncunun gerçek ilerlemesi kaydedildiğinde kullan.

<a id="olcum"></a>

## 5. Sonuçları nasıl yorumlarım?

İlk turda iki açılışı benzer zaman aralıklarında, yayın sırasını değiştirerek tekrar denerim. Her paylaşım için ilk 72 saati karşılaştırırım. Bu süre karşılaştırmayı tutarlı kılmak için seçildi. Organik yayınlarda izleyici kitlesi değişebildiğinden sonuçlar bir sonraki deneyi yönlendirir.

| Kayıt alanı | Nasıl doldurulur? |
|---|---|
| Bağlam | Tarih, platform, format, hedef kitle, değiştirilen tek öğe |
| Görünürlük | Görüntülenme, varsa izlenme süresi ve tamamlanma oranı |
| İlgi | Kaydetme, paylaşım, profil ziyareti ve anlamlı yorumlar |
| İş sonucu | Kaynağı izlenebilen kayıt, ilk tamamlanan oturum veya sipariş |
| Kanıt | Ölçüldü, zaman eşleşmesinden tahmin edildi veya veri yok |
| Karar | Tekrarla, açılışı değiştir, ürünle bağlantıyı düzelt veya durdur |

**Karşılaştırma ölçüsü** — Her eylem için `1.000 × eylem sayısı / görüntülenme` hesapla. Görüntülenme sıfırsa veya eylem verisi yoksa oranı boş bırak. Mümkünse her sürüme ayrı takip bağlantısı ver. Ortak profil bağlantısındaki toplam kayıtları tek tek gönderilere paylaştırma.

- **Çok izleniyor, az kişi ürüne geçiyorsa** ilk vaadin ekranda gösterilen özellikle örtüşüp örtüşmediğine bak.
- **Az izleniyor, görenler sık paylaşıyorsa** ana içeriği koru ve ilk kareyi yeniden dene.
- **Çok kişi rehberi kaydediyor ama az kişi ürünü deniyorsa** rehberin sonunda ürünün çözdüğü somut işi göster ve çağrıyı o bölüme taşı.
- **Birden fazla denemede hedef eylem artıyorsa** başarılı düzeni şablona dönüştür. Metin, görsel ve çağrı alanlarını değişken yap.

**Yayın öncesi kontrol** — Ürünü hiç tanımayan biri ilk kareyi anlayabilir mi? İçeriği saklamak ya da bir arkadaşına göndermek için ne sebebi var? Gösterilen özellik gerçekten çalışıyor mu? Başarıyı hangi tek sonuçla ölçeceğiz?
