# NIGHT FOCUS | Android Native Geliştirme İş Planı

**Sürüm:** 1.1 · **Tarih:** 27.11.2026 · **Durum:** Planlandı, geliştirme başlamadı
**Stack:** Kotlin, Jetpack Compose, Coroutines/Flow, ViewModel, Hilt (uygun olduğunda), DataStore/Room, UsageStatsManager, AlarmManager, Android lifecycle, JUnit / Compose UI Test, Gradle, Google Play
**Bağımlılık:** `WORKING_AGREEMENT.md`, `DESIGN_HANDOFF.md`, `PROJECT_STATE.md`

## 1. Android'in gerçek teknik ve politika sınırları

Android'in `UsageStatsManager` servisi, kullanıcı 'Usage Access' özel iznini verdiyse belirli kullanım olaylarını raporlayabilir; **tek başına uygulama engellemez**. Teknik olarak `AccessibilityService` ile ön plandaki uygulama değişimlerini algılayıp kullanıcının izin verdiği kapsamda engelleme UX'i araştırılabilir; ancak Android geliştirici dokümanları erişilebilirlik servislerinin amaç kullanımını sınırlar ve Google Play özel bildirim, açık rıza, bildirime uygun kullanım ve mağaza beyanı ister. **Teknik POC başarısı = Play yayın onayı değildir.** Play politikasıyla uyumlu kullanım teyit edilmeden bu yönteme bağlanmayacağız.

`QUERY_ALL_PACKAGES` geniş paket görünürlüğü izni varsayılan değildir; gerekmiyorsa kullanılmaz, minimum görünürlük ve `<queries>` tercih edilir. `Usage Access` özel erişim, bildirim izni ve varsa diğer izinler ihtiyaç anında açıklanır; sistem ayarları kullanıcı tarafından etkinleştirilir. Android 14+ cihazlarda `SCHEDULE_EXACT_ALARM` çoğu yeni kurulumda varsayılan kapalıdır; **WorkManager periyodik işleri tam dakika garantisi vermez**. Saat hassasiyeti ve izin ihtiyacı bir spike ile ölçülecek.

Android normal consumer app'i cihazı OS seviyesinde kilitleyen 'device owner' kabul edilmez. Tam ekran 'çıkılamaz' overlay, sistem ayarlarını engelleme, acil çağrı veya alarmı önleme, izin iptaline müdahale yasaktır. İsteğe bağlı minimal launcher yalnız ileride ayrı kapsam olabilir; enforce edilmiş kilit sayılmaz.

**Google Play (26.11.2026):** Yeni uygulamalar için hedef API 36 veya üzeri gereklidir. 13 Kasım 2023 sonrası açılan kişisel Play geliştirici hesaplarında belirli üretim erişimi öncesi en az 12 test kullanıcısının 14 gün kesintisiz opt-in olduğu kapalı test şartı uygulanmaktadır; hesap durumuna göre kontrol edilecek.

## 2. Mimari ve öğrenme yöntemi

**Başlangıç mimarisi:** Feature-first paketleme, MVVM + unidirectional state; domain (mode, policy, schedule), data (persistence), platform adapters (usage permission, event observer, enforcement, scheduler), UI (Compose). Hilt ancak nesne bağımlılıkları gerçek karmaşıklık oluşturduğunda eklenir. Flow/StateFlow UI durumunu yönetir, coroutine lifecycle farkı öğretilir.

```
app/src/main/java/.../nightfocus/
  app/
  core/{designsystem,model,time,logging}
  feature/{onboarding,home,routine,mode,commitment,history,settings}
  domain/{model,policy,usecase,repository}
  data/{local,repository}
  platform/{permissions,usage,enforcement,scheduling,boot}
app/src/test/
app/src/androidTest/
```

**Öğretme sözleşmesi:** Her yeni konu önce örnekle (Kotlin `val/var`, null safety, data class, sealed interface, suspend, coroutine, Flow, Compose recomposition, lifecycle, permissions, Gradle, adb). Sonra neden ihtiyaç var, gerçek kod, el ile test, otomatik test, issue/PR ve kullanıcının kendi özetini iste. 'Sadece kopyala/yapıştır' yöntemi yok. Windows PowerShell ve macOS Terminal komutları doğru yerde ayrı verilir.

