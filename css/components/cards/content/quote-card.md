# Alıntı Kartı · `quote-card.css`

**Component:** `quote-card`  
**Project:** Uruz - Web Design Architecture    
**Category:** Card  
**Author:** Uruz · Utku Ün · Kurt  
**Created:** 2026-12-01  
**Version:** 1.0.0

---

## 1. Bileşen Tanımı

`quote-card`, alıntı metinlerini ve bu metinlere ait yazar veya kaynak bilgilerini görsel olarak sunmak için oluşturulmuş bağımsız bir kart bileşenidir.

Alıntı alanının sol kenarında marka rengini kullanan bir çizgi bulunur. Alıntı metni ve kaynak bilgisi farklı tipografik özelliklerle biçimlendirilir.

## 2. Amaç ve Kullanım Alanları

Bileşenin hangi amaçlarla ve hangi durumlarda kullanılabileceği açıklanır.

**Temel kullanım amacı:**

- Alıntı metinlerini ve bunlara ait kaynak bilgilerini ayırt edilebilir bir görsel düzen içerisinde sunmak.

**Kullanım alanları:**
- Kişisel alıntılar.
- Edebi veya düşünsel ifadeler.
- Açıklayıcı ve vurgulayıcı metinler.
- Yazar veya kaynak bilgisiyle birlikte sunulan ifadeler.

## 3. Mimari Yapı ve Sorumluluklar

Bileşen, alıntı alanının çerçevesini ve içeriklerine ait tipografik biçimlendirmeleri yönetir.

### 3.1. Alıntı Metni Yönetimi

- Alıntı metninin maksimum genişliğini belirler.
- Metnin rengini merkezi tasarım değişkeninden alır.
- Yazı boyutunu ve kalınlığını belirler.
- Satır yüksekliği ve harf aralığını düzenler.
- Metnin dış ve iç boşluklarını sıfırlar.

### 3.2. Kaynak Bilgisi Yönetimi

- Yazar veya kaynak bilgisinin maksimum genişliğini belirler.
- Kaynak bilgisinin rengini marka renginden alır.
- Yazı boyutunu ve kalınlığını belirler.
- Satır yüksekliği ve harf aralığını düzenler.
- Metnin dış ve iç boşluklarını sıfırlar.

### 3.3. Görsel Çerçeve Yönetimi

- Bileşenin sol kenarında `2px` kalınlığında çizgi oluşturur.
- Çizgi rengini `--color-brand` değişkeninden alır.
- Bileşenin iç boşluğunu `20px` olarak belirler.
- Bileşenin dış boşluğunu sıfırlar.
- Temel yazı tipini merkezi tasarım değişkeninden alır.

## 4. Alt Bileşenler ve Sınıf Yapısı

| CSS Class | Görevi |
|---|---|
| `.quote-card` | Ana bileşen |
| `.quote-text` | Alıntı metni |
| `.quote-author-info` | Yazar veya kaynak bilgisi |

### 4.1. Quote Text

**Görevi:** Alıntının ana metnini biçimlendirmek.

**Sorumlulukları:**
- Metnin maksimum genişliğini `780px` ile sınırlandırmak.
- Metin rengini `--color-` değişkeninden almak.
- Yazı boyutunu `--font-size-xl` değişkeninden almak.
- Yazı kalınlığını `--font-weight-regular` değişkeninden almak.
- Satır yüksekliği ve harf aralığını düzenlemek.

### 4.2. Quote Author Info

**Görevi:** Alıntıya ait yazar veya kaynak bilgisini biçimlendirmek.

**Sorumlulukları:**
- Metnin maksimum genişliğini `780px` ile sınırlandırmak.
- Metin rengini `--color-brand` değişkeninden almak.
- Yazı boyutunu `--font-size-base` değişkeninden almak.
- Yazı kalınlığını `--font-weight-regular` değişkeninden almak.
- Satır yüksekliği ve harf aralığını düzenlemek.

## 5. Temel Kullanım

Bileşenin HTML içerisinde bağımsız olarak nasıl oluşturulacağı gösterilir.

### 5.1. HTML Yapısı

```html
<div class="quote-card">

    <p class="quote-text">
        Buraya alıntı metni yazılır.
    </p>

    <p class="quote-author-info">
        Alıntının yazarı veya kaynak bilgisi.
    </p>

</div>
```

### 5.2. Kullanım Kuralları

- Ana bileşen `.quote-card` sınıfıyla oluşturulur.
- Alıntı metni `.quote-text` sınıfıyla tanımlanır.
- Yazar veya kaynak bilgisi `.quote-author-info` sınıfıyla tanımlanır.
- Alıntı metni ve kaynak bilgisi ayrı HTML elemanlarında tutulur.
- Bileşenin temel görsel yapısı için bu üç sınıf kullanılır.

## 6. Yerleşim ve Mimari İlişki

Bileşenin sayfa içerisindeki konumlandırılması ve diğer bağımsız mimari parçalarla ilişkisi açıklanır.

**Yerleşim sorumluluğu:**

`quote-card`, kendi çerçevesinden ve içeriklerinin görsel biçimlendirmesinden sorumludur. Dış yerleşim, hizalama ve içerik gruplandırma işlemleri ilgili Shell bileşenlerine bırakılır.

**Bağımsızlık:**

`quote-card`, başka bir card veya shell bileşenine zorunlu bağımlılık taşımaz. Kendi HTML yapısıyla bağımsız olarak kullanılabilir.

**Birlikte kullanım:**

İhtiyaç duyulduğunda `column-shell` gibi Shell bileşenleriyle birlikte kullanılabilir. Shell bileşenleri içeriklerin yerleşimini düzenler; `quote-card` kendi çerçeve ve tipografi sorumluluklarını korur.

Bu kullanım zorunlu bir bağımlılık değildir.

## 7. Tasarım Sistemi ve Görsel Standartlar

Bileşenin kullandığı merkezi tasarım değişkenleri ve görsel özellikleri açıklanır.

| Özellik | Değer / Değişken |
|---|---|
| Çerçeve rengi | `--color-brand` |
| Alıntı metni rengi | `--color-` |
| Kaynak bilgisi rengi | `--color-brand` |
| Yazı tipi | `--font-family-base` |
| Alıntı yazı boyutu | `--font-size-xl` |
| Kaynak yazı boyutu | `--font-size-base` |
| Yazı kalınlığı | `--font-weight-regular` |
| Satır yüksekliği | `--line-height-heading` |
| Harf aralığı | `--letter-spacing-normal` |

**Bileşene özgü ölçüler:**

| Özellik | Değer |
|---|---:|
| Sol kenar çizgisi | `2px` |
| İç boşluk | `20px` |
| Dış boşluk | `0` |
| Alıntı metni maksimum genişliği | `780px` |
| Kaynak bilgisi maksimum genişliği | `780px` |

## 8. Kapsam Dışı Sorumluluklar ve Tasarım İlkeleri

**Kapsam dışı sorumluluklar:**
- Sayfa genelindeki yerleşim ve konumlandırma.
- Dış içerik gruplandırması ve hizalama.
- Diğer bağımsız bileşenlerin yönetimi.
- Sayfa navigasyonu ve yönlendirme.

**Tasarım ilkeleri:**
- Bağımsız ve yeniden kullanılabilir olmalıdır.
- Kendi sorumluluk sınırlarını korumalıdır.
- Merkezi tasarım değişkenleriyle uyumlu olmalıdır.
- Başka bileşenlerin varlığına zorunlu olarak bağlı olmamalıdır.
- Dış yerleşim sorumluluklarını ilgili Shell bileşenlerine bırakmalıdır.

## 9. Sürüm Geçmişi

| Version | Date | Description |
|---|---|---|
| 1.0.0 | 2026-12-01 | İlk sürüm |
