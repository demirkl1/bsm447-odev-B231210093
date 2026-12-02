# F1 Takımlar 2024 — BSM447 Dönem Ödevi

| | |
|---|---|
| Öğrenci no | B231210093 |
| Konu ve varyant | K15-d · Formula 1 Puan Durumu, 2024 takımlar |
| Ek kural | 4 · Silerken onay |
| Kalıcı veri | AsyncStorage (`@react-native-async-storage/async-storage`) |
| API | `https://api.jolpi.ca/ergast/f1/2024/constructorstandings/` |

## Özellikler
- **Liste:** 2024 takımlar puan durumu API'den `fetch` ile çekilir. Her satırda sıra, takım adı, puan ve lidere puan farkı (`−x`) gösterilir. İlk üç takım altın, gümüş ve bronz rozet alır.
- **Arama:** Büyük/küçük harfe duyarsız arama kutusu.
- **Detay:** Galibiyet, uyruk, takım adı ve lidere fark gösterilir. Takım `route.params` ile gelir.
- **Kaydedilenler:** Kaydedilen takımlar AsyncStorage'da saklanır ve uygulama kapatılıp açılınca yerinde durur.
- **Ek kural 4:** Kaydedilenlerden çıkarırken "Emin misiniz?" diye sorulur. "Vazgeç" seçilirse kayıt silinmez.
- Yükleniyor göstergesi ve bağlantı hatasında "Tekrar dene" düğmesi var.

## Teknolojiler
- Expo SDK 58 (JavaScript)
- React Navigation: Native Stack ve Bottom Tabs
- AsyncStorage

## Çalıştırma
```bash
npm install
npx expo start
```
APK derlemesi: `npx eas-cli@latest build -p android --profile preview`

## Ekran görüntüleri
_Eklenecek: Liste, Detay, Kaydedilenler._

## Bağlantılar
- APK: [F1-Takimlar-2024.apk](https://github.com/demirkl1/bsm447-odev-B231210093/releases/download/v1.0.0/F1-Takimlar-2024.apk) (GitHub Release v1.0.0) · [EAS derleme sayfası](https://expo.dev/accounts/demirkl1/projects/bsm447-odev-b231210093/builds/bb5c8e4a-f8f5-4b7b-8b50-cb61d9d68e29)
- Ekran kaydı (≤1 dk): _eklenecek_
