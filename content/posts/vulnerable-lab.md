+++
date = '2026-07-29T13:00:00+03:00'
draft = false
title = 'Kasıtlı Zafiyetli Bir Web Uygulaması Yapmak'
translationKey = 'vulnerable-lab'
tags = ['web güvenliği', 'owasp', 'sql injection', 'xss', 'idor', 'nodejs']
+++
Bir zafiyeti anlamanın en hızlı yolu, onu bizzat yapmaktır. Bu yüzden OWASP Top 10'u sadece okumak yerine, kasıtlı olarak güvensiz küçük bir web uygulaması yazdım — gerçek oturum tabanlı girişi olan "ShopLab" adında küçük bir mağaza. DVWA ve OWASP Juice Shop ruhunda, ama her zafiyetin tam olarak nerede yaşadığını görebilmek için sıfırdan.

Her zafiyet, çalışan bir payload'la sömürülüyor; kök nedeni, düzeltmesi ve OWASP kategorisiyle belgeleniyor. Bu yazı üç sınıfı anlatıyor: **SQL injection**, **cross-site scripting (XSS)** ve **broken access control (IDOR)**.

> Kaynak kod, zafiyet başına dokümanlar ve kurulum: [github.com/veyselaldogan/vulnerable-lab](https://github.com/veyselaldogan/vulnerable-lab)

## Teknoloji

Node.js ve Express, giriş için `express-session`, depolama için Node'un yerleşik `node:sqlite` modülü, sayfalar için EJS. Sadelik önemli: framework gürültüsü ne kadar azsa, zafiyetli satır o kadar net görünüyor.

## Bulgu 01 — SQL Injection

**OWASP A03 · Injection**

İki zafiyetli sorgu da tek bir hatayı paylaşıyor: kullanıcı girdisi doğrudan SQL metnine yapıştırılıyor, yani veri değil komut olarak işleniyor. Aynı hata iki farklı saldırıya kapı açıyor.

**Giriş atlatma.** Giriş formunda kullanıcı adı alanına `admin' --` yazınca sorgu şuna dönüşüyor:

```sql
SELECT * FROM users WHERE username = 'admin' --' AND password = ''
```

Tırnak metni erken kapatıyor, `--` şifre kontrolünü yoruma alıyor. Şifresiz admin girişi yapıyorum.

**Veri sızdırma (UNION).** Ürün araması birden çok satır döndürdüğü için `UNION SELECT` ile başka bir tablodan veri ekleyebiliyorum:

```
' UNION SELECT username, password, role FROM users -- 
```

`UNION`, aynı sütun sayısına sahip iki sonucu birleştirdiği için tüm kullanıcı bilgileri ürün listesinde beliriyor. Tek hata, kapıyı açmaktan kasayı boşaltmaya uzanıyor.

**Çözüm:** Parametreli sorgular (`?` yer tutucusu). Girdi değer olarak bağlanır; tırnak, `--` ve `UNION` zararsız metin olarak kalır.

## Bulgu 02 — Cross-Site Scripting (XSS)

**OWASP A03 · Injection**

EJS bir değeri iki şekilde basar: `<%= %>` HTML'i kaçışlar (güvenli), `<%- %>` ham basar (tehlikeli). Ham etiketi bilerek kullandım; iki tür XSS çıkıyor.

```html
<img src=x onerror=alert('XSS')>
```

Arama kutusunda bu **reflected** — tarayıcı bunu gerçek bir öğe sanıyor, resim yüklenemiyor, `onerror` tetikleniyor, JavaScript'im çalışıyor. Yorum defterinde ise **stored**: yorum kaydedilip ham basılıyor, yani link gerekmeden o sayfayı açan herkeste çalışıyor — kalıcı ve daha tehlikeli.

Testten bir ders: `alert()` birkaç tetiklemeden sonra bastırılıyor ve başarısız gibi görünüyor. Görünür bir yan etki çalıştığını kanıtlar: `<img src=x onerror="document.body.style.background='red'">`. Varsayma; doğrula.

**Çözüm:** Çıktıyı kaçışla (`<%= %>`), izin verilmesi gereken HTML'i sanitize et, Content-Security-Policy ekle.

## Bulgu 03 — Broken Access Control (IDOR)

**OWASP A01 · Broken Access Control**

Mağaza giriş yapmanı gerektiriyor ve hesap sayfası sadece kendi siparişlerini gösteriyor. Bu iki zafiyeti gerçekçi kılan da bu: kimlik doğrulama var, ama yetkilendirme — bir nesneye erişebilir misin kontrolü — yok.

**Başkasının verisini okumak.** Her sipariş `/order?id=2` adresinde açılıyor. Sunucu siparişi id'ye göre getiriyor ve bana ait olup olmadığını kontrol etmiyor. id'yi `1` yapınca başka bir müşterinin siparişini görüyorum — ad, telefon, teslimat adresi, maskeli kart. id'yi artırmak tüm müşteri tablosunu dolaşıyor.

**Hesap ele geçirme (yazma).** Şifre değiştirme formu, hedef kullanıcının id'ini gizli bir alanda taşıyor. Sunucu, oturumla karşılaştırmadan gelen `user_id`'yi güncelliyor. Geliştirici araçlarıyla o alanı `2`'den `1`'e çevirip yeni bir şifre gönderince admin'in şifresi değişiyor — ve admin olarak giriş yapıyorum. Okuma, tam ele geçirmeye dönüşüyor.

Buradaki sorgular parametreli — bu SQL injection değil. Girdi geçerli ve güvenli işleniyor; sorun eksik sahiplik kontrolü. IDOR'u farklı bir sınıf yapan şey bu: girdi işleme değil, yetkilendirme hatası.

**Çözüm:** Kimliği istemciden değil oturumdan al; sahiplik/rol kontrolü ekle; sıralı id yerine tahmin edilemez referans (UUID) kullan.

## Çıkardığım dersler

- Injection zafiyetleri tek bir kök nedeni paylaşıyor: veri olması gereken girdi, kod olarak işleniyor.
- Erişim kontrolü zafiyetleri farklı bir kök nedeni paylaşıyor: istemciden gelen referansa güvenmek. Çözüm, kimliği ve yetkiyi sunucuda, oturumdan belirlemek.
- Her bulguyu OWASP Top 10'a göre, exploit'i ve düzeltmesiyle belgelemek, bir yığın bozuk kodu anlatabileceğim bir şeye dönüştürdü.
- Sonuçları doğrudan doğrula. Açılmayan bir alert kutusu, güvenli olduğunun kanıtı değildir.

---

*Not: Burada anlatılan uygulama kasıtlı olarak güvensizdir ve yalnızca eğitim amaçlıdır. Localhost'ta veya izole bir lab ortamında çalıştırılmak üzere tasarlanmıştır — asla public bir sunucuya deploy edilmez.*