## 3. Faz ve bağımlılık haritası

| Faz | Başlık | Önkoşul | Çıkış kanıtı |
|---|---|---|---|
| A00 | Android Studio + GitHub | G0 | Basit Compose app build / PR |
| A01 | Engelleme & Play politika spike | A00 | Teknik + politika feasibility belgesi |
| A02 | UI iskeleti / ortak tasarım | G3, A01 | Navigasyon, theme smoke |
| A03 | Domain gece planlama | A02 | Tarih / tekrar unit tests |
| A04 | İzin akışı / uygulama seçimi | A03 | Usage Access / listed apps kanıtı |
| A05 | Event gözlemi / sınırlama POC | A04 | Gerçek cihaz behavior / policy kararı |
| A06 | Planlama / reboot / Doze | A05 | Time & recovery matrisi |
| A07 | Modlar / taahhüt / erken çıkış | A06 | Kayıt ve güvenli çıkış testi |
| A08 | Kalıcı veri / geçmiş | A07 | Migration, data deletion testi |
| A09 | Otomasyon / performans | A08 | CI + Espresso/Compose UI |
| A10 | Play internal/closed beta | A09 | Testers / review / feedback |
| A11 | Production submission | A10 | Review sonucu / release |
| A12 | Yayın sonrası bakım | A11 | Release cadence / hotfix |

A01 'policy go / no-go' kararı olumsuzsa yüksek eforlu enforcement ve Katı Mod tasarımına devam edilmeyecek; ürünün daha sınırlı, dürüst bir varyantı değerlendirilecek.

## A00 — Android Studio, Gradle, Git ve ilk Compose ekranı

**Amaç:** Uzun aradan sonra Android geliştirme ortamı ve araç akışını yeniden kurmak.

**Uygulama:** Android Studio/SDK/jdk/simulator kontrolü; Android 16 API 36 target; minimal Compose projesi; Gradle version catalog, build variants, .gitignore; emulator + fiziksel cihaz temel smoke; `adb devices`, Logcat, Run/Debug.

**Öğren:** Activity, Compose entry, Gradle sync, applicationId, minSdk / targetSdk farkı, Git commit-push, branch ve PR.

**Test:** `./gradlew assembleDebug` (Windows: `gradlew.bat assembleDebug`), basit emulator launch, fiziksel cihaz bağlantısı.

**GitHub:** `AND-001`, `feat/android-foundation`, ilk Android PR, build log.

**Kabul:** Temiz clone'dan projenin açılıp derlenmesi tekrarlanabilir, çalışma ortamı README'de.

## A01 — Platform kısıtları + Google Play uygunluk spike (kritik kapı)

**Amaç:** Android engellemeyi gerçek bir yayın planına dönüştürüp dönüştüremeyeceğimizi erkenden öğrenmek.

**Uygulama:** `UsageStatsManager` üzerinden usage access kontrolü; seçilen uygulama foreground olaylarının sınırlı ve izinli gözlemi; `AccessibilityService` olası akışının yalnız prototipte sınanması; Google Play'in core-purpose, Accessibility ve user-data policy şartlarını ayrı yazılı inceleme; geniş paket görünürlüğünün gerekip gerekmediğini test et; alternatifi değerlendir.

**Öğren:** Special app access, AccessibilityService service lifecycle, Play policies, package visibility ve permission disclosure.

**Test:** Kullanıcı izin vermezse / geri alırsa; Instagram benzeri test uygulaması açılırsa; home, recents, sistem ayarları, call/alarm davranışı; cihaz / OS bilgisi, latency, servis durumu. AccessibilityService kullanımı hiçbir noktada kullanıcıdan gizli olamaz.

**GitHub:** `spike/android-enforcement-policy`, `POC_ANDROID.md`, ADR-0003, kanıt videosu, 'policy unclear' ise `blocked` issue.

