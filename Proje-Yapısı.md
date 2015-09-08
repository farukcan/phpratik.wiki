phpratik'te projemizin klasör yapısı şu şekildedir. klasörlere ayrılan bu yapı ikiye ayrılır

**Public erişimli klasörler**

_Bu klasörler direk erişim vardır, ve sizde kendi klasörünüzü ekleyebilirsiniz_

`/css`

`/img`

`/js`


**Erişime kapalı klasörler**

_Bu klasörlere güvenlik sebebiyle kullanıcılar dışardan erişemez_

`/model` : model classları burada tutulur. model dosyaları .php uzantılıdır

`/kontrol` : kontrol dosyaları burada tutulur. kontrol dosyaları .php uzantılıdır


`/sayfa` : sayfa dosyaları burada tutular. sayfalar .html uzantılıdır


`/sistem` : phpratiğin kendi dosyaları ve apiler ve ayarları burada saklanır.

> `/sistem/rota.php` : rotalar bu dosyada tanınmlanır

> `/sistem/api` : apiler burda kendi adıyla saklanır. bir api 2 dosya bulundur. .php(kendi) ve .json(önbilgisi)

> `/sistem/ayar` : bütün ayarlar burada saklanır. apilerde burada kendi ayarları için .php dosyası oluşturur.

> `/sistem/fonksiyon` : frameworkun öz fonksiyonları bu klasörde saklanır.

> `/sistem/cache` : cache(önbellek) dosyaları burada oluşturur ve saklanır.
