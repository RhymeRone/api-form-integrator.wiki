# Form Factory Kullanım Kılavuzu

`FormFactory`, API form entegrasyonu için dinamik form sınıfları oluşturmanızı sağlayan bir modüldür. Bu doküman, `FormFactory`'nin nasıl kullanılacağını, yapılandırma seçeneklerini ve kullanım örneklerini açıklamaktadır. Aşağıdaki örnekler, modülü projeye entegre etmenizi kolaylaştıracak.

---

## 1. Genel Bakış

- **Dinamik Form Oluşturma:**  
  Belirli bir form anahtarı (örneğin, `LOGIN`) kullanılarak, varsayılan konfigürasyon ile özel ayarlar merge edilir ve dinamik bir form sınıfı oluşturulur.  
- **Konfigürasyon Merge İşlemi:**  
  `APP_CONFIG.FORMS` içerisindeki varsayılan ayarlar, `MergeDeep` fonksiyonu ile kullanıcı tarafından sağlanan konfigürasyon ile birleştirilir.
- **Validasyon ve Hata Yönetimi:**  
  Oluşturulan form sınıfı, `BaseForm`'ı extend eder ve form validasyonu, validasyon hatalarının gösterimi gibi işlevleri içerir.
- **API İsteği Entegrasyonu:**  
  `handleSubmit` metodu form gönderimi sırasında validasyonu kontrol eder, gerekirse verileri `onSubmit` callback'iyle işleterek API isteğini `ApiService` üzerinden gerçekleştirir.

---

## 2. Özellikler

- **Esneklik:**  
  Farklı form tipleri (örneğin, giriş, kayıt, şifre sıfırlama) için ayrı konfigürasyonlar tanımlayabilirsiniz.
- **Validasyon İşlevselliği:**  
  Her form alanı için validasyon kurallarını (`rules`) dinamik olarak oluşturur ve gerekli durumlarda hata mesajlarını kullanıcıya bildirir.
- **Callback Desteği:**  
  Form gönderimi öncesi (`onSubmit`), başarılı (`onSuccess`) veya hata durumunda (`onError`) tetiklenecek fonksiyonları ayarlayabilirsiniz.

---

## 3. Kullanım Örnekleri

### Örnek 1: Basit Login Formu Oluşturma

Aşağıdaki örnekte, `FormFactory` kullanılarak basit bir giriş formu nasıl oluşturulur, gösterilmiştir:

  ```javascript
  import { FormFactory } from 'api-form-integrator';
  
  // Kullanıcıya özel login konfigürasyonu
  const customLoginConfig = {
    selector: '#loginForm',
    endpoint: '/login',
    method: 'POST',
    fields: {
      email: { rules: ['required', 'email'] },
      password: { rules: ['required', 'min:6'] }
    },
    actions: {
      onSubmit: (formData,config) => {
        // Form ve konfigürasyon verileri gönderilmeden önce işlenebilir.
        console.log("Gönderilmeden önce form verileri:", formData);
        console.log("Gönderilmeden önce config verileri:", config);
      },
      onSuccess: (response) => {
        console.log("Giriş başarılı!", response);
      },
      onError: (error) => {
        console.error("Giriş hatası", error);
      },
      success: {
        timer: 2000, // Hata durumunda bildirim süresi
        showConfirmButton: false, // Hata durumunda bildirim butonu gösterimi
        preventRedirect: false // İstek durumunda yönlendirme engelleme
        redirect: '/dashboard',
        redirectTimer: 2000, (Yönlendirme süresi)
        message: 'Giriş başarılı!'
      },
      errors: {
        timer: 2000, // Hata durumunda bildirim süresi
        showConfirmButton: false, // Hata durumunda bildirim butonu gösterimi
        preventRedirect: false // İstek durumunda yönlendirme engelleme
        redirect: '/login',
        401: { message: 'Yetkisiz işlem', redirect: '/dashboard', redirectTimer: 2000, // (Yönlendirme süresi) }
      }
    }
  };

  
  // DOM yüklendikten sonra form nesnesi başlatılıyor
  document.addEventListener('DOMContentLoaded', () => {
    // FormFactory kullanılarak dinamik form sınıfı oluşturuluyor
    const LoginForm = new FormFactory().createForm('LOGIN', { baseURL: 'https://custom-api-adresi.com' }, customLoginConfig);
    const loginForm = new LoginForm();
  });
  ```

### Örnek 2: Kayıt Formu Oluşturma

