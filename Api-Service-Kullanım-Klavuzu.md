# API Service Kullanım Kılavuzu 

Bu doküman, `ApiService` 'in güncellenmiş versiyonunun kullanımını, konfigürasyon parametrelerinin işleyiş mantığını, örnek API istek senaryolarını ve yapılandırmaları ayrıntılı olarak açıklar. Tüm token ve güvenlik işlemleri arka planda otomatik yapılır; siz yalnızca istek gönderirken gerekli parametreleri belirtirsiniz.

---

## 1. Genel Bakış 

`ApiService` sınıfı, API isteklerini merkezi bir yapı altında yönetir. Servis, aşağıdaki işlemleri otomatik olarak gerçekleştirir:

- **Yetkilendirme (Authorization):**  
  İstek öncesinde, `tokenName` veya `tokenKey` parametreleri ile belirtilen token, localStorage’dan alınarak HTTP header’da `Authorization: Bearer {token}` şeklinde eklenir.

- **Token Yönetimi:**  
  Yanıt alındıktan sonra, API yanıtındaki token bilgisi (nested JSON yapılarında dot notation desteğiyle) kaydedilir.  
  `clearToken: true` parametresiyle yanıt sonrası token temizlenir.

- **Güvenlik ve CSRF İşlemleri:**  
  - `security` ayarlarına göre ek güvenlik header’ları (örn: `X-XSS-Protection`, `Content-Security-Policy`, `X-Content-Type-Options`) istek header’a eklenir.  
  - `csrf.autoDetect` true ise, belirtilen cookie (örn: `XSRF-TOKEN`) okunarak istek header’ına (`X-XSRF-TOKEN`) eklenir.

- **Rate Limiting:**  
  `rateLimiting.enabled` aktifse, istekler belirlenen stratejiye (örn: `token-bucket` veya `fixed-window`) göre sınırlandırılır; limit aşıldığında istek reddedilir.

- **Otomatik Yönlendirme ve Callback Fonksiyonları:**  
  Yanıt sonrası, `preventRedirect` false ise tanımlı yönlendirme ve mesaj ayarları otomatik uygulanır.  
  İstek esnasında tanımlanan `actions` nesnesinde yer alan `onSuccess` ve `onError` callback fonksiyonları, isteğe özel iş akışlarının gerçekleştirilmesini sağlar.

- **Konfigürasyon Birleştirme:**  
  Varsayılan ayarlar, `default.config.js`’deki `APP_CONFIG.API` üzerinden sağlanır. `customConfig` parametresi ile gönderilen ayarlar, `MergeDeep` yöntemi ile derinlemesine birleştirilir.

---

## 2. Konfigürasyon Parametreleri

### Temel Ayarlar

- **baseURL:**  
  API isteklerinin gönderileceği temel URL (örn: `/api`).

- **headers:**  
  Varsayılan header bilgileri (örnek:  
  - `Content-Type: application/json`  
  - `Accept: application/json`).

- **timeout:**  
  İstek zaman aşımı süresi (milisaniye cinsinden, örn: 30000).

- **sweetalert2:**  
  Hata ve başarı mesajlarının SweetAlert2 kullanılarak gösterilip gösterilmeyeceğini belirler.

- **preventRedirect:**  
  Yanıt sonrası otomatik yönlendirmeyi engellemek için ayarlanır; istek bazında veya genel olarak kullanılabilir.

- **disableNotifications:** 
  True yapılırsa tüm bildirimleri devre dışı bırakır.(sweetalert ve console)

- **redirectTimer**
  Yönlendirme süresi belirleyebilirsiniz

### Token ve Güvenlik Ayarları

- **tokenKey**  
  İstek öncesinde token eklemek için kullanılır. Token, HTTP header’da `Authorization: Bearer {token}` formatında gönderilir.

