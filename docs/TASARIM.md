# Tasarım notları

## Kimlik

Kriz dolu bir piyasada nesilden nesile ayakta kalmaya çalışan bir aile teknoloji şirketi. Herkesin oynayabileceği bir oyun hedefleniyor: öğrenmesi kolay, ustalaşması zor.

## Temel sistemler (prototipte var)

**Üretim hattı ve dinamik darboğaz.** Hat beş istasyondan oluşur: Hammadde → Fabrika → Bellek → Paketleme → Lojistik. Üretim en dar istasyonun kapasitesine eşittir. Olaylar istasyonlara geçici çarpanlar ekler, bu yüzden darboğaz sürekli yer değiştirir. Genişletme kademeli olarak pahalılaşır ve inşaat 1–2 yıl sürer. Toplam kapasite gideri artırdığı için her yeri genişletmek kârlı değildir. Bu yapı Kısıtlar Teorisi'nin (Goldratt) oyunlaştırılmış halidir.

**Pazar.** Pazar yılda %4,5 büyür. Pazar payını teknoloji farkı, itibar ve CEO özellikleri belirler. Üretim talebin altında kalırsa fiyat yükselir, üstüne çıkarsa düşer. Satılamayan ürün stoğa girer ve tutma maliyeti vardır.

**Hisse.** Hisse fiyatı kâr, kasa, itibar, teknoloji farkı ve üretime göre yumuşatılarak hesaplanır. Bazı olaylar piyasa havasını (duygu çarpanı) değiştirir. Oyunun skoru budur.

**Olaylar.** 22 olay kartı vardır. Her kartta 2–3 seçenek bulunur ve kartın etkisi yıllarca sürebilir. Bazı kartlar zincirleme çalışır: balon şişer, sonra patlar; susturulan iddiacı geri döner. Aynı kart 5 yıl içinde tekrar gelmez. Sızıntı olasılığı güvenlik seviyesine bağlıdır.

**Hanedan.** CEO her yıl yaşlanır ve 62 yaşından sonra ölüm riski artar. Sağlık olayında dinlenmek bu riski azaltır. Varislerin 2 özelliği, bir yetenek puanı (1–5), bir hazırlık yüzdesi ve bir sadakat değeri vardır. Kurul desteği = yetenek × 11 + hazırlık × 0,45 + itibar etkisi. %55'in altında kalan aday ancak zorla atanabilir. Seçilmeyen varislerin sadakati düşer ve küsenler restleşme olayını tetikler.

**Mini oyun: sızıntı avı.** Şüphelilere sahte bilgi verirsin. Bilgi rakipte ortaya çıkarsa sızdıran o gruptadır. En fazla 3 tuzak hakkın vardır. Bu aslında ikili aramadır: 5–6 şüpheli 3 turda bulunabilir. "Ekibe bırak" seçeneği sonucu şansa bırakır.

**Sonlar.** 2060'a ulaşmak, iflas (ilk seferde bir kurtarma paketi teklif edilir), kurulun dışarıdan CEO ataması ya da uygun varis olmaması.

## Eğlence ve kolaylık katmanı (v0.2)

- **Danışman Nermin:** durumu okuyup tek bir öneri yapar (darboğazı genişlet, varisi yönetime al, Ar-Ge'yi ayarla). Önerinin yanında tek tıkla uygulama düğmesi bulunur.
- **Zorluk:** Kolay, Normal ve Zor seviyeleri; başlangıç parası, kriz sertliği, kurul eşiği, olay sıklığı ve kurtarma hakkı değişir.
- **Kâr önizlemesi:** her genişletme düğmesinin altında yıllık kâra etkisi yazar.
- **Geri alma:** aynı yıl başlatılan inşaat ücretsiz iptal edilebilir.
- **Otomatik genişletme:** açıldığında, kasa elverirse darboğaz yıl sonunda kendiliğinden genişletilir.
- **Gazete kartları:** olaylar kategori rozetli manşetler olarak gelir. Karar sonrası kasa, itibar, hisse ve teknoloji değişimi rozetlerle gösterilir.
- **Geri bildirim:** yıl sonu bildirimleri, beş yılda bir harf notlu dönem karnesi, konfeti.
- **Başarımlar:** 11 başarım; oyunlar arası tarayıcıda saklanır.
- **Portreler:** her karakterin kimliğinden üretilen çizim yüz; yaşlandıkça saçı ağarır, mühendislerin gözlüğü olur.
- **Kayıt:** oyun tarayıcıya otomatik kaydedilir.

## v0.3 değişiklikleri

- **Sıfırdan başlangıç:** 3 adımlı kuruluş sihirbazı. Ad, aile adı, cinsiyet, yüz (6 seçenek), karakter özellikleri (yeniden çekilebilir), şirket adı, rengi, pazar (oyun kartı, yapay zekâ çipi, mobil çip) ve zorluk seçilir. CEO 30 yaşında ve bekâr başlar. Oyun 2076'da biter.
- **Pazar modeli:** pazar payı artık oyuncunun çip kalitesi, itibarı ve konumu ile üç rakibin kalitesi ve marka gücüne göre hesaplanır. Rakipler her yıl ilerler, oyuncu öne geçince aradaki farkın bir kısmını kapatır.
- **Ürün tasarımı:** Ar-Ge bir birikim üretir. Yeni nesil çip tasarlanınca kalite bu birikime eşitlenir. Çip eskidikçe kalite düşer. Tasarımda ad, pazar, konum (ekonomik, ana akım, premium), özellik (hız, verimlilik, güvenilirlik) ve renk seçilir. 1 yıl sonra lansman ekranı ve inceleme puanı gelir.
- **Aile:** eş arama ekranında tercih (kadınlar, erkekler, fark etmez) sorulur ve 3 aday gelir. Her eş adayının bir özelliği vardır. Farklı cinsiyetten eşlerin her yıl çocuk sahibi olma ihtimali vardır. Her CEO evlat edinebilir. Doğan ya da evlat edinilen çocuğa oyuncu isim koyar.
- **Yöneticiler:** CTO, CFO ve COO. Yetenekleri, sadakatleri ve özellikleri vardır, emekli olunca yerlerine yenileri gelir. Veraset ekranında aile dışı aday olarak çıkarlar. Yönetici seçilirse şirket aile dışına geçer ve soyadı değişir.
- **Güncel olaylar:** CEO skandalı (istifa, geçici CEO, kurulun hükümet görüşüyle geri çağırması), ihracattan devlete %15 pay, gece yarısı gelen gümrük vergisi, devlet ortaklığı, kredili çip fonu ve kredi balonu, veri merkezlerinin yol açtığı bellek kıtlığı, ekipman gecikmesi, yapay zekâya fren çağrısı, rakip hamleleri.
- **Karakterler:** olaylar konuşan bir karakterle gelir: kurgusal Başkan Harlan Rook, Sanayi Bakanı Aydan Er, muhabir Ece Tan, Danışman Nermin, rakip CEO'lar, aile üyeleri ve yöneticiler. Portre animasyonlu ve konuşma balonu var.
- **Arayüz:** ürünler hat boyunca ikon olarak akar (cevher, çip, ekran kartı, kutu, tır). Akış hızı istasyon kapasitesine göre değişir, darboğazın önünde ürünler birikir. Alt kısım sekmelere ayrıldı: Şirket, Ürün, Aile, Rakipler, Başarımlar, Haberler. Olay maliyetleri şirketin büyüklüğüne göre ölçeklenir.

## v0.4 değişiklikleri

- **Ar-Ge ağacı:** 4 dal (Üretim, Tedarik, Ürün, Pazar) ve 13 teknoloji. Araştırma puanı Ar-Ge bütçesine göre yılda 0, 1, 2 ya da 3 gelir. Teknolojiler kalıcıdır: gider indirimi, kapasite artışı, kriz dayanıklılığı, ucuz ve hızlı inşaat, çip kalitesi, yavaş eskime, pazar payı, pazar büyüklüğü ve şansa bağlı kararlarda %75 başarı.
- **Ortaklıklar:** 6 kurgusal şirket (bulut, konsol, telefon, otonom araç, güneş enerjisi, madencilik). Bir kerelik yatırım, süre boyunca yıllık getiri, yıllık erken bitme riski ve bazı ek etkiler var. Teklifler 3 yılda bir yenilenir. Hisse yapısı aile, devlet ve halka açık olarak gösterilir.
- **Hedefler:** her an 3 aktif hedef olur (satış, kasa, pazar payı, yeni çip, genişleme, teknoloji, ortaklık, evlilik, varis hazırlığı, itibar). Ödül para, araştırma puanı ya da itibardır. Hedefler ana ekranda ilerleme çubuğuyla görünür.
- **Soy ağacı:** kurucudan başlayıp doğum, evlat edinme, evlilik, CEO dönemleri, ölüm, aileden ayrılma ve aile dışı CEO'ları gösteren girintili ağaç.
- **İflas:** yıl sonunda kasa eksideyse uyarı gelir. Ertesi yıl da eksideyse oyun biter. Kurtarma paketi kaldırıldı.
- **Puan ve rekorlar:** puan = piyasa değeri + başarım × 120 + CEO × 150 + teknoloji × 40 + 2076 bonusu (1500) + kasanın yarısı. Zorluk çarpanı uygulanır (Kolay ×0,7, Normal ×1, Zor ×1,4). En iyi 10 skor tarayıcıda saklanır.
- **Rehber:** sağ üstte, 11 bölümlük açılır kapanır anlatım. Kuruluş ekranından da açılabilir.
- **Akıcılık:** kasa, itibar ve hisse değişince yeşil ya da kırmızı yanıp söner. Danışman Ar-Ge puanı ve boşta duran para için de öneri yapar. Sekmelerde yapılacak bir şey varsa işaret çıkar.
- **Kayıt uyumluluğu:** v0.3 kayıtları otomatik olarak yeni sürüme taşınır.

## v0.5 değişiklikleri

- **Ajanlar:** iki imza ajan var. Lara Veyra (kod adı Kuzgun, Novacore) ve Aras Demirel (kod adı Tilki, Zenthra). Detaylı üst vücut portreleri var. Hangisinin geleceğini oyuncunun eş tercihi belirler.
  - Tanışma: davet et, geçmişini araştırt (%70 maske düşer) ya da uzaklaş.
  - İlişki ilerlerse evlenme teklifi gelir. Araştırma bu aşamada %75 başarılıdır.
  - Ajanla evlilik: her yıl ilgili rakibin kalitesi artar ve çocukların sadakati düşebilir. "Sızıntı evden geliyor olabilir" ve "Evde huzur kalmadı" olayları gelir. Sızıntı avında eş de şüpheliler arasındadır.
  - Maske düştü ekranında iki seçenek var: teslim et ya da boşan (kasanın %15'i mal paylaşımına gider), veya çift ajan yap (%60 başarı, Lobi ofisiyle %75).
  - Yakalananlar Rakipler sekmesindeki karşı istihbarat dosyasına girer. İki yeni başarım eklendi.
- **Ağaçlar:** alt çubuktaki Ağaçlar düğmesi ve Ağaçlar sekmesi küçük bir seçici açar.
  - **Soy ağacı:** gövdesi, budakları, dalları, yaprakları ve toprağı olan bir SVG. Kurucu gövdenin dibindedir, nesiller yukarı doğru dallanır. CEO'ların tacı, şu anki CEO'nun bakır çerçevesi, aile dışı CEO'ların kesik çizgisi vardır.
  - **Şirket ağacı:** yönetim kurulu ve hisse yapısı, CEO, CTO/CFO/COO ve onların altında Ar-Ge, kasa ve ortaklar ile 5 istasyon. Darboğaz kırmızıyla gösterilir. Bağlantılar devre kartı izi gibi çizilir.
  - **Yetenek ağacı:** Ar-Ge teknolojileri (eski Ar-Ge sekmesi).
  - Ağaçlar ekrana sığacak şekilde açılır. Yakınlaştırma ve uzaklaştırma düğmeleri vardır.
- **Alt menü (v0.5.1):** sekmeler ayrı ekranlara dönüştü. Ekranın altında telefon uygulaması gibi sabit bir menü var: Üretim (hat, danışman, hedefler, yönetim ayarları, hisse), Ürün, Pazar (rakipler, karşı istihbarat dosyası, ortaklıklar, hisse yapısı), Aile, Ağaçlar (seçici açar), Hedefler (hedefler, başarımlar, rekorlar, haberler). Yılı bitir düğmesi menünün hemen üstünde, her ekrandan erişilebilir.
- Danışman, kâra katkısı olmayan bir darboğaz genişletmesini artık önermiyor.

## v0.6 eğlence güncellemesi

- **Mini oyunlar:** kalite kontrol (9 saniyede 6 çatlak çipi bul; yanlış dokunuş puan siler), lansman sunumu (3 tur, ibre yeşil alanda durdurulur, her tur daha hızlı ve dar; coşku lansman talebini ve inceleme puanını belirler), pazarlık (müşterinin 3 sabır hakkı, +%10/+%25/+%40 istekleri, kabul olasılığı istekle düşer). En geç iki yılda bir mini oyun gelir.
- **Sosyal medya:** 13 komik ve güncel paylaşım (Başkan Rook, rakip CEO'lar, yayıncı, kripto meraklısı, hisse forumu, RGB sever, kutu açılışı, lise robotik takımı). Her yıl %55 ihtimalle gelir ve esprili cevaplar şansa bağlı olarak viral olur.
- **Yetenek ağacı v2:** etkiler büyütüldü. Üç dalda "ya bu ya o" seçimi var: Karanlık fabrika / Mutlu fabrika, Uzun ömürlü tasarım / Deneysel çekirdek, Lobi ofisi / Hayran kulübü. Bazı teknolojilerin bedeli var (itibar kaybı, hatalı parti riski, sık soruşturma). Teknoloji açılınca kâr, üretim ve pazar payının önce/sonra değerleri gösterilir.
- **Ajan garantisi:** ilk ajan, CEO bekârsa 2028'de mutlaka gelir.
- **Darboğaz düzeltmesi:** talep üretimden azsa istasyonda darboğaz yazmaz, pazarda "Talep az" çıkar. Gerçek darboğaza "Fazla mesai" (bu yıl +%20) düğmesi gelir.
- **Daha dramatik olaylar:** olay sıklığı arttı, olumsuz etkiler %25, olumlu talep ve fiyat etkileri %20 güçlendi.
- **Arayüz:** Fredoka yazı tipi, oyun tarzı basmalı düğmeler, yeşil "Yılı bitir ▶", renkli arka plan, yıl sonunda kasadan uçan kâr ya da zarar, zarar edince sallanan üst çubuk, zıplayan menü simgeleri.

## v0.7 bağlılık güncellemesi

- **Hızlı başlangıç:** kuruluş tek ekrana indi (ad, aile adı, cinsiyet, yüz, Hemen oyna). Özelleştirme isteğe bağlı.
- **Eğitim:** ilk oyunda 4 ödüllü görev (darboğazı genişlet, yılı bitir, Ar-Ge'yi Orta yap, yetenek ağacından teknoloji aç). Hedef düğme parlayarak gösterilir. Atlanabilir, bir kez bitince tekrar çıkmaz.
- **Ses ve titreşim:** Web Audio ile üretilen sesler (dosya yok): tık, para, zarar, alkış, başarı, hata, doğru, bildirim, damga. Android'de titreşim. Üst çubuktan açılıp kapatılır.
- **Oyunlar arası ilerleme:** oyun sonunda puan/600 jeton. Dükkân: 3 başlangıç tipi (Üniversite spin-off, Aile serveti, Düşmüş dev), 3 çip rengi, 2 kalıcı avantaj (Tecrübeli danışman, İflas sigortası).
- **Günün meydan okuması:** tarihe göre tohumlanan pazar, karakter özellikleri ve 5 kuraldan biri. Olay seçimi aynı tohumla yapılır.
- **Ortak rekor tablosu:** ayrı bir Supabase projesi (silikon-hanedani) ve `skorlar` tablosu. Herkes okuyup ekleyebilir; güncelleme ve silme kapalı. Değerler veritabanı kısıtlarıyla sınırlı. Bitiş ekranında ve Hedefler ekranında tüm zamanlar ile bugünün listesi var. Sonuç paylaşma kartı eklendi.
- **Daha az yazı:** olay metni 3 satıra kısaltıldı. Seçeneklerin etkileri renkli çiplerle gösteriliyor: yeşil iyi, kırmızı kötü, sarı para.

Not: Rekorlara herkes yazabildiği için hile yapılabilir. İleride sunucu tarafında doğrulama eklenebilir.

## Yol haritası

1. Denge ayarı: kazanma oranı, olay sıklığı ve genişletme maliyetleri. Şu anki sayılar ilk tahmin.
2. Kalıcı ilerleme: oyunlar arası deneyim, açılan başlangıç şirketleri ve senaryolar (çip kıtlığı, YZ balonu).
3. Günlük senaryo: herkes aynı tohumla oynar, sonuç paylaşılabilir bir kart olarak çıkar.
4. Daha fazla mini oyun: pazarlık diyaloğu, zamana karşı kriz yönetimi.
5. Rakip şirketin bir yapay zekâ olarak kendi kararlarını vermesi.
6. Zorluk seviyeleri ve sonsuz mod.
7. Ses ve animasyon cilası.

## v0.8 — Kolay başla, derinleş
- **Seviye ve XP:** satış, kâr, hedef, mini oyun ve lansman XP verir. Başta sadece üretim açık; Ürün (Sv 2), Aile (Sv 3), Pazar (Sv 4), Ağaçlar (Sv 5) sırayla açılır.
- **Güç kartları:** her seviye atlayışında 3 karttan biri seçilir (yaygın/nadir/efsane). Kartlar birikir, her oyun farklı bir yapı kurar.
- **Kâr serisi:** üst üste 3+ kârlı yıl bonus getirir, zarar seriyi bozar.
- **Günlük ödül:** her gün girişte jeton, üst üste günlerde artar.
- **Müzik:** hafif arka plan müziği (aç/kapa), ses ve müzik düğmeleri ikonlu.
- **Hareket:** kasa sayarak değişir, üst çubukta XP ilerleme çubuğu.

## v0.9 — Gerçek yüzler
- **Kadro:** 20 çalışan portreli (img/p). Yöneticiler (CTO/CFO/COO) kadrodan atanır, istasyonların şefleri kartın köşesinde görünür, sızıntı mini oyunundaki şüpheliler gerçek çalışanlardır, şirket içi olaylarda konuya göre ilgili çalışan konuşur. Bazı çalışanların birden çok görünümü var; her oyunda rastgele biri seçilir.
- **Ajanlar:** Lara Veyra, Elara Solace, Bianca Rossi, Mei Lin, Zeynep Kılıç ve Yiğit Keskin portreli. Hangi ajanın geleceği ve hangi rakip için çalıştığı her oyunda rastgele.
- **İşe alım ve köstebek:** "Başvuru" olayı: aday bazen gerçek bir yetenek, bazen kılık değiştirmiş ajan. Referans araştırması ajanı yakalar; doğrudan işe alınan ajan köstebek olur, rakibi güçlendirir ve birkaç yıl sonra yakalanır.

## v0.10 — Diyalog ekranı ve daha rastgele olaylar
- Olaylar görsel roman tarzı açılır: bulanık sahne arka planı, büyük karakter portresi, isim etiketli diyalog kutusu, daktilo efekti, dokununca ilerleme, "Atla" düğmesi, sonra seçenekler.
- İstasyon şefleri ikonun köşesinde küçük rozet (telefonda taşma düzeltildi).
- Rastgelelik: her olayın bekleme süresi 3-6 yıl arası rastgele, ağırlıklar her yıl oynar, 2029 sonrası %30 ihtimalle aynı yıl ikinci (farklı kategoride) bir olay, mini oyunlar sabit aralıkla değil rastgele gelir.

## v0.12 — Sadeleştirme ve net sonuçlar
- Portre görselleri kaldırıldı, çizim yüzlere ve eski olay penceresine dönüldü. Olay rastgeleliği korundu.
- Üst çubuk 4 göstergeye indi: Yıl, Kasa, Yıllık kâr, İtibar (+ ince seviye çubuğu). Hisse ve pazar payı Pazar ekranında.
- Üretim ekranında sadece darboğaz istasyonunda (ya da kâr getiren yerde) düğme var; diğerleri sade satır.
- Hisse tablosu kaldırıldı, Yönetim kısa.
- Seçim sonucu: büyük renkli hüküm ("İyi hamle!", "Ağır darbe"…), yeşil/kırmızı oklu kutular (kasa, yıllık kâr, itibar, hisse, pazar payı), etkiler insan diliyle ("Talep %25 düşer · 3 yıl sürer"), sesli ve titreşimli geri bildirim.
- Aynı anda en fazla 2 bildirim.

## v0.13: karakterler, ilişkiler ve dönemler

- **Diyalog ekranı:** olaylar bir CEO masasında açılır. Solda çerçeveli büyük portre ve isim plakası, sağda kâğıt bir not (başlık, konuşanın sözü, durum), altta masanın üstünde numaralı seçenekler. Seçenekler 1, 2, 3 tuşlarıyla da seçilir. Sonuç ekranında konuşan kişi kararına tepki verir; altta ilişki değişimleri yazar.
- **Portre motoru:** tüm yüzler tek bir SVG büst motorundan çizilir: 6 ten rengi, 3 yüz şekli, 11 saç modeli, sakal ve bıyık, 4 gözlük, 6 şapka ve eşarp, küpe, kolye, 7 kıyafet. Yaşlandıkça saç ağarır, kırışıklık çıkar.
- **Kadro:** 20 isimli karakter: Nermin Ilgaz, Harlan Rook, Aydan Er, Ece Tan, Viktor Hale, Selma Brandt, Kai Moreno, Rıza Usta, Derya Koç, Bora Yalın, Leyla Aras, Tarık Sezer, Mina Kaya, Hakan Demir, Zeynep Ulu, Kenji Mori, Lucas Brenner, Selin Ay, Emre Can, Fatma Özer. Aile üyeleri, yöneticiler ve figüranlar aynı motorla rastgele üretilir.
- **İlişkiler:** her karakterle −100 ile +100 arası bir ilişki puanı var. Olay seçimleri bu puanları değiştirir. Hedefler ekranındaki Çevren bölümü tanıdığın herkesi gösterir.
- **Kalıcı sonuçlar:** ilişki ±25–30'u geçince yeni olaylar gelir: bakanlıktan teşvik ya da denetim baskını, başkandan muafiyet ya da hedef gösterme, övgü dolu dosya ya da araştırma haberi, sendika sözü ya da genel grev, ustaların gayreti ya da küsmesi, bankadan dost eli, fon yatırımı ya da açığa satış, üniversiteden yetenek, yayıncı tanıtımı ya da yıkıcı inceleme, tedarik önceliği, rakipten intikam ya da ittifak, güvenlik yaması. Bu olaylar hangi yılın hangi kararından doğduğunu söyler. Lobici Lucas'la iyi ilişki yazı turaları, kurul başkanı Zeynep'le iyi ilişki kurul desteğini artırır.
- **Rastgelelik:** her oyun bir dönemle başlar (çip kıtlığı, ticaret savaşları, ucuz para, yapay zekâ çılgınlığı, kırılgan tedarik, sert rekabet). Dönem olay türlerinin sıklığını ve başlangıç etkilerini belirler. Beş rastgele karakterle tanışık başlanır; rakiplerin başlangıç kalitesi oyundan oyuna değişir.
- **Sadeleştirme:** ortaklıklar, hisse yapısı ve haber arşivi açılır kapanır bölümlere alındı.
- **Hareket:** ekran değişince içerik yumuşakça gelir, yıl değişince yıl sayısı kayar, diyalogda portre, not ve seçenekler sırayla belirir. Hareket azaltma tercihi açıksa hepsi kapanır.

## v0.14: retro arcade mini oyunlar

Ortak bir canvas motoru üzerinde beş özgün arcade oyunu. Düşmanlar olayla ilgili kişilerin portreleri. Telefonda dokunmatik tuşlar ve kaydırma, bilgisayarda ok tuşları ve boşluk. Her oyunda "Ekibe bırak" ile atlama seçeneği var.

- **Rakip hücumu (nişancı):** rakip CEO ve ekibi sıra sıra iner, çip gemisiyle vurulur, fiyat etiketlerinden kaçılır. Kazanırsan rakip geriler ve talep artar.
- **Labirent:** belgeler toplanırken müfettişler ya da muhabirler peşinden gelir. Denetim ve basın olaylarında çıkar.
- **Devre yılanı:** yeni çip tasarlanınca transistörler birbirine bağlanır; her bağlantı kaliteyi artırır (en fazla +1,5). Rakip CEO'lar engeldir.
- **Spot piyasa (yakalama):** düşen gofretler ve bellekler yakalanır, spekülatörlerin yüzlerinden kaçılır. Tedarik krizlerinde çıkar.
- **Bürokrasi duvarı (tuğla kırma):** form tuğlaları top ile yıkılır; bakan ve başkanın yüzlü tuğlaları iki vuruşta düşer. Ruhsat ve ihracat olaylarında çıkar.

Mini oyunlar artık daha sık gelir (en geç üç yılda bir) ve dört yeni olaydan (rakip saldırısı, spot piyasa fırsatı, sürpriz denetim, ruhsat bürokrasisi) ya da mevcut krizlerdeki yeni seçeneklerden açılır.

## v0.19: dört yeni arcade oyunu

- **Katman kulesi:** kayan silikon katmanı alttakinin üstüne bırakılır; taşan kısım kesilir, tam isabet katmanı büyütür. Ürün tasarlarken devre yılanı ile rastgele değişir, ürün kalitesine +1,5'e kadar ekler.
- **Basın kordonu:** muhabir ve paparazzi şeritlerinden geçip üç kez yönetim kuruluna ulaşılır. Kazanmak itibar ve yatırımcı güveni verir, kaybetmek manşet olmaktır.
- **Hisse uçuşu:** tek tuşla yükselen hisse grafiği, açığa satanların duvarlarındaki boşluklardan geçirilir. Sonuç yatırımcı güvenini etkiler.
- **Köstebek avı:** 3x3 Ar-Ge masasında beliren casuslara dokunulur (ya da 1–9 tuşları), kendi ekibine dokunmak can götürür. Kazanmak rakibi zayıflatır.

Her biri yeni bir olaydan (kapıda gazeteciler, açığa satış saldırısı, Ar-Ge'de köstebek) açılır. Mini oyunlar artık en geç iki yılda bir gelir.

## v0.20: tam ekran mini oyunlar

Mini oyunlar artık küçük bir pencerede değil tam ekranda açılır. Ekrandaki tuşlar kaldırıldı: yön oyunlarında parmak gitmek istenen yöne kaydırılır, raket ve gemi oyunlarında parmak sağa kayınca nesne sağa gider (göreli sürükleme, ekranın her yerinde çalışır), kule, hisse ve köstebek oyunlarında ekrana dokunulur. Tek istisna rakip hücumu: altta üç büyük tuş var, ortadaki kırmızı-sarı Ateş tuşunda yıldız simgesi.
