PHPratik model sistemi farklı bir bakış açısı getirmiştir. PHPratikte model kavramı şu anlama gelir;

Veritabanındaki tabloların, nesneye dayalı olarak kullanımı.

Misal: "insan" tablomuz olsun. Bu tablonunda id,ad ve dogumtarihi diye sutunları olsun. Normal PHPde bu tabloloyu SQL kodları ile değiştirirdik fakat PHPratik basit bir bakış açısıyla her tabloyu bir class haline getirdi.

"insan" eklenmesi:

    $yeni = new insan;
    $yeni->ad = "Faruk";
    $yeni->dogumtarihi= "1923";
    $yeni->kaydet(); // veya ->save();

bir "insan" ın silinmesi

    $insan = insan::al(1); // veya ->getById (1 idsine sahip insanı alır)
    $insan->sil(); // veya ->delete();

