# DersFlow PWA — Kurulum

Bu paket Windows ve iPhone'da ana ekrana/uygulama olarak kurulabilen PWA sürümüdür.
Bulut senkronizasyonu için ücretsiz Supabase hesabı ve HTTPS statik barındırma gerekir.
Uygulama kodu hazırdır; hesap ve yayınlama adımları kullanıcı hesabında tamamlanmalıdır.

## 1) Supabase (ücretsiz bulut veritabanı ve e-posta girişi)
1. https://supabase.com adresinde ücretsiz hesap aç ve New project oluştur.
2. Proje açılınca Project Settings > API bölümünden Project URL ve anon/public key değerlerini al.
3. `index.html` dosyasını metin düzenleyicide aç:
   - `SUPABASE_URL_BURAYA` yerine Project URL'yi,
   - `SUPABASE_ANON_KEY_BURAYA` yerine anon/public key'i yaz.
   `service_role` key kullanma ve kimseyle paylaşma.
4. Supabase > SQL Editor bölümünde `supabase.sql` dosyasının tamamını çalıştır.
5. Authentication > URL Configuration bölümünde uygulamanın yayınlanacağı HTTPS adresini Site URL ve Redirect URLs alanlarına ekle.
6. Authentication > Providers > Email bölümünde Email provider açık olsun. E-posta doğrulaması açık kalabilir.

## 2) Ücretsiz yayınlama
PWA'nın iPhone'da kurulabilmesi için HTTPS adresinden yayınlanması gerekir.
Örnek ücretsiz seçenek: GitHub Pages.
1. GitHub'da yeni, public bir repository oluştur.
2. Bu klasördeki `index.html`, `manifest.webmanifest`, `sw.js`, `icon.svg` dosyalarını repository'nin köküne yükle.
3. Repository > Settings > Pages > Deploy from a branch > main / root > Save.
4. Yayınlanan `https://KULLANICI.github.io/REPO/` adresini Supabase Authentication URL Configuration'a ekle.
Not: GitHub Pages yalnızca statik dosyaları barındırır; veriler Supabase'de saklanır.

## 3) Windows'a yükleme
1. Yayınlanan siteyi Microsoft Edge veya Chrome ile aç.
2. Adres çubuğundaki yükle simgesine tıkla veya tarayıcı menüsünden "Uygulamayı yükle" seç.
3. DersFlow ayrı pencere ve Başlat menüsünden açılabilir.

## 4) iPhone'a yükleme
1. Yayınlanan adresi Safari'de aç.
2. Paylaş > Ana Ekrana Ekle.
3. "Web Uygulaması Olarak Aç" seçeneği görünüyorsa açık bırak ve Ekle'ye dokun.
4. DersFlow simgesi ana ekranda görünür.

## Veri ve senkronizasyon
- Giriş yapmadan önce kayıtlar yalnızca o cihazın tarayıcısında saklanır.
- Hesap açıp giriş yaptıktan sonra mevcut cihaz verisi Supabase'e aktarılır.
- Diğer cihazda aynı e-posta/şifreyle giriş yapınca bulut verisi yüklenir.
- Çevrimdışı kullanımda yerel kayıt devam eder; tekrar çevrimiçi olunca eşitleme denenir.
- İlk cihazdan veri aktarımı yapmadan önce iki cihazda ayrı ayrı ders verisi oluşturmayın. İlk girişte buluttaki kayıt, yerel başlangıç verisinin yerini alabilir.

## Önemli
Bu paket başlangıç sürümüdür. Bulut eşitleme temel tek-kayıt senaryosu içindir; aynı anda iki cihazda düzenleme yapılırsa son kaydedenin verisi öne geçebilir. Supabase URL ve anon key tarayıcıda görünür olması normaldir; güvenlik Row Level Security politikalarıyla sağlanır. `service_role` anahtarı kesinlikle frontend'e koymayın.
