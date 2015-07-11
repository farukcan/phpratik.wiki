Kontrol dosyalarının bağlandığı url'lardır.

Örn : siteniz/anasayfa

Burada "/anasayfa" bir rotadır. 

Her rota bir kontrole gider. Aşağıdaki örnekte anasayfa, anaKontole bağlıdır.


	<?php
	return array(
		"rotalar" => array(
			array(
					"url" => "anasayfa",
					"kontrol" => "anaKontrol",
					"get" => array(),
					"post" => array(),
					"validasyon" => array("Oturum@Kapali")
				),


			)
	);