# API Form Integrator Wiki - Ana Sayfa

API Form Integrator, API ile entegre çalışan formların yönetimini kolaylaştıran, esnek ve yapılandırılabilir bir pakettir. Proje, API isteklerinin yönetimi, token işlemleri, form validasyonu, güvenlik ayarları (CSRF, güvenlik header’ları, rate limiting) ve CLI desteği gibi gelişmiş özellikleri bir arada sunar.

---

## Proje Özeti

- **API İstek Yönetimi:**  
  Axios tabanlı yapılandırılmış istek gönderimi ile API çağrılarınızı merkezi bir yerden kontrol edebilirsiniz. İstek gönderilmeden önce gerekli header’lar (örn. Authorization, CSRF) otomatik eklenir.

- **Token Yönetimi:**  
  İstek öncesinde localStorage’dan alınan token, `tokenKey` veya `tokenName` üzerinden header’a eklenir. API yanıtında ise `setTokenName` (ya da `setTokenKey`) kullanılarak token kaydedilir ya da `clearToken: true` ile temizlenir.

- **Form Yönetimi ve Validasyon:**  
  Dinamik form oluşturma, validasyon kuralları ve callback fonksiyonları (onSubmit, onSuccess, onError) ile formlarınızın işlemlerini özelleştirebilirsiniz.

- **Güvenlik ve CSRF:**  
  Projenin yapılandırma ayarlarında yer alan `security` ve `csrf` parametreleri sayesinde, istekleriniz otomatik olarak güvenlik header’ları ve CSRF token’ı içerir.

- **Rate Limiting:**  
  Belirlenen stratejiler (örn. token-bucket, fixed-window) ile API istek sınırlandırması uygulanarak sunucu yükü ve kötü niyetli istekler kontrol altına alınır.

- **CLI Desteği:**  
  `npx create-integrator` komutu ile proje dizininde otomatik olarak `integrator.config.js` şablonunu oluşturabilir, yapılandırma ayarlarınızı hızlıca başlatabilirsiniz.

---

## Kurulum

API Form Integrator paketini npm üzerinden kolayca yükleyebilirsiniz:

```bash
npm install api-form-integrator
```

Paket yüklendikten sonra, `default.config.js` içindeki ayarları temel alarak, ihtiyacınıza göre custom konfigürasyonlar ekleyebilirsiniz.

---

## Konfigürasyon ve Dosya Yapısı

### Konfigürasyon

- **API Ayarları:**  
  `baseURL`, `headers` (örn. `Content-Type`, `Accept`), `timeout` gibi temel ayarlar;  
  **Token İşlemleri:** `tokenKey`, `tokenName`, `setTokenName` / `clearToken` parametreleri;  
  **Hata & Başarı Yönetimi:** `errors` ve `success` blokları ile hata mesajları, yönlendirme ayarları;  
  **Güvenlik:** `security` ayarları ile XSS, CSP gibi header’lar;  
  **CSRF Yönetimi:** `csrf` parametreleri (autoDetect, cookieName, headerName, refreshOnSubmit);  
  **Rate Limiting:** İstek sayısının kontrolü için stratejiler ve limit ayarları.

### Dosya Yapısı

- **`src/`**  
  Kaynak kodları içeren ana dizin:
  - **`services/api.service.js`**: API isteklerinin yönetildiği ana sınıf.
  - **`managers/TokenManager.js`**: Token ekleme, kaydetme ve temizleme işlemlerini yöneten yönetici sınıf.
  - **`config/`**: `default.config.js` dahil proje konfigürasyon ayarlarının bulunduğu yer.
  - **`utils/mergeDeep.js`**: Derinlemesine konfigürasyon birleştirme işlemini gerçekleştiren yardımcı fonksiyon.

- **`dist/`**  
  Derlenmiş dosyalar (ESM, CJS ve CDN dağıtım paketleri).

- **`bin/`**  
  CLI ile alakalı dosya ve komut dosyaları; örneğin, `create-integrator` komutu.

- **`docs/`**  
  Projenin kapsamlı dokümantasyonu ve kullanım örnekleri.

- **`package.json` ve diğer yapılandırma dosyaları:**  
  Proje bağımlılıkları, script'ler ve metadata bilgilerini içerir.

---

## CLI Entegrasyonu

CLI desteği sayesinde, proje dizininizde otomatik konfigürasyon dosyası oluşturabilirsiniz. Terminal üzerinden çalıştırdığınızda:

```bash
npx create-integrator
```

Bu komut, `resources/js/config/integrator.config.js` dosyasını oluşturacak ve örnek konfigürasyon şablonunu yerleştirecektir.

---

## Katkıda Bulunma ve Destek

API Form Integrator, açık kaynaklı bir proje olup GitHub üzerinden geliştirilmektedir. Hata bildirimleri, özellik önerileri ve katkılar için [GitHub repository’si](https://github.com/RhymeRone/api-form-integrator) üzerinden pull request gönderebilirsiniz.

---

## Lisans

Proje, [MIT Lisansı](https://opensource.org/licenses/MIT) altında lisanslanmıştır.

---

## Sonuç

API Form Integrator, API entegrasyonunu, form yönetimini ve gelişmiş güvenlik işlemlerini merkezileştiren modern bir çözümdür. Bu Wiki, projenin temel özelliklerini, kurulumu ve yapılandırmasını özetler; daha ayrıntılı bilgi için diğer Wiki sayfalarına göz atabilirsiniz.

Hoş geldiniz, iyi çalışmalar!