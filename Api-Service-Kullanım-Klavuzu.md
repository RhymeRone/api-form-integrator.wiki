# Api Service Kullanım Kılavuzu

Bu doküman, `api.service.js` dosyasının kullanımını, konfigürasyon parametrelerinin işleyiş mantığını ve çeşitli örnek API istek senaryolarını açıklamaktadır. Tüm token ve güvenlik işlemleri arka planda otomatik olarak yapılır. Kullanıcı, yalnızca istek gönderirken gerekli parametreleri belirtmekle ilgilenir.

## Genel Bakış

`ApiService` sınıfı, API isteklerini merkezi bir yapı altında yönetir. Aşağıdaki özellikler otomatik olarak uygulanır:

- **Yetkilendirme (Authorization):**  
  İstek öncesinde, `tokenName` veya `tokenKey` parametreleri ile belirtilen anahtar doğrultusunda localStorage’dan alınan token, isteğin HTTP header’ında `Authorization: Bearer {token}` olarak eklenir.

- **Token Kaydetme / Temizleme:**  
  Yanıt alındığında, `setTokenName` (ya da `setTokenKey`) parametresi ile API yanıtındaki token değeri localStorage’a kaydedilir. Eğer `clearToken: true` olarak belirtilmişse token temizlenir.

- **Güvenlik ve CSRF İşlemleri:**  
  İstek gönderilmeden önce, `security` ve `csrf` ayarlarına göre ekstra header’lar otomatik eklenir.

- **Rate Limiting:**  
  API istekleri, konfigürasyonda etkinleştirildiyse belirlenen istek limitlerine göre kontrol edilir.

- **Otomatik Yönlendirme (Redirect):**  
  Yanıt sonrası, `success` veya `errors` konfigürasyonunda belirlenen yönlendirme adreslerine, `preventRedirect: false` ise otomatik olarak yönlendirme yapılır.

## Konfigürasyon Parametreleri

`api.service.js` dosyası, varsayılan ayarları `default.config.js` üzerinden alır. Aşağıda tüm önemli konfigürasyon parametrelerinin açıklamaları yer almaktadır:

- **baseURL:**  
  API isteklerinin gönderileceği temel URL (örneğin, `/api`).

- **headers:**  
  Tüm isteklerde gönderilecek varsayılan header bilgileri. Örnek:
  - `Content-Type`: `application/json`
  - `Accept`: `application/json`

- **timeout:**  
  İstek zaman aşımı süresi (milisaniye cinsinden, örn: 30000).

- **sweetalert2:**  
  Hata ve başarı mesajlarının SweetAlert2 kütüphanesi ile gösterilip gösterilmeyeceğini belirler.

- **preventRedirect:**  
  Otomatik yönlendirmeyi (redirect) engellemek için kullanılır. Eğer `true` ise, hem başarılı hem de hata durumlarında yönlendirme yapılmaz.

- **tokenKey / tokenName:**  
  İstek ve yanıt işlemlerinde token ile ilgili işlemler için kullanılacak anahtar isimleri. İstek öncesi `TokenManager.addAuthHeader(config)` bu parametreleri kontrol eder.

- **errors:**  
  Hata durumlarına özel ayarları içerir. Örneğin:
  - `401`:  
    - **redirect:** Hata durumunda yönlendirilecek sayfa (örn: `/login`)
    - **clearToken:** `true` ise, token temizlenir.
  - `500`:  
    - **message:** Özel hata mesajı (örn: `'Sistem hatası oluştu'`).

- **success:**  
  Başarılı yanıtlar için ayarlardır:
  - **redirect:** Yanıt sonrası yönlendirme yapılacak sayfa (örn: `/dashboard`).
  - **message:** Gösterilecek başarı mesajı (örn: `'İşlem başarılı!'`).

- **security:**  
  Eğer `enableSecurityHeaders` true ise, tanımlı güvenlik header’ları (ör. `X-XSS-Protection`, `Content-Security-Policy`, `X-Content-Type-Options`) otomatik olarak istek header’larına eklenir.

- **csrf:**  
  CSRF token yönetimi ayarları. Eğer `autoDetect` true ise, belirtilen cookie (örn: `XSRF-TOKEN`) okunarak istek header’ına (örn: `X-XSRF-TOKEN`) eklenir.  
  Ayrıca, `refreshOnSubmit` form gönderimlerinde token’ın yenilenmesini sağlar.

- **rateLimiting:**  
  API isteklerinin kontrol altında tutulabilmesi için kullanılan ayar.  
  - **enabled:** İstek limitlerinin aktif olup olmadığını belirler.
  - **strategy:** Limit kontrol stratejisi (`token-bucket` veya `fixed-window`).
  - **limits:** İstek sınırları (örn: `perMinute` ve `perHour`).
  - **headers:** İlgili rate limit bilgilerini isteğin header’larında göstermeye yarar.

## Örnek Custom Konfigürasyon

Varsayılan ayarlar, `customConfig` parametresi ile derinlemesine birleştirilebilir. Örnek bir custom konfigürasyon ve kullanımı:

```javascript

  import { ApiService } from 'api-form-integrator';
  export const apiConfig = {
    baseURL: 'https://api.example.com/v1',
    timeout: 10000,
    preventRedirect: true,
    tokenKey: 'user_token',
    security: {
      enableSecurityHeaders: true,
      headers: {
        'X-Custom-Security': 'Enabled'
      }
    },
    csrf: {
      autoDetect: true,
      cookieName: 'CUSTOM_CSRF_TOKEN',
      headerName: 'X-CUSTOM-CSRF-TOKEN'
    },
    rateLimiting: {
      enabled: true,
      strategy: 'fixed-window',
      limits: {
        perMinute: 30,
        perHour: 500
      }
    },
    sweetalert2: false,
    errors: {
      401: {
        redirect: '/custom-login',
        clearToken: true
      }
    },
    success: {
      redirect: '/custom-dashboard',
      message: 'Giriş başarılı!'
    }
  };

  const apiService = new ApiService(customApiConfig);

   // Örnek API isteği:
   async function fetchData() {
       const response = await apiService.request({
          url: '/data',
          method: 'GET'
        });
     console.log('Veri:', response.data);
   }

   fetchData();
```

Bu custom ayarlar, `ApiService` oluşturulurken varsayılan konfigürasyon ile MergeDeep yöntemiyle birleştirilir.

## Örnek Request Konfigürasyon

`ApiService.request` asenkron metodu kullanarak bu konfigürasyon ayarlarıyla isteğinizi özelleştirebilirsiniz.

```javascript
1. preventRedirect (boolean):
   - Yanıt alındığında otomatik yönlendirmeyi engellemek için kullanılır.
   - Örn: preventRedirect: true

2. successRedirect (string):
   - Başarılı (success) yanıt sonrası, sayfanın otomatik yönlendirilmesi için hedef URL.
   - Örn: successRedirect: '/dashboard'

3. errorRedirect (string):
   - Hata (error) durumunda, otomatik yönlendirme yapılacak URL.
   - Örn: errorRedirect: '/login'

4. onSuccess (function):
   - İstek başarılı olduğunda (handleSuccess) çağrılacak callback fonksiyonu.
   - Parametre olarak response nesnesi alır.
   - Örn:
      onSuccess: (response) => {
          console.log("İstek başarılı:", response);
      }

5. onError (function):
   - İstek hata aldığında (handleError) çağrılacak callback fonksiyonu.
   - Parametre olarak error nesnesi alır.
   - Örn:
      onError: (error) => {
          console.error("Hata oluştu:", error);
      }

6. Token ile ilgili ayarlar:
   - tokenKey / tokenName: Request öncesinde token eklenebilmesi için belirlenen anahtar.
   - clearToken: Yanıttan sonra token'ın temizlenmesi isteniyorsa true değeri verilir.
   - setTokenKey / setTokenName: Yanıt içerisindeki token bilgisinin hangi key altında saklanacağı tanımlanır.
```
Not: Belirtilen bu ayarlar, ApiService içindeki handleSuccess ve handleError metotlarında kontrol edilip, gerekli işlemler (başarı mesajı gösterme, yönlendirme, callback tetikleme vb.) gerçekleştirilmektedir.

## Kullanım Örnekleri

Aşağıdaki örnekler, `ApiService` sınıfı ile yapılan bazı temel istek senaryolarını göstermektedir.

### 1. Basit GET İsteği

LocalStorage’da saklanan token, istek öncesinde otomatik olarak header’a eklenir.

```javascript
  // localStorage'da saklanan token (örneğin: "user_token")
  localStorage.setItem('user_token', 'abc123');

  import { ApiService } from 'api-form-integrator';

  const apiService = new ApiService();

  apiService.request({
    url: '/profile',
    method: 'GET',
    tokenName: 'user_token'  // İsteğe token eklemek için bu parametre kullanılır.
  })
  .then(response => {
    console.log('Profil bilgileri:', response.data);
  })
  .catch(error => {
    console.error('Hata oluştu:', error);
  });
```

### 2. Giriş İşlemi (Login) ve Token Kaydetme

Giriş işlemi sonrası, API yanıtındaki token değeri `setTokenName` parametresi ile otomatik olarak kaydedilir.

```javascript
  import { ApiService } from 'api-form-integrator';

  const apiService = new ApiService();

  apiService.request({
    url: '/login',
    method: 'POST',
    data: { username: 'john', password: 'secret' },
    // API yanıtındaki token bilgisi "user_token" alanında ise bu parametre sayesinde token kaydedilir.
    setTokenName: 'user_token'
  })
  .then(response => {
    console.log('Giriş başarılı, token kaydedildi:', response.data);
  })
  .catch(error => {
    console.error('Giriş hatası:', error);
  });
```

### 3. Çıkış İşlemi (Logout) ve Token Temizleme

Logout işlemi sırasında, önceden saklanan token `clearToken: true` parametresi sayesinde temizlenir.

```javascript
  import { ApiService } from 'api-form-integrator';

  const apiService = new ApiService();

  apiService.request({
    url: '/logout',
    method: 'POST',
    tokenName: 'user_token', // İsteğe token eklenmişse bu parametre üzerinden alınır.
    clearToken: true       // Yanıt sonrası token temizleme işlemi gerçekleştirilir.
  })
  .then(response => {
    console.log('Çıkış başarılı:', response.data);
  })
  .catch(error => {
    console.error('Çıkış hatası:', error);
  });
```

### 4. İç İçe Yapıdan Token Kaydetme (Nested JSON)

API yanıtı iç içe (nested) bir JSON yapıdaysa, dot notation kullanılarak token değeri kaydedilir.

```javascript
  import { ApiService } from 'api-form-integrator';

  const apiService = new ApiService();

  apiService.request({
    url: '/login',
    method: 'POST',
    data: { username: 'john', password: 'secret' },
    // Yanıt örneği: { "data": { "auth": { "access_token": "ghi789" } } }
    // Token, dot notation ile "data.auth.access_token" üzerinden kaydedilir.
    setTokenName: 'data.auth.access_token'
  })
  .then(response => {
    console.log('Giriş başarılı, token kaydedildi:', response.data);
  })
  .catch(error => {
    console.error('Giriş hatası:', error);
  });
```
### 5. Callback Fonksiyonları

`ApiService` sınıfı, API istekleri sonrasında özel işlemleri yürütmek için `onSuccess` ve `onError` callback fonksiyonlarını destekler. Bu özellik sayesinde, istek başarılı veya hata verdiğinde, isteğe özel ek davranışlar tanımlayabilirsiniz.

**Örnek Kullanım:**

```javascript
apiService.request({
  url: '/login',
  method: 'POST',
  data: {
    email: 'admin@example.com',
    password: 'password'
  },
  onSuccess: (response) => {
    console.log("İstek başarılı:", response);
    // Başarılı yanıt sonrası ek işlemler
  },
  onError: (error) => {
    console.error("Hata oluştu:", error);
    // Hata durumunda yapılacak işlemler
  }
});
```

Callback fonksiyonları, API isteğinizin tamamlanmasının ardından özel iş akışlarını tetikleyerek, uygulamanızın esnekliğini artırır.

## Ek Özellikler

- **Rate Limiting:**  
  API isteği gönderilmeden önce, `rateLimiting` ayarlarında tanımlanan stratejiye göre (örn: `token-bucket` veya `fixed-window`) istek limiti kontrol edilir. Limit aşıldığında, istek reddedilir.

- **Güvenlik Header’ları ve CSRF Yönetimi:**  
  İstek öncesinde, `security.enableSecurityHeaders` true ise tanımlı güvenlik header’ları;  
  `csrf.autoDetect` true olduğunda ise CSRF token ilgili cookie’den okunarak istek header’ına eklenir.

## Özet

`ApiService` sınıfı, API ile etkileşimi kolaylaştırmak için tüm istek yönetimi işlemlerini merkezi ve otomatik bir yapı altında sunar.  
- **Token İşlemleri:** İstek öncesinde token header’a eklenir, yanıt sonrası ise `setTokenName` veya `clearToken` parametreleri ile token kaydedilir veya temizlenir.
- **Güvenlik:** Ek güvenlik header’ları ve CSRF yönetimi otomatik olarak uygulanır.
- **Yönlendirme:** Yanıt başarılı veya hata durumunda, `success` ve `errors` ayarlarına göre otomatik yönlendirme yapılır; `preventRedirect` true ise bu yönlendirme engellenir.
- **Rate Limiting:** API istek sayıları, belirlenen limitlere göre kontrol edilir.

Bu kılavuzda yer alan örnekler ve açıklamalar, `ApiService` kullanırken ihtiyaç duyabileceğiniz tüm temel bilgileri kapsamaktadır.