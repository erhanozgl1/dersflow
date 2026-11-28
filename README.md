# DersFlow PWA

DersFlow; günlük ders planı, özelleştirilebilir odak/mola zamanlayıcısı, çalışma kayıtları, haftalık grafik, ders/konu/alt konu takibi ve Supabase bulut eşitlemesi sunan bir web uygulamasıdır.

## Yayınlama

1. Bu klasördeki dosyaların tamamını GitHub repository köküne yükleyin.
2. GitHub > Settings > Pages > Deploy from a branch > `main` > `/ (root)` seçin.
3. Yayınlanan Pages adresini açın. Yeni sürümün görünmesi için sayfayı yenileyin. Bu sürüm konu ve alt konu ilerlemesini de aynı Supabase JSON kaydında saklar; SQL şemasını değiştirmeniz gerekmez. Eski PWA önbelleği kalırsa uygulamayı tamamen kapatıp yeniden açın.

## Supabase

`index.html` içindeki `SUPABASE_URL` ve `SUPABASE_ANON_KEY` alanları proje URL'si ve Publishable Key ile doldurulmuştur. Publishable key tarayıcıda kullanılmak içindir; `service_role` anahtarını asla istemciye koymayın.

SQL Editor'de `supabase.sql` dosyasını bir kez çalıştırın. `study_data` tablosunda RLS etkin olmalı ve kullanıcı yalnızca kendi `user_id` kaydına erişebilmelidir.

## iPhone'a ekleme

Safari'de Pages adresini açın > Paylaş > Ana Ekrana Ekle.

## Bildirimler

Bildirim izni, uygulamadaki **Bildirimleri aç** düğmesine basılarak istenir. Zamanlayıcı bitiş bildirimleri uygulama açıkken çalışır; bu sürüm arka planda sunucu push bildirimi sağlamaz.
