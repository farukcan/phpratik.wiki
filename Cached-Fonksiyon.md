Cached fonksiyon, kendi kodunu optimizasyon için değiştiren fonksiyondur.

Mesela

`$toplam = topla($x,$y);`

diye fonksiyonumuz olsun.

framework kodu önbellekledikten (cache) sonra bu fonksiyon

`$toplam = $x + $y`

şeklinde bir koda karşılık gelecektir.

En önemli cache fonksiyonu

Sayfa::yap("sayfa");

fonksiyonundur.

bu fonksiyon Sayfa::yap("sayfa"); şeklinde olan kodu sayfa.html dosyasının içindeki kodun işlemiş haliyle değiştirecektir

`Sayfa::yap("sayfa");` => `?> <html><body> sayfamız ... <?php`