Aşağıda, kayıt işlemi için örnek bir form oluşturma süreci gösterilmiştir:

  ```javascript
  import { FormFactory } from 'api-form-integrator';
  
  const customRegisterConfig = {
    selector: '#registerForm',
    endpoint: '/register',
    method: 'POST',
    // Ayrıca tüm axios ayarlarını (url, timeout, headers, vs.) buraya da ekleyebilirsiniz 
    useFormData: false, // Form verilerini FormData olarak göndermeye zorlar.
    disableNotifications: false, // True yapılırsa tüm bildirimleri devre dışı bırakır.(sweetalert ve console)
    fields: {
      username: { rules: ['required', 'min:3'] },
      email: { rules: ['required', 'email'] },
      password: { rules: ['required', 'min:8'] }
    },
    actions: {
      onSubmit: (formData,config) => {
        console.log("Kayıt formu gönderilmeden önce:", formData);
        console.log("Kayıt formu gönderilmeden önce:", config);
      },
      onSuccess: (response) => {
        console.log("Kayıt başarılı!", response);
      },
      onError: (error) => {
        console.error("Kayıt hatası", error);
      },
      success: {
        timer: 2000, // Hata durumunda bildirim süresi
        showConfirmButton: false, // Hata durumunda bildirim butonu gösterimi
        preventRedirect: false // İstek durumunda yönlendirme engelleme
        redirect: '/welcome',
        message: 'Kayıt başarılı!'
      }
    }
  };
  
  document.addEventListener('DOMContentLoaded', () => {
      const RegisterForm = new FormFactory().createForm('REGISTER', { baseURL: 'https://custom-api-adresi.com' }, customRegisterConfig);
      const registerForm = new RegisterForm();
  });
  ```

---

## 4. İleri Seviye Kullanım

- **API Konfigürasyonu Geçersiz Kılma:**  
  `createForm` metoduna gönderilen ikinci parametre olan `apiConfig` ile, API isteklerinde kullanılacak temel ayarları geçersiz kılabilirsiniz. Bu ayarlar, formun gönderiminde `ApiService` tarafından kullanılacaktır.
  
  ```javascript
  import { FormFactory } from 'api-form-integrator';
  
  // Özel API konfigürasyonu ile form oluşturma
  const apiConfigOverride = {
    baseURL: 'https://api.customdomain.com',
    timeout: 45000
  };
  
  const customFormConfig = {
    selector: '#customForm',
    endpoint: '/custom-endpoint',
    // Ayrıca tüm axios ayarlarını (url, timeout, headers, vs.) buraya da ekleyebilirsiniz 
    useFormData: false, // Form verilerini FormData olarak göndermeye zorlar.
    disableNotifications: false, // True yapılırsa tüm bildirimleri devre dışı bırakır.(sweetalert ve console)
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
    method: 'PUT',
    fields: {
      field1: { rules: ['required'] }
    },
    actions: {
      onSuccess: (response) => { console.log("Özel form işlemi başarılı!", response); }
    }
  };
  
  document.addEventListener('DOMContentLoaded', () => {
    const CustomForm = new FormFactory().createForm('CUSTOM', apiConfigOverride, customFormConfig);
    const customForm = new CustomForm();
  });
  ```

- **Validasyon Mesajlarını Özelleştirme:**  
  `APP_CONFIG.UI.validation.messages` üzerinden validasyon mesajlarını proje ihtiyaçlarınıza göre özelleştirebilirsiniz. Bu, her alan için döndürülen hata mesajlarının içeriğini değiştirecektir.

---
### showConfirm Özelliği - ✨ Yeni Özellik 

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

### Validasyon Mesajları Konfigürasyonu (APP_CONFIG.UI.VALIDATION.MESSAGES) - ✨ Yeni Özellik 

API Form Integrator artık her alan için özel validasyon mesajları tanımlamanıza olanak sağlıyor. Bu özellik sayesinde formlarınızdaki validasyon hatalarını daha açıklayıcı ve kullanıcı dostu şekilde gösterebilirsiniz.

#### Kullanım

Form alanları (`fields`) için `rules` tanımının yanına `messages` ekleyebilirsiniz:

  ```javascript
  fields: {
    name: {
      rules: [
        'required',
        'min:2',
        'max:100',
        'regex:/^[a-zA-ZğüşıöçĞÜŞİÖÇ\\s]+$/'
      ],
      messages: {
        required: 'İsim alanı zorunludur.',
        min: 'İsim en az 2 karakter olmalıdır.',
        max: 'İsim en fazla 100 karakter olmalıdır.',
        regex: 'İsim sadece harflerden oluşmalıdır.'
      }
    },
    phone: {
      rules: [
        'required',
        'min:10',
        'max:15',
        'regex:/^[0-9]+$/'
      ],
      messages: {
        required: 'Telefon alanı zorunludur.',
        min: 'Telefon numarası en az 10 karakter olmalıdır.',
        max: 'Telefon numarası en fazla 15 karakter olmalıdır.',
        regex: 'Telefon numarası sadece rakamlardan oluşmalıdır.'
      }
    }
  }
  ```

