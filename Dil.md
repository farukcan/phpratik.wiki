Dil apisi çoklu dil desteği sağlar.

*  Diller csv'de saklanır, ve excel ile güncelleştirilebilir. 
* Api dili oturum boyunca saklar ve tarayıcıdan kullanıcı dilini öğrenebilir.

## dil.csv
```
lang;Türkçe;English
lang_code;tr;en
welcome;Hoşgeldin;Welcome
```

## ayar/dil.php
```
<?php
	return array(
			"browser" => true, // browserdan dil bilgisi alınsın mı
			"oturum" => true, // kullanıcı dili oturumda saklansınmı
			"dosya" => "dil.csv" // dil dosyasının konumu
		);
```


## Dil::set($lang_code)
Dilin 2 karakterli koduna göre , değiştirmesini sağlar

## Dil::setFromBrowser()
Dili tarayıcıdan alır. (Dil seçili değil ise zaten taratıcıdan almaktadır)

## Dil::str("welcome")
Kullanıcın dilinde karşılık düşen kelimeyi veya cümleyi döndürür.