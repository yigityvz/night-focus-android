# NIGHT FOCUS

## Android geliştirme yol haritası

Kotlin • Jetpack Compose • Google Play

NF-ANDROID-ROADMAP / v2.0 / 22 Aralık 2026

Çalışma Kuralları v2.0 ile uyumlu plan. Amaç: yayınlanabilir native Android ürünü ve mülakatlarda açıklanabilir mühendislik deneyimi. Bu belge ilerleme kanıtı değil, yapılacak işler rehberidir.

### Faz haritası

A00  |  Geliştirme ortamı ve Kotlin temelleri  ·  s. 3

A01  |  Teknik fizibilite ve politika kapısı  ·  s. 4

A02  |  Ürün kapsamı ve ortak UI/UX  ·  s. 5

A03  |  Mimari ve uygulama iskeleti  ·  s. 6

A04  |  Yerel veri ve gece planlama  ·  s. 7

A05  |  İzinler ve kısıtlama motoru  ·  s. 8

A06  |  Native kullanıcı ekranları  ·  s. 9

A07  |  Erken çıkış ve istatistikler  ·  s. 10

A08  |  Test, kalite ve otomasyon  ·  s. 11

A09  |  Google Play dağıtım ve beta  ·  s. 12

A10  |  Google Play canlı yayın ve bakım  ·  s. 13

## Çalışma protokolü

### Her mesaj

Aktif faz/alt faz → tek hedef → kavram ve gerekçe → kesin dosya/komut → beklenen çıktı → doğrulama. Kod İngilizce, açıklama Türkçe. Kullanıcı kodu yazar; Codex yalnız tasarım için.

### Alt faz kapanışı

Yerel test ve PROJECT_STATE güncellemesi. Gerektiğinde local commit; push/PR yok. Yeni sohbet için yerel diff ve son test sonucunu aktar.

### Ana faz kapanışı

Faz başında Issue ve branch; sonunda kabul kriterleri, test, PROJECT_STATE, SESSION_LOG, DECISIONS ve LEARNING_LOG; commit/push, PR inceleme, merge ve main doğrulama. Merge öncesi READY_FOR_REVIEW, kanıt ve merge sonrası DONE. Faz başına 2–4 mülakat sorusu ve güçlü cevap noktaları kaydet.

### Durum etiketleri

NOT_STARTED / IN_PROGRESS / BLOCKED / READY_FOR_REVIEW / DONE / DEFERRED. Engel varsa neden ve tek sonraki eylem yaz. Yüzde uydurma.

### Başlangıç durumu

Son bilinen Android uzak commit dc09dd4; ilk commit a610e22, Issue #1 kapalı, PR #2 kapalı. Native proje ve test henüz doğrulanmadı. Android geliştirme ertelendi; iOS öncelikli. Android başladığında A00.1 ile güncel kanıtları kontrol et.

### Kapsam ve güvenlik

Local-first, hesapsız MVP; VDS zorunlu değil. Acil arama, alarm ve cihaz sahibi kontrolü korunur. Public repo: anahtar, token, kişisel veri ve imzalama dosyaları yok.

### Yeni sohbet devri

Onaylı kurallar, roadmap, PROJECT_STATE, SESSION_LOG, git status -sb, git log -1 ve varsa yerel diff özeti. Aktif alt faz, tamamlanan test, engel ve tek sonraki görev yaz. GitHub yerel değişiklikleri göstermez.

## A00 | Geliştirme ortamı ve Kotlin temelleri

Ön koşul: Mevcut repo ve çalışma kuralları

Öğrenilecekler: Android Studio, Gradle, Kotlin, Compose

### A00.1 Mevcut durumu doğrula

Repo kökünde git status -sb, git log -1 --oneline ve gh issue list çalıştır. Mevcut dosyaları koru; eski roadmap ile yeni kimlikleri eşleştir. Android Studio ve JDK uyumunu kontrol et.

### A00.2 Native proje oluştur

Empty Activity / Compose şablonu kullan; mevcut repo içinde oluştur, ikinci Git deposu açma. Application ID, namespace, minSdk ve targetSdk kararlarını kaydet; sürümleri resmi uyumluluk tablosundan doğrula.

### A00.3 İlk cihaz çalıştırması

USB debugging ile gerçek Android cihazı bağla veya AVD oluştur. adb devices, Run ve Logcat ile ilk ekranı doğrula; cihaz ve OS bilgisini kaydet.

### A00.4 Kotlin ve Compose temelleri

val/var, null safety, data class, sealed interface, lambda ve collection işlemlerini küçük örneklerle öğren. @Composable, Column, Text, Button, remember ve state ile Night Focus deneme ekranı yap.

