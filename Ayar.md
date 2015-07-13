`= Ayar::al(apiadı,ayaradı)` şeklinde kodlar içinde ayarlara erişebilirsiniz.
apiadı girilmezse: genel proje ayarlarını alırsınız. (yani sistem/ayar/ayar.php içindekileri)
ayardı girilmezse ayarları dizi olarak alırsınız. array("OrnekAyar" => "degeri") olarak.


Ayarlara isterseniz
`$GLOBALS['__phpratikAyar']['sayfa(apiadı)']['ayrac(ayar)']` şeklinde erişebilirsiniz. ( kontrol ve sayfa dışı kullanımlarda (örn: kendi apinizde) bu şekilde kullanım tavsiye edilir)
