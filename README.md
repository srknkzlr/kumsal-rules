# kumsal-rules

Kumsal iOS uygulamasının **web köprüsü kural dosyası** (`rules.json`) ve bu kuralları her gece
canlı sitelere karşı sınayan **kanarya**.

`rules.json` yalnız **yapılandırma verisidir**: CSS seçicileri, URL kalıpları (düzenli ifade),
eşikler, süreler ve özellik bayrakları. Çalıştırılabilir kod içermez. Uygulama dosyayı açılışta
ve 24 saatte bir arka planda çeker (ETag / If-Modified-Since, 5 sn), doğrular, önbelleğe alır;
çekemezse pakete gömülü kopyayı kullanır.

## Ne işe yarar

Google'ın sonuç sayfası ya da bir akor sitesinin HTML yapısı değişince, mağaza sürümü beklemeden
seçicileri burada güncellemek. Bayraklar (`flags`) bir özelliği uzaktan kapatır:

| Bayrak | Kapalıyken |
|---|---|
| `serpListEnabled` | Köprü araması normal Google sayfasıyla açılır (sonuç listesi yok) |
| `genericCaptureEnabled` | Arama motorundan tanınmayan siteye dokunuş yakalanmaz |
| `smartPreviewEnabled` | Hiçbir bağlantı yakalanmaz (akıllı önizleme tamamen kapalı) |
| `suggestionsEnabled` | Köprü öneri panelinde "Popüler şarkılar" (Deezer) gizli; istek yok, önbellek silinir (1.4.1+; anahtar yoksa açık) |

## Öneri paneli bölümü (`suggestions`)

"Popüler şarkılar" (Deezer açık API'si, uygulama 1.4.1+; eski sürümler bölümü yok sayar). Öneriler
kullanıcının defterindeki sanatçılardan türer; defter boşsa `seedArtists[dil]`den günlük tohumla 3
sanatçı alınır. Bölüm yoksa ya da bozuksa uygulama gömülü kopyayı kullanır.

## Puan isteği bölümü (`review`)

App Store puan isteğinin (yalnız Apple'ın resmî `requestReview` API'si) eşikleri — uygulama 1.4.2+;
eski sürümler bölümü yok sayar ve kendi sabitleriyle çalışır. Bölüm yoksa ya da bozuksa (tek bir
alan aralık dışıysa bile) bölümün TAMAMI yok sayılır, uygulama aşağıdaki varsayılanları kullanır —
köprü kuralları bundan etkilenmez. Eksik alan yalnız kendi varsayılanına düşer. Değişiklik bir
sonraki tetikte geçerli olur.

| Alan | Varsayılan | Aralık | Anlamı |
|---|---|---|---|
| `enabled` | `true` | — | **Kill-switch.** `false` → hiçbir istek gönderilmez, sinyal atılmaz |
| `minimumDaysSinceFirstLaunch` | 2 | 0–365 | İlk açılıştan bu yana en az takvim günü |
| `minimumUseCount` | 2 | 0–100 | En az kullanım (oturum) sayısı |
| `minimumSongCount` | 2 | 0–100 | Etkileşim (VEYA): repertuvarda en az şarkı |
| `minimumFullTuneCount` | 2 | 0–100 | Etkileşim (VEYA): en az tam akort |
| `cooldownDays` | 60 | 0–730 | Son istekten bu yana en az gün |
| `versionLockEnabled` | `true` | — | Aynı sürümde en çok bir istek; `false` → yalnız cooldown işler |
| `settleDelaySeconds` | 2 | 0–10 | Tetikten sonra bekleme (sn) |
| `dismissTransitionAllowanceSeconds` | 0.8 | 0–5 | Kayıt tetiğinde kapanma animasyonu payı (sn) |
| `triggers.songSaved` | `true` | — | Tetik: önizleme → Kaydet |
| `triggers.allStringsTuned` | `true` | — | Tetik: tüm teller akortlandı (kapalıyken de tam-akort sayacı artar) |

- `0` geçerli bir değerdir: o koşulu fiilen kapatır (ör. `minimumSongCount: 0` → etkileşim koşulu
  herkes için geçer; `cooldownDays: 0` + `versionLockEnabled: false` → her tetikte denenir).
- **Apple sınırı:** panel kullanıcı başına 365 günde en çok 3 kez çıkar; gösterip göstermemeye
  Apple karar verir. Bu yüzden `cooldownDays`'i ~120 günün altına indirmek gösterim sayısını
  ARTIRMAZ, yalnız isteğin daha erken denenmesini sağlar.
- Uzaktan yönetilMEYENLER (uygulama kodunda): oturum aralığı (30 dk; ipucu kurgusu da kullanır) ve
  kullanıcıyı koruyan kurallar — ilk oturumda, karşılama ekranında ve oturumda hata varken sorulmaz.
- Kanarya bu bölüme dokunmaz (kontrol de tamir de etmez).

## Güncelleme uyarısı bölümü (`update`)

Uygulama içi "Yeni sürüm var" uyarısı (sistem alert'i; "Güncelle" App Store sayfasını açar). En
güncel sürüm bilgisi YALNIZ bu bölümden gelir (iTunes lookup yok). Bu özelliği içeren ilk sürümden
(1.4.2 Build 64'ten sonraki ilk yayın) itibaren çalışır; eski sürümler bölümü yok sayar. Bölüm yoksa ya da bozuksa (tek bir alan
aralık dışıysa bile) bölümün TAMAMI yok sayılır ve uyarı çıkmaz — köprü kuralları bundan etkilenmez.
Eksik alan yalnız kendi varsayılanına düşer.

| Alan | Varsayılan | Aralık | Anlamı |
|---|---|---|---|
| `enabled` | `true` | — | **Kill-switch.** `false` → hiçbir uyarı yok (zorunlu mod dahil), sinyal yok |
| `latestVersion` | `null` | `x.y` / `x.y.z` | Mağazadaki en güncel sürüm. Uygulama sürümü bundan küçükse normal uyarı. `null` → normal uyarı yok |
| `minimumVersion` | `null` | `x.y` / `x.y.z` | Uygulama sürümü bundan küçükse **zorunlu mod**: "Sonra" yok. `latestVersion`dan büyük olamaz. `null` → zorunlu mod yok |
| `cooldownDays` | 3 | 0–60 | "Sonra"dan sonra tekrar hatırlatmadan önce beklenecek takvim günü |
| `maxReminders` | 1 | 0–5 | Aynı `latestVersion` için ilk gösterimden sonra en fazla kaç hatırlatma (toplam = 1 + maxReminders) |
| `settleDelaySeconds` | 3 | 0–15 | Uygulama öne gelip karşılama kapandıktan sonra bekleme (sn) |
| `notes.tr` / `notes.en` | `null` | ≤ 200 karakter | İsteğe bağlı kısa "yenilikler" cümlesi; uygulama diline göre seçilir |

- **Her yayından sonra:** sürüm App Store'da yayında ve App Store uygulamasında "Güncelle"
  görünüyorsa (tercihen 1–2 gün sorunsuz gittikten sonra) `update.latestVersion` = yeni sürüm,
  kökteki `version` +1, `updatedAt` güncellenir, push edilir. Uygulamalar 24 saat içinde çeker.
- **Zorunlu mod:** kritik hatada `minimumVersion` = hatasız ilk sürüm. Altındaki sürümlerde uyarı
  tek düğmelidir ("Güncelle") ve her öne gelişte yeniden çıkar; uygulama kilitlenmez.
- **Susturmak:** `enabled: false`.
- Yalnız mağaza kanalında gösterilir (App Store'dan kurulan mağaza derlemesi); TestFlight, geliştirme
  ve kişisel derlemede ASLA. İlk oturumda, karşılama ekranında ve puan isteği / tanışma sahnesiyle
  aynı oturumda çıkmaz (zorunlu mod yalnız karşılamayı bekler). Bu kurallar uygulama kodundadır.
- Normal uyarı her `latestVersion` için bir kez + `cooldownDays` sonra en çok `maxReminders` kez
  daha çıkar, sonra susar; `latestVersion` değişince sayaç sıfırlanır.
- Kanarya bu bölüme dokunmaz (kontrol de tamir de etmez).

## Hızlı Başlangıç bölümü (`quickstart`)

Boş defteri dolduran "Hızlı Başlangıç" listelerinin yapılandırması (uygulama 1.4.0+; eski sürümler
bölümü yok sayar). Bölüm yoksa ya da bozuksa uygulama pakete gömülü kopyadaki bölümü kullanır —
köprü kuralları bundan etkilenmez.

| Alan | Anlamı |
|---|---|
| `cacheHours` / `timeoutSeconds` | Liste önbelleği (saat) / kaynak başına toplam süre (sn) |
| `poolSize` / `showCount` | Kategori başına havuz / ekranda gösterilen satır |
| `sources.{akorlab,akorlar,ug}` | Liste sayfası seçicileri: `rowSelector` (şarkı bağlantısı; ug'de `data-content` taşıyan öğe), `titleSelector` / `artistSelector` (bağlantının içinde; ug'de JSON alan adı), `rendered` (liste yalnız tarayıcıda çiziliyorsa `true` → düz istek atlanır) |
| `locales.{tr,en}[]` | Kategori çipleri: `id` (telemetri değeri), `title` (çip metni), `url` (liste sayfası), `source` |

Kategori eklemek/çıkarmak ya da bir kategorinin adresini değiştirmek için yalnız `locales` düzenlenir
(`version+1`); yeni `source` türü uygulama güncellemesi gerektirir.

## Nasıl güncellenir (elle)

1. `rules.json`'da değeri düzelt, **`version`'ı 1 artır**, `updatedAt`'i güncelle.
   Uygulama sürümü düşük ya da şeması/değerleri geçersiz bir dosyayı **reddeder** ve önceki
   geçerli kurallarla devam eder — bozuk bir yayın uygulamayı bozamaz.
2. Yerelde sına: `npm ci && mkdir -p canary/bin && swiftc -O canary/fetch.swift -o canary/bin/fetch && swiftc -O canary/render.swift -o canary/bin/render && node canary/check.mjs`
3. `main`'e push et. Uygulamalar 24 saat içinde (ya da sonraki açılışta) alır.

Alan ekleme/silme uygulama güncellemesi gerektirir (eski uygulamalar yeni şemayı reddeder).

## Gece kanaryası

**Zamanlanmış koşu Mac mini'de (launchd); Actions yalnız elle tetikleme.** Her gece 03:30'da
(yerel saat) `canary/run.sh` koşar; `.github/workflows/canary.yml` yalnız elle çalışır
(Actions → canary → Run workflow; cron devre dışı).

1. `canary/check.mjs`: `canary/fixtures/fixtures.json`'daki durağan şarkı sayfalarını (akorlar.com,
   akorlab.com, Ultimate Guitar) çeker, kural seçicilerini uygular, sonucu yer gerçeğiyle
   (başlık, sanatçı, birkaç akor, kısa söz parçaları) karşılaştırır. Google için sabit sorguda
   asgari organik sonuç sayısına bakar.
   - Cloudflare doğrulaması ve Google izin/JavaScript sayfası **belirsiz** sayılır, hata değil.
   - **Deezer** (`suggestions.deezer`): `search/artist?q=Duman` + `artist/{id}/top` → HTTP 200 ve ≥5
     parça. Yalnız durum döner; tamir edilmez (Deezer verisi Claude'a GİTMEZ), kırıksa issue/bildirim.
   - **Hızlı Başlangıç liste sayfaları** (`quickstart.akorlab`, `quickstart.akorlar`,
     `quickstart.ug`): kategori adresi `rules.json → quickstart.locales`'ten okunur, `quickstart.sources`
     seçicileriyle asgari N şarkı satırı (fixtures `lists[].minSongs`) çıkarılabiliyor mu diye bakılır.
     akorlab tür listesi istemcide çizildiği için WKWebView çizicisiyle (`canary/render.swift`) okunur;
     çizici yoksa/sayfa üretemezse kontrol **belirsiz** kalır.
2. Bir kaynak kırıksa `canary/fix.mjs` koşar: güncel HTML'i kırpıp Claude'a (Haiku) gönderir,
   yalnız o kaynağın (sağlayıcı bloğu ya da `quickstart.sources.*` liste bloğu) seçici değerleri için aday alır. **Doğrulama kapısı:** aday kurallarla kontrol
   yeniden koşar; geçerse `version+1` ile bot commit'i atılır
   (`canary: <kaynak> seçicileri otomatik tazelendi`), geçmezse hiçbir şey yazılmaz, push olmaz ve issue açılır.
   Korkuluklar: koşu başına en çok 1 tamir; betik yalnız `rules.json` yazar; şema alanı eklenemez,
   silinemez.

Kuru koşu (API anahtarı gerekmez): `node canary/fix.mjs --dry-run --mock-response yanit.json [--snapshots dizin]`

## Mac mini'de gece koşusu

akorlar.com Cloudflare'i GitHub'ın veri merkezi IP'lerini engelliyor (19.11.2026 ilk koşu: 403,
"belirsiz"); ev bağlantısı geçiyor. Bu yüzden kanarya her gece 03:30'da (yerel saat) Mac mini'de
`canary/run.sh` ile koşar: `git pull` → kontrol → kırıksa tamir → doğrulama kapısı geçerse
`rules.json` commit + push, geçmezse push yok.

Kurulum (bir kez, kalıcı kopyada — `~/projects/kumsal-rules`):

```
canary/install-local.sh                                # launchd kaydı + gizliler dosyası iskeleti
$EDITOR ~/.config/kumsal-canary/env                    # ANTHROPIC_API_KEY=... (isteğe bağlı NTFY_TOPIC=, IMESSAGE_TO=)
launchctl kickstart gui/$(id -u)/com.kumsal.canary     # elle bir koşu
tail -n 20 ~/Library/Logs/kumsal-canary.log
```

- **Gizliler:** `~/.config/kumsal-canary/env` (chmod 600; `run.sh` source'lar). Anahtar repoya
  ASLA girmez. Anahtar boşsa yalnız kontrol koşar; kırıkta tamir denenmez, "tamir edilemedi" sayılır.
- **Bildirim:** `NTFY_TOPIC` tanımlıysa `ntfy.sh/<topic>`'e, `IMESSAGE_TO` (telefon/e-posta)
  tanımlıysa iMessage ile tek satır — 🟢 tamir edildi / 🔴 tamir edilemedi. Tamir edilemediyse
  ayrıca issue (`gh` kuruluysa). Olaysız gecede bildirim yok. Kanalı denemek:
  `launchctl kickstart` yerine `canary/run.sh --test-notify` (ilk seferde macOS, Messages'ı
  denetleme izni sorar).
- **Günlük:** `~/Library/Logs/kumsal-canary.log` (her koşu eklenir).

Gereksinimler: Mac mini açık ve kullanıcı oturumu açık; `git push` ve `gh` (issue) için GitHub
kimliği geçerli. Ağ yoksa koşu sessizce atlanır (yanlış alarm yok).

## Issue açılırsa

"KANARYA: <kaynak> kırık, otomatik tamir başarısız" — issue gövdesinde düşme nedenleri ve (varsa)
reddedilen aday durur.

1. Sayfayı tarayıcıda aç; yapı mı değişti, sayfa mı kalktı (404), yoksa bot duvarı mı?
2. Sayfa kalktıysa `fixtures.json`'da başka durağan bir şarkıya geç.
3. Yapı değiştiyse seçiciyi elle düzelt (yukarıdaki "Nasıl güncellenir"), `node canary/check.mjs`
   yeşil olunca push et, issue'yu kapat.
4. Acil durumda ilgili bayrağı `false` yap (`version+1`) — özellik uygulamalarda sessizce kapanır,
   köprü eski davranışıyla çalışır.

## Geri alma (rollback)

Bozuk bir kural yayınlandıysa: `git revert <commit>` → `version` **yine artırılmalı** (uygulama
düşük sürümü reddeder). Yani revert'ten sonra `version`'ı son yayınlanandan büyük yapıp push et.

## Sınırlar

- Google kontrolü düz istekle neredeyse her zaman "belirsiz" kalır (Google JavaScript istiyor);
  SERP seçicilerinin gerçek sınaması uygulamanın içindeki tarayıcıda olur
  (`bridge.serpExtractFailed` telemetrisi).
- GitHub'ın macOS makineleri veri merkezi IP'sidir; elle tetiklenen Actions koşusunda Cloudflare
  korumalı kaynaklar "belirsiz" kalır (yanlış alarm ve yanlış "tamir" olmaz). Gerçek sınama Mac mini'de.
