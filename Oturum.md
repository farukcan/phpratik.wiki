Bir kullanıcının , verilerini sunucu tarafında tutan apidir. O kullanıcı için, herseferinde erişilebilir.

(Tekil kullanıcı için Hesap apisini kontrol edebilirsiniz)

## Oturum bilgisi ekleme/değiştirme

_Oturum@kullan validasyonundan veya Oturum::kullan() fonksiyonundan sonra._

`$_OTURUM["değişken"] = "değer" `

altından erişilebilir.

veya sadece

`Oturum::al("değişken") `veya Oturum::get(..),Oturum:bilgi(..) fonkisyonları ile alınabilir

`Oturum::yaz("değişken","değer")` veya Oturum::set(...) ile değerleri değiştirilebilmektedir.


Oturum verileri dosyada, veritabanında veya mcache'de saklanabilir. motor : dosya | vt | mcache
Bunun ayarları sistem/ayar/oturum.php dosyası içinden yapılabilir. Yapıldıktan sonra sistem/api/oturum.js içindeki gerekli apiler ["vt"] veya ["mcache"] olarak değiştirilmelidir. dosya için gerekli ek api yoktur.

`Oturum::$ip `veya `Oturum::ip()`, fonksiyonları kullanıcının ip adresini döndürür. 

`$_OTURUM["creation-time"]` veya `Oturum::al("creation-time")` oturumum ilk oluşturulma zamanını döndürür.

Oturumların, browser tarafındaki geçerlilik süreleri sistem/ayar/oturum.php'dan ayarlanabilir. Varsayılan olarak 1 saattir. Kullanıcı 1 saat birşey yapmazsa , oturum kapanır.

### Ayarları
ayarlar/oturum.php'den oturum verilerinin nerede saklanacağımı belirleyebilirsiniz