- **tokenName**  
  İstek öncesinde token kaydetmek / almak için kullanılır. Token, localStorage’da `data.token.tokenName` formatında saklanır.
  Örnek: {"data.token": "1234567890"} şeklinde bir yanıt aldığınızda tokenName değerini "data.token" olarak giriniz. Bu değer, token değerinin saklandığı key'dir.
  Daha sonra token değeri, `localStorage.getItem('data.token')` şeklinde alınır. tokenName girilmez ise varsayılan olarak "token" değeri kullanılır.

- **clearToken:**  
  Yanıt sonrası token’ın temizlenmesini sağlar.

- **security:**  
  - `enableSecurityHeaders`: Tanımlı güvenlik header’larının otomatik olarak eklenmesini sağlar.  
  - `headers`: Ek güvenlik header bilgilerini içerir.

- **csrf:**  
  - `autoDetect`: CSRF token’ını ilgili cookie’den otomatik olarak alır.  
  - `cookieName`: Kullanılan CSRF cookie adı.  
  - `headerName`: İstek header’ına eklenecek CSRF token adı.  
  - `refreshOnSubmit`: Form gönderimi sırasında CSRF token’ın güncellenmesini sağlar.

### Rate Limiting Ayarları

- **rateLimiting:**  
  - `enabled`: Rate limiting işlemlerinin aktif olup olmadığını belirler.  
  - `strategy`: Kullanım stratejisi (örn: `token-bucket` veya `fixed-window`).  
  - `limits`: İstek sınırlarını belirler (örn: `perMinute`, `perHour`).  
  - `headers`: Rate limiting bilgilerini header’a eklemek için ayarları içerir.

### Callback Ayarları

- **endpoint:**  
  API endpoint’i (örn: `/login`).

- **method:**  
  HTTP metodu (örn: `POST`, `GET`, `PUT`, `DELETE`).

- **actions:**  
  İstek sırasında kullanılacak callback ve yönlendirme ayarları:  
  - **onSubmit:** Form gönderilmeden önce çalışır.  
  - **onSuccess:** API yanıtı başarılı olduğunda çalışır. Örnek:
  ```javascript
  onSuccess: (response) => {
    console.log(response);
    return true; // Varsayılan işlemlerin devamını sağlar.
  }
  ```
  - **onError:** API hata aldığında çalışır. Örnek:
  ```javascript
  onError: (error) => {
    console.error(error);
    return true; // Varsayılan hata işlemlerini devreye sokar.
  }
  ```
  - **success:**  
    - `timer`: Hata durumunda bildirim süresi
    - `showConfirmButton`: Hata durumunda bildirim butonu gösterimi
    - `preventRedirect`: İstek durumunda yönlendirme engelleme
    - `redirect`: Başarılı yanıt sonrası yönlendirilecek sayfa (örn: `/dashboard`).  
    - `redirectTimer`: Yönlendirme süresi belirleyebilirsiniz.
    - `message`: Gösterilecek başarı mesajı.
  - **errors:**  
    - `timer`: Hata durumunda bildirim süresi
    - `showConfirmButton`: Hata durumunda bildirim butonu gösterimi
    - `preventRedirect`: İstek durumunda yönlendirme engelleme
    - `redirect`: Hata durumunda yönlendirme yapılacak URL (örn: `/login`). 
    - `redirectTimer`: Yönlendirme süresi belirleyebilirsiniz. 
    - `message`: Genel hata mesajı.  
    - Hata kodlarına özel ayarlar (örn: `400`, `401`, `422`) 
    - `redirect`, `message` ve `redirectTimer` hata kodlarına özel olarak tanımlanabilir.
  - **axios**
       Axios yapılandırmasının özel ayarlarını belirtir. Özel yapılandırmalarını buraya ekleyebilirsiniz.
---

### showConfirm Özelliği

`showConfirm` özelliği, API istekleri gerçekleştirilmeden önce kullanıcıdan onay almanızı sağlar. Silme, ödeme veya kritik değişiklikler öncesinde kullanıcıya "Emin misiniz?" diyaloğu gösterir.

#### Kullanım

#### API İsteğinde:

  ```javascript
  apiService.request({
    url: '/users/123',
    method: 'DELETE',
    showConfirm: {
      enabled: true,
      title: 'Kullanıcı Silme',
      text: 'Bu kullanıcıyı silmek istediğinize emin misiniz?',
      icon: 'warning',
      confirmButtonText: 'Evet, Sil',
      cancelButtonText: 'İptal',
      confirmButtonColor: '#3085d6',
      cancelButtonColor: '#d33'
    }
  });
  ```

#### Form Konfigürasyonunda:

  ```javascript
  FORMS: {
    DELETE_USER: {
      selector: '#deleteUserForm',
      endpoint: '/users/delete',
      method: 'DELETE',
      showConfirm: {
        enabled: true,
        title: 'Kullanıcıyı Sil',
        text: 'Bu işlem geri alınamaz!',
        icon: 'warning',
        confirmButtonText: 'Evet, Sil',
        cancelButtonText: 'İptal',
        confirmButtonColor: '#3085d6',
        cancelButtonColor: '#d33'
      }
    }
  }
  ```

#### Konfigürasyon Seçenekleri

| Seçenek | Tip | Varsayılan | Açıklama |
|---------|-----|------------|----------|
| `enabled` | Boolean | `false` | Onay mekanizmasını etkinleştirir |
| `title` | String | `'İşlemi Onaylayın'` | Diyaloğun başlığı |
| `text` | String | `'Emin misiniz?'` | Diyaloğun mesajı |
| `icon` | String | `'question'` | İkon tipi (`'warning'`, `'question'`, vb.) |
| `confirmButtonText` | String | `'Evet'` | Onay butonu metni |
| `cancelButtonText` | String | `'İptal'` | İptal butonu metni |
| `confirmButtonColor` | String | `'#3085d6'` | Onay butonu rengi |
| `cancelButtonColor` | String | `'#d33'` | İptal butonu rengi |

#### İptal Edilme Durumu

Kullanıcı diyaloğu iptal ettiğinde, istek gerçekleştirilmez ve özel bir hata fırlatılır:

  ```javascript
  try {
    await apiService.request({
      url: '/users/123',
      method: 'DELETE',
      showConfirm: { enabled: true }
    });
  } catch (error) {
    if (error.userCancelled) { // Kullanıcı diyaloğu iptal ettiğinde true döner.
      console.log('Kullanıcı işlemi iptal etti');
    }
  }
  ```

## 3. Örnek Custom Konfigürasyon

Aşağıda, örnek bir custom konfigürasyon verilmiştir:

  ```javascript
  const customConfig = {
    baseURL: '/api', // API'nin temel URL'i
    headers: {
      'Content-Type': 'application/json', // İçerik tipi
      'Accept': 'application/json', // Kabul edilen içerik tipi
      'X-CSRF-TOKEN': typeof document !== 'undefined' 
       ? document.querySelector('meta[name="csrf-token"]')?.content
       : process.env.CSRF_TOKEN // CSRF token'ının otomatik algılanması
    },
    timeout: 30000, // İstek zaman aşımı (ms)
    axios: {
      withCredentials: true, // çapraz kökenli isteklerde kimlik bilgilerini gönderme özelliği
      // diğer axios yapılandırmalarını buraya ekleyebilirsiniz.
    },
    sweetalert2: true, // Sweetalert2 kullanımı
    disableNotifications: false, // True yapılırsa tüm bildirimleri devre dışı bırakır.(sweetalert ve console)
    preventRedirect: false, // Yönlendirme engelleme
    // tokenKey: 'token', // Token anahtarı (header'da token değeri), tokenName'e göre önceliklidir.
    tokenName: 'token', // Token adı (localStorage'da token adı, dot notation desteği bulunmaktadır örneğin data.token.tokenName. tokenKey değeri girilirse bu alan gerekli değildir.)
    // tokenName ne işe yarar? 
    // tokenName değeri girildiğinde, token değeri localStorage'da data.token.tokenName şeklinde saklanır.
    // tokenName değeri api yanıtında token ismidir. Yanıtta token ismi verilmişse bu değeri giriniz. 
    // Örnek: {"data.token": "1234567890"} şeklinde bir yanıt aldığınızda tokenName değerini "data.token" olarak giriniz.
    // tokenKey değeri girildiğinde, token değeri header'da Authorization: Bearer tokenKey değeri şeklinde saklanır.
    showConfirm: { // Kullanıcıdan onay ister.
         enabled: false, // Varsayılan olarak devre dışı
         title: 'İşlemi Onaylayın',
         text: 'Bu işlemi gerçekleştirmek istediğinize emin misiniz?',
         icon: 'question',
         confirmButtonText: 'Evet, Onayla',
         cancelButtonText: 'İptal',
         confirmButtonColor: '#3085d6',
         cancelButtonColor: '#d33'
     },
    errors: { // Hata durumları
        timer: 2000, // Hata durumunda bildirim süresi
        showConfirmButton: false, // Hata durumunda bildirim butonu gösterimi
        preventRedirect: false // İstek durumunda yönlendirme engelleme
        // redirect: '/', // Hata durumunda yönlendirme
        message: 'Bir hata oluştu', // Hata durumunda mesaj
        401: {
           redirect: '/login',
           redirectTimer: 2000 // (Yönlendirme süresi ms)
           message: 'Yetkisiz erişim'
        },
        500: {
           message: 'Sistem hatası oluştu'
        }
    },
    success: {
         timer: 2000, // Hata durumunda bildirim süresi
         showConfirmButton: false, // Hata durumunda bildirim butonu gösterimi
         preventRedirect: false // İstek durumunda yönlendirme engelleme
      // redirect: '/', // Başarı durumunda yönlendirme
         message: 'İşlem başarılı!' // Başarı durumunda mesaj
    },
    // Yeni: Güvenlik header'ları ayarları
     security: { 
      enableSecurityHeaders: true, // Güvenlik header'larını etkinleştir
      headers: {
                'X-XSS-Protection': '1; mode=block', // XSS saldırılarını engellemek için
                'Content-Security-Policy': "default-src 'self'", // CSP ayarları
                'X-Content-Type-Options': 'nosniff' // MIME türü kontrolünü engellemek için
            }
        },

        // Yeni: CSRF Token otomatik yönetimi ayarları
      csrf: {
            autoDetect: true, // CSRF token'ını otomatik olarak algılamak için
            cookieName: 'XSRF-TOKEN', // CSRF token'ının adı
            headerName: 'X-XSRF-TOKEN', // CSRF token'ının header adı
            refreshOnSubmit: true // Form gönderiminde CSRF token'ını yenilemek için
        },

        // Yeni: Rate limiting konfigürasyonu
      rateLimiting: {
            enabled: false, // Varsayılan kapalı; isteğe bağlı açılabilir
            strategy: 'token-bucket', // Alternatif: 'fixed-window'
            limits: {
                perMinute: 60, // Her dakika 60 istek
                perHour: 1000 // Her saat 1000 istek
            },
            headers: {
                show: true, // Rate limit bilgilerini header'larda göstermek için
                limit: 'X-RateLimit-Limit', // Maksimum istek sayısı
                remaining: 'X-RateLimit-Remaining', // Kalan istek sayısı
                reset: 'X-RateLimit-Reset' // Sıfırdan başlama zamanı
            }
        }
  };
  ```

---

## 4. Örnek Request Konfigürasyonu