### A00.5 İlk test ve debug

JUnit ile basit saf Kotlin fonksiyonunu test et; breakpoint ve Logcat kullan. Gradle wrapper ile build ve test komutlarını README’ye ekle.

### Kabul kriteri / Definition of Done

Gerçek cihaz veya AVD üzerinde ilk açılış, başarılı debug build ve birim testi; repo içinde native proje.

### Mülakat hazırlığı

val ile var farkı; null safety nasıl çalışır; Gradle ne yapar?

### GitHub kapanışı

İlk native kod PR’ı; mevcut Android geçmişini koru. Ortak ana faz kapanış protokolünü uygula.

## A01 | Teknik fizibilite ve politika kapısı

Ön koşul: A00 tamamlandı

Öğrenilecekler: UsageStatsManager, AccessibilityService, PackageManager, Android izinleri

### A01.1 Politika araştırması

Google Play Accessibility API, User Data, package visibility ve exact alarm kurallarını resmi belgelerden kontrol et. Night Focus erişilebilirlik aracı değil; isAccessibilityTool beyanını yanlış kullanma.

### A01.2 Kullanım erişimi prototipi

UsageStatsManager ve özel kullanım erişimi ayarlarıyla seçilen uygulamanın kullanım olaylarını incele. Bu API tek başına engelleme sağlamaz; gecikme ve veri eksikliği ölç.

### A01.3 Engelleme prototipi

Politika izin veriyorsa açık kullanıcı onayıyla AccessibilityService üzerinden yalnızca zararsız test uygulamasında pencere olaylarını ve geri dönüş davranışını dene. İçerik okuma, gizli izleme ve otomatik ayar değişikliği yapma.

### A01.4 Sistem sınırları

Arama, alarm, acil erişim, Ayarlar, izin iptali, kaldırma, force-stop ve yeniden başlatma senaryolarını dene. Kiosk/device owner yetkisini sıradan tüketici cihazı için varsayma.

### A01.5 Zamanlama ve cihaz matrisi

AlarmManager, WorkManager ve arka plan sınırlarını karşılaştır; Doze ve üretici pil politikalarını gerçek cihazda dene. Exact alarm izni olmadan davranışı ölç.

### A01.6 Go/no-go kararı

Kanıtları cihaz/OS/izin bazında yaz. Güçlü engelleme politika veya cihaz nedeniyle uygun değilse dürüst, daha hafif hatırlatma/odak modu tasarla; kullanıcı onayı olmadan kapsamı değiştirme.

### Kabul kriteri / Definition of Done

Fizibilite raporu, ölçülen sınırlamalar, güvenli çıkış ve onaylı ürün kapsamı; politika belirsizliği açıkça kayıtlı.

### Mülakat hazırlığı

UsageStats ile AccessibilityService farkı; Doze nedir; neden kiosk kullanmıyoruz?

### GitHub kapanışı

Spike PR; DECISIONS ve TEST_MATRIX güncelle. Ortak ana faz kapanış protokolünü uygula.

## A02 | Ürün kapsamı ve ortak UI/UX

Ön koşul: A01 kararları

Öğrenilecekler: Material 3, tasarım tokenları, erişilebilirlik

### A02.1 Tasarımı teslim al

Codex çıktısını ekranlar ve bileşenler bazında incele; kaynak ve kullanım hakkını kontrol et. Onaylanmamış tasarımı nihai sayma.

### A02.2 Kullanıcı akışları

Onboarding, izin reddi, rutin oluşturma, mod seçimi, aktif oturum, erken çıkış, geçmiş ve ayar akışlarını çiz.

### A02.3 Native tasarım sistemi

Material 3 renk, typography, spacing, shape ve dark/light tema tokenlarını tanımla. iOS ile ürün dili ortak, Android geri davranışı ve sistem çubukları native olsun.

### A02.4 Erişilebilirlik

TalkBack, font scaling, kontrast, 48dp dokunma alanı, edge-to-edge ve küçük ekranları kontrol et.

### A02.5 Tasarım onayı

Ekran durumlarını (boş, hata, yükleme, izin yok) ve MVP kapsamını kullanıcıyla onayla; design klasöründe referans sürümü kaydet.

### Kabul kriteri / Definition of Done

Onaylı ekran akışları, tokenlar, erişilebilirlik kontrolü ve tasarım referansı.

### Mülakat hazırlığı

dp ile sp farkı; MaterialTheme ne sağlar?

### GitHub kapanışı

