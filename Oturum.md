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
`<?php`
`return array(`
		`"motor" => "dosya", // dosya olarak kaydeder : "vt" :: veri tabanına kaydeder "mcache" :: mcacheye kaydeder`
		`"zaman" => 60*60, // 1 saaat`

		

		`// Dosya için ayarlar`

		`"klasor" => "sistem/cache/oturum",`
		

		
		`/*`

		
			`// Veri Tabanı için ayarlar`
			`// önemliNOT: api/oturum.js 'dan gerekli apiler'e vt'yi ekleyin.`

			`"tablo" => "oturum_tablosu",`
			`"kodSutunu" => "kod", // varchar(45)`
			`"veriSutunu" => "veri", // text`


		`*/		`

		`/*`
		
		 	`// Mcache için ayarlar`
		 	`// önemliNOT: api/oturum.js 'dan gerekli apiler'e mcache'yi ekleyin`

			`"soyad_" => "oturum_", // oturum_das5d4a564 gibi değişken isimleriyle kaydedilecek.`

		`*/`

		



		`"yol" => null // null kalırsa kendi ayarlar, "/" şekliden değer verebilirsiniz.`


	`);`

