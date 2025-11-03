# Expo Template Base

## Öz
Expo Router ile yapılandırılmış, TypeScript denemeleri ve React Compiler deneysel özellikleri açık bir Expo 54 + React Native 0.81 başlangıç şablonu. Proje, mobil ve web hedeflerine hazır bir temel sağlar ve linking için özel bir URI şeması içerir.

## Teknoloji Yığını
- Expo 54
- React Native 0.81 & React 19
- Expo Router 6
- React Navigation paketi (native, stack, bottom-tabs)
- Expo Sistem eklentileri (Linking, Splash Screen, Status Bar, System UI)

## Hızlı Başlangıç
1. Proje klonlayın:
   ```bash
   npx create-expo-app my-new-project --template https://github.com/burak-ayd/expo-template-base
   ```
   ```bash
   
   yarn create expo-app my-new-project --template https://github.com/burak-ayd/expo-template-base
   ```

2. Bağımlılıkları yükleyin:
   ```bash
   npm install
   # veya
   yarn install
   ```
2. Geliştirme sunucusunu başlatın:
   ```bash
   npm run start
   # platform kısayolları
   npm run android
   npm run ios
   npm run web
   ```

> **Not:** Windows ortamında Expo CLI kullanırken Android emülatörleri için Android Studio, iOS için ise fiziksel cihaz/Expo Go gereklidir.

## Uygulama Komutları
| Komut | Açıklama |
| --- | --- |
| `npm run start` | Expo Metro sunucusunu başlatır. |
| `npm run android` | Android emülatörde Expo uygulamasını açar. |
| `npm run ios` | iOS simülatörde (yalnızca macOS) Expo uygulamasını açar. |
| `npm run web` | Web önizlemesini başlatır. |

## Proje Yapısı
```
expo-template-base/
├── app/
│   ├── _layout.jsx        # Expo Router için kök Stack düzeni
│   └── index.jsx          # Giriş ekranı
├── assets/                # Uygulama ikonları ve splash görselleri
├── src/
│   ├── components/        # Paylaşılan bileşenler
│   ├── hooks/             # Özel hook'lar için alan
│   └── utils/             # Yardımcı fonksiyonlar için alan
├── app.json               # Expo konfigürasyonu
├── babel.config.js        # Module resolver & Expo Router Babel ayarları
├── jsconfig.json          # Yollar için alias tanımları
├── package.json           # NPM komutları ve bağımlılıklar
└── README.md              # Bu dosya
```

## Konfigürasyon Notları
- **Derin Linking Şeması:** `app.json` içinde `scheme: "expo-template-base"` olarak tanımlı. Üretim derlemelerinde Linking kullanan ekranlar için gereklidir.
- **Adaptive Icon Yapısı:** Android için `foregroundImage`, `backgroundImage` ve `monochromeImage` tanımlıdır.
- **Deneysel Özellikler:** `experiments.typedRoutes` ve `experiments.reactCompiler` bayrakları etkin. Bu nedenle Expo CLI ve bağımlılıklar güncel olmalıdır.

## Geliştirme ve Yayın İpuçları
1. **Navigasyon:** Yeni ekranlar için `app/` dizini altına dosya ekleyerek Expo Router rotalarını oluşturun.
2. **Stiller:** React Native stil yaklaşımları (StyleSheet, inline) kullanılabilir. Tailwind benzeri çözümler eklemek için bağımlılıkları yapılandırın.
3. **Çevre Değişkenleri:** `.env` dosyaları Git takibinden hariç tutulmuştur. Özel anahtarları bu dosyada saklayın ve `process.env` üzerinden erişin (Expo varsayılanı).
4. **Tip Destekleri:** Gerekirse `@types` paketlerini ekleyin, typed routes ile yönlendirme tiplerini güçlendirin.
5. **CI/CD:** Expo EAS veya klasik `expo build` çözümleri için `eas.json` eklenebilir.

## Test ve Kalite
- Jest, React Native Testing Library gibi araçlar eklenerek birim ve bileşen testleri uygulanabilir.
- TypeScript geçişi hedefleniyorsa, `app/` ve `src/` dizinlerinde `*.tsx` dosyaları ile başlayın; Babel ve Expo Router ayarları bu geçişi destekleyecek biçimdedir.

## Faydalı Kaynaklar
- [Expo Dokümantasyonu](https://docs.expo.dev/)
- [Expo Router Rehberi](https://docs.expo.dev/router/introduction/)
- [React Native Resmî Doküman](https://reactnative.dev/)
- [Deep Linking Rehberi](https://docs.expo.dev/guides/linking/)

---
Projeyi klonlayıp hızlıca mobil/web uygulaması geliştirmek için temel bir başlangıç arıyorsanız bu şablon size hazır bir mimari sunar. Özelleştirmeye başlamak için `app/index.jsx` dosyasını düzenleyebilir, yeni rotaları `app/` dizinine ekleyebilirsiniz.
