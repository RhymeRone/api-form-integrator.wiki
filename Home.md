# API Form Integrator Wiki - Ana Sayfa

---

## Proje Özeti

API Form Integrator, modern web projelerinde formların API ile entegre çalışmasını, gelişmiş güvenlik önlemlerinin uygulanmasını, token yönetiminin otomatikleştirilmesini ve isteklerin merkezi yönetimini sağlayan esnek bir pakettir. Proje, aşağıdaki temel özellikleri sunar:

- **API İstek Yönetimi:**  
  Axios tabanlı yapılandırılmış istek gönderimi, otomatik header ekleme (Authorization, CSRF, güvenlik header’ları) ve hata/başarı yönetimi interceptors'ı.

- **Token Yönetimi:**  
  İstek öncesinde `tokenKey` veya `tokenName` ile localStorage’dan token çekilip, HTTP isteğine eklenir. Yanıt sonrası ise `setTokenName` (veya `setTokenKey`) ile token kaydedilir ya da `clearToken: true` ile token temizlenir.

- **Form Tabanlı Entegrasyon:**  
  FormFactory ve ilgili konfigürasyonlar sayesinde; callback fonksiyonları (onSubmit, onSuccess, onError), validasyon kuralları ve dinamik form üreteci desteği ile formlarınız API ile uyumlu şekilde çalışır.

- **Güvenlik ve CSRF:**  
  Proje, `security` ayarları ile XSS, CSP ve MIME kontrolleri sağlarken, `csrf` ayarları ile CSRF token’larını otomatik algılar ve ekler.

- **Rate Limiting:**  
  `token-bucket` veya `fixed-window` stratejileriyle API isteklerinin sınırlandırılmasını ve kötü niyetli isteklerin engellenmesini mümkün kılar.

- **Konfigürasyon Esnekliği & MergeDeep:**  
  Varsayılan ayarlar, `default.config.js` dosyasında tanımlanır; custom konfigürasyonlar ise MergeDeep aracı ile derinlemesine birleştirilir.

- **CLI Desteği:**  
  `npx create-integrator` komutu sayesinde, proje dizininde otomatik yapılandırma dosyası (örneğin, `integrator.config.js`) oluşturularak hızlı başlangıç imkanı sunar.

- **Dual Paket Desteği:**  
  Hem CommonJS hem de ES Module formatında paketlenmiş yapısıyla geniş kullanım alanı sağlar.

- **Test ve Hata Yönetimi:**  
  Entegre test araçları ve global hata yönetimi sayesinde, projelerde sürümdaki güvenliği artırır.

---

## Kurulum

Paket npm üzerinden hızlıca kurulabilir:

```bash
npm install api-form-integrator
```

Kurulum sonrası CLI aracı ile custom konfigürasyonlar ekleyebilirsiniz.

---

## Konfigürasyon ve Dosya Yapısı

### Konfigürasyon

Varsayılan ayarlar `default.config.js` dosyasında tanımlıdır. Önemli konfigürasyon öğeleri:

- **API Ayarları:**
  - **baseURL:** API isteklerinin temel adresi (örn: `/api`).
  - **headers:** `Content-Type`, `Accept` gibi varsayılan header’lar.
  - **timeout:** İstek zaman aşımı (örn: 30000 ms).

- **Token İşlemleri:**
  - **tokenKey / tokenName:** İstek öncesinde token header eklemesi.
  - **setTokenName / clearToken:** Yanıt sonrası token kaydetme veya temizleme işlemleri.

- **Hata & Başarı Yönetimi:**
  - **errors:** Hata durumlarına özel mesajlar, yönlendirme ve token temizleme.
  - **success:** Başarılı isteklerde gösterilecek mesaj ve yönlendirme.

- **Güvenlik:**
  - **security:** XSS, CSP, MIME tipi kontrolleri için header’lar.
  - **csrf:** Auto-detect, cookie ve header isimleri ve form submitlerde token yenileme.

- **Rate Limiting:**
  - **enabled, strategy, limits, headers:** İstek sınırlandırma ayarları.

### Dosya Yapısı

- **`src/`**  
  - **`services/api.service.js`** - API isteklerini yöneten temel sınıf.
  - **`managers/TokenManager.js`** - Token ekleme/kontrol işlemleri.
  - **`config/default.config.js`** - Varsayılan yapılandırma ayarları.
  - **`utils/mergeDeep.js`** - Derinlemesine konfigürasyon birleştirme.
  - **`forms/`** *(varsa)* - Form tabanlı entegrasyon ve FormFactory desteği.

- **`bin/`** - CLI scriptleri (ör. `create-integrator`).
- **`docs/`** - Ek dokümantasyon ve kullanım rehberleri.
- **`dist/`** - Derlenmiş paket dosyaları (CJS, ESM, CDN).

---

## CLI Entegrasyonu

CLI aracı, kullanıcıların yapılandırma dosyasını kolayca oluşturmasını sağlar:

```bash
npx create-integrator
```

Bu komut, projenizin kaynak dizininde örnek konfigürasyon şablonunu içeren dosyayı (ör. `integrator.config.js`) otomatik olarak oluşturur.

---

## Ek Araçlar ve Destek

- **MergeDeep:**  
  Custom konfigürasyonun varsayılan ayarlarla derinlemesine birleştirilmesini sağlar.

- **Callback Fonksiyonları:**  
  Form tabanlı entegrasyonda; `onSubmit`, `onSuccess` ve `onError` gibi callback’lerle istek öncesi ve sonrası işlemleri özelleştirebilirsiniz.

- **Test Desteği:**  
  Proje, test süreçlerini kolaylaştırmak için entegre test araçlarını ve örnek komutları (örn: `npm test`, `npm run test:coverage`) destekler.

- **Sıkça Sorulan Sorular (SSS) ve Sorun Giderme:**  
  Wiki içerisindeki ilgili bölümlerde, kullanıcıların en çok karşılaştığı sorunlar ve çözümleri yer almaktadır.

---

## Katkıda Bulunma ve Destek

API Form Integrator, açık kaynak kodlu bir projedir. Sorun bildirimleri, öneriler veya katkılar için lütfen [GitHub repository’si](https://github.com/RhymeRone/api-form-integrator) üzerinden pull request gönderin veya issue açın.

---

## Lisans

Proje, [MIT Lisansı](https://opensource.org/licenses/MIT) kapsamında lisanslanmıştır.

---

## Sonuç

API Form Integrator, modern web uygulamalarında form ve API entegrasyonlarını yönetmek için kapsamlı ve modüler bir yapı sunar. Bu Wiki sayfası, projenin ana özelliklerini, dosya yapısını, konfigürasyon seçeneklerini ve ek entegrasyon araçlarını özetler. Daha detaylı kullanım rehberleri, örnekler ve SSS bölümleri için lütfen diğer Wiki sayfalarına göz atın.

Hoş geldiniz, iyi çalışmalar!