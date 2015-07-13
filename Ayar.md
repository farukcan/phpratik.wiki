ayarlar `/sistem/ayar` klasörü altında saklanmaktadır.

phpratigin ayarları `/sistem/ayar/genel.php` de saklanır.

`/sistem/ayar/ayar.php` dosyasına kişisel ayarlarınızı ekleyebilirsiniz.

`= Ayar::al(apiadı,ayaradı)` ayarlara erişebilirsiniz.

apiadı girilmezse: genel proje ayarlarını alırsınız. (yani sistem/ayar/ayar.php içindekileri)

ayardı girilmezse ayarları dizi olarak alırsınız. array("OrnekAyar" => "degeri") olarak.



Ayarlara isterseniz

`$GLOBALS['__phpratikAyar']['sayfa(apiadı)']['ayrac(ayar)']` şeklinde erişebilirsiniz. ( kontrol ve sayfa dışı kullanımlarda (örn: kendi apinizde) bu şekilde kullanım tavsiye edilir)