Tasarım dokümanı PR; büyük görselleri ve lisansları kontrol et. Ortak ana faz kapanış protokolünü uygula.

## A03 | Mimari ve uygulama iskeleti

Ön koşul: A02 onayı

Öğrenilecekler: MVVM, UDF, Coroutines, Flow, DI

### A03.1 Katmanlar

UI, domain ve data sorumluluklarını ayır; feature bazlı paket yapısı kur. Tek modülle başla, gereksiz modülerleşme yapma.

### A03.2 State yönetimi

Immutable UiState, StateFlow ve ViewModel ile tek yönlü veri akışı kur. collectAsStateWithLifecycle kullan; recomposition ile lifecycle farkını öğren.

### A03.3 Concurrency

suspend, structured concurrency, cancellation, dispatcher ve exception handling kavramlarını küçük veri yükleme örneğinde uygula.

### A03.4 Dependency injection

Repository arayüzü ve fake implementasyon oluştur; constructor injection ile başla, Hilt ihtiyacını gerekçelendir.

### A03.5 Navigasyon

Navigation Compose ile rotalar, back stack ve saved state kur; izin ekranından dönüşü test et.

### Kabul kriteri / Definition of Done

Fake veriyle çalışan navigasyon, test edilebilir ViewModel ve katman sınırları.

### Mülakat hazırlığı

StateFlow ve SharedFlow farkı; ViewModel neyi saklar; DI neden kullanılır?

### GitHub kapanışı

Mimari karar ve iskelet PR. Ortak ana faz kapanış protokolünü uygula.

## A04 | Yerel veri ve gece planlama

Ön koşul: A03

Öğrenilecekler: Room, DataStore, java.time

### A04.1 Veri modeli

Routine, FocusSession, Mode, SessionOutcome ve izin durumlarını tanımla; kişisel uygulama listesini gereksiz toplamadan sakla.

### A04.2 Room

Entity, DAO, database ve repository oluştur; Flow sorguları ve transaction öğren. Şema sürümü ve migration testi planla.

### A04.3 DataStore

Tema, onboarding ve kullanıcı tercihlerini DataStore ile sakla; oturum geçmişini Room’da tut.

### A04.4 Zaman hesapları

Gece yarısını aşan aralıklar, gün seçimi, saat dilimi, yaz saati ve cihaz saat değişikliğini Clock bağımlılığıyla test et.

### A04.5 Dayanıklılık

Process death ve yeniden açılışta oturum durumunu yeniden hesapla; veri silme ve migration davranışını doğrula.

### Kabul kriteri / Definition of Done

Kalıcı rutin ve oturum verisi; sınır zaman testleri ve migration kanıtı.

### Mülakat hazırlığı

Room ve DataStore farkı; transaction nedir; Clock neden enjekte edilir?

### GitHub kapanışı

Veri katmanı PR; gerçek kullanıcı verisi commit edilmez. Ortak ana faz kapanış protokolünü uygula.

## A05 | İzinler ve kısıtlama motoru

Ön koşul: A01 go kararı ve A04

Öğrenilecekler: Android service, AlarmManager, lifecycle

### A05.1 İzin koordinasyonu

İzinleri ayrı durum modeliyle izle; açıklama ve açık onaydan sonra sistem ayarına yönlendir. İzin iptalini uygulama dönüşünde kontrol et.

### A05.2 Uygulama seçimi

Launcher uygulamalarını görünürlük kurallarına uygun listele; QUERY_ALL_PACKAGES kullanımını varsayma. Sistem ve acil erişim uygulamalarını koru.

### A05.3 Mod motoru

Esnek Mod seçili uygulamaları, Katı Mod yalnızca kanıtlanan güvenli kapsamı hedeflesin. Saf policy fonksiyonu ve platform adaptörü ayır.

### A05.4 Zamanlayıcı

Uygun AlarmManager veya alternatif mekanizmayı kullan; WorkManager kesin zaman garantisi vermez. İzin yoksa gecikme ihtimalini kullanıcıya açıkla.

### A05.5 Oturum yaşam döngüsü

Başlatma, bitiş, reboot, saat değişimi, izin iptali ve process death durumlarında idempotent yeniden hesaplama yap; gerekiyorsa receiver kullan.

### A05.6 Güvenli hata davranışı

Engelleme hatasında cihazı kilitleme; acil çıkış her zaman erişilebilir olsun. Foreground service yalnız gerekliyse ve uygun tip/politika ile kullan.

### Kabul kriteri / Definition of Done

Gerçek cihazda iki modun doğrulanmış kapsamı, zamanlama ve güvenli çıkış testleri.

### Mülakat hazırlığı

Service ile Activity farkı; exact alarm ne zaman gerekir; idempotency nedir?

### GitHub kapanışı

Motor PR; izin ve cihaz test kanıtları. Ortak ana faz kapanış protokolünü uygula.

## A06 | Native kullanıcı ekranları

Ön koşul: A02–A05

Öğrenilecekler: Compose, Material 3, Navigation

### A06.1 Onboarding

Ürün sınırlarını ve izin gerekçelerini açıkla; reddetme ve tekrar deneme akışını uygula.

### A06.2 Ana ekran

Sıradaki rutin, aktif durum ve hızlı başlatma bileşenlerini ViewModel state ile bağla.

### A06.3 Rutin düzenleme

Saat seçici, gün seçimi, mod ve uygulama seçimini doğrula; hatalı aralıkları anlaşılır göster.

### A06.4 Aktif oturum

Kalan süreyi gerçek zaman kaynağından türet; ekran yeniden oluşunca doğru göster. Güvenli çıkışa erişim sağla.

### A06.5 Ayarlar ve yerelleştirme

Tema, dil, izin durumu, veri silme ve yardım ekranları; string resources, Türkçe/İngilizce, TalkBack ve büyük yazı testleri.

### Kabul kriteri / Definition of Done

Onaylı temel ekranlar, gerçek state bağlantıları ve erişilebilirlik kontrolleri.

### Mülakat hazırlığı

Recomposition nedir; state hoisting neden önemlidir; string resources neden kullanılır?

### GitHub kapanışı

UI PR; ekran görüntülerini kişisel veri olmadan ekle. Ortak ana faz kapanış protokolünü uygula.

## A07 | Erken çıkış ve istatistikler

Ön koşul: A05–A06

Öğrenilecekler: Domain state machine, Room, Compose

### A07.1 Çıkış kuralları

Normal çıkış için önerilen 60 saniye düşünme ve bilinçli onayı kullanıcıyla kesinleştir. Acil çıkış geciktirilmez; OS kontrolü engellenmez.

### A07.2 Durum makinesi

Scheduled, Active, Completed, EarlyExit ve Interrupted durumlarını tanımla; geçişleri ve tekrar çağrıları test et.

### A07.3 Başarı serisi

Tamamlanan rutin ve erken çıkış etkisini açık kurallarla hesapla; izin iptalini başarı olarak sayma. Para cezası veya utandırma yok.

### A07.4 Geçmiş ve özet

Oturum süresi, tamamlanma ve kesinti nedenlerini yerel göster; gerçek ölçülmeyen ekran süresini tahmin diye sunma.

### A07.5 Bildirimler

İsteğe bağlı rutin hatırlatmaları, notification channel ve gerekli runtime izni; izin reddinde uygulama çalışmaya devam etsin.

### Kabul kriteri / Definition of Done

Erken çıkış ve acil erişim testleri; doğru geçmiş ve seri hesapları.

### Mülakat hazırlığı

State machine neden kullanılır; notification channel nedir?

### GitHub kapanışı

Davranış ve istatistik PR. Ortak ana faz kapanış protokolünü uygula.

## A08 | Test, kalite ve otomasyon

Ön koşul: A07

Öğrenilecekler: JUnit, Compose UI Test, Gradle, GitHub Actions

### A08.1 Unit test

Zaman aralığı, policy, seri, state transition ve ViewModel testlerini fake bağımlılıklarla yaz.

### A08.2 Integration test

Room migration, repository ve izin adaptörlerini test et; platform davranışını cihaz testinden ayır.

### A08.3 UI test

Onboarding, rutin oluşturma, izin reddi ve erken çıkış akışlarını Compose semantics ile test et.

### A08.4 Cihaz matrisi

En az mevcut gerçek cihaz ve farklı API seviyesinde AVD; mümkünse farklı üretici. Doze, reboot, process death, erişilebilirlik ve alarm testleri.

### A08.5 Performans

Android Studio Profiler, ANR, jank, bellek ve pil kullanımını incele; gereksiz polling ve servisleri azalt.

### A08.6 CI ve güvenlik

GitHub Actions ile Gradle build, lint ve unit test; uygun runner ile cihaz testleri. Secrets, bağımlılık taraması ve branch koruma ayarlarını öğren.

### Kabul kriteri / Definition of Done

Kritik testler başarılı, CI yeşil, açık kritik hata yok; cihaz matrisi ve sınırlamalar kayıtlı.

### Mülakat hazırlığı

Unit/integration/UI farkı; ANR nedir; CI neden kullanılır?

### GitHub kapanışı

Kalite PR; Actions ve test raporları. Ortak ana faz kapanış protokolünü uygula.

## A09 | Google Play dağıtım ve beta

Ön koşul: A08

Öğrenilecekler: AAB, signing, Play Console

### A09.1 Hesap ve gereksinimler

Play Console hesap türü, kimlik doğrulama, cihaz doğrulama, güncel target API ve üretim erişimi koşullarını resmi kaynaklardan kontrol et.

### A09.2 Release build

versionCode/versionName, release variant, R8 ve mapping dosyası; imzalı AAB oluştur. Upload key ve Play App Signing farkını öğren; anahtarı güvenli yedekle.

### A09.3 Mağaza ve gizlilik

Açıklama, ikon, ekran görüntüleri, içerik derecelendirme, Data safety, gizlilik politikası ve destek adresi; gerçek veri davranışıyla eşleştir.

### A09.4 İzin beyanları

AccessibilityService ve varsa diğer hassas izinler için gereken beyan, açıklama ve inceleme materyalini hazırla; onayı garanti sayma.

### A09.5 Beta test

Internal testing ardından gerekiyorsa closed testing; hesap türüne bağlı güncel tester/süre şartlarını doğrula. Pre-launch report ve geri bildirimleri değerlendir.

### A09.6 Release candidate

Release AAB’yi gerçek cihazda test et; kritik hata ve politika engeli varsa üretime geçme.

### Kabul kriteri / Definition of Done

İmzalı AAB, beta test kanıtı, doğru beyanlar ve üretim başvurusu için uygunluk.

### Mülakat hazırlığı

AAB/APK farkı; upload key ile app signing key farkı; R8 ne yapar?

### GitHub kapanışı

Release candidate PR ve rc etiketi; gizli anahtar yok. Ortak ana faz kapanış protokolünü uygula.

## A10 | Google Play canlı yayın ve bakım

Ön koşul: A09 ve üretim erişimi

Öğrenilecekler: Production rollout, Android vitals, sürümleme

### A10.1 Üretim başvurusu

Production release oluştur; ülke, fiyat ve dağıtım seçeneklerini kullanıcıyla onayla. İnceleme notları ve gerekli test erişimini sağla.

### A10.2 İnceleme ve düzeltme

Ret veya politika uyarısı gelirse nedeni kaydet; uygun çözümü issue ile geliştir, yeniden test et ve gönder.

### A10.3 Canlı doğrulama

Onay ve gerçek mağaza erişimini ayrı doğrula; Play üzerinden yükleme, izin ve temel akışları test et. Uygunsa kademeli rollout kullan.

### A10.4 Bakım

Android vitals, crash/ANR, yorumlar ve destek taleplerini takip et; gizlilik odaklı hata teşhisi, hotfix ve yeni versionCode ile yayın.

### A10.5 Portföy ve mülakat

README mimari diyagramı, demo, test sonuçları ve teknik kararlar; Kotlin, Compose, concurrency, izinler ve yayın deneyimini sözlü anlat.

### Kabul kriteri / Definition of Done

Gerçek Play Store bağlantısı ve canlı cihaz testi; bakım planı ve portföy. Onay bekliyorsa BLOCKED/IN_PROGRESS.

### Mülakat hazırlığı

Rollout nedir; crash ile ANR farkı; bu projede en önemli trade-off neydi?

### GitHub kapanışı

v1.0.0 etiketi, GitHub Release ve kapanış kayıtları. Ortak ana faz kapanış protokolünü uygula.

## Resmi kaynaklar ve devir şablonu

Aşağıdaki resmi belgeler ilgili fazda güncel olarak okunacaktır. Bu plan güncel mağaza onayı veya izin uygunluğu garantisi vermez.

https://developer.android.com/develop/ui/compose

https://developer.android.com/topic/architecture

https://developer.android.com/develop/background-work

https://developer.android.com/guide/topics/ui/accessibility/service

https://developer.android.com/training/package-visibility

https://developer.android.com/studio/publish

https://support.google.com/googleplay/android-developer/

https://docs.github.com/en/actions

### Yeni sohbet için kayıt

Platform: Android | Aktif faz/alt faz: ... | Durum: ... | Branch/Issue: ... | Son uzak ve yerel commit: ... | Değişen dosyalar: ... | Test sonucu: ... | Engel: ... | Tek sonraki görev: ...

Asistan önce bu kaydı ve ilgili fazı okur; tamamlanan işleri tekrar yaptırmaz. Her ana fazda öğrenilen kavramlar ve mülakat cevapları LEARNING_LOG içinde saklanır.
