# BSM447 — Yapılacaklar ve Durum

> Son güncelleme: **1 Aralık 2026**. Yeni oturumda önce bu dosyayı oku.
> Kural: **Günde 1 commit + push.** Ödev ≥10 commit ve ≥10 farklı gün istiyor. Kullanıcı aynı gün ikinci push istemiyor.
> Commit tarihi asla değiştirilmez. Son commit tarihi 15 Aralık 23.59.

## Durum özeti
Kodun yaklaşık %90'ı bitti. GitHub: https://github.com/demirkl1/bsm447-odev-B231210093

### GitHub'a gönderilen commit'ler (10/10 gün — gün şartı tamam)
| Gün | Tarih | Commit |
|---|---|---|
| 1 | 18 Kas | `7e3138c` Expo projesi kuruldu, navigasyon ve AsyncStorage bağımlılıkları eklendi |
| 2 | 19 Kas | `e8a251c` Stack ve alt sekme navigasyonu eklendi |
| 3 | 20 Kas | `c6e5900` Takım puan durumu API'den çekilip listeleniyor |
| 4 | 21 Kas | `1761d19` Arama kutusu ile liste süzme çalışıyor |
| 5 | 24 Kas | `779c282` Lidere puan farkı ve ilk üç rozeti eklendi |
| 6 | 26 Kas | `2d72830` Detay ekranı ve AsyncStorage ile kaydetme eklendi |
| 7 | 27 Kas | `2d2f67e` Kaydedilenler ekranı ve silerken onay (ek kural 4) eklendi |
| 8 | 29 Kas | `e792de1` Uygulama adı ve simgesi güncellendi |
| 9 | 30 Kas | `b52df14` EAS APK derleme ayarları ve README taslağı eklendi |
| 10 | 1 Ara | `a23f17e` Yapılacaklar listesi (TODO.md) eklendi |

### Bilgisayarda hazır, commit bekleyen iş → sonraki günlerin commit planı
Her gün **yalnızca o günün dosyalarını** `git add` ile ekle. Commit'ten önce `git stash push --keep-index --include-untracked` yapıp `npx expo export --platform android` ile commit'lenecek hâlin derlendiğini kontrol et, sonra `git stash pop` ile geri al.

| Gün | Dosyalar | Commit mesajı |
|---|---|---|
| — | 1 Ara (2. push, kullanıcı istedi) | Expo 58.1 sürümüne güncellendi, expo-doctor 20/20 — yazılım tamam |
| 11 | `README.md` (ekran görüntüleri `docs/screenshots/`, APK linki, ekran kaydı) | `README'ye ekran görüntüleri ve APK bağlantısı eklendi` |
| 12+ | Ek 3 provasında çıkan düzeltmeler | işi anlatan mesaj |

10 gün şartı 1 Aralık'ta tamamlandı; sonraki commit'ler yine günde en fazla bir tane.

## Kullanıcının yapması gerekenler
- [ ] **Telefonda test.** `npx expo start` ile aç ve QR kodu Expo Go ile okut.
  - Bir takımı kaydet, uygulamayı tamamen kapatıp aç → kayıt durmalı.
  - Silerken "Vazgeç" → kayıt kalmalı. "Çıkar" → silinmeli.
  - Arama, rozetler, Detay ekranı ve "Tekrar dene" düğmesi (internet kapalıyken) denenmeli.
- [ ] **Expo hesabına giriş.** Şu an giriş yapılmamış. Terminalde `! npx eas-cli@latest login` yaz.
- [ ] **Ekran görüntüleri ve kayıt.** Telefonda 3 ekranın görüntüsünü (Liste, Detay, Kaydedilenler) ve en fazla 1 dakikalık bir ekran kaydı al. Kaydı YouTube (liste dışı) veya Drive'a yükleyip linkini ver.

## Claude'un yapacakları
- [ ] Günlük commit + push (yukarıdaki plan).
- [ ] Giriş yapıldıktan sonra APK derlemesini başlat: `npx eas-cli@latest build -p android --profile preview` (bulut derlemesi, 10–20 dk). Linki README'ye koy.
- [ ] `README.md` taslağı var (30 Kas); ekran görüntüleri, APK ve kayıt linki eksik. İçermesi gerekenler:
  - öğrenci no: B231210093
  - konu ve varyant: K15-d, 2024 takımlar
  - ek kural: 4, silerken onay
  - kalıcı veri yöntemi: AsyncStorage
  - 3 ekran görüntüsü
  - APK bağlantısı
  - ≤1 dk ekran kaydı bağlantısı
- [ ] Ek 3'teki 30 canlı görevin provası. Her biri 2,5 dakikanın altında yapılabilmeli; liste `CLAUDE.md`'de.
- [ ] İsteğe bağlı: uyruğu Türkçe göstermek (British → İngiliz). Konu kartı bunu istemiyor.

## Teslim
- [x] 1 Ara: Ödev dokümanı yeniden kontrol edildi (aynı sürüm). Bütün şartlar kodda karşılanıyor. API çalışıyor, depo PUBLIC, 10 farklı günde commit var.
- [x] Ek 3 prova rehberi: `~/Desktop/BSM447_Prova_Rehberi.md` (repo dışında).
- [ ] Zip (README bitince, son commit'ten sonra). Proje klasörünün bir üstünde çalıştır:
  `cd ~/Desktop && zip -r B231210093_BSM447.zip bsm447-odev-b231210093 -x '*/node_modules/*' '*/.expo/*' '*/.git/*' '*/dist/*' '*.DS_Store'`
- [ ] `npx expo-doctor` temiz (24 Kas itibarıyla 20/20).
- [ ] OBİS: `B231210093_BSM447.zip`. İçinde `node_modules` ve `.expo` **olmamalı**. **Son tarih 15 Aralık 2026 Salı 23.59.**
- [ ] **Kontrol günü 17 Aralık 2026 Perşembe.** Yanında telefon (APK kurulu), VS Code'da açık proje ve şarj aleti olmalı. Telefon ve bilgisayar aynı ağda olmalı, olmazsa `npx expo start --tunnel`.

## Teknik notlar
- Arama: `toLocaleLowerCase('tr-TR')` sonrası `ı → i` yapılır. Takım adları İngilizce olduğu için bu gerekli.
- API sayıları string olarak döner; `api.js` bunları `Number()` ile çevirip `gap` (lidere fark) değerini hesaplıyor.
- Navigasyon React Navigation ile; **Expo Router kullanılmıyor** (ödev şartı).
- Simgeler bir Python/Pillow betiğiyle üretildi (koyu #15151E zemin, kırmızı hız çizgileri, "F1", damalı bayrak, 2024).
