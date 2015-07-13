Uygulamanızın Front-end kısmının saklandığı, html/css ağırlıklı proje dosyalarıdır.

# Şablonlama kodları

## if-else

	@if(5>7)
		<br> Bu gösterilmeyecek
	@elseif(13>7 && 50=100/5)
		<b> Fakat Bu  HTML Kodu gösterilecek 
	@else
		<b> Eğer üsteki şart sağlanmasaydı bu gösterilirdi
	@endif

## for

	@for($i=0;$i<5;$i++)
		<li> {{ ($i+1) }} . şey </li>
	@endfor

## foreach

	@foreach($insanlar as $insan)
		Adı : {{ $insan->ad }} <br>
		Yaş : {{ $insan->yas }} <br>
	@endforeach