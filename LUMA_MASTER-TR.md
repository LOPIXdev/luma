---
project: LUMA
slug: luma-smartglasses
subtitle: Giyilebilir, bağlama duyarlı kişisel yapay zekâ arayüzü
category: Artificial Intelligence / Wearable Computing / Human–AI Interaction
status: Concept & Hardware Proof of Concept
development_state: On Hold — teknoloji ve entegrasyon olgunluğu bekleniyor
language: tr-TR
version: '1.0'
updated: '2026-12-05'
---

# LUMA — Yapay zekâ, hayatın doğal akışında

> **AI within reach. Life uninterrupted.**
>
> Yapay zekâya ulaşmak için işini bırakma. Konuş, gör, düşün, kaydet; kaldığın yerden devam et.

**Proje türü:** Giyilebilir yapay zekâ deneyimi ve kişisel üretkenlik arayüzü  
**Proje durumu:** Kavramsal ürün tasarımı; gerçek donanımla sesli iletişim ön doğrulaması yapılmıştır. Tam otomasyon ve ürünleşme henüz gerçekleştirilmemiştir.  
**Yaklaşım:** ChatGPT-native, donanımdan bağımsız, ses öncelikli, gerektiğinde multimodal.  
**Temel platformlar:** ChatGPT, iOS, Android, Wear OS; gelecekte belgelenmiş geliştirici erişimi sunan akıllı gözlükler.  
**Rol:** Ürün vizyonu, kullanıcı deneyimi, sistem mimarisi, donanım araştırması ve prototip doğrulama.  
**Tasarım ilkesi:** Bir işi otomatikleştirmenin maliyeti, ortadan kaldırdığı sürtünmeden büyük olmamalıdır.

> **Bu dosyanın kullanım notu:** İlk bölümler, okul/kişisel portföy sitesinde kullanılabilecek ürün diliyle hazırlanmıştır. Teknik bölümler tasarım spesifikasyonu ve gerçekleştirilmesi hedeflenen mimariyi anlatır. Prototipte bizzat gözlenen sonuçlar ayrıca işaretlenmiştir. Ürün lansmanı, çalışan özel uygulama, tamamlanmış SDK entegrasyonu, satış, kullanıcı sayısı veya ölçülmemiş performans iddiası yapılmamalıdır. Sayfa üzerinde küçük ama görünür bir `Concept / Proof of Concept` etiketi korunmalıdır.

## İçindekiler

