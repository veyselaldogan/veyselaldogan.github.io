+++
date = '2026-07-29T13:00:00+03:00'
draft = false
title = 'Kasıtlı Zafiyetli Bir Web Uygulaması Yapmak'
translationKey = 'vulnerable-lab'
tags = ['web güvenliği', 'owasp', 'sql injection', 'xss', 'nodejs']
+++
Bir zafiyeti anlamanın en hızlı yolu, onu bizzat yapmaktır. Bu yüzden OWASP Top 10'u sadece okumak yerine, kasıtlı olarak güvensiz küçük bir web uygulaması yazdım — DVWA ve OWASP Juice Shop ruhunda, ama her zafiyetin tam olarak nerede yaşadığını görebilmek için sıfırdan.

Projedeki her zafiyet, çalışan bir payload'la sömürülüyor; kök nedeni, düzeltmesi ve OWASP kategorisiyle birlikte belgeleniyor. Bu yazı ilk ikisini anlatıyor: **SQL injection** ve **cross-site scripting (XSS)**.

> Kaynak kod, zafiyet başına dokümanlar ve kurulum: [github.com/veyselaldogan/vulnerable-lab](https://github.com/veyselaldogan/vulnerable-lab)

## Teknoloji

Bilinçli olarak sade tuttum — Node.js ve Express, depolama için Node'un yerleşik `node:sqlite` modülü, sayfalar için EJS. Sadelik burada önemli: framework gürültüsü ne kadar azsa, zafiyetli satır o kadar net görünüyor.

## Bulgu 01 — SQL Injection: şifresiz giriş

**OWASP A03 · Injection · POST /login**

Giriş fonksiyonu, veritabanı sorgusunu kullanıcı adını doğrudan SQL metnine yapıştırarak kuruyor. Zafiyetin tamamı bu tek kısayolda:

```js
// kullanıcı girdisi doğrudan sorgu metnine giriyor
SELECT * FROM users
WHERE username = '${username}' AND password = '${password}'
```

Girdi, veri olarak değil komutun parçası olarak işlendiği için, sorgunun mantığını giriş formundan yeniden yazabiliyorum. Kullanıcı adı alanına `admin' --` yazınca sorgu şuna dönüşüyor:

```sql
SELECT * FROM users
WHERE username = 'admin' --' AND password = ''
```

Yazdığım tek tırnak `username` metnini erken kapatıyor; `--` ise SQL'de yorum satırı başlatıp satırın geri kalanını — tüm şifre kontrolü dahil — siliyor. Sorgu artık sadece `admin` kaydını istiyor ve şifreyi hiç bilmeden yönetici olarak giriş yapmış oluyorum.

**Çözüm:** Parametreli sorgu (`?` yer tutucusu) kullan. Girdi böylece değer olarak bağlanır ve sorgunun yapısını asla değiştiremez — tırnaklar ve tireler zararsız metin olarak kalır.

## Bulgu 02 — Cross-Site Scripting: kodumu senin tarayıcında çalıştırmak

**OWASP A03 · Injection · GET /search, /guestbook**

EJS bir değeri iki şekilde yazdırır: `<%= %>` HTML'i kaçışlar (güvenli), `<%- %>` ham basar (tehlikeli). Ham etiketi bilerek iki yerde kullandım ve her biri farklı bir XSS türü üretiyor.

Arama kutusunda, yazılan sorgu doğrudan sayfaya geri basılıyor. Şu payload:

```html
<img src=x onerror=alert('XSS')>
```

metin olarak gösterilmiyor — tarayıcı bunu gerçek bir öğe olarak okuyor. Resim yüklenemiyor, `onerror` tetikleniyor ve JavaScript'im çalışıyor. Bu **reflected XSS**: saldırının her kurbana hazırlanmış bir linkle ulaşması gerekiyor.

Yorum defteri daha kötü. Yorumlar veritabanına kaydedilip ham basıldığı için, bir kez bırakılan payload her ziyaretçinin tarayıcısında, hiçbir link gerekmeden çalışıyor. Bu **stored XSS** — kalıcı ve kendiliğinden yayılan.

Test ederken pratik bir ders çıktı. Birkaç yorumdan sonra `alert()` kutusu açılmayı bıraktı ve sanki saldırı başarısız olmuş gibi göründü. Olmamıştı — tarayıcılar tekrar eden diyalogları bastırıyor. Sayfanın arka planını boyayan bir payload'a geçmek, kodun hâlâ çalıştığını kanıtladı:

```html
<img src=x onerror="document.body.style.background='red'">
```

Gerçek payload'lar zaten sessizdir — bir oturum çerezini çalmak popup açmaz. O yüzden doğru doğrulama yolu, görünür bir yan etki ya da tarayıcı konsoludur. **Varsayma; doğrula.**

**Çözüm:** Çıktıyı kaçışla (`<%= %>`), gerçekten izin verilmesi gereken HTML'i sanitize et ve ikinci katman olarak Content-Security-Policy ekle.

## Çıkardığım dersler

- Her iki zafiyet de tek bir kök nedeni paylaşıyor: veri olması gereken girdi, komut olarak işleniyor. Bu deseni tanımak işin büyük kısmı.
- Çözüm neredeyse her zaman sınırlarla ilgili — parametreli sorgular ve çıktı kaçışlaması, kullanıcı girdisini çizginin veri tarafında tutar.
- Her bulguyu OWASP Top 10'a göre, exploit'i ve düzeltmesiyle birlikte belgelemek, bir yığın bozuk kodu anlatabileceğim bir şeye dönüştürdü.
- Sonuçları doğrudan doğrula. Açılmayan bir alert kutusu, güvenli olduğunun kanıtı değildir.

---

*Not: Burada anlatılan uygulama kasıtlı olarak güvensizdir ve yalnızca eğitim amaçlıdır. Localhost'ta veya izole bir lab ortamında çalıştırılmak üzere tasarlanmıştır — asla public bir sunucuya deploy edilmez.*
