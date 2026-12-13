!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
ONEMLI NOT ABILERE YADA REMZI HOCAYA KOYDUGUM PDFLER DOCS TA BULUNUYOR FAKAT ACMAYA CALISTIGIMDA BENDE HATA VERIYOR ESKIDEN YAPTIGIM SEKLIN AYNI SEKLINDE DOSYALARI YUKLUYORUM EYER SADECE BENDE ACLIMIYORSA SORUN YOK AMA EGER SIZDE DE ACILMIYORSA LUTFEN GERI DONUSTE BULUNUN SANIRSAM AYNI HATA AYNI GUNE VERILEN ARASTIRMA ODEVINDE DE BULUNDUYOR BANA WATTZSAPP DAN YAZARSANIZ EKREN GORUNTUSU ALIP ATABILIRIM AMA SADECE BU ODEVDE KULLANDIGIM DIYAGRAMDA VE SEMADA AI KULLANDIM O DA GORSELLERI NASIL OLUSTURMAYI BILMEDIGIM ICIN PARASTIRMADA KEDIM YAPTIM PDFI  (DOCSADA VAR DIYE URLSINI RAPORA KOYMADIM)
!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!



# Rapor

**Ad Soyad: Ege KARADUMAN**
**Numara: 793**

## 1. UML Sınıf Diyagramı

![UML Sınıf Diyagramı](docs/uml-sinif-diyagrami.png)

## 2. Sınıflar, Özellikleri ve Metotları
<!-- Her sınıf için bir bölüm açın. Gerekirse sınıf ekleyin. -->

### Sınıf Adı:(kullanici),(siparis),(esya),(kart)

**Özellikler:**
-
kullanici: adres,telno,isim,soyisim,sifre,kullaniciadi
esya:esyano,esyaad,esyafiyat,stok
siparis:kartid,tutar,stokvarliigi
kart:kartid,kartparola

**Metotlar:**
-
kullanici:kayitislemleri
esya:stokdurumu
kart:parolagecerlilik,bakiye
siparis:tutar,bakiyedurumu,odemeislemi

## 3. Sınıflar Arası İlişkiler
<!-- Hangi sınıf hangisiyle, nasıl bir ilişki içinde? Neden? -->
kart sinifi siparis sinifi ile icice sayilir ikisinde de kartid kulalaniliyor. esya sinifi tabiki de siparis sinifiyala ilisikili cunku siparis esyalarin toplamindan olusuyor.


## 4. Akış Diyagramı (Ürün seçiminden sipariş oluşturmaya)

![Akış Diyagramı](docs/akis-diyagrami.png)

## 5. Soruların Cevapları

**1. Bir ürün ile sepet arasında nasıl bir ilişki olmalıdır?**
Urun sepetin icinde olmali

**2. Sepet neden doğrudan kullanıcı sınıfının içerisinde tutulmak zorunda değildir?**
Kullanici olarak giris yapilmadanda sepete irin ekleyebiliriz toplam tutari gormek cin bu yuzden ayri olmasi daha cazip gelmektedir

**3. Sipariş oluşturulduğunda hangi bilgiler saklanmalıdır?**
Sepette olanlar kulanici bilgileri ve urun bilgileri


**4. Stok kontrolü hangi bileşenin sorumluluğunda olmalıdır?**
Urunler belki

**5. Ödeme işlemleri neden ayrı bir sınıfta tasarlanabilir?**
Odeme farkkli bir islem oldugu icin

**6. Bir ürünün fiyatı değiştiğinde geçmiş siparişlerin fiyatı etkilenmeli midir?**
Hayir

## 6. Ek Görev (Opsiyonel): İndirim Kuponu
yapmadim uykum vardi.

