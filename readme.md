 Emlak Fiyat Analizi ve Tahmini Sistemi

Bu proje, gayrimenkul piyasasında kullanıcıların ev fiyatlarını analiz edebilmesini, bölgesel karşılaştırmalar yapabilmesini ve ev özelliklerine göre doğru fiyat tahminleri alabilmesini sağlamaktır.

 Proje Amacı
- Emlak piyasasında fiyat analizini kolaylaştırmak  
- Bölgesel fiyat karşılaştırmaları sunmak  
- Ev özelliklerine göre doğru fiyat tahmini yapmak  

 Kullanılan Teknolojiler
- Microsoft Excel (.xlsm)
- VBA (Visual Basic for Applications)

Veri Seti
- Kaggle: House Prices - Advanced Regression Techniques  
- İçerdiği bazı sütunlar:
  - `OverallQual`: Evin genel kalitesi  
  - `GrLivArea`: Yaşanabilir alan büyüklüğü  
  - `YearBuilt`: İnşa yılı  
  - `Neighborhood`: Bölge  
  - `SalePrice`: Satış fiyatı  
  - `TotRmsAbvGrd`: Toplam oda sayısı  

 Uygulama Özellikleri

Proje dosyasında yer alan VBA makroları:

- BolgeBazliAnaliz: Girilen bölgedeki evlerin ortalama fiyatını hesaplar.
- EvSecimi: Belirtilen fiyat aralığı ve oda sayısına göre uygun evleri listeler.
- FiyatTahmini: Kullanıcının girdiği ev özelliklerine göre tahmini fiyat hesaplar.

> Tüm makrolar `EmlakFiyatTahmini.xlsm` dosyasında yer almaktadır. Dosyayı açtıktan sonra makroları etkinleştirerek kullanabilirsiniz.

Performans Kriterleri
- Doğruluk: Gerçek fiyatlara yakın tahminler  
- Kullanılabilirlik: Basit ve sezgisel arayüz  
- Verimlilik: Hızlı veri işleme  

 Gelecek Geliştirmeler
- Gelişmiş tahmin algoritmaları  
- Arayüz iyileştirmeleri  
- Daha geniş veri setleri  