**Kabul:** Teknik olarak gözlenen davranış + politikaya uygunluk/kararsızlık belgeli. Yayın garanti edilmez; politika belirsizse GO verilmez.

## A02 — Material 3 & ortak UI tasarımının native implementasyonu

**Amaç:** Ortak brand diliyle Android'e doğal bir arayüz kurmak.

**Uygulama:** Compose Material3 theme, semantics, navigation, mode cards, schedule editor, permission rationale, banner, active session, loading/empty/error states; light/dark ve Dynamic Color kararı; ekranların Figma çizimine referanslarla karşılaştırılması.

**Öğren:** composable vs View, recomposition, state hoisting, `remember`, lifecycle-aware state, Navigation, modifiers, previews.

**Test:** UI screenshot/smoke, TalkBack, font scale 200%, landscape, touch targets (en az 48dp hedef), contrast.

**GitHub:** `feat/android-ui-foundation`, screenshot + design-review PR.

**Kabul:** Sahte verilerle iki modun konfigürasyon akışı uygulanabilir; hiçbir sistem izni otomatik verilmiş gibi gösterilmez.

## A03 — Domain modelleri ve zamanlama kuralları

**Amaç:** Gece takvimini Android servislerinden bağımsız hesaplamak.

**Uygulama:** `Routine`, `Session`, `Mode`, `SessionOutcome`, `AllowedApps`, `ExitAttempt`; LocalTime ve ZoneId ile gece yarısı ve gün tekrarı; `Clock` injection; duplicate session/idempotency; paylaşılan davranış testleri iOS ile eşlenir.

**Öğren:** Kotlin data/sealed class, interfaces, coroutines temelleri, java.time API compatibility, pure functions, parameterized JUnit tests.

**Test:** Gün değişimi, DST ileri/geri, timezone, 00:00–08:00, hafta sonu, boş/gün eşitliği, çakışma, duplicate callbacks.

**GitHub:** `feat/android-domain`, unit test CI checkpoint, PR.

**Kabul:** Zaman motoru tüm sınır testlerinden geçer; hem platformun gereksinimleri hem ortak ürün kuralı belgeli.

## A04 — İzin yönetimi ve uygulama seçimi

**Amaç:** Kullanıcının neye izin verdiğini görerek karar vermesi.

**Uygulama:** Usage access açıklama ve sistem ayarına yönlendirme; izin dönüşü state refresh; `PackageManager` görünür uygulamalarının izinli/belirli kapsamda listelenmesi; `QUERY_ALL_PACKAGES` gerekirse Play politikasına göre ayrı değerlendirme, varsayılan istememe; uygulama seçme + güvenli paket saklama.

**Öğren:** intents, special permissions vs runtime permissions, lifecycle callbacks, state flows, package visibility restrictions.

**Test:** İlk izin, reddetme, kaldırma, cancel, paket uninstall/reinstall, izinli app listesinin güncelliği.

**GitHub:** `feat/android-permission-picker`, PR'de izin gerekçesi / privacy açıklaması.

**Kabul:** İzin yokken gerçek engelleme varmış gibi gösterilmez; yeni uygulama/kurulum durumları dürüstçe ele alınır.

## A05 — Kullanım olayı / engelleme stratejisi

**Amaç:** Sistem tarafından izin verilen kullanıcı kontrollü bir müdahaleyi değerlendirmek.

**Uygulama:** `ForegroundAppObserver` arayüzü; izinli olayların saptanması, aktif rutinle eşleştirme, engelleme gösterimi POC; platforma uygun başarısızlık davranışı; kullanıcı ayarlarını bloke etmeme. Accessibility tabanlı yöntem politika gözden geçirmesi geçmezse production app'den çıkarılır; uygulamaya erişimi zorla kesen gizli servis geliştirilmez.

**Öğren:** service lifecycle, event deduplication/debounce, coroutine cancellation, notification behavior, policy-driven architecture.

**Test:** gecikme, foreground değişimi, ekran aç-kapa, recents, oyun, web, sistem uygulamaları, pil / servis sonlandırma, overlay davranışı.

**GitHub:** `feat/android-enforcement` (yalnız G2 GO kararıyla), latency & policy ADR, demonstration PR.

**Kabul:** Uyumlu ve kullanıcı iznine dayanan yaklaşım kanıtlandı ya da MVP kısıtlaması açıkça revize edildi.

## A06 — Zamanlayıcı, izinler ve cihaz yeniden başlatma

**Amaç:** Kullanıcının belirlediği saatte güvenilir davranış için platform mekanizmalarını doğru seçmek.

**Uygulama:** schedule coordinator; AlarmManager inexact / exact tradeoff; yalnız gerekiyorsa `SCHEDULE_EXACT_ALARM` ve sistem ayarları; `WorkManager` yalnız ertelenebilir iş için; `BOOT_COMPLETED` alıcısı ve sistem ayarı değişimiyle yeniden hesaplama; timezone/date/time broadcast olayları; doz, battery optimization ve OEM davranışını belgele.

**Öğren:** PendingIntent, BroadcastReceiver, Doze, power manager, scheduling correctness, idempotency.

**Test:** 2 dk sonra test, tam gece, reboot, Doze, battery saver, service killed, manual clock / timezone change, exact alarm izni yokken degradasyon.

**GitHub:** `feat/android-scheduler`, cihaz matrisi sonuçları, ADR.

**Kabul:** Elde edilen zaman doğruluğu ölçülmüş; çalışmayabilecek senaryolar ekranda ve belgede anlaşılır; 'her cihazda saniye kesinliği' vaadi yok.

## A07 — Katı/Esnek mod ve taahhütlü erken çıkış

**Amaç:** Ürün davranışını tutarlı kılmak ve güvenli self-control etkileşimi eklemek.

**Uygulama:** Mode policies; strict allowlist / flexible selected blocklist; normal çıkış için 60 saniye, neden seçimi/yazma, ikinci onay; erişimi süratle geri yükleme; 'Completed / Early exit / Unverified' sonuçları; acil erişimin gecikmemesi; izin iptalini engellememe.

**Öğren:** reducer/state machine, timer lifecycle, Compose dialogs, navigation back stack, cancellation, user agency.

**Test:** erken çıkışın çift kaydı, bekleme süresinde app kill, acil erişim, geçersiz timer, cihazın back/home işlemleri, erişim restorasyonu.

**GitHub:** `feat/android-commitment`, security-check PR, screenshot/video.

**Kabul:** Normal çıkış dikkatli ama açık; ceza yalnız gönüllü erken bitişe uygulanır; gerçek kilit illüzyonu yok.

## A08 — Kalıcılık ve geçmiş

**Amaç:** Oturumlar, tercihler ve istatistikleri güvenli ve yerel saklamak.

**Uygulama:** DataStore ayarlar/rutin için basit seçenek; Room oturum geçmişi gerekirse; versioned schema / migration; repository interface; sanitize edilmiş local log; kullanıcı verileri sıfırla.

**Öğren:** Room entities/DAO, Flow and repository, migrations, storage choice, privacy by design.

**Test:** reboot, database migration, app update, reinstall (data persistence varsayımları), corrupt data, local delete, başarı serisi, beklenmeyen servis durumu.

**GitHub:** `feat/android-persistence`, data migration tests / PR.

**Kabul:** Yerel veriler doğru geri yüklenir; 'doğrulanamadı' ayrı tutulur; veri silme çalışır.

## A09 — Otomatik test, CI, pil ve erişilebilirlik

**Amaç:** Geliştirme tamamlandıktan sonra da tekrarlanabilir kalite.

**Uygulama:** JUnit + coroutine test dispatcher + fake clock, repository integration tests, Compose UI test, instrumented tests, Android Lint, GitHub Actions Gradle build/test, Gradle cache, dependency security, StrictMode/Profiler/Battery Historian uygunluğu; gerçek cihaz smoke.

**Öğren:** test pyramid, unit vs instrumented, Flows testing, GitHub Actions, artifacts, performance measurement.

**Test:** A03 birim testleri, izin reddi UI, gerçek ekranın açılıp geri kapanması, accessibility TalkBack, fon, ANR/crash, battery.

**GitHub:** `ci/android-checks`, `ubuntu-latest` build, status check, protected `main` uygunsa, coverage raporu.

**Kabul:** CI yeşil, kritik senaryolar gerçek cihazda tekrar geçti; engelleme özelliklerinin teknik ve politika riskleri kapatıldı veya açıkça scope'tan çıkarıldı.

## A10 — Play Console test kanalları / beta

**Amaç:** Gerçek kullanıcı geri bildirimi, izin açıklamaları ve mağaza gereklilikleriyle uyumlu beta dağıtmak.

**Uygulama:** package/application ID kalıcılığı, signing & upload key yedekleme politikası, AAB build, Play Console listing, internal testing, closed testing, content rating, Data Safety, privacy policy ve Accessibility declaration gerekiyorsa video/kanıt, ülke ve pricing seçimi. Yeni kişisel hesapta 12 tester / 14 gün şartı hesabın uygunluğuna göre doğrulanır.

**Öğren:** AAB vs APK, Play App Signing, release tracks, Data Safety, policy declaration, staged rollout.

**Test:** Play üzerinden temiz indirme, permission setup, cihaz/üretici matrisi, beta crash ve geri bildirim, store review notları.

**GitHub:** `v0.9.0-android-beta` gerçek beta build sonrası tag/Release, tester feedback issues, milestone.

**Kabul:** Beta feedback toplanmış, blocker yok, test gereksinimleri belgelenmiş.

## A11 — Google Play Production yayını

**Amaç:** Mağazada sürdürülebilir, şeffaf ve politika uyumlu sürüm.

**Uygulama:** current target API tekrar doğrula (26.11.2026 itibarıyla ≥36), accessibility / package visibility / exact alarm declarative izinleri sorgula; tüm ekran görüntüleri, privacy policy, e-posta ve support URL, yerelleştirme, versionCode ve release notes; staged rollout; red yanıt varsa karar kaydı ve rework.

**Öğren:** publishing checklist, review feedback, phased rollout, rollback/hotfix, quality SLIs.

**Test:** release AAB smoke, fresh install, update, permissions revoke, erişim restorasyonu, test report; otomatik mağaza kabulü varsayılmaz.

**GitHub:** `release/android-1.0.0`, `v1.0.0-android` yalnız gerçek yayınla, milestone kapanışı, changelog.

**Kabul:** Google Play'de uygulama canlı, listing linki ve üretim build numarası PROJECT_STATE içinde.

## A12 — Yayın sonrası operasyon

**Amaç:** OS / OEM kaynaklı problemleri düzenli takip etmek.

**Uygulama:** cihaz sürümü bazlı hata raporu; ANR/Crash triage; Android güncellemesi regresyonu; policy changes takibi; service arızası support guide; güvenlik düzeltmesi için patch release.

**Öğren:** incident severity, postmortem, issue lifecycle, release versioning.

**GitHub:** `bug`, `priority:p0`, milestone Hotfix, release note ve PR test kanıtları.

**Kabul:** Kullanıcı sorunu tekrar üretme ve güvenli fix süreci standarda bağlı.

## 4. Android cihaz & kalite test matrisi

| Test ID | Senaryo | Beklenti |
|---|---|---|
| AND-T01 | Usage access reddi / geri alması | UI durumu güncel, gizli izleme yok |
| AND-T02 | Uygulama seçimi / paket görünürlüğü | Gerçek izin sınırları belgeli |
| AND-T03 | Foreground app olayı | Hedef uygulama tespit ölçümleri kaydedildi |
| AND-T04 | Katı / Esnek mode | Yalnız izin verilen kapsamdaki kısıtlamalar |
| AND-T05 | 00:00–08:00 | Gün değişimi ve program yorumlaması doğru |
| AND-T06 | Doze / pil optimizasyonu | Gecikme ölçüldü, yanlış garanti yok |
| AND-T07 | Boot / force stop / servis öldürme | Beklenen recovery ve başarısızlık UX'i |
| AND-T08 | Alarm permission denied | Uygulama kısıtları bildirir, çökmüyor |
| AND-T09 | Acil arama / alarm / sistem ayarı | Hiçbiri engellenmez |
| AND-T10 | 60s çıkış / iki kere onay | Tek sonuç kaydı, güvenli çıkış |
| AND-T11 | TalkBack / font 200% | Erişilebilir kullanıcı akışı |
| AND-T12 | API 36 / önceki supported SDK | Uyumlu build ve davranışlar |
| AND-T13 | Google Play beta on-device | Mağazadan kurulum, izin politikası test |
| AND-T14 | Upgrade / migration / data deletion | Veri tutarlı ve silinebilir |

Cihaz matrisi: Fiziksel Google Pixel veya eşdeğer stock Android, mümkünse ayrıca Samsung/Xiaomi gibi OEM varyantları; model/OS **bilinmiyor, henüz seçilmedi**. Emulator testleri sistem politikası / OEM etkileri için tek başına yeterli değil.

## 5. Android risk ve azaltma tablosu

| Kod | Risk | Önlem |
|---|---|---|
| AR-01 | AccessibilityService kullanımının Play tarafından reddi | Erken policy spike, açıklama/rıza, uygun değilse enforcement'ı geri çekme |
| AR-02 | Background / OEM öldürme, gecikme | Gerçek cihaz matrisi, alarm fallback ve dürüst UX |
| AR-03 | Exact alarm izni reddi | Kullanıcıya degrade edilen davranışı açıkla; WorkManager'ı exact sanma |
| AR-04 | QUERY_ALL_PACKAGES politika riski | Minimum package visibility, açıklama ve beyandan kaçınma değil, doğru beyan |
| AR-05 | Battery drain / ANR | Event frequency sınırlama, lifecycle takibi, profiler |
| AR-06 | Cihazın sistem kullanımını yanlışlıkla engelleme | Emergency / Phone / Settings güvenliği, kill switch, release blocker |
| AR-07 | Yeni account closed testing | Tester bulunabilirliği ve 14 gün şartını erkenden planla |

## 6. Her fazın GitHub kapanış ve öğrenme standardı

- [ ] İlgili `AND-xxx` issue ve kabul ölçütleri.
- [ ] Kısa branch + anlamlı Conventional Commits (`feat`, `fix`, `docs`, `test`).
- [ ] Öğrenilen Kotlin/Android kavramını geliştirici kendi sözleriyle açıklayabiliyor.
- [ ] `gradlew.bat testDebugUnitTest` ya da uygun Gradle görevi ve gerçek cihaz smoke çıktısı.
- [ ] Permission/policy riskleri ve alternatifler PR'de.
- [ ] PR review, merge, proje board güncelleme.
- [ ] `PROJECT_STATE.md`, `SESSION_LOG.md`, `LEARNING_LOG.md` güncel.

**İlk Android görevi:** `AND-001 — Compose proje oluşturma ve ilk Gradle build`; ancak önce ayrı Android reposu kurulacak, mevcut Codex tasarımı incelenecek.

## 7. Resmî kaynaklar (26.11.2026)

- https://developer.android.com/reference/android/app/usage/UsageStatsManager
- https://developer.android.com/reference/android/accessibilityservice/AccessibilityService
- https://developer.android.com/guide/topics/ui/accessibility/service
- https://developer.android.com/training/package-visibility/declaring
- https://developer.android.com/develop/background-work/services/alarms
- https://developer.android.com/reference/androidx/work/PeriodicWorkRequest
- https://support.google.com/googleplay/android-developer/answer/18265346
- https://support.google.com/googleplay/android-developer/answer/11150561
- https://support.google.com/googleplay/android-developer/answer/11926878
- https://support.google.com/googleplay/android-developer/answer/14151465

*Bu konular hızlı değişir; A01, A10 ve A11'de yeniden resmî kontrol gerekir.*
