Framework, mevcut rotalar üzerinden, kontrol dosyasına erişirerek bir cache dosyası oluşturmaya başlar. Bu dosya şu bilgileri içerir.


1. Rotanın Validasyon Bilgileri :  başa eklenir.

2. Kontrol dosyası incelenerek gerekli apiler ve apilerin ayarları - başa eklenir.

3. Kontrol dosyası : apilerin cache fonksiyonları tarafından değiştirilmiş şekilde.


** Framework her rota için kodları cache ederken şunları yapar **

1. Rotanın gerekli get/post değişkeni şartlarını başa ekle ( Girdi::gerekliGet(x) )

2. Rotanın gerekli validasyon fonksiyonlarını ekle. ( Oturum@Kapalı )

3. Kontrol dosyası içinde kullanılan apileri tespit eder. (Yani kodlarda: API:: veya new API  değerlerini arar.)

4. Gerekli apileri ve apilerin ayarlarını cache dosyasına dahil eder. 

5. Şuana kadar işlenmiş koddaki, apilerin cache fonksiyonları arar ve çalıştırır.

6. (APIlerin cache fonksiyonlarının koda yeni api dahil etmesi durumdan 3. aşamaya dönülür.)