`ApiService.request` metodu, yukarıdaki konfigürasyon parametrelerini kullanarak API isteğini gerçekleştirir. Aşağıdaki örnekte, custom konfigürasyonu ile ek istek ayarları birlikte kullanılmıştır:

  ```javascript
  import { ApiService } from 'api-form-integrator';

  const apiService = new ApiService(customConfig);

  async function submitLoginForm() {
    try {
      const response = await apiService.request({
         endpoint: '/login',                // API endpoint'i
         method: 'POST',                    // HTTP methodu (GET, POST, PUT, DELETE, vs.)
         preventRedirect: true,             // Başarılı istekten sonra yönlendirmeyi engeller
         sweetalert2: true,                 // SweetAlert2 kullanımını etkinleştirir false ile console hataları gösterir.
         disableNotifications: false,       // True yapılırsa tüm bildirimleri devre dışı bırakır.(sweetalert ve console)
         // tokenKey: 'token',              // Token anahtarı (header'da token değeri), tokenName'e göre önceliklidir.
         // tokenName: 'token',             // Token adı (localStorage'da token adı, dot notation desteği bulunmaktadır örneğin data.token.tokenName. tokenKey değeri girilirse bu alan gerekli değildir.)
         // -> tokenName ne işe yarar? 
         // -> tokenName değeri girildiğinde, token değeri localStorage'da data.token.tokenName şeklinde saklanır.
         // -> tokenName değeri api yanıtında token ismidir. Yanıtta token ismi verilmişse bu değeri giriniz. 
         // -> Örnek: {"data.token": "1234567890"} şeklinde bir yanıt aldığınızda tokenName değerini "data.token" olarak giriniz.
         // -> tokenKey değeri girildiğinde, token değeri header'da Authorization: Bearer tokenKey değeri şeklinde saklanır.
         // clearToken: true,               // İstek sonrası token temizleme, eğer true ise tokenName değeri varsa localStorage'da silinir.
         actions: {
           // onSuccess callback desteği: API başarılı yanıt verdiğinde çalışır.
           onSuccess: (response) => { console.log(response); return true }, // true döndürürse default işlemler çalışır.
           // onError callback desteği: API hata döndürdüğünde çalışır.
           onError: (error) => { console.log(error); return true },        // false döndürürse default hata işlemleri çalışmaz.
           success: {
             timer: 2000, // Hata durumunda bildirim süresi
             showConfirmButton: false, // Hata durumunda bildirim butonu gösterimi
             preventRedirect: false // İstek durumunda yönlendirme engelleme
             redirect: '/dashboard',         // Yönlendirme yapılacak sayfa
             message: 'Giriş başarılı!',     // Başarı mesajı
           },
           errors: {
             timer: 2000, // Hata durumunda bildirim süresi
             showConfirmButton: false, // Hata durumunda bildirim butonu gösterimi
             preventRedirect: false // İstek durumunda yönlendirme engelleme
             redirect: '/login',
             message: 'Bir hata oluştu',     
             400: {
               message: 'Zaten giriş yapılmış', // 400 hatası için mesaj
               redirect: '/dashboard',
             },
             401: {
               message: 'Email veya şifre hatalı!', // 401 hatası için mesaj
             },
             422: {
               message: 'Lütfen tüm alanları doldurun', // 422 hatası için mesaj
             },
           },
         },
  }

  submitLoginForm();
  ```

---

## 5. Kullanım Örnekleri

### Basit GET İsteği

LocalStorage’da saklanan token, istek öncesinde otomatik olarak header’a eklenir:

  ```javascript
  // localStorage'da saklanan token (örneğin: "user_token")
  localStorage.setItem('user_token', 'abc123');

  import ApiService from 'api-form-integrator';

  const apiService = new ApiService();

  apiService.request({
    url: '/profile',
    method: 'GET',
    tokenName: 'user_token'
  })
    .then(response => {
      console.log('Profil bilgileri:', response.data);
    })
    .catch(error => {
      console.error('Hata oluştu:', error);
    });
  ```

### Giriş İşlemi (Login) ve Token Kaydetme

API yanıtındaki token, yanıt sonrası ilgili parametre kullanılarak kaydedilir:

  ```javascript
  import ApiService from 'api-form-integrator';

  const apiService = new ApiService();

  apiService.request({
    url: '/login',
    method: 'POST',
    data: { username: 'john', password: 'secret' },
    tokenName: 'user_token',
    actions: {
      success: {
        message: 'Giriş başarılı!'
      },
      errors: {
        redirect: "/"
        message: 'Giriş hatası'
      }
    }
  });
  ```

### Çıkış İşlemi (Logout) ve Token Temizleme

Logout isteği sonrasında, `clearToken: true` kullanılarak token temizlenir:

  ```javascript
  import ApiService from 'api-form-integrator';

  const apiService = new ApiService();

  apiService.request({
    url: '/logout',
    method: 'POST',
    tokenName: 'user_token',
    clearToken: true,
    actions: {
      success: {
        message: 'Çıkış başarılı!'
      },
      errors: {
        redirect: '/dashboard',
        message: 'Çıkış hatası'
      }
    }
  });
  ```

### İç İçe Yapıdan Token Kaydetme (Nested JSON)

API yanıtı iç içe bir JSON yapısında token içeriyorsa, dot notation kullanılarak tanımlanır:

  ```javascript
  import ApiService from 'api-form-integrator';

  const apiService = new ApiService();

  apiService.request({
    url: '/login',
    method: 'POST',
    data: { username: 'john', password: 'secret' },
    tokenName: 'data.auth.access_token',
    actions: {
      success: {
        message: 'Giriş başarılı!'
      },
      errors: {
        redirect: '/homepage',
        message: 'Giriş hatası, tokenName değeri yanıtta bulunamadı.'
      }
    }
  });
  ```

### Callback Fonksiyonları ile Ek İş Akışları

Callback fonksiyonları, API isteğinin sonucuna bağlı olarak özel iş akışlarını tanımlar:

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
      // İsteğe özel ek işlemler
    },
    onError: (error) => {
      console.error("Hata oluştu:", error);
      // Hata durumunda yapılacak ek işlemler
    }
  });
  ```

---

## 6. Ek Özellikler

- **Rate Limiting:**  
  API istekleri, `rateLimiting` ayarlarına göre belirlenen stratejiye (örn: `token-bucket` veya `fixed-window`) göre sınırlandırılır; limit aşıldığında istek reddedilir.

- **Güvenlik & CSRF Yönetimi:**  
  `security.enableSecurityHeaders` ve `csrf.autoDetect` ayarları etkinse, istek gönderilmeden önce otomatik olarak ek header’lar eklenir.

---

## 7. Özet

`ApiService`, aşağıdaki temel özellikleri sunar:

- **Token İşlemleri:**  
  İstek öncesinde token HTTP header’a eklenir; yanıt sonrası token kaydetme veya temizleme işlemleri otomatik gerçekleştirilir.

- **Güvenlik:**  
  Ek güvenlik header’ları ve CSRF yönetimi ile istekler koruma altına alınır.

- **Yönlendirme:**  
  Yanıtlar, `preventRedirect`, `actions.success` ve `actions.error` ayarlarına bağlı olarak otomatik veya manuel yönlendirilir.

- **Callback Fonksiyonları:**  
  `onSuccess` ve `onError` fonksiyonları, istek sonrası özel iş akışlarını tanımlamanıza olanak sağlar.

- **Rate Limiting:**  
  Belirlenen limitler, API isteklerini kontrol altında tutarak aşırı istek gönderimini engeller.

Bu kılavuz, `ApiService`'in güncellenmiş versiyonunu kullanırken ihtiyaç duyabileceğiniz tüm bilgileri, örnek yapılandırmaları ve kullanım senaryolarını kapsamaktadır.