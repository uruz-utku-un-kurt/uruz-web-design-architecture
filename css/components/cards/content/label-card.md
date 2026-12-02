# Etiket Kartı · `label-card.css`

**Component:** `label-card`  
**Project:** Uruz - Web Design Architecture    
**Category:** Item  
**Author:** Uruz · Utku Ün · Kurt  
**Created:** 2026-11-03  
**Version:** 1.0.0

---

## 1. Bileşen Tanımı

`label-card`, bir içerik alanının kategorisini, türünü veya bağlamını tanımlayan kısa metinsel ifadeleri sunmak için oluşturulmuş bağımsız bir Item bileşenidir.

İçeriğin ana başlığından önce kullanılarak ilgili alanın ne hakkında olduğunu belirtir.

## 2. Amaç ve Kullanım Alanları

Bileşenin hangi amaçlarla ve hangi durumlarda kullanılabileceği açıklanır.

**Temel kullanım amacı:**

- İçerik alanlarını kısa ve tanımlayıcı ifadelerle sınıflandırmak.

**Kullanım alanları:**
- İçerik kategorilerini belirtmek.
- İçerik türlerini tanımlamak.
- Sayfa ve bölüm bağlamını açıklamak.
- Başlık öncesinde kısa tanımlayıcı ifadeler sunmak.
- İçeriklerin tematik sınıflandırmasını göstermek.

## 3. Mimari Yapı ve Sorumluluklar

Bileşen, kendisine verilen tanımlayıcı metnin görsel biçimlendirmesini yönetir.

### 3.1. Metin Görünümü Yönetimi

- Metnin yazı tipini merkezi tasarım değişkeninden alır.
- Metin rengini marka renginden alır.
- Yazı boyutunu belirler.
- Yazı kalınlığını belirler.
- Harf aralığını düzenler.

### 3.2. Boşluk Yönetimi

- Varsayılan dış boşluğu sıfırlar.
- Varsayılan iç boşluğu sıfırlar.
- Dış yerleşim veya içerik gruplandırması oluşturmaz.

## 4. Alt Bileşenler ve Sınıf Yapısı

Bileşen, tek bir ana CSS sınıfından oluşur.

| CSS Class | Görevi |
|---|---|
| `.label-card` | Tanımlayıcı metin alanını biçimlendirir |

### 4.1. Label Card

**Görevi:** İçerik kategorisini, türünü veya bağlamını belirten kısa metinsel ifadeleri biçimlendirmek.

**Sorumlulukları:**
- Tanımlayıcı metnin rengini belirlemek.
- Yazı tipini ve boyutunu düzenlemek.
- Yazı kalınlığını belirlemek.
- Harf aralığını düzenlemek.
- Varsayılan iç ve dış boşlukları sıfırlamak.

## 5. Temel Kullanım

Bileşenin HTML içerisinde bağımsız olarak nasıl oluşturulacağı gösterilir.

### 5.1. HTML Yapısı

```html
<div class="label-card">
    İÇERİK KATEGORİSİ · İÇERİK TÜRÜ
</div>
```

### 5.2. Kullanım Kuralları

- Bileşen `.label-card` sınıfıyla oluşturulur.
- Kısa ve tanımlayıcı ifadeler kullanılmalıdır.
- İçeriğin kategorisini, türünü veya bağlamını belirtmelidir.
- Ana başlığın yerine kullanılmamalıdır.
- Uzun açıklama metinleri için tercih edilmemelidir.

## 6. Yerleşim ve Mimari İlişki

Bileşenin sayfa içerisindeki konumlandırılması ve diğer bağımsız mimari parçalarla ilişkisi açıklanır.

**Yerleşim sorumluluğu:**

`label-card`, yalnızca kendisine verilen metnin görsel biçimlendirmesinden sorumludur. Dış yerleşim, hizalama ve içerik gruplandırma işlemleri ilgili Shell bileşenlerine bırakılır.

**Bağımsızlık:**

`label-card`, başka bir Card veya Shell bileşenine zorunlu bağımlılık taşımaz. Tek başına kullanılabilir.

**Birlikte kullanım:**

İhtiyaç duyulduğunda `banner-card` gibi Card bileşenleriyle birlikte kullanılabilir.

Örneğin:

```html
<section class="banner-card banner-underline">

    <div class="column-shell shell-items">

        <div class="label-card">
            KİŞİSEL ANLATI · ZAMAN ÇİZGİSİ
        </div>

        <h1 class="banner-title primary-banner-title">
            Ben kimim?
        </h1>

    </div>

</section>
```

Bu kullanımda `label-card`, içerik bağlamını tanımlar; `banner-card` başlık ve açıklama sunumunu yönetir; `column-shell` ise içeriklerin yerleşimini düzenler.

Bu bileşenler birbirlerinin yerine geçmez ve birbirlerine zorunlu olarak bağımlı değildir.

## 7. Tasarım Sistemi ve Görsel Standartlar

Bileşenin kullandığı merkezi tasarım değişkenleri ve görsel özellikleri açıklanır.

| Özellik | Değer / Değişken |
|---|---|
| Metin rengi | `--color-brand` |
| Yazı tipi | `--font-family-base` |
| Yazı boyutu | `--font-size-xs` |
| Yazı kalınlığı | `--font-weight-medium` |
| Harf aralığı | `--letter-spacing-wide` |

**Bileşene özgü ölçüler:**

| Özellik | Değer |
|---|---:|
| Dış boşluk | `0` |
| İç boşluk | `0` |

## 8. Kapsam Dışı Sorumluluklar ve Tasarım İlkeleri

**Kapsam dışı sorumluluklar:**
- Sayfa genelindeki yerleşim ve konumlandırma.
- Dış içerik gruplandırması ve hizalama.
- Ana başlık ve açıklama metinlerinin yönetimi.
- Diğer bağımsız bileşenlerin görsel yönetimi.
- Sayfa navigasyonu ve yönlendirme.

**Tasarım ilkeleri:**
- Bağımsız ve yeniden kullanılabilir olmalıdır.
- Kendi sorumluluk sınırlarını korumalıdır.
- Merkezi tasarım değişkenleriyle uyumlu olmalıdır.
- Kısa ve tanımlayıcı metinler için kullanılmalıdır.
- İçerik başlığının veya açıklamasının yerine geçmemelidir.
- Dış yerleşim sorumluluklarını ilgili Shell bileşenlerine bırakmalıdır.

## 9. Sürüm Geçmişi

| Version | Date | Description |
|---|---|---|
| 1.0.0 | 2026-11-03 | İlk sürüm |
