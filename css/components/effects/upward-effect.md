# Yukarı Yönlü Efekt · `upward-effect.css`

**Component:** `upward-card`  
**CSS Class:** `.upward-effect`  
**Project:** Uruz - Web Design Architecture  
**Category:** Effects  
**Author:** Uruz · Utku Ün · Kurt  
**Created:** 2026-12-03  
**Version:** 1.0.0

---

## 1. Bileşen Tanımı

`upward-effect`, üzerine gelindiğinde (hover) uygulandığı HTML elemanını dikey eksende yukarı taşıyan bir görsel efekt bileşenidir.

CSS `transform` ve `transition` özelliklerini kullanarak etkileşim sırasında hafif bir hareket oluşturur.

## 2. Amaç ve Kullanım Alanları

Bileşenin temel amacı, kullanıcı etkileşimi sırasında arayüz elemanlarına hafif bir hareket kazandırarak görsel geri bildirim sağlamaktır.

**Temel kullanım amacı:**
- Hover durumunda elemanı yukarı yönde hareket ettirmek.
- Etkileşimli elemanların görsel olarak belirginleşmesini sağlamak.
- Arayüzde tutarlı bir hareket efekti oluşturmak.

**Kullanım alanları:**
- Kart bileşenleri.
- Bağlantı elemanları.
- Butonlar.
- Görsel içerik alanları.
- Hover etkileşimi destekleyen diğer HTML elemanları.

## 3. Mimari Yapı ve Sorumluluklar

`upward-effect`, uygulandığı HTML elemanının hover durumundaki hareketini ve bu hareketin geçişini yönetir.

### 3.1. Hareket Yönetimi

- `transform: translateY(-2px)` ile elemanı dikey eksende 2 piksel yukarı taşır.
- Hareket yalnızca `:hover` durumunda uygulanır.

### 3.2. Geçiş Yönetimi

- `transition` özelliğiyle hareketin geçişini düzenler.
- `transform` değişimi için `0.2s ease` geçiş süresi ve zamanlama fonksiyonu tanımlar.

## 4. Alt Bileşenler ve Sınıf Yapısı

Bu modül tek bir CSS sınıfından oluşur. Ayrı alt bileşen veya görsel varyasyon tanımlanmamıştır.

| CSS Class | Görevi |
|---|---|
| `.upward-effect` | Efektin uygulanacağı ana sınıf |
| `.upward-effect:hover` | Hover durumundaki yukarı yönlü hareketi tanımlar |

### 4.1. Yukarı Yönlü Hareket

**Görevi:** Uygulandığı elemanı hover durumunda yukarı taşımak.

**Sorumlulukları:**
- Dikey eksende `-2px` hareket uygulamak.
- Hareketin geçişini `transition` özelliğiyle düzenlemek.

## 5. Temel Kullanım

### 5.1. HTML Yapısı

```html
<div class="upward-effect">
    <!-- Element content -->
</div>
```

Efekt, mevcut bir HTML elemanına sınıf eklenerek uygulanır.

Örneğin:

```html
<a href="#" class="button-card upward-effect">
    Bağlantı
</a>
```

### 5.2. Kullanım Kuralları

- Efekt uygulanacak HTML elemanına `.upward-effect` sınıfı eklenir.
- Efekt, elemanın hover durumunda etkinleşir.
- Bileşenin çalışması için özel bir HTML içerik yapısı gerekmez.
- Farklı HTML elemanlarına uygulanabilir.
- Efektin hareket mesafesi ve geçiş özellikleri CSS üzerinden düzenlenebilir.

## 6. Yerleşim ve Mimari İlişki

**Yerleşim sorumluluğu:**

`upward-effect`, sayfa yerleşimini, elemanların konumlandırılmasını veya içerik gruplandırmasını yönetmez. Yalnızca uygulandığı elemanın hover durumundaki görsel hareketini düzenler.

**Bağımsızlık:**

- Herhangi bir card veya shell bileşenine zorunlu bağımlılığı bulunmaz.
- Tek başına herhangi bir HTML elemanına uygulanabilir.
- Başka bir bileşenin sınıflarıyla birlikte kullanılabilir.

**Birlikte kullanım:**

`upward-effect`, ihtiyaç duyulduğunda `button-card`, `banner-card` veya diğer görsel bileşenlerle birlikte kullanılabilir.

Bu kullanım, ilgili bileşenlerin `upward-effect` modülüne zorunlu bağımlı olduğu anlamına gelmez.

## 7. Tasarım Sistemi ve Görsel Standartlar

Bu modül, mevcut CSS kodunda merkezi tasarım değişkeni kullanmamaktadır.

| Özellik | Değer |
|---|---|
| Hareket ekseni | Dikey (Y) |
| Hareket yönü | Yukarı |
| Hareket mesafesi | `-2px` |
| Geçiş özelliği | `transform` |
| Geçiş süresi | `0.2s` |
| Zamanlama fonksiyonu | `ease` |
| Etkileşim durumu | `:hover` |

## 8. Kapsam Dışı Sorumluluklar ve Tasarım İlkeleri

**Kapsam dışı sorumluluklar:**
- HTML içerik yapısını oluşturmak.
- Sayfa genelindeki yerleşimi yönetmek.
- Elemanların boyutlarını veya boşluklarını düzenlemek.
- Renk, tipografi veya kenarlık görünümünü yönetmek.
- Tıklama veya başka etkileşim davranışları oluşturmak.
- Responsive yerleşim sağlamak.

**Tasarım ilkeleri:**
- Bağımsız ve yeniden kullanılabilir olmalıdır.
- Yalnızca tanımlı hareket efektinden sorumlu olmalıdır.
- Farklı HTML elemanlarına uygulanabilmelidir.
- Başka bileşenlerin varlığına zorunlu olarak bağlı olmamalıdır.
- Mevcut bileşenlerin görsel sorumluluklarını devralmamalıdır.

## 9. Sürüm Geçmişi

| Version | Date | Description |
|---|---|---|
| 1.0.0 | 2026-12-03 | İlk sürüm |