1. [Ürün özeti](#1-ürün-özeti)
2. [Problem ve fırsat](#2-problem-ve-fırsat)
3. [Misyon, vizyon ve ilkeler](#3-misyon-vizyon-ve-ilkeler)
4. [Hedef kitle ve değer önerisi](#4-hedef-kitle-ve-değer-önerisi)
5. [Kişisel AI ekosistemi](#5-kişisel-ai-ekosistemi)
6. [Ürün deneyimi ve kullanım senaryoları](#6-ürün-deneyimi-ve-kullanım-senaryoları)
7. [İşlevler ve etkileşim sözleşmesi](#7-işlevler-ve-etkileşim-sözleşmesi)
8. [Teknik mimari](#8-teknik-mimari)
9. [Donanım ve tedarik stratejisi](#9-donanım-ve-tedarik-stratejisi)
10. [Prototip vakası ve çıkarımlar](#10-prototip-vakası-ve-çıkarımlar)
11. [Mahremiyet, güvenlik ve erişilebilirlik](#11-mahremiyet-güvenlik-ve-erişilebilirlik)
12. [Başarı ölçümü ve kabul kriterleri](#12-başarı-ölçümü-ve-kabul-kriterleri)
13. [Yol haritası ve riskler](#13-yol-haritası-ve-riskler)
14. [Portföy mikro sitesi — tasarım ve hazır içerik](#14-portföy-mikro-sitesi--tasarım-ve-hazır-içerik)
15. [Sık sorulan sorular](#15-sık-sorulan-sorular)
16. [Audit ve yayın kontrolü](#16-audit-ve-yayın-kontrolü)
17. [Kaynaklar ve kapsam sınırları](#17-kaynaklar-ve-kapsam-sınırları)

---

# 1. Ürün özeti

LUMA, günlük hayatta kullanılan kişisel yapay zekâ sistemlerini bir ekranın içine hapsolmaktan çıkarıp kullanıcının doğal etkileşim alanına taşıyan giyilebilir arayüz konseptidir. Mikrofon, açık kulak hoparlörü, fiziksel kontrol ve uygun donanımda kamera gibi giriş-çıkış bileşenlerini, kullanıcının zaten sahip olduğu AI bağlamıyla buluşturur.

Kullanıcı bilgisayarında çalışırken, İngilizce pratik yaparken, yürürken veya yeni bir fikir üretirken telefon ekranında uygulama aramak yerine sesle iletişim kurar. LUMA'nın uzun vadeli hedefi, doğru ChatGPT proje sohbetini doğrudan başlatmak, konuşmayı doğal biçimde sürdürmek, ihtiyaç olduğunda bir görüntüyü analiz etmek ve düşünceleri güvenli biçimde kayıt altına almaktır.

LUMA yeni bir dil modeli, ChatGPT rakibi veya kendi başına çalışan bir işletim sistemi değildir. **Kullanıcının mevcut AI ekosistemine erişimini sadeleştiren bir deneyim katmanıdır.** Zekâ ve proje bağlamı ChatGPT'de kalır; giyilebilir cihazın görevi iletişimi daha erişilebilir kılmaktır. DropI gibi ayrı bir hızlı yakalama sistemi, gerektiğinde kendi bağımsız entegrasyonuna sahip olabilir.

### Tek cümlelik ürün tanımı

LUMA, ses ve seçici görsel etkileşim aracılığıyla kişisel AI çalışma alanlarını günlük yaşamın doğal bir parçasına dönüştürmeyi hedefleyen giyilebilir arayüz konseptidir.

### Elevator pitch

Bir fikir aklınıza geldiğinde telefonunuzu çıkarmak, bir uygulama açmak, doğru sohbeti bulmak ve düşüncenizi yeniden toparlamak zorunda kalmamalısınız. LUMA, bu küçük ama sürekli tekrar eden etkileşim maliyetlerini azaltmayı amaçlar. Mevcut ChatGPT projeleri, Bluetooth ses cihazları ve gelecekte geliştirici dostu akıllı gözlükler üzerinden kurulan yaklaşım; insanı ekrana değil, yaptığı işe geri döndürür.

### Proje kartı için kısa metin

**LUMA / Wearable AI Interface**  
Kişisel AI projelerini ses, giyilebilir teknolojiler ve isteğe bağlı görsel algılama ile gündelik çalışma akışına taşıyan, düşük sürtünmeli etkileşim konsepti.

# 2. Problem ve fırsat

## 2.1. Problem: Ekranlar arasında kaybolan düşünceler

Kişisel yapay zekâ araçları birçok işi hızlandırabilir; ancak onlara erişmek çoğu zaman hâlâ elle yürütülen bir süreçtir. Telefonu almak, kilidini açmak, uygulamaya geçmek, doğru proje veya sohbeti seçmek, mikrofonu başlatmak ve yanıtı beklemek gerekir. Tek başına kısa görünen her hareket, gün içinde tekrarlandığında odağı böler.

| Günlük durum | Geleneksel deneyim | LUMA'nın hedeflediği deneyim |
|---|---|---|
| Kod yazarken bir sorunun ortaya çıkması | Pencereden çık, doğru sohbeti bul, yaz veya konuş | Doğru bağlamda kısa sesli yardım |
| İngilizce pratik yapmak | Dil çalışma oturumunu elle başlat | İlgili ENGRAM görüşmesini sesle aç |
| Aklına aniden fikir gelmesi | Uygulama bulana kadar düşünceyi akılda tut | Kısa sesli kayıt ve doğrulanmış teslim |
| Bir nesne veya metni anlamak | Telefon kamerasını aç, fotoğraf yükle | Uygun donanımda kontrollü görsel yakalama |
| Uzun çalışmada AI'ya danışmak | Tekrar tekrar ekran değiştir | Aktif görüşmeye sesle devam et |

LUMA'nın çözdüğü varsayılan sorun AI'nın bilgi kapasitesi değil, **AI'ya erişimin etkileşim maliyetidir.** Daha gelişmiş bir modelin bile erişim süreci zahmetliyse günlük kullanımda gerçek değer üretmesi zorlaşır.

## 2.2. Fırsat: Giyilebilir cihazları birer arayüz olarak görmek

Bluetooth kulaklıklar zaten sesli giriş ve çıkış sunar. Akıllı saatler kısa etkileşimler ve hızlı kayıtlar için elverişlidir. Akıllı gözlükler, uygun mikrofon ve kamerayla sesin yanı sıra kullanıcının görüş alanından alınan seçici görüntülerle etkileşim kurabilir. Ancak donanımın varlığı, otomatik proje yönlendirmesi veya açık geliştirme erişimi bulunduğu anlamına gelmez.

LUMA bu cihazları ayrı AI ekosistemleri olarak değil, ortak bir etkileşim tasarımının farklı uçları olarak konumlandırır. Yeni donanım yalnızca kanıtlanmış bir ihtiyacı karşılıyorsa sisteme eklenir.

## 2.3. Tasarım sorusu

**Kullanıcının düşünce akışını kesmeden, doğru AI bağlamına güvenilir ve mahremiyet dostu biçimde nasıl ulaşabiliriz?**

Bu soru, kamera çözünürlüğü veya en ucuz gözlük modeli gibi ikincil kararların önünde yer alır. Başarı, sahip olunan cihaz sayısıyla değil, daha az dikkat değişimi ve daha az tekrar eden işlemle ölçülür.

# 3. Misyon, vizyon ve ilkeler

## Misyon

Kişisel yapay zekâ sistemlerine erişimi doğal, hızlı ve bağlama duyarlı hale getirerek öğrenme, üretme, düşünce yakalama ve günlük karar süreçlerinde ekran bağımlılığını ve gereksiz etkileşim adımlarını azaltmak.

## Vizyon

Yapay zekânın sürekli bakılan bir uygulama değil, gerektiğinde erişilen doğal bir yardımcı arayüz olduğu bir gelecek. Kullanıcının AI bağlamı cihazlar arasında korunurken, ses ve görsel algılama kişisel mahremiyeti gözeten, kontrol edilebilir ve görünmez denecek kadar sade bir deneyim oluşturur.

## Teknik misyon

- Yapay zekâ bağlamını yeniden üretmeden mevcut ChatGPT proje alanlarına bağlanabilen bir deneyim tasarlamak.
- Standart ses profillerini ilk tercih yapmak; kamera ve gelişmiş girdiler için yalnızca belgelenmiş, desteklenen bağlantı mekanizmalarını değerlendirmek.
- iOS ve Android'in güvenlik, izin ve arka plan sınırlamalarına saygı göstermek.
- Gerektiğinde Wear OS üzerinden hızlı yakalama kanalı sağlamak; DropI entegrasyonunu ChatGPT proje erişiminden bağımsız tutmak.
- Donanım, işletim sistemi ve sağlayıcı değişikliklerine karşı sürdürülebilir bir tasarım oluşturmak.

## Pratik misyon

Kullanıcının bir işi nasıl yaptığını değiştirmesini istemeden o işin çevresindeki küçük engelleri azaltmak. Bir soru sormak, öğrenme oturumuna dönmek veya fikir kaydetmek için kurduğu çalışma ortamını terk etmesine gerek kalmamasını hedeflemek.

## Temel ürün ilkeleri

| İlke | Tasarıma etkisi |
|---|---|
| **Friction first** | Önce ölçülebilir etkileşim sorunu, sonra çözüm. |
| **Context stays native** | ChatGPT projelerinin bağlamı ayrı bir veritabanına kopyalanmaz. |
| **Voice first, vision when needed** | Ses temel arayüz, kamera isteğe bağlı yetenektir. |
| **Hardware agnostic** | Belirli bir gözlük markası LUMA'nın kimliği değildir. |
| **Intentional activation** | Mikrofon ve kamera sürekli açık varsayılmaz; açık kullanıcı kontrolü esastır. |
| **Safe by design** | Donanım güvenilirliği ve izinler, geliştirilebilirlikten önce gelir. |
| **Graceful fallback** | Otomasyon çalışmıyorsa mevcut telefon deneyimine dönülür. |
| **Less infrastructure** | Birkaç dokunuşu kaldırmak için yeni bir sistem bakım yükü doğurulmaz. |

# 4. Hedef kitle ve değer önerisi

LUMA öncelikle üretkenlik ve öğrenme araçlarını halihazırda yoğun kullanan, kendi AI çalışma alanlarını oluşturmuş bireyler için tasarlanmıştır. Bir kitleye sunulmuş ticari ürün değildir; kişisel prototipten türetilmiş bir ürün konseptidir.

### Birincil kullanıcı profili

Uzun süre bilgisayar başında çalışan, yazılım ve yapay zekâ araçlarıyla uğraşan, aynı gün içinde birden fazla düşünsel iş akışına geçen kullanıcı. ChatGPT projeleri belirli amaçlara göre organize edilmiştir. Kullanıcı yeni bir AI sistemi kurmak yerine var olan sistemlerle daha hızlı konuşmak ister.

### İkincil kullanım alanları

- Dil öğrenen ve doğal konuşma pratiğine ihtiyaç duyan kişiler.
- Araştırma, yazma ve yazılım geliştirme sırasında düşünce akışını korumak isteyenler.
- Fikirlerini veya kısa notlarını hızla kaydetmek isteyen yaratıcı çalışanlar.
- Giyilebilir bilişim ve insan–AI etkileşimi üzerine çalışan öğrenciler ve araştırmacılar.

### Değer önerisi

| Boyut | Hedeflenen değer |
|---|---|
| Fonksiyonel | Doğru bağlamda konuşma, hızlı kayıt ve gerektiğinde görsel analiz. |
| Bilişsel | Daha az görev değişimi; düşünceyi uygulamaya göre yeniden şekillendirme ihtiyacının azalması. |
| Ekonomik | Mevcut donanımı kullanmak; yalnızca kanıtlanmış fayda için yeni donanım veya yazılım harcaması yapmak. |
| Teknik | Üçüncü taraf kapalı firmware'e bağımlılığı azaltmak; desteklenen arayüzleri tercih etmek. |
| Duygusal | Yapay zekâya erişimin daha doğal, kontrollü ve sakin hissettirmesi. |

Bu değerler ürün hipotezleridir; kullanıcı çalışması veya ölçüm yapılmadan nicel fayda olarak sunulmaz.

# 5. Kişisel AI ekosistemi

LUMA'nın merkezinde tek bir genel sohbet yerine farklı amaçlara göre oluşturulmuş kişisel AI çalışma alanları vardır. Proje isimleri kullanıcının kendi ekosistemine aittir; aşağıdaki roller bu konsept için özetlenmiştir.

| Sistem | Rol | LUMA'daki etkileşim | Bağlantı durumu |
|---|---|---|---|
| **ENGRAM** | Öğrenme, dil pratiği, bilgi ve kavramlarla çalışma | Sesli İngilizce sohbet, açıklama isteme, kısa tekrar | ChatGPT proje alanı; otomatik belirli sohbet başlatma hedefi doğrulanmadı |
| **PACE** | Günlük çalışma, planlama ve üretkenlik desteği | Görevleri konuşma, kararları değerlendirme, bir sonraki adımı sorma | ChatGPT proje alanı; ilgili bağlamda manuel Voice erişimi temel yol |
| **VERA** | Genel kişisel AI desteği ve uygun bağlamda düşünsel çalışma | Kısa danışma ve fikir değerlendirme | ChatGPT ekosistemi; rol ve erişim ayrıntıları ilgili projenin kendi tasarımına bağlı |
| **DropI** | Hızlı fikir, not ve bilgi yakalama | Kısa sesli not, isteğe bağlı görsel, kayıt onayı | ChatGPT dışında kalan ayrı sistem; uygun mevcut entegrasyonla bağlanması hedeflenir |

### Bağlamın tek kaynağı

ChatGPT içindeki projelerde mevcut sohbetler, talimatlar ve kullanılabilir kaynaklar korunur. LUMA bunları dışarıdan okuduğunu, kopyaladığını ya da bütün proje geçmişine programatik olarak eriştiğini varsaymaz. Her proje kendi sınırları içinde çalışır; diğer projelerin içeriklerinin otomatik olarak erişilebilir olduğu söylenemez.

**DropI istisnası:** DropI zaten ayrı bir sistem olarak sürdürüldüğünden, varsa kendi kayıt uç noktası veya desteklenen bağlantısı üzerinden kısa veri teslimi mantıklı olabilir. Bu, ChatGPT'nin yerine geçen yeni bir merkezi backend kurmak anlamına gelmez.

# 6. Ürün deneyimi ve kullanım senaryoları

Aşağıdaki akışlar hedeflenen ürün deneyimini gösteren örneklerdir. Özellikle özel uyandırma sözcüğü ve doğrudan belirli sohbet başlatma mevcut prototipin doğrulanmış özellikleri değildir. Örnek diyaloglar kurgusaldır; gerçek kullanıcı görüşmesi kaydı değildir.

## 6.1. Ana deneyim — doğru bağlamda konuşmak

1. Kullanıcı giyilebilir ses cihazını takar; cihaz telefona normal ses donanımı olarak bağlanır.
2. Kullanıcı telefonun desteklenen sesli asistanını, fiziksel kontrolü veya gelecekte desteklenecek LUMA komutunu kullanır.
3. İstenen çalışma alanı belirlenir: örneğin ENGRAM için önceden tanımlanmış bir sohbet.
4. Uygun ve izinli bir mekanizma varsa o sohbet içinde ChatGPT Voice oturumu başlatılır. Yoksa kullanıcıya manuel açılış yolu sunulur; yeni sohbet açılmış gibi yanlış onay verilmez.
5. Kullanıcı doğal biçimde konuşur; yanıt bağlı ses cihazından duyulur.
6. Kullanıcı oturumu bitirir. Mikrofonun ve oturumun kapandığı doğrulanır; kapanma doğrulanamazsa açıkça bildirilir.

**Hedef komut:** “Hey LUMA, ENGRAM çalışma oturumumu aç.”  
**Hedef kapanış:** “LUMA, görüşmeyi bitir.”

Bugünkü güvenilir alternatif, ilgili proje sohbetini uygulamada seçip Voice'u başlatmak ve normal uygulama kontrolleriyle sonlandırmaktır.

## 6.2. Flow — bilgisayar başında üretim

Kullanıcı bir yazılım projesi üzerinde çalışırken kısa bir karar sorusu ortaya çıkar. Klavyeyi ve ekranı terk etmeden aktif PACE görüşmesinde AI'ya danışır. Yanıtın kısa olması ve kullanıcıyı kendi işine döndürmesi esastır.

**Kurgusal diyalog**

> Kullanıcı: PACE, bu fonksiyonda önce hata kontrolünü mü yazayım, yoksa veri modelini mi düzenleyeyim?  
> PACE: Önce veri modelini netleştir, ardından sınır durumları için hata kontrolünü ekle. İstersen tek bir test senaryosuyla başlayalım.  
> Kullanıcı: Tamam, şimdi çalışmaya dönüyorum.

Bu senaryoda LUMA bilgisayar ekranını kendiliğinden görmez, kod dosyalarına izinsiz erişmez. Kullanıcı gerekli bağlamı ilgili sohbet veya desteklenen araç aracılığıyla sağlar.

## 6.3. Learn — ENGRAM ile doğal İngilizce pratiği

Kullanıcı kısa bir mola sırasında ENGRAM'ın ilgili sesli çalışma sohbetini açar. Yapay zekâ konuşma pratiği yaptırır, gerektiğinde telaffuz veya ifade konusunda geri bildirim verir. Yanıt biçimi ENGRAM'ın kendi proje talimatlarına tabidir.

> User: Let's practice explaining what I'm working on.  
> ENGRAM: Sure. Describe the problem in two sentences, and I'll help you make the explanation more natural.  
> User: I'm building a system that helps me capture ideas quickly.

Hedef, dil öğrenmenin ayrı bir masa başı etkinliği olmak zorunda kalmaması; kısa, doğal oturumların günlük rutine karışabilmesidir. Otomatik ölçme, öğrenme skoru veya telaffuz doğruluğu iddiası bu konseptin parçası değildir.

## 6.4. Capture — bir düşünceyi kaybetmeden DropI'a bırakmak

Giyilebilir cihazın en uygun formu her zaman gözlük olmayabilir. Kısa kayıt için Galaxy Watch8 veya telefon, uzun konuşma için kulaklık daha ergonomik olabilir.

**Hedef senaryo:** Kullanıcı saatte bir hızlı kayıt kontrolüne dokunur veya desteklenen ses girişini başlatır. “DropI, akıllı gözlük sayfasında demo ile yol haritasını ayırmayı unutma” der. Kayıt mevcut DropI sistemine teslim edilir. Başarılı teslim doğrulanırsa kısa bir sesli ya da görsel onay verilir; ağ yoksa yalnızca yerel kuyruk durumunu bildirir.

Kullanıcının saatinde DropI uygulamasının gerçekten kurulu veya entegrasyonunun tamamlanmış olduğu iddia edilmez. Wear OS istemcisi ayrı bir olasılık olarak tasarlanır.

## 6.5. See — gerektiğinde görsel algılama

Kullanıcı bir nesneye, ürüne, dokümana veya etikete bakar ve açıklama ister. Kamera erişimi olan uyumlu bir gözlükte, açık çekim komutu ve cihazın çekim göstergesiyle tek bir görüntü yakalanır. Kullanıcı görselin hangi AI alanına gideceğini kontrol eder; desteklenen aktarım yoluyla analiz yapılır.

> Kullanıcı: LUMA, şu cihaz üzerindeki iki bağlantı noktasının işlevi ne olabilir?  
> AI: Görüntüdeki işaretlere göre bunlar şarj temas noktaları olabilir. Kesin bağlantı için model kılavuzunu kontrol etmek gerekir.

Bu senaryo canlı video akışını zorunlu kılmaz. Tek kare, birçok görsel soru için yeterli olabilir. Bugünkü geri dönüş yolu telefon kamerasıyla fotoğraf çekip ilgili sohbetin desteklediği görsel giriş özelliğiyle paylaşmaktır. Live'ın kendi kamera/video yetenekleri, ayrı ses modu, plan ve cihaz desteğine göre değişebilir; gözlük kamerasının ChatGPT uygulamasında doğrudan bir kamera kaynağı olarak seçilebildiği varsayılmaz.

## 6.6. Review — konuşmayı çalışma çıktısına dönüştürmek

Kullanıcı oturum sonunda kısa bir özet ister. ChatGPT görüşmede erişebildiği içerikten kararları, açık soruları ve yapılacak işleri toparlar. Kullanıcı gerekirse bir kaydı DropI'a gönderir veya kendi proje sohbetinde saklar. Bir araçla harici işlem yapılacaksa işlemin sonucu doğrulanır; yalnızca sesli bir onayla tamamlandı varsayılmaz.

## 6.7. Cihaz seçimi, göreve göre

| İhtiyaç | En sade arayüz | İleri seçenek |
|---|---|---|
| Tek kısa ses komutu | Telefonun yerleşik sesli asistanı | Uyumlu kulaklık kontrolü |
| Uzun AI diyaloğu | Mevcut Bluetooth kulaklık | Konforlu, açık kulak ses gözlüğü |
| Fikir yakalama | Telefon / akıllı saat | Doğrulanmış DropI saat istemcisi |
| Görsel soru | Telefon kamerası | SDK destekli kamera gözlüğü |
| Proje değiştirme | ChatGPT uygulamasında doğru sohbet seçimi | Resmî sohbet hedefleme ve Voice başlatma desteği |

# 7. İşlevler ve etkileşim sözleşmesi

## 7.1. Özellik kapsamı ve kanıt durumu

**Durum anahtarı:** `Doğrulandı` = kişisel donanım denemesinde gözlendi; `Platform` = platformun belgelenmiş genel yeteneği, LUMA'ya özel entegrasyon değildir; `Hedef` = tasarım gereksinimi, gerçekleştirilmedi; `Ertelendi` = güncel kapsamın dışında.

| İşlev | Durum | Açıklama |
|---|---|---|
| Bluetooth üzerinden ChatGPT Live | Doğrulandı | İlk OEM gözlük iPhone'da mikrofon ve hoparlör olarak çalıştı. |
| ChatGPT proje sohbetinde sesli kullanım | Platform | İlgili projeyi uygulama içinde seçerek Voice kullanma. [S1] · [S2] |
| Telefon kilitliyken aktif görüşmeyi sürdürme | Platform | Uygun arka plan ayarı ve platform sınırlamaları dahilinde. [S2] |
| Özel “Hey LUMA” uyandırma sözcüğü | Hedef | Donanıma ve desteklenen işletim sistemi arayüzlerine bağlı; hazır değil. |
| Belirli mevcut sohbeti sesle açıp Live başlatma | Hedef | Uçtan uca güvenilir, resmî yöntem doğrulanmadı. |
| Sesle oturumu sonlandırma ve kapanmayı doğrulama | Hedef | Doğrudan destek veya güvenilir platform mekanizması gerektirir. |
| Gözlükte fotoğraf çekme ve üretici AI analizi | Doğrulandı | İlk OEM ünitenin kendi uygulaması üzerinde sınırlı deneyim; ChatGPT otomasyonu değil. |
| Gözlükten doğrudan ChatGPT'ye otomatik görsel gönderme | Hedef | Resmî destek, SDK ve veri aktarımı gerektirir. |
| DropI hızlı sesli yakalama | Hedef | Mevcut ayrı sisteme uygun istemciyle bağlanması planlanabilir. |
| Wear OS hızlı giriş | Hedef | Galaxy Watch8 mevcut; özel LUMA/DropI istemcisi doğrulanmadı. |
| Sürekli ortam dinleme, gizli video veya kalıcı çevre kaydı | Ertelendi / kapsam dışı | Mahremiyet ve güç tüketimi nedeniyle temel deneyimin parçası değildir. |
| Bağımsız LUMA dil modeli ve proje hafızası | Kapsam dışı | ChatGPT-native stratejisine aykırı. |

## 7.2. Kavramsal komut kataloğu

| Komut | Beklenen eylem | Kontrol |
|---|---|---|
| “LUMA, ENGRAM'ı aç.” | Belirlenmiş ENGRAM sohbetinde Voice | Doğru sohbet doğrulanmadan başarı mesajı verme. |
| “LUMA, PACE'e geç.” | Önce mevcut oturumu güvenli sonlandır, sonra PACE hedefle | Sessizce yanlış bağlama geçme. |
| “LUMA, bunu DropI'a kaydet.” | Yalnızca ilgili notu hedef sisteme ilet | Teslim sonucu ve başarısızlık durumu açıkça gösterilir. |
| “LUMA, bu nedir?” | Açık çekim isteğiyle seçici görsel analiz | Kamera izni ve çekim göstergesi. |
| “LUMA, görüşmeyi kapat.” | Oturumu bitir, mikrofonu bırak | Kapanma durumu doğrulanır. |
| “LUMA, iptal.” | Bekleyen işlemi iptal et | Yan etki oluştuysa kullanıcı bilgilendirilir. |

Komutlar ürün tasarımıdır; herhangi bir cihazda mevcut bir komut sözlüğü veya firmware özelliği olarak kabul edilmez.

## 7.3. Oturum durumları

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Intent: User activates
    Intent --> TargetCheck: Resolve target
    TargetCheck --> VoiceActive: Supported launch + verified target
    TargetCheck --> ManualFallback: Unsupported or unavailable
    VoiceActive --> Capture: Explicit visual or note request
    Capture --> VoiceActive: Result or failure notice
    VoiceActive --> Ending: User ends session
    Ending --> Idle: Closure verified
    Ending --> ManualFallback: Closure not verified
    ManualFallback --> Idle: User resumes or cancels
```

Mermaid çizimi kavramsal durum makinesidir; çalışan kod değildir. Web ortamında Mermaid desteklenmiyorsa aynı akış SVG veya HTML olarak yeniden çizilebilir.

# 8. Teknik mimari

## 8.1. Mimari yaklaşım: ChatGPT-native

İlk araştırmada ayrı bir API sunucusu, model bağlantısı, hafıza ve yönlendirme katmanı değerlendirilmişti. Ancak kişisel projelerin ChatGPT içindeki proje sohbetlerine taşınmasıyla bu yaklaşımın önemli bölümü gereksiz hale geldi. Resmî sohbet bağlamını yeniden üretmek veya sürekli kopyalamak bakım yükünü artırır ve tutarsızlık yaratabilir.

**Nihai mimari tercihi:** Zekâ ve proje bağlamı ChatGPT'de; cihaz ve erişim yönetimi telefonun işletim sistemi üzerinden; kısa yakalama için ayrı ve isteğe bağlı DropI yolu. LUMA adı, bu deneyim tasarımını ve gelecekteki erişim katmanını ifade eder.

```mermaid
flowchart TD
    A[Wearable input and output] --> B[Phone / OS audio and permissions]
    A1[Bluetooth audio glasses or earbuds] --> A
    A2[Future SDK camera glasses] --> A
    B --> C[Supported ChatGPT app access]
    C --> D[Existing project chat and Voice]
    D --> E[ENGRAM]
    D --> F[PACE]
    D --> G[VERA]
    D --> B
    B --> A
    W[Galaxy Watch8 or phone quick capture] -. optional .-> Q[DropI capture interface]
    Q -. verified delivery .-> R[Existing DropI system]
    B -. conditional visual handoff .-> C
```

Kesintisiz çizgiler temel hedeflenen platform akışını, kesikli çizgiler opsiyonel/henüz doğrulanmamış bağlantıları temsil eder. Diyagramda her ok çalışan bir entegrasyon anlamına gelmez; ENGRAM, PACE ve VERA ayrı proje bağlamlarıdır.

## 8.2. Katmanlar

| Katman | Sorumluluk | Tercih edilen teknoloji |
|---|---|---|
| Fiziksel arayüz | Mikrofon, ses çıkışı, düğme, uygun cihazda kamera | Standart Bluetooth ses cihazı; ileride desteklenen gözlük SDK'sı |
| Ses ve cihaz yönetimi | Bağlantı, ses yönlendirmesi, izinler | iOS/Android yerleşik ses ve Bluetooth yönetimi |
| Başlatma | Kullanıcı niyeti, uygulama veya sohbet hedefi | Siri/Kestirmeler ya da Android'in resmî asistan ve kısayol olanakları; yalnızca doğrulanan eylemler |
| AI bağlamı | Proje talimatları, sohbet ve model yanıtı | Resmî ChatGPT uygulaması ve Projects |
| Görsel giriş | Kullanıcının izinli görüntüsü | Telefon kamerası; gelecekte belgeli SDK ile yakalama ve desteklenen paylaşım |
| Hızlı kayıt | Kısa notun güvenilir teslimi | DropI'ın mevcut arayüzü; gerekirse küçük Wear OS/Android istemcisi |
| Durum ve geri dönüş | Hata bildirimi, iptal, manuel geçiş | Yerleşik arayüzler; ancak gerektiğinde küçük yerel yardımcı |

## 8.3. Bluetooth ve medya iletişimi

Bluetooth Classic üzerinden HFP gibi görüşme profilleri çift yönlü konuşma sağlayabilir; A2DP ses oynatımı ve AVRCP medya kontrolü gibi farklı işlevlere hizmet eder. Bir kulaklığın ses çıkışı çalışıyor olması, konuşma sırasında kendi mikrofonunun kullanıldığını kanıtlamaz; bu uygulama ve işletim sistemi düzeyinde test edilir.

BLE GATT, bazı cihazlarda kontrol ve telemetri için kullanılabilir; üreticiye özel karakteristikler için resmî belge veya uyumluluk testi gerekir. BLE desteği tek başına kamera kontrolü ya da serbest programlama anlamına gelmez. Kamera aktarımında üreticiye bağlı olarak Wi-Fi, yerel ağ veya resmî SDK kullanılabilir.

LUMA'nın donanım önceliği: güvenli şarj, iyi konuşma mikrofonu, düşük bağlantı kopması, konfor ve kontrol edilebilir giriş. İşlemci markası, Bluetooth sürüm numarası ve reklam edilen megapiksel, tek başlarına satın alma kararı oluşturmaz.

## 8.4. iOS yolu

- Güncel ve desteklenen iPhone üzerinde resmî ChatGPT uygulaması.
- Kullanıcının ilgili proje sohbetini açması ve Voice başlatması temel güvenilir akış.
- Siri ve Kestirmeler üzerinden desteklenen açılış eylemleri, kullanıcı cihazında test edilerek değerlendirilir.
- Belirli mevcut sohbetin açılması, o sohbet içinde Voice'un başlaması ve oturumun sesle bitirilmesi ayrı kabul testleridir. Birinin çalışması diğerlerini kanıtlamaz.
- Arka plan görüşmesini sürdürmek, kilitli telefonda yeni bir görüşme başlatabilmekle eşdeğer değildir.
- Mikrofon, kamera ve kilit ekranı izinleri atlatılmaz. Uygulama korumalı bir işlem gerektiriyorsa kullanıcıya standart onay yolu sunulur.

## 8.5. Android ve Wear OS yolu

Rootlu Android cihaz, yalnızca araştırma ortamı olarak kullanılabilir. Öncelik Android'in resmî ses yönlendirme, medya oturumu, kısayol ve erişilebilirlik mekanizmalarındadır. Tasker gibi araçlar küçük deneyler için bir seçenek olabilir, ancak arayüzde koordinatlara basan otomasyonlar günlük kullanımın temel bağımlılığı haline getirilmez. Root bir zorunluluk veya güvenlik kısıtlarını atlama yöntemi değildir.

Galaxy Watch8, kısa etkileşimler ve DropI'a hızlı yakalama için düşünülen Wear OS uç cihazıdır. Saatin iPhone'a doğrudan bağlanıp tüm bu işlemleri yapacağı varsayılmaz; desteklenen Android eşleştirmesi ve gerçek ağ davranışı kontrol edilir. [S5] Geliştirme gerekirse Kotlin ve Wear OS SDK'sı gibi yerel araçlar değerlendirilebilir. Bu dosya kurulmuş bir saat uygulaması veya tamamlanmış ses kaydı hattı tarif etmez.

## 8.6. ChatGPT entegrasyonunun gerçek sınırı

| Gerçekçi olan | Varsayılmaması gereken |
|---|---|
| Kullanıcı tarafından açılmış bir proje sohbetinde Voice kullanmak | Üçüncü taraf uygulamanın mevcut sohbet geçmişini otomatik okuyabilmesi |
| Desteklenen telefon asistanı veya kısayollarıyla bazı uygulama eylemlerini başlatmak | Her cihazda belirli proje + sohbet + Voice üçlüsünün tek komutla açılması |
| ChatGPT'nin izin verdiği görsel girişleri kullanmak | Gözlük kamerasının resmî ChatGPT uygulamasına doğrudan bağlanabilmesi |
| İlgili platformun sunduğu ve yetkilendirilmiş araçlarla işlem yapmak | Başka bir projenin hafızasına otomatik, eksiksiz erişim |
| Bağlantı yoksa manuel akışa dönmek | Tam çevrimdışı ChatGPT kullanımı veya sıfır ağ gecikmesi |

OpenAI API, ayrı uygulamalar için model erişimi sağlayabilir; ancak bu yolun mevcut ChatGPT Projects oturumunu, belleğini veya sohbet geçmişini otomatik yönetebildiği kabul edilmez. Bu nedenle LUMA'nın ana mimarisinde bağımsız Realtime API, ayrı STT/TTS servisi, vektör veritabanı ve yeniden oluşturulmuş proje ajanları bulunmaz. Bunlar ancak proje stratejisi değişirse yeniden değerlendirilir.

## 8.7. DropI veri sözleşmesi — opsiyonel tasarım

DropI entegrasyonu yapılırsa yalnızca yakalanan notu teslim eden küçük, bağımsız bir adaptör yeterli olabilir. Aşağıdaki şema örnektir; çalışan API veya mevcut DropI sözleşmesi değildir.

```json
{
  "capture_id": "example-unique-id",
  "source": "wear_os",
  "kind": "voice_note",
  "captured_at": "2026-12-05T15:00:00Z",
  "text": "LUMA sayfasında prototip ve hedefleri ayrı göster.",
  "attachment_ref": null,
  "delivery_state": "pending"
}
```

Aynı `capture_id` ile yeniden gönderim çift kayıt oluşturmamalı; teslim yalnızca hedef sistem onayladığında tamamlanmış sayılmalıdır. Kimlik bilgileri cihazda güvenli depoda tutulmalı, ağ yoksa kayıt yerel olarak bekletilmeli ve kullanıcı silme/iptal hakkına sahip olmalıdır. Kullanıcının bütün ChatGPT sohbetleri bu akışa dahil edilmez.

# 9. Donanım ve tedarik stratejisi

LUMA için özel bir gözlük fabrikada üretilmemiştir. Proje piyasadaki cihazları değerlendirerek uygun bir arayüz seçmeyi hedefler. Web sitesinde konsept gözlük tasarımı kullanılabilir; ancak render, gerçek LUMA üretimi veya mevcut Meta iş birliği gibi gösterilmemelidir.

## 9.1. Cihaz envanteri ve adaylar

| Cihaz | Konseptteki rol | Durum |
|---|---|---|
| Marbar / AI-Vares kamera gözlüğü | İlk giyilebilir ses ve kamera denemesi | Satın alındı, kısa deneyim yaşandı, güç/şarj sorunu nedeniyle iade başvurusu açıldı |
| Omix MixPods Pro | Mevcut Bluetooth ses arayüzü | Kullanıcıda mevcut; LUMA için özel Android komut entegrasyonu yapılmadı |
| iPhone | Birincil ChatGPT uygulaması ve günlük kullanım | Mevcut |
| Root erişimli Android telefon | İsteğe bağlı kontrollü araştırma ortamı | Mevcut; model/sürüm bu dosyada kesinleştirilmedi |
| Samsung Galaxy Watch8 | Wear OS üzerinden kısa kayıt potansiyeli | Mevcut; özel entegrasyon hedefi |
| Ray-Ban Meta veya gelecekteki SDK destekli AI gözlük | Olgun ses/görsel arayüz için olası yükseltme | Satın alınmadı; bölge ve yetenek doğrulaması gerekli |

## 9.2. Nereden ve nasıl satın alınacak?

**Bugünkü karar:** Yeni gözlük satın alınmaz. Mevcut donanım kullanılır; LUMA, ilgili erişim kabiliyeti olgunlaştığında yeniden açılır.

**Gelecekteki tedarik kanalları:**

| Kanal | Nasıl değerlendirilecek? | Dikkat noktası |
|---|---|---|
| [Ray-Ban resmî sitesi](https://www.ray-ban.com/) ve doğrulanabilir yetkili satıcılar | O dönemde güncel, geliştirici desteği bulunan kamera gözlüğü araştırılır | Türkiye desteği, uygulama bölgesi, garanti, model ve seri doğrulaması |
| [Meta Wearables geliştirici portalı](https://developers.meta.com/wearables/) | Donanım satın almadan önce SDK, erişim izinleri ve desteklenen cihazlar incelenir | SDK indirilebilmesi, tüm özelliklerin Türkiye'de erişilebilir olması demek değildir [S3] · [S4] |
| [Trendyol](https://www.trendyol.com/), [Hepsiburada](https://www.hepsiburada.com/), [Amazon Türkiye](https://www.amazon.com.tr/) | Yerel stok, fatura ve garanti sunan, gerçek model kodu doğrulanabilir satıcılar | Aynı görsel farklı OEM revizyonlarına ait olabilir; satıcı beyanı tek başına yeterli değildir |
| [Akakçe](https://www.akakce.com/) | Yerel fiyat karşılaştırması | Fiyat karşılaştırması kalite veya uyumluluk testi değildir |
| [Alibaba](https://www.alibaba.com/), [Made-in-China](https://www.made-in-china.com/) | OEM araştırması, fiyat ve teknik referans tedarikçisi | Minimum sipariş, gerçek teslim maliyeti, Türkiye uygunluğu ve garanti belirsizliği; doğrudan satın alma varsayılan yol değil |
| [Samsung Türkiye](https://www.samsung.com/tr/watches/) | Mevcut Watch8 için resmî destek ve uyumluluk bilgisi | Saat üzerinden özel kayıt akışı ayrıca test edilir |

Yurtdışı ithalat maliyetleri ve mevzuatı işlem tarihinde resmî kaynaklardan kontrol edilmelidir. Ürün başı fabrika fiyatı ile Türkiye'ye ulaşan tekli ürün maliyeti aynı değildir. Bu dosya güncel stok veya vergi/ithalat hesabı sunmaz.

## 9.3. Donanım satın alma kapıları

Bir cihaz, yalnızca aşağıdaki kapıları geçiyorsa aday olarak tutulur:

1. **İşlev:** Mevcut telefonda gerçek çift yönlü ses; kamera gerekiyorsa resmî erişim/aktarım yolu.
2. **Kontrol:** Kullanıcının açık bir girişle oturumu başlatıp sonlandırabilmesi; gereken sohbet hedefleme yeteneği ayrıca doğrulanır.
3. **Güvenlik:** Tanımlanabilir üretici, sağlam güç yönetimi, uygunluk ve batarya belgeleri, güvenilir garanti/satış sonrası destek.
4. **Ergonomi:** Uzun kullanımda konfor, uygun ses seviyesi, pratik şarj ve yeniden bağlantı.
5. **Geliştirme:** Belgeli API/SDK, gerçek cihaz ve bölge uyumluluğu, sürdürülebilir güncelleme politikası.
6. **Ekonomi:** Ürün + aksesuar + garanti + kargo/ithalat + bakım ve geliştirme zamanı dahil toplam maliyet.

Kapılar geçilmeden kamera çözünürlüğü veya pazarlama puanına göre satın alma yapılmaz. Arıza belirtisi görülen cihaz yeniden test amacıyla takılmaz, şarj edilmez veya firmware müdahalesine sokulmaz; güvenli üretici/satıcı yönlendirmesi alınır.

## 9.4. Bütçe modeli — tarihsel maliyet ve gelecek harcama

| Kalem | Durum |
|---|---|
| İlk OEM gözlük | Ekim 2026'da 3.800 TL ödenen deneme ünitesi; iade başvurusu yapıldı, nihai bedel iadesi bu dosyada doğrulanmadı |
| Mevcut kulaklık, telefon, saat | Yeni satın alma maliyeti öngörülmüyor |
| Yeni LUMA yazılım altyapısı | Dondurulan strateji kapsamında ayrı backend veya model API bütçesi yok |
| Gelecek gözlük | Bütçe belirlenmedi; karar anında gerçek fiyat, destek ve fayda karşılaştırılacak |
| ChatGPT | Mevcut kullanım/plan koşullarına bağlı; ücretsiz veya sınırsız kullanım vaat edilmez |

Bu model portföyde yatırımcı mali tablosu olarak değil, tasarım tercihinin maliyet gerekçesi olarak kullanılmalıdır.

# 10. Prototip vakası ve çıkarımlar

## 10.1. Gerçek deney: ilk akıllı gözlük

Ekim 2026'da Türkiye'deki bir pazaryerinden AI-Vares/Marbar markasıyla satılan düşük maliyetli bir kamera gözlüğü satın alındı. Amaç üretim donanımı tasarlamak değil, ses ve kamera girişleriyle günlük AI kullanımının nasıl hissettirdiğini anlamaktı.

Cihaz AIBuds eşlikçi uygulaması, “Hey Turbo” uyandırma komutu, fiziksel sürgülü güç anahtarı, dokunmatik alan ve kamera kontrolü sundu. Uygulamada görülen `563B-E1769` cihaz kimliği, yaklaşık 1,67 GB kullanılabilir depolama ve `AiGlassDb_...` Wi-Fi adı, MT5 Ultra ailesine benzer bir OEM platformu düşündürdü. **Kesin anakart, SoC, revizyon ve üretici kimliği fiziksel inceleme veya üretici belgesiyle doğrulanmadı.**

### Başarılı gözlemler

- iPhone ile Bluetooth ses bağlantısı kuruldu; ChatGPT Live üzerinden gerçek bir çift yönlü görüşme yapıldı.
- Mikrofon sessiz ortamda kullanışlı bulundu; arka plan gürültüsü belirgin biçimde iletilebiliyordu. Bu nitel gözlemdir, laboratuvar testi değildir.
- Üreticinin kendi asistanında sesli komutla fotoğraf çekme ve AI görsel analizi denendi; deneyim zaman zaman yavaş ve dil açısından tutarsızdı.
- Gözlüğün kullanım biçimi, uzun vadeli giyilebilir AI fikrinin ergonomik çekiciliğini gösterdi.

### Başarısız gözlemler

- Güç anahtarı OFF konumundayken cihazın elektronik olarak aktif kalması ve kamera düğmesiyle fotoğraf çekebilmesi gözlendi.
- Şarj kutusunda tekrar eden sesler, düzensiz LED davranışı ve hafif cızırtı oluştu; sorun yeniden ortaya çıktı.
- Kullanım durduruldu ve kusurlu ürün iade talebi oluşturuldu. Arıza görüntüleri kaydedildi.

Elektriksel kök neden tespit edilmedi. Sorunun güç anahtarı, şarj etkileşimi veya firmware ile ilişkili olması olasıdır; tüm OEM ailesinin kusurlu olduğu, bataryanın hasarlı olduğu veya belirli bir PMIC arızasının kanıtlandığı ileri sürülmez.

## 10.2. Araştırılan ama doğrulanmayan geliştirme yolları

AIBuds/TopStep SDK'ları ve HeyCyan/CyanBridge gibi ayrı OEM ekosistemlerine ait alternatif yazılım projeleri incelendi. Bunların varlığı, denenen cihazla tam uyumluluğu, kamera erişimini veya özel wake-word değişimini kanıtlamadı. DVYEN G2 Pro, AIMB-G2 ve diğer OEM aileleri olası alternatifler olarak araştırıldı; satın alınmış veya geliştirilmiş ürünler değildir. Aynı kasa, işlemci ismi veya benzer uygulama ismi, aynı firmware/protokol anlamına gelmez.

## 10.3. Pivot: Gözlükten deneyim katmanına

İlk plan ayrı bir companion uygulama, BLE/Wi-Fi araştırması ve kişisel ajan yönlendiricisi geliştirmeyi de içeriyordu. Projelerin ChatGPT'ye taşınmasıyla böyle bir yapının zaman ve bakım maliyeti, birkaç dokunuşu ortadan kaldırma amacına göre orantısız hale geldi.

Yeni karar: mevcut ChatGPT çalışma alanları korunacak, telefon ve mevcut ses donanımı kullanılacak, DropI için saat gibi ayrı bir kanal gerektiğinde değerlendirilecek. Gözlük tarafı, daha güvenilir donanım ve resmî erişim olanağı oluşana kadar bekletilecek.

**Portföyde öne çıkarılacak sonuç:** Bu deney, bir giyilebilir AI fikrini satın alınabilir donanımla sınamak, temel sesli etkileşimi göstermek, teknik ve ekonomik engelleri teşhis etmek ve gereksiz sistem geliştirmeden vazgeçmek açısından değerli bir erken ürün keşfidir.

# 11. Mahremiyet, güvenlik ve erişilebilirlik

## 11.1. Mahremiyet tasarımı

- Sesli oturum kullanıcı tarafından başlatılır; durum görünür veya anlaşılır olmalıdır. Sürekli ve gizli ortam kaydı temel ürün davranışı değildir.
- Kamera sadece açık çekim isteğiyle etkinleşir. Donanımın görünür çekim göstergeleri devre dışı bırakılmaz; üçüncü kişilerin mahremiyeti gözetilir.
- Analiz için gerekli minimum görüntü veya not paylaşılır. Kişisel belge, ekran, yüz ve hassas bilgilerin aktarımı konusunda kullanıcı kontrolü sağlanır.
- Veri saklama, silme ve model eğitimi ayarları kullanılan sağlayıcıların güncel koşullarına tabidir. LUMA, ChatGPT'ye gönderilen verilerin tamamen yerel kaldığını iddia etmez.
- DropI kayıtlarının teslim durumu ve hata kayıtları, içeriklerin gereksiz kopyalanmasına yol açmamalıdır. Hassas veri uygulama günlüklerine yazılmamalıdır.

## 11.2. Tehditler ve güvenlik gereksinimleri

| Risk | Önleyici tasarım |
|---|---|
| Yanlışlıkla mikrofon/kamera açılması | Bilinçli tetikleme, durum göstergesi, hızlı iptal |
| Yanlış proje bağlamı | Hedef doğrulaması ve kısa geri bildirim; şüphede manuel seçim |
| İzinsiz not veya görev gönderilmesi | İzinli hedef, gerekli işlemlerde onay, doğrulanmış sonuç |
| Hesap veya token sızıntısı | Resmî oturum mekanizmaları; güvenli yerel depolama; web sitesinde gerçek kimlik bilgisi yok |
| Rootlu telefon riski | Ayrı deney ortamı, günlük hassas hesaplar için varsayılan olmayan yol |
| Donanım/şarj arızası | Güvenilir tedarik, normal kullanım talimatı, arızada kullanımın durdurulması |
| Ağ kesintisi | Hata bildirimi, güvenli manuel dönüş; DropI için uygun yerel kuyruk |
| Oturum kapanmaması | Görünür durum, kapanış doğrulaması, fiziksel/uygulama üzerinden sonlandırma |

LUMA güvenlik, acil yardım, tıbbi karar veya araç sürüşü için garantili bir sistem değildir. Yapay zekâ cevapları hata içerebilir. Kullanıcının dikkatini gerektiren ortamlarda cihaz etkileşimi ikincil tutulmalıdır.

## 11.3. Erişilebilirlik

Ses, ekranla sürekli etkileşim ihtiyacını azaltabilir; ancak herkes için tek ve yeterli arayüz değildir. Kullanıcı fiziksel düğme, ekran veya metin alternatifini seçebilmelidir. Türkçe/İngilizce konuşma kalitesi, gürültü, aksan ve işitme konforu gerçek testlerle değerlendirilmelidir. Yanıtın kesilmesi ve oturumun kapatılması kolay olmalıdır. Sağlık veya erişilebilirlik performansı klinik olarak doğrulanmış gibi sunulmaz.

# 12. Başarı ölçümü ve kabul kriterleri

LUMA'nın performansı için henüz sistematik nicel veri toplanmamıştır. Aşağıdaki değerler **önerilen geliştirme hedefleri ve kabul eşikleridir**, ölçülmüş sonuçlar değildir. İlk deneme ses bağlantısının mümkün olduğunu gösterir; hız, pil, hatasızlık ve kullanıcı memnuniyeti hakkında genellenebilir sonuç çıkarmaz.

| Ölçüt | Önerilen hedef | Ölçüm yöntemi |
|---|---|---|
| Belirli sohbeti açıp Live başlatma | Telefona dokunmadan doğru sohbet | Her hedef sohbet için uçtan uca görev testi |
| Başlatma güvenilirliği | En az 19/20 başarılı deneme | Kilitli/açık telefon ve farklı ağ koşulları ayrı raporlanır |
| Sonlandırma güvenilirliği | 20/20 doğrulanmış kapanış veya açık hata | Mikrofon ve oturum durumu kontrol edilir |
| Yanlış proje hedefleme | 0/20 | Hedef sohbet ve oturum kimliği gözlemlenir |
| Etkileşim maliyeti | Manuel yönteme göre anlamlı adım ve dikkat azalması | Aynı görev için dokunuş, süre ve dikkat değişimi karşılaştırılır |
| Ses bağlantısı | 30 dakikalık görüşmede sürekli yeniden eşleştirme gerekmemesi | Sessiz ve gündelik gürültülü ortamda tekrarlanır |
| Pil ve konfor | Kullanıcının olağan çalışma oturumlarını karşılayacak süre | Müzik değil gerçek konuşma, bekleme ve yeniden başlatma ayrı ölçülür |
| DropI teslimi | Kayıp veya çift kayıt olmaması | Ağ kesintisi, yeniden gönderim ve iptal senaryoları |
| Görsel kontrol | Kullanıcı isteği dışında görüntü yakalanmaması | İzin, çekim göstergesi ve iptal testleri |
| Bakım maliyeti | Güncelleme sonrası sürekli elle düzeltme gerektirmemesi | İşletim sistemi ve uygulama sürümleri değiştikçe regresyon kontrolü |

**Go/no-go eşiği:** Belirli mevcut ChatGPT proje sohbetinde sesli görüşme başlatma ve kapatma deneyimi, normal manuel yöntemden daha az sürtünme yaratmıyorsa LUMA için yeni yazılım veya donanım yatırımı yapılmaz. Alternatif olarak yeni gözlük bugün telefonla yapılamayan, belirgin değer taşıyan ve güvenli bir görsel etkileşim sunmalıdır. Tek başına teknoloji merakı, günlük kullanım için kabul kriteri sayılmaz.

# 13. Yol haritası ve riskler

## 13.1. Fazlar

| Faz | Teslimat / amaç | Durum ve geçiş koşulu |
|---|---|---|
| **0 — Discovery** | İhtiyaç analizi, OEM araştırması, fiziksel prototip denemesi | Tamamlanan erken keşif |
| **1 — Voice validation** | Bluetooth ile ChatGPT Live deneyimini doğrulama | İlk ünitede nitel ön doğrulama gerçekleşti |
| **2 — Native access** | Belirli sohbeti açma, Live başlatma ve kapatma yolunu bulma | Beklemede; resmî veya düşük bakım gerektiren yöntem gerekir |
| **3 — Wearable selection** | Gerekli olduğunda güvenilir, güncel gözlük seçimi | Faz 2 veya yeni anlamlı görsel fayda doğrulanırsa |
| **4 — Selective vision** | İzinli tek kare yakalama ve uygun AI bağlamına aktarım | Belgeli SDK ve gerçek cihaz/bölge uyumu şart |
| **5 — Experience refinement** | Güvenilirlik, konfor, mahremiyet ve kullanım süreleri | Gerçek test verisi ve fayda ölçümüyle |
| **Paralel, opsiyonel — DropI capture** | Wear OS üzerinden hızlı kayıt | DropI için bağımsız, gerçek ihtiyaç oluştuğunda; LUMA'yı yeniden açma şartı değil |

## 13.2. Proje durumu

LUMA aktif geliştirme aşamasında değildir. Son tasarım kararı, mevcut araçların yeterli olduğu alanlarda yeni sistem geliştirmemek ve entegrasyon olgunlaşmasını beklemektir. Bu karar gözlük fikrinden vazgeçmek değil, kaynakları gerçek fayda sağlayan projelerde kullanmaktır.

### Yeniden açma tetikleyicileri

- ChatGPT'nin belirli proje sohbetinde Voice başlatma ve bitirme için uygun resmî erişim mekanizması sağlaması.
- Telefon kilitliyken çalışabilen, doğru sohbeti hedefleyen, sürdürmesi kolay ve gerçek cihazda doğrulanmış bir alternatifin ortaya çıkması.
- Güvenilir bir akıllı gözlüğün belgeli kamera/ses erişimiyle bugün mevcut yöntemlerin sunmadığı anlamlı bir işlev sağlaması.

## 13.3. Risk kaydı

| Risk | Öncelik | Yönetim stratejisi |
|---|---|---|
| ChatGPT sohbet hedefleme desteği bulunmaması | Kritik | Projeyi beklet; uygulama içi manuel kullanım korunur |
| Bölgesel SDK veya cihaz kısıtı | Yüksek | Satın almadan önce resmi destek ve hesap/bölge kontrolü |
| Markasız donanım revizyonu ve güç sorunları | Yüksek | Tanımlanabilir üretici, kalite belgeleri, güvenilir satıcı ve iade desteği |
| Uygulama güncellemesiyle otomasyonun bozulması | Yüksek | Koordinat tabanlı makrolardan kaçın; resmî entegrasyon önceliği |
| Gereksiz paralel AI altyapısı | Yüksek | ChatGPT-native mimari ve net kapsam dışı listesi |
| Pil ömrü veya mikrofon kalitesinin yetersizliği | Orta | Gerçek konuşma testleri; cihazı göreve göre seçme |
| Kişisel verilerin gereksiz paylaşılması | Yüksek | Minimum veri, açık izin, görünür kayıt ve kullanıcı kontrolü |
| LUMA'nın zaman tüketen bir yan projeye dönüşmesi | Yüksek | Go/no-go eşikleri; yalnızca ölçülebilir fayda için yeniden başlatma |

---

# 14. Portföy mikro sitesi — tasarım ve hazır içerik

Bu bölüm, yaklaşık on projenin yer aldığı bir okul veya kişisel portföy sitesindeki tek bir detay sayfası için içerik ve tasarım şartnamesidir. Ana sayfa kartı kısa, LUMA detay sayfası ise zengin bir ürün case study olmalıdır. Aşağıdaki metinler yayımlanabilir taslaklardır; teknik dosyanın tamamını ziyaretçiye göstermek gerekmez.

## 14.1. Marka kimliği

**Ad:** LUMA  
**Kategori:** Wearable AI / Human–AI Interface  
**Ana motto (EN):** Intelligence, within reach.  
**Ana motto (TR):** Yapay zekâ, hayatın doğal akışında.  
**İkincil motto:** Less friction. More flow.  
**Marka kişiliği:** Sakin, modern, insani, ölçülü, işlevsel.  
**Dil:** Teknoloji jargonu yerine insan deneyimi; teknik ayrıntılar istenirse açılır.  
**Konumlandırma:** Bir donanım markası değil, kişisel AI erişim deneyimi.

LUMA adı konsept marka olarak kullanılır. İsim veya logo üzerinde tescil iddiası yapılmaz; gerçek ticari yayından önce marka ve alan adı uygunluğu ayrıca kontrol edilmelidir.

### Önerilen görsel sistem

| Öğe | Tasarım kararı |
|---|---|
| Arka plan | Koyu grafit `#101216`; açık temada kırık beyaz `#F5F7FA` |
| Metin | Koyu temada `#F3F5F7`, ikincil metin `#B6BEC9` |
| Vurgu | Yumuşak mint `#8CF0CC`; sınırlı kullanımla aktif bağlantı ve etkileşim |
| İkinci vurgu | Soluk mavi `#8FA9FF`; sistem diyagramı ve görsel derinlik |
| Tipografi | Inter veya sistem sans-serif; büyük ama sade başlıklar; teknik etiketlerde monospace |
| Logo fikri | L harfi ve ince ışık/yörünge izi; soyut ses dalgası veya lens çağrışımı |
| Fotoğraf dili | Gerçekçi gözlük formu, açık kulak tasarımı, çalışma masası ve doğal ışık |
| Animasyon | Hafif ses dalgası ve bağlantı akışı; azaltılmış hareket tercihini destekle |

Renkler ve tipografi öneridir; nihai kontrast erişilebilirlik testi yapılmalıdır. Yapay üretim görselleri `Concept render` / `Konsept görseli` olarak etiketlenmelidir. Meta veya başka markaların ticari görselleri izin/lisans koşulları dışında kullanılmamalı; LUMA'ya ait üretilmiş donanım olarak gösterilmemelidir.

## 14.2. Ana portföy kartı

**Başlık:** LUMA  
**Alt başlık:** Wearable AI Interface  
**Durum etiketi:** Concept · Hardware PoC  
**Kart açıklaması:** Kişisel ChatGPT çalışma alanlarına ses ve gelecekte görsel algılama üzerinden erişmeyi hedefleyen düşük sürtünmeli giyilebilir yapay zekâ deneyimi.  
**Etiketler:** AI · Wearables · Bluetooth · Multimodal UX · ChatGPT  
**Bağlantı metni:** Projeyi incele / Explore case study

## 14.3. Hero bölümü

**Üst etiket:** HUMAN–AI INTERACTION / CONCEPT CASE STUDY

# Yapay zekâ, hayatın doğal akışında.

LUMA, kişisel AI çalışma alanlarını giyilebilir ses arayüzleri ve isteğe bağlı görsel algılama ile günlük yaşamın parçası haline getirmeyi hedefler. Daha az ekran, daha az dikkat değişimi, daha doğal bir iletişim.

**Birincil CTA:** Deneyimi keşfet → sayfanın kullanım senaryoları bölümüne kaydır.  
**İkincil CTA:** Teknik mimari → sistem diyagramı bölümüne kaydır.  
**Durum açıklaması:** Ürün konsepti · Bluetooth ses ön doğrulaması · Tam entegrasyon yol haritasında.

**Hero görsel brief'i:** Grafit arka plan üzerinde sade, ince siyah bir gözlük. Bir köşede minimal mikrofon dalgası, diğer köşede kontrollü kamera girişini temsil eden küçük bir nokta. Arkasında telefonun soyut sohbet kartları. Gözlük ekranında hologram veya AR görüntüsü gösterilmemeli; LUMA'nın ekran içi projeksiyon yeteneği kapsamda değildir.

**Alt metin (alt text):** LUMA konsept gözlüğü ile telefondaki kişisel yapay zekâ çalışma alanı arasında ses ve görüntü etkileşimini gösteren illüstrasyon.

## 14.4. Problem bölümü — “Bir düşünce kaç dokunuşa mal olur?”

Bir fikri yakalamak veya bir soru sormak çoğu zaman birkaç küçük adım gerektirir: telefonu almak, uygulamayı açmak, doğru sohbeti bulmak, konuşmayı başlatmak. LUMA bu tekrar eden adımları sorguluyor. Amacı daha fazla teknoloji üretmek değil, teknolojiye erişimi kolaylaştırmak.

**Görsel önerisi:** Yan yana iki deneyim akışı. Solda geleneksel `Telefon → Uygulama → Proje → Sohbet → Voice`; sağda hedef `Sesli niyet → Doğru sohbet → Konuşma`. Sağ akışın üzerinde `Hedef deneyim` etiketi olmalı. Gerçekte kaç dokunuş veya saniye kazanıldığı ölçülmediğinden sayısal fayda iddiası kullanılmamalı.

## 14.5. Çözüm bölümü — “Bir arayüz. Birçok bağlam.”

LUMA'nın temel fikri, yapay zekânın kendi çalışma alanında kalmasıdır. Giyilebilir cihaz ses ve görsel etkileşim sağlar, telefon erişimi yönetir, ChatGPT ise kullanıcının mevcut öğrenme ve üretkenlik bağlamını taşır. DropI, kısa fikirlerin ve notların hızlı yakalanması için bağımsız bir kanal olarak düşünülür.

**Üç özellik kartı:**

- **Speak naturally** — Mevcut AI çalışma alanlarında sesli iletişim; klavye ve ekran arasında sürekli geçiş yapmadan düşünme.
- **Capture the moment** — Bir fikri, notu veya uygun durumda tek kareyi açık kullanıcı komutuyla yakalama; doğru hedefe güvenilir teslim.
- **Stay in context** — AI bağlamını yeniden kurmadan mevcut proje sohbetleriyle çalışma; hedeflenen otomatik sohbet seçimi platform desteğine bağlı.

## 14.6. Ekosistem bölümü

**Başlık:** Your AI, where you need it.

| ENGRAM | PACE | VERA | DropI |
|---|---|---|---|
| Learn | Focus | Think | Capture |
| Dil pratiği ve öğrenme | Çalışma ve planlama | Kişisel AI desteği | Hızlı fikir ve not yakalama |

Merkezde `LUMA — interaction layer`, çevrede dört ayrı çalışma alanı. Bağlantılar hedef etkileşimleri temsil etmeli; uygulanmış API bağlantıları gibi çizilmemeli. DropI bağlantısının ayrı entegrasyon rotası olduğu belirtilmeli.

## 14.7. İnteraktif konsept demo — isteğe bağlı

Mikro sayfada gerçek ses kaydı veya API gerektirmeyen, düğmeyle ilerleyen bir hikâye demosu bulunabilir. Her zaman görünür `Simulated experience / Temsili deneyim` etiketi taşımalıdır.

| Adım | Gösterilecek kullanıcı arayüzü | Metin |
|---|---|---|
| 1 | Bekleme durumunda ince ses halkası | “LUMA, ENGRAM'ı aç.” |
| 2 | Hedef kartı ve durum göstergesi | “ENGRAM / Speaking practice” — hedef akış örneği |
| 3 | Kısa animasyonlu dalga ve iki sohbet balonu | Kullanıcı ve yapay zekâ örnek diyaloğu |
| 4 | Kapanış simgesi | “Görüşmeyi bitir.” |
| 5 | Başlangıca dönme düğmesi | “Başka bir senaryoyu keşfet.” |

Kullanıcı Flow, Learn, Capture ve See sekmeleri arasında geçebilir. Demo örnek metinlerle çalışır; mikrofon izni, gerçek ChatGPT oturumu, kullanıcı kimliği veya fotoğraf yükleme gerektirmez. Ses dalgası animasyonu gerçek ses verisi değildir. Bir “Demo başlat” düğmesi gerçek donanımı tetiklemiyorsa bunu açıkça belirtmelidir.

## 14.8. Teknik mimari bölümü

**Başlık:** The intelligence stays. The interface evolves.

**Metin:** LUMA, kişisel AI bağlamını yeni bir sunucuya kopyalamak yerine ChatGPT'nin mevcut proje yapısını temel alır. Bluetooth ses cihazları ilk etkileşim kanalını oluşturur. Belgelenmiş kamera erişimi ve Wear OS hızlı kayıt gibi yetenekler, yalnızca gerçek ihtiyaç ve platform desteği olduğunda eklenir.

**Teknik etiketler:** Bluetooth Audio · ChatGPT Projects · iOS / Android · Wear OS · Conditional Wearables SDK

**Mimari diyagram:** `Wearable ↔ Phone / OS ↔ ChatGPT Projects` ve ayrı `Watch / phone → DropI` rotası. Hedeflenen otomasyonları kesikli çizgiyle göster.

## 14.9. Case study — “Bir günlük prototipten ürün kararına”

Erken donanım deneyi, akıllı gözlük üzerinden ChatGPT ile konuşmanın mümkün ve doğal hissettirdiğini gösterdi. Buna karşın güvenilir olmayan güç yönetimi ve belirli bir proje sohbetini otomatik başlatmadaki platform sınırlamaları, ilk donanım yaklaşımının sürdürülebilir olmadığını ortaya koydu.

LUMA bu deneyimden sonra yön değiştirdi: ayrı bir AI altyapısı inşa etmek yerine mevcut çalışma alanlarını ve güvenilir erişim yollarını önceleyen bir arayüz konseptine dönüştü. Donanım yatırımı ve özel yazılım geliştirmesi, gerçek fayda doğrulanana kadar beklemeye alındı.

**Gerçek sonuç kartları:**

- `Bluetooth Voice` — Gerçek cihazla ön doğrulandı.
- `Project-native context` — Platform özellikleri üzerine kurulan tasarım yaklaşımı.
- `Hands-free targeted sessions` — Henüz doğrulanmamış ürün hedefi.
- `Hardware strategy` — Düşük maliyetli OEM araştırmasından güvenilir, belgeli donanıma geçiş kararı.

Kullanıcıya ait arıza videoları, cihaz kimlikleri ve sipariş ekranları kamuya açık sayfada kullanılacaksa kişisel veriler ve seri/hesap bilgileri gizlenmelidir. Satıcı adı, tüketici uyuşmazlığı ve detaylı arıza tartışması kamuya açık ürün tanıtımında gerekli değildir.

## 14.10. Gelecek ve kapanış

**Başlık:** Designed for the next generation of personal AI.

LUMA'nın sonraki adımı, daha fazla donanım satın almak değil, daha güvenilir ve daha doğal bir bağlantının mümkün olduğu zamanı yakalamaktır. ChatGPT'nin sohbet erişimi ve olgun giyilebilir geliştirici ekosistemleri geliştikçe, ses öncelikli bu konsept seçici görsel algılama ve kısa etkileşimlerle genişleyebilir.

**Kapanış metni:** Yapay zekânın değeri, kaç cihazda çalıştığında değil, insanın yaptığı işe ne kadar doğal eşlik edebildiğinde ortaya çıkar.

**CTA:** Diğer projeleri keşfet / Back to all projects.

## 14.11. Sayfa bilgi mimarisi

| Sıra | Bölüm | Bileşen | Amaç |
|---|---|---|---|
| 01 | Hero | Görsel, başlık, durum etiketi, iki CTA | Konsepti ilk bakışta anlat |
| 02 | Problem | Karşılaştırmalı etkileşim akışı | Neden gerekli olduğunu göster |
| 03 | Solution | Üç özellik kartı | Değer önerisini özetle |
| 04 | Experience | Senaryo sekmeleri veya statik kartlar | Nasıl kullanılacağını canlandır |
| 05 | Ecosystem | Proje ilişkileri | Portföydeki diğer AI sistemlerine bağla |
| 06 | Architecture | Sistem diyagramı, teknik notlar | Gerçekçi teknik yaklaşımı göster |
| 07 | Validation | Doğrulanan / hedeflenen ayrımı | Portföy güvenilirliği sağla |
| 08 | Roadmap | Kısa zaman çizgisi, koşullu ilerleme | Projenin durumunu açıkla |
| 09 | FAQ | Açılır/kapanır sorular | Belirsizlikleri çöz |
| 10 | Footer | Projelere dön, kaynak/konsept notu | Doğal gezinme |

### Mobil ve erişilebilir deneyim

Kartlar küçük ekranda tek sütuna geçmeli. Uzun tablolar yatay taşma yerine özet kartlara dönüştürülebilir. Metin ve CTA klavye ile erişilebilir olmalı; odak göstergeleri, semantik başlıklar, metin alternatifleri ve hareket azaltma desteği bulunmalıdır. Diyagramların metinsel karşılığı olmalı; durum etiketleri yalnızca renkle anlatılmamalıdır.

### Web uygulama kapsamı

Statik HTML/CSS/JS, Astro, React veya mevcut portföyün kullandığı framework yeterlidir. Yeni backend gerekmez. Mikro sayfa tek slug altında yayınlanır; gerçek ChatGPT API anahtarı, kişisel sohbet URL'leri veya DropI kimlik bilgileri frontend'e konulmaz. Demo durumları istemci tarafında temsili verilerle yönetilebilir. Gerçek mikrofon erişimi bu tanıtımın gereksinimi değildir.

## 14.12. SEO ve paylaşım metinleri

| Alan | Önerilen içerik |
|---|---|
| Slug | `/projects/luma` |
| HTML title | LUMA — Giyilebilir Yapay Zekâ Arayüzü · Proje Portföyü |
| Meta description | LUMA, ChatGPT projelerini ses ve seçici görsel etkileşimle günlük yaşama taşımayı hedefleyen giyilebilir AI konsepti ve donanım ön doğrulaması. |
| OG title | LUMA — AI within reach |
| OG description | Daha az ekran, daha doğal etkileşim. ChatGPT-native bir giyilebilir AI arayüzü için konsept ve prototip case study. |
| Anahtar kavramlar | Wearable AI, smart glasses, human–AI interaction, ChatGPT Projects, voice interface, Wear OS, Bluetooth |
| OG görseli | 1200×630 önerilen kompozisyon: konsept gözlük, LUMA sözcük markası ve küçük `Concept` etiketi |

### İngilizce kısa portföy metni

**LUMA — AI within reach.**  
LUMA is a wearable AI interface concept designed to make existing personal AI workspaces more accessible through natural voice interaction and optional visual input. An early hardware proof of concept validated Bluetooth-based ChatGPT voice communication. The next stage explores reliable, context-specific session access and documented wearable integrations without duplicating the user's existing AI infrastructure. Development is currently on hold pending platform maturity and a clear reduction in interaction friction.

### Yapılandırılmış proje verisi örneği

```json
{
  "id": "luma",
  "slug": "/projects/luma",
  "name": "LUMA",
  "subtitle": "Wearable AI Interface",
  "status": "concept-hardware-poc",
  "developmentState": "on-hold",
  "summary": "ChatGPT-native, ses öncelikli giyilebilir AI deneyimi konsepti.",
  "tags": ["Artificial Intelligence", "Wearables", "Human-AI Interaction", "Voice UX"],
  "verified": ["Bluetooth voice conversation with ChatGPT on iPhone"],
  "planned": ["Targeted project-chat voice sessions", "Selective visual input", "Optional Wear OS capture"],
  "commercialProduct": false
}
```

Bu veri portföy kartı veya içerik yönetimi için örnektir. Mevcut bir uygulama rotası veya yayına alınmış internet sitesi olduğunu göstermez.

# 15. Sık sorulan sorular

**LUMA gerçekten üretilmiş bir akıllı gözlük mü?**  
Hayır. LUMA bir giyilebilir yapay zekâ arayüzü konseptidir. Erken aşamada piyasadan alınan bir kamera gözlüğüyle Bluetooth üzerinden ChatGPT Voice deneyimi test edilmiştir. Özel LUMA gözlüğü üretilmemiştir.

**Kendi yapay zekâ modelini mi kullanıyor?**  
Hayır. Temel tasarım, kullanıcının ChatGPT içindeki mevcut çalışma alanlarını korur. Kendi modelini, ayrı proje belleğini veya paralel ajan sunucusunu zorunlu kılmaz.

**Hey LUMA diyerek ENGRAM'ı açabiliyor muyuz?**  
Bu hedeflenen deneyimdir. Önceden belirlenen sohbet içinde Voice başlatma ve sesle kapatma işleminin güvenilir uçtan uca otomasyonu henüz doğrulanmamıştır. Manuel proje sohbeti seçimi bugünkü geri dönüş yoludur.

**Kamera olmadan çalışabilir mi?**  
Sesli etkileşim için kamera gerekli değildir. Öncelik uygun ses cihazıdır; görsel analiz için telefon kamerası veya ileride belgeli erişim sunan gözlük kullanılabilir.

**LUMA bütün gün açık mı kalıyor?**  
Temel tasarım sürekli kayıt yerine ihtiyaç anında etkinleşmeyi hedefler. Gerçek pil ve oturum süresi seçilen donanıma ve uygulama koşullarına bağlıdır. Kesintisiz bütün gün görüşme vaat edilmez.

**Kullanıcının gördüğü her şeyi analiz ediyor mu?**  
Hayır. Seçici, açık komutla başlayan görsel yakalama hedeflenir. Sürekli ortam algılama veya gizli kayıt kapsam dışıdır.

**DropI ile nasıl ilişkili?**  
DropI hızlı yakalama sistemidir. LUMA onun yerine geçmez; gelecekte sesli notu veya izinli görseli DropI'a aktaracak küçük bir istemci veya mevcut entegrasyon değerlendirilebilir.

**Galaxy Watch8 gözlüğün yerini alabilir mi?**  
Kısa kayıt ve komutlarda uygun bir alternatif olabilir. Kamera görüş açısı ve uzun sesli konuşma deneyimi farklıdır; her cihaz kendi görevine göre seçilir. Özel saat entegrasyonu henüz doğrulanmamıştır.

**Neden şu anda geliştirme beklemede?**  
Belirli ChatGPT sohbetine sıfır dokunuşla erişim için güvenilir, sürdürülebilir yöntem henüz doğrulanmadı. Proje yeni bir sistemin bakım yükünü yaratmak yerine doğru teknolojik koşulları beklemeyi tercih ediyor.

**Ne zaman yeniden geliştirilecek?**  
Resmî sohbet erişimi, güvenilir otomasyon veya belirgin değer sunan belgeli giyilebilir donanım oluştuğunda. Belirli bir tarih veya ticari çıkış taahhüdü yoktur.

# 16. Audit ve yayın kontrolü

Bu bölüm portföy sayfasını değerlendirecek insan veya yapay zekâ denetçisi için kaynak kontrol listesidir. Teknik rapor içeriğinin tamamı kamuya açık sayfaya kopyalanmak zorunda değildir; ana anlatı, kanıt durumu ve görsel sistem korunmalıdır.

## 16.1. İçerik doğruluğu

- [ ] LUMA'nın ürün konsepti ve donanım ön doğrulaması statüsü açıkça belirtiliyor.
- [ ] Tamamlanmış ürün, satışa çıkmış cihaz, hazır companion veya uygulama entegrasyonu iddiası yok.
- [ ] Gerçek Bluetooth Voice denemesi, gelecekteki özel sohbet başlatma ve kamera otomasyonundan ayrılıyor.
- [ ] ChatGPT Projects bağlamına dışarıdan programatik erişim varmış gibi anlatılmıyor.
- [ ] Demo, örnek diyalog ve yapay görseller temsili olarak etiketleniyor.
- [ ] İlk donanım arızası tek bir üniteye ait gözlem olarak anlatılıyor; kök neden veya bütün üretici ailesi hakkında kanıtsız hüküm yok.
- [ ] İade başvurusu yapılmış olması tamamlanmış para iadesi olarak sunulmuyor.
- [ ] Gerçek kullanıcı sayısı, başarı oranı, gecikme, pil süresi, maliyet tasarrufu veya ticari iş birliği uydurulmuyor.

## 16.2. Ürün ve teknik audit

- [ ] Misyon, vizyon ve problem anlatısı açık ve tutarlı.
- [ ] ENGRAM, PACE, VERA ve DropI rolleri doğru bağlamda yer alıyor.
- [ ] ChatGPT-native mimari ve ayrı backend kurmama kararı korunuyor.
- [ ] Donanım satın alma ve SDK bölge desteği koşullu ifade ediliyor.
- [ ] Siri, Android, Wear OS ve ChatGPT Voice yetenekleri ayrı ayrı doğrulanıyor; birbirlerinin yerine geçmiyor.
- [ ] Sesli oturum, görüntü yakalama ve kayıt tesliminde güvenli iptal ve hata durumları ele alınıyor.
- [ ] Mikrofon ve kamera erişimi için kullanıcı izni ve mahremiyet açıklanıyor.
- [ ] Yol haritası kesin teslim tarihi değil, doğrulama kapıları üzerinden ilerliyor.

## 16.3. Arayüz, erişilebilirlik ve teknik web audit

- [ ] Hero metni ilk bakışta neyin tasarlandığını ve durumunu anlatıyor.
- [ ] Ana CTA gerçek bir sayfa bölümüne gidiyor; çalışmayan satın al veya indir düğmesi yok.
- [ ] Mobil görünümde taşan tablo, kırılan başlık veya kesilen içerik yok.
- [ ] Klavye gezintisi, kontrast, alternatif metinler ve hareket azaltma desteği kontrol edildi.
- [ ] Konsept görseli gerçek ürün fotoğrafı gibi sunulmuyor; marka kullanım hakları kontrol edildi.
- [ ] Örnek animasyon veya ses halkası kullanıcı mikrofonu açıkmış izlenimi yaratmıyor.
- [ ] SEO başlığı, açıklama, OG görseli ve proje slug'ı tutarlı.
- [ ] Sayfa mevcut portföy navigasyonuyla uyumlu; diğer projelere doğru bağlantılar veriliyor.
- [ ] Gerçek API anahtarı, özel proje bağlantısı, seri numarası, sipariş kodu veya kişisel yazışma yayımlanmıyor.
- [ ] Kaynak bağlantıları ve durum bilgileri yayın öncesinde yeniden kontrol edildi.

## 16.4. Audit girdisi olarak kısa talimat

Bu dosyayı kullanarak LUMA için tek bir ürün case study mikro sayfası tasarla veya mevcut sayfayı denetle. LUMA'yı teknoloji ürünü gibi görsel ve anlatısal olarak güçlü sun; ancak henüz gerçekleştirilmemiş özellikleri konsept veya hedef olarak işaretle. Projenin merkezinde giyilebilir erişim, ChatGPT-native bağlam ve sürtünmeyi azaltma ilkesi yer almalı. En az hero, problem, çözüm, kullanım senaryoları, ekosistem, mimari, gerçek prototip sonucu, yol haritası ve FAQ bölümlerini değerlendir. Bu dosyadaki gerçek kanıtları abartma; demo ve örnek diyalogları gerçek entegrasyon olarak sunma. Teknik karmaşıklığı artırmadan erişilebilir, mobil uyumlu ve estetik bir sayfa üret. Özel kullanıcı verilerini yayımlama.

# 17. Kaynaklar ve kapsam sınırları

## 17.1. Birincil proje kaynağı

LUMA'nın kişisel proje araştırması, Ekim 2026'daki gerçek gözlük denemesi, cihaz gözlemleri, ChatGPT Voice testi, iade başvurusu, OEM/SDK araştırması, mevcut cihaz envanteri ve sonradan alınan ChatGPT-native mimari ile dondurma kararı. Bu dosya hazırlanırken bu konuşmada anlatılan gözlemler temel alınmıştır. Donanımın kesin çip kimliği, iadenin tamamlanması veya özel yazılımın çalışması bağımsız olarak doğrulanmış kabul edilmez.

## 17.2. Resmî teknik referanslar

Aşağıdaki kaynaklar 5 Aralık 2026 tarihli derlemede kontrol edilen platform bilgilerine dayanak oluşturur. Özellikler, bölgesel erişim, uygulama sürümü ve plan koşulları zamanla değişebilir. Bunlar LUMA'nın özel entegrasyonunun çalıştığına dair kanıt değildir.

- **S1 — OpenAI, Projects in ChatGPT:** https://help.openai.com/en/articles/10169521-using-projects-in-chatgpt — Proje bağlamı ve proje içi araçlar.
- **S2 — OpenAI, ChatGPT Voice:** https://help.openai.com/en/articles/20001274-chatgpt-voice — Ses modları, arka plan görüşmeleri, kullanım ve mikrofon koşulları.
- **S3 — Meta, Wearables Device Access Toolkit:** https://developers.meta.com/wearables/device-access-toolkit/ — Desteklenen gözlüklerde mobil uygulama erişim olanakları.
- **S4 — Meta, Wearables FAQ:** https://developers.meta.com/wearables/faq/ — SDK yetenekleri ve desteklenen ülke/erişim koşulları.
- **S5 — Samsung Türkiye, Galaxy Watch8:** https://www.samsung.com/tr/watches/galaxy-watch/galaxy-watch8-40mm-silver-bluetooth-sm-l320nzsatur/ — Donanım ve desteklenen telefon eşleştirme koşulları.
- **S6 — Ray-Ban, Meta smart glasses FAQ:** https://www.ray-ban.com/global/c/frequently-asked-questions-ray-ban-meta-smart-glasses — Resmî satış kanalları ve eşlikçi uygulama bilgileri.

## 17.3. Ek teknik inceleme için kaynaklar

Bu bağlantılar geliştirme araştırması içindir; aynı donanıma uygulanabilirliği doğrulanmadan işlev vaat edilmemelidir.

- Android Bluetooth ve ses geliştirme belgeleri: https://developer.android.com/develop/connectivity/bluetooth
- Wear OS geliştirme belgeleri: https://developer.android.com/training/wearables
- Apple Kestirmeler kılavuzu: https://support.apple.com/guide/shortcuts/welcome/ios
- CyanBridge / alternatif HeyCyan araştırması: https://github.com/FerSaiyan/Alternative-HeyCyan-App-and-SDK
- AIBudsSDK paket referansı: https://cocoapods.org/pods/AIBudsSDK

## 17.4. Bu derlemede alınan tasarım inisiyatifleri

Portföy marka dili, sloganlar, görsel kimlik, senaryo isimleri (Flow, Learn, Capture, See, Review), örnek komutlar ve diyaloglar, mimari diyagramlar, önerilen veri sözleşmesi, test eşikleri, sayfa bölümleri ve SEO metinleri konsepti tamamlamak amacıyla öneri olarak geliştirilmiştir. Bunlar geçmişte tamamlanmış teknik uygulamalar değildir. VERA'nın kesin rolü, DropI'ın gerçek API sözleşmesi, telefon modelleri ve gelecekteki gözlük seçimi özellikle açık bırakılmıştır. Yeni bir ürün bütçesi, fiyat, SDK bölge uygunluğu veya iade sonucu hakkında doğrulanmamış güncel iddia eklenmemiştir.

---

## Son söz

LUMA'nın çıkış noktası basit bir soruydu: Kişisel yapay zekâmıza erişmek için neden yaptığımız işi bırakmak zorundayız?

İlk fiziksel deneyim, sesli giyilebilir etkileşimin mümkün olduğunu gösterdi. Araştırma ise bu deneyimi gerçekten kolay ve sürdürülebilir hale getirmek için doğru bağlama erişim, güvenilir donanım ve açık platform desteğinin gerekli olduğunu ortaya koydu.

LUMA bu nedenle tek bir gözlük modelinden daha geniş bir fikirdir. İnsan ile kişisel yapay zekâ arasındaki etkileşimi doğal hale getirmeyi hedefleyen, teknolojinin doğru zamanda ve doğru ölçekte kullanılmasını savunan bir ürün tasarımıdır.

**Less friction. More flow.**

[S1]: https://help.openai.com/en/articles/10169521-using-projects-in-chatgpt
[S2]: https://help.openai.com/en/articles/20001274-chatgpt-voice
[S3]: https://developers.meta.com/wearables/device-access-toolkit/
[S4]: https://developers.meta.com/wearables/faq/
[S5]: https://www.samsung.com/tr/watches/galaxy-watch/galaxy-watch8-40mm-silver-bluetooth-sm-l320nzsatur/
[S6]: https://www.ray-ban.com/global/c/frequently-asked-questions-ray-ban-meta-smart-glasses
