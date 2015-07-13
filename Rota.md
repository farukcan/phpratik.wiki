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


# Rota URLları

## Değişkensiz rota

`anasayfa` => siteniz.com/anasayfa

`indeks` => siteniz.com/indeks

şeklindeki rotalardır. 

Bu rotaların erişim daha hızlıdır.

## Değişkenli Rota

`/kullanıcı:{kullanıcıadı}` => /kullanıcı:ömer

`/konular/{konu}` => /konular/yenikodu

`/{x}inci evin {renk} kapısının {parça}` => /5inci evin kırmızı kapısınız kolu

şeklindeki rotalardır.

URL üzerinde bir değişken bulunur. ÖRN `...{değişken}...`

URL üzerinde değişkeni `{değişken}` veya `|değişken|` şeklinde tanımlayabilirsiniz.

Bu url de alınan değişkine kontrol dosyasında `$değişken` olarak direk global değişkenmiş gibi erişibilirsiniz.



**Kullanıcı olmayan bir rotaya erişmeye çalışırsa 404 hatası alır.** Bknz: `sistem/fonksiyon/404.php`
