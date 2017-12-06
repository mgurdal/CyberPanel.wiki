## Yapılacaklar
* Modeller oluşturulacak
* Veritabanı ile senkronizasyon sağlanacak
* URL yolları, girdileri ve çıktıları belirlenecek
* Rest api oluşturulacak

### Modeller oluşturulacak
**Takım**
* Name
* kullanıcılar (Foreign-key yada OneToOne)
* invite-link (Foreing-key)
* Score
* Slug
* Kişi-sayısı
* Min kişi sayısı
* Hash-değeri [Bunu biz üretiyoruz.]

**ScoreBoard**
* Slug
* Teamname (Foreign-key)
* Takımdaki kişiler
* Takım sayısı
* Çözülen sorular
* Puan

**Kullanıcılar**
* nickname
* e_mail
* linkedin
* github
* slug
* Leader (Boolean)
* invite-link (Foreign-key)
* Slug
* takım (Foreign-key)

**Soru**
* S_Kategori (Foreing-key)
* Slug
* Bonus
* Bonus-boolean
* Boolean-soru-çözüldü mü kontrolü
* çözentakımlar (Foreign-key)

**S_Kategori**
* Reverse
* Pwn
* Web
* Crypto
* Mobile
* Misc
* Slug

### Veritabanı ile senkronizasyon sağlanacak
* settings.py içerisinde postgres veritabanının değerleri belirlenecek
* * IP
* * veritabanı adı
* * kullanıcı adı 
* * şifre
* modeller veritabanında oluşturulacak
* admin kullanıcılar belirlenecek

### URL yolları, girdileri ve çıktıları belirlenecek
* front-endi besleyecek URLler tanımlanacak
* * metodları (POST, GET, PUT, DELETE) 
* * parametreleri
* * status code ları (başarılı 200, başarısız 400...)
* * isteklere göre getirecekleri veriler

### Rest api oluşturulacak
* rest-framework kullanılarak 
* * modeller serialize edilecek
* * duruma göre restful viewler oluşturulacak (istatistik, görselleştirme...)

## Kaynaklar
https://docs.djangoproject.com/en/2.0/topics/db/models/
http://www.django-rest-framework.org/
http://www.marinamele.com/taskbuster-django-tutorial/install-and-configure-posgresql-for-django
https://www.digitalocean.com/community/tutorials/how-to-use-postgresql-with-your-django-application-on-ubuntu-14-04