Kontrol dosyalarının bağlandığı url'lardır.
Örn : siteniz/anasayfa
Burada "/anasayfa" bir rotadır. Her rota bir kontrole gider.

   <?php
   return array(
   	"rotalar" => array(
   
		array(
				"url" => "test{sayfa}",
				"kontrol" => "mainKontrol",
				"get" => array(),
				"post" => array(),
				"validasyon" => array("H@csrf")
			),