#### Regex Örnekleri

Yaygın kullanılan regex örnekleri:

  ```javascript
  // Sadece harfler ve boşluk
  'regex:/^[a-zA-ZğüşıöçĞÜŞİÖÇ\\s]+$/'
  
  // Sadece sayılar
  'regex:/^[0-9]+$/'
  
  // E-posta adresi
  'regex:/^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\\.[a-zA-Z]{2,}$/'
  
  // URL
  'regex:/^(https?:\\/\\/)?([\\da-z.-]+)\\.([a-z.]{2,6})([\\/\\w .-]*)*\\/?$/'
  
  // Türkiye telefon numarası (5XX XXX XX XX)
  'regex:/^5[0-9]{2}[0-9]{3}[0-9]{2}[0-9]{2}$/'
  ```

#### Desteklenen Validasyon Kuralları

API Form Integrator aşağıdaki validasyon kurallarını destekler ve her biri için özel mesajlar tanımlayabilirsiniz:

- `required`: Alan zorunlu
- `email`: Geçerli bir e-posta adresi olmalı
- `min:x`: Minimum karakter sayısı veya sayısal değer
- `max:x`: Maksimum karakter sayısı veya sayısal değer
- `numeric`: Sadece sayısal değer
- `boolean`: Boolean değer
- `url`: Geçerli bir URL
- `date`: Geçerli bir tarih
- `before:date`: Belirtilen tarihten önce
- `after:date`: Belirtilen tarihten sonra
- `regex:/pattern/`: Düzenli ifade kontrolü
- `nullable`: Boş bırakılabilir
- `file`: Dosya tipi kontrolü
- `image`: Resim dosyası kontrolü
- `mimes:ext1,ext2`: Belirli dosya uzantıları
- `dimensions:params`: Resim boyutları kontrolü

### FormFactory ile getData Kullanımı  - ✨ Yeni Özellik 

#### Temel Kullanım

  ```javascript
  // Form yapılandırması
  const formConfig = {
    key: 'USER_EDIT_FORM',
    selector: '#userEditForm',
    getData: {
      endpoint: '/api/users/{id}',
      autoFill: true,
      params: { id: 5 },
      onSuccess: (data) => {
        console.log('Veriler yüklendi:', data);
        document.querySelector('.loading').style.display = 'none';
      },
      onError: (error) => {
        console.error('Hata:', error);
        document.querySelector('.error').style.display = 'block';
      },
      mapping: {
        'name': 'name',
        'email': 'email',
        'profile_image': {
          selector: '#profileImage',
          attribute: 'src'
        },
        '*': true // Diğer alanları otomatik eşleştir
      }
    }
  };

  // FormFactory ile formu oluştur
  const userForm = window.integrator.createForm(formConfig);
  ```

#### Manuel Veri Yükleme

  ```javascript
  // Form oluşturma
  const userForm = window.integrator.createForm({
    key: 'USER_FORM',
    selector: '#userForm',
    getData: {
      endpoint: '/api/users/{id}',
      autoFill: false // Otomatik yükleme kapalı
    }
  });

  // Butona tıklandığında veri yükleme
  document.getElementById('loadBtn').addEventListener('click', () => {
    const userId = document.getElementById('userId').value;
    
    // Form nesnesinden doğrudan yükleme
    userForm.loadFormData({
      params: { id: userId },
      onSuccess: (data) => alert('Yüklendi')
    });
    
    // VEYA integrator API'si üzerinden
    window.integrator.loadFormData('USER_FORM', {
      params: { id: userId }
    });
  });
  ```

#### Önemli Notlar

- `onSuccess` ve `onError` callback'leri hem form yapılandırmasında hem de `loadFormData` çağrısında kullanılabilir
- `autoFill: true` ile form oluşturulduğunda otomatik veri yüklenir
- FormFactory ile oluşturulan formlara `window.integrator.getForm('FORM_KEY')` ile erişilebilir
- Veri yükleme işlemi form oluşturulduktan sonra manuel olarak da tetiklenebilir

## 5. Sonuç

`FormFactory` modülü, form tabanlı API entegrasyonlarını kolay, esnek ve dinamik bir şekilde gerçekleştirmenizi sağlar. Kullanıcı tarafından sağlanan konfigürasyonlar ile varsayılan ayarların merge edilmesi sayesinde, projenize özgü formları hızlıca yapılandırabilir, validasyon ve API iş akışlarını merkezi bir şekilde yönetebilirsiniz.

Bu örnekler ve açıklamalar, `FormFactory`'yi projelerinizde nasıl rahatça kullanabileceğinizi göstermektedir. Geliştirilmiş yapılandırma seçenekleri ve callback desteği sayesinde, formlarınızı ihtiyaçlarınıza uygun şekilde özelleştirebilirsiniz.