# Görsel Kartı · `image-card.css`

**Component:** `image-card`  
**Project:** Uruz - Web Design Architecture  
**Category:** Item Card  
**Author:** Uruz · Utku Ün · Kurt  
**Created:** 2026-11-10  
**Version:** 1.0.0

---

## 1. Bileşen Tanımı

`image-card`, görselleri belirlenen alan içerisinde görüntülemek ve isteğe bağlı olarak kutu biçiminde görsel bir çerçeveyle sunmak için oluşturulmuş bağımsız bir bileşendir.

Temel yapısı görselin bulunduğu alanı kaplamasını ve taşan içeriğin gizlenmesini sağlar. Farklı sınıf kombinasyonlarıyla çerçeveli, arka planlı ve etkileşimli görsel kartları oluşturulabilir.

## 2. Amaç ve Kullanım Alanları

**Temel kullanım amacı:**

Görselleri ortak bir boyutlandırma ve sunum yapısı içerisinde düzenlemek.

**Kullanım alanları:**
- Sayfa içerisinde görsel sunumu.
- Proje ve çalışma görselleri.
- Portfolyo görselleri.
- Çerçeveli görsel alanları.
- Üzerine gelindiğinde hareket efekti gösteren görsel kartları.

## 3. Mimari Yapı ve Sorumluluklar

Bileşen, görsel alanının temel boyutlandırmasını ve görsel sunumuna ait biçimlendirmeleri yönetir.

### 3.1. Temel Görsel Alanı

- Bulunduğu alanın genişliğini ve yüksekliğini tamamen kaplar.
- Minimum genişlik ve yükseklik değerlerini sıfırlar.
- Taşan içeriği gizler.

### 3.2. Kutu Görünümü ve Efektler

- Görselin çevresinde kenarlık oluşturur.
- İç boşluk, köşe yuvarlatma ve gölge uygular.
- İsteğe bağlı arka plan rengi sağlar.
- Etkileşimli varyasyonda hover durumunda yukarı yönlü hareket efekti uygular.

### 3.3. Görselin Sunumu

- Görseli kapsayıcı alanın genişlik ve yüksekliğine göre boyutlandırır.
- `object-fit: contain` ile görselin en-boy oranını koruyarak alan içerisinde gösterilmesini sağlar.

## 4. Alt Bileşenler ve Sınıf Yapısı

| CSS Class | Görevi |
|---|---|
| `.image-card` | Ana bileşen |
| `.image-box` | Kutu görünümü varyasyonu |
| `.image-box-bg` | Kutuya arka plan rengi ekler |
| `.image-box-effect` | Kutuya hover efekti ekler |
| `.image-card img` | Görselin boyutlandırılmasını ve sunumunu yönetir |

### 4.1. Kutu Görünümü · Image Box

**Görevi:** Görsel kartına çerçeveli kutu görünümü kazandırmak.

**Sorumlulukları:**
- `10px` iç boşluk oluşturmak.
- Marka renginde `1px` kenarlık uygulamak.
- `5px` köşe yuvarlatması sağlamak.
- Marka rengini kullanan kutu gölgesi oluşturmak.
- Varsayılan olarak şeffaf arka plan kullanmak.

### 4.2. Arka Plan · Image Box Background

**Görevi:** Kutu görünümüne arka plan rengi eklemek.

**Sorumlulukları:**
- `--color-image-box-bg` değişkenini arka plan rengi olarak kullanmak.

**Kullanım koşulu:** `.image-box` ile birlikte kullanılmalıdır.

### 4.3. Etkileşimli Kutu · Image Box Effect

**Görevi:** Kutu görünümüne hover animasyonu eklemek.

**Sorumlulukları:**
- `transform` ve `border-color` özelliklerinde geçiş efekti uygulamak.
- Hover durumunda kartı `-2px` yukarı taşımak.
- Hover durumunda kenarlık rengini `--color-brand` olarak belirlemek.

**Kullanım koşulu:** `.image-box` ile birlikte kullanılmalıdır.

### 4.4. Görsel · Image

**Görevi:** Kart içerisindeki görselin boyutlandırılmasını ve sunumunu sağlamak.

**Sorumlulukları:**
- `display: block` kullanmak.
- Genişliği ve yüksekliği kapsayıcı alanın tamamına yaymak.
- `object-fit: contain` ile görselin oranlarını korumak.

## 5. Temel Kullanım

### 5.1. HTML Yapısı

```html
<div class="image-card">

    <img
        src="assets/images/example.jpg"
        alt="Görsel açıklaması"
    >

</div>
```

### 5.2. Kutu Görünümü

```html
<div class="image-card image-box">

    <img
        src="assets/images/example.jpg"
        alt="Görsel açıklaması"
    >

</div>
```

### 5.3. Arka Planlı Kutu

```html
<div class="image-card image-box image-box-bg">

    <img
        src="assets/images/example.jpg"
        alt="Görsel açıklaması"
    >

</div>
```

### 5.4. Etkileşimli Kutu

```html
<div class="image-card image-box image-box-effect">

    <img
        src="assets/images/example.jpg"
        alt="Görsel açıklaması"
    >

</div>
```

### 5.5. Kullanım Kuralları

- Ana bileşen için `.image-card` sınıfı kullanılır.
- Görsel, bileşen içerisinde bir `img` elementiyle tanımlanır.
- Kutu görünümü için `.image-box` eklenir.
- Arka plan görünümü için `.image-box-bg`, `.image-box` ile birlikte kullanılır.
- Hover efekti için `.image-box-effect`, `.image-box` ile birlikte kullanılır.
- Görselin açıklayıcı alternatif metni `alt` niteliğiyle belirtilir.

## 6. Yerleşim ve Mimari İlişki

**Yerleşim sorumluluğu:**

`image-card`, kendi görsel alanının boyutlandırılmasını ve görselin bu alan içerisindeki sunumunu yönetir.

Bileşenin genişlik ve yüksekliği `100%` olarak tanımlandığı için kullanılabilir alanın boyutları dış kapsayıcı tarafından belirlenir. Özellikle yüksekliğin doğru hesaplanabilmesi için üst kapsayıcıda uygun bir yükseklik tanımlanmalıdır.

**Bağımsızlık:**

`image-card`, başka bir card veya shell bileşenine zorunlu bağımlılık taşımaz.

**Birlikte kullanım:**

İhtiyaç duyulduğunda dış yerleşim, hizalama ve içerik gruplandırma işlemleri bağımsız Shell bileşenleri aracılığıyla gerçekleştirilebilir.

Shell bileşenleri, `image-card` bileşeninin zorunlu bir parçası değildir.

## 7. Tasarım Sistemi ve Görsel Standartlar

Bileşen, merkezi tasarım değişkenlerinden yararlanır.

| Özellik | Değer / Değişken |
|---|---|
| Kenarlık rengi | `--color-brand` |
| Kutu arka planı | `--color-image-box-bg` |
| Genişlik | `100%` |
| Yükseklik | `100%` |
| Minimum genişlik | `0` |
| Minimum yükseklik | `0` |
| İç boşluk | `10px` |
| Kenarlık kalınlığı | `1px` |
| Köşe yuvarlatma | `5px` |
| Kutu gölgesi | `0 3px 8px var(--color-brand)` |
| Görsel yerleşimi | `object-fit: contain` |
| Hover hareketi | `translateY(-2px)` |
| Geçiş süresi | `0.2s ease` |

**Görsel standartları:**

- Görsel, kapsayıcı alanın genişliğini ve yüksekliğini kaplar.
- `contain` kullanımı görselin en-boy oranını korur.
- Görselin kapsayıcı alanı tamamen doldurması, görselin kırpılacağı anlamına gelmez; boş alan kalabilir.

## 8. Kapsam Dışı Sorumluluklar ve Tasarım İlkeleri

**Kapsam dışı sorumluluklar:**
- Sayfa genelindeki yerleşim ve konumlandırma.
- Dış içerik gruplandırması ve hizalama.
- Görselin kaynak dosyasını yönetmek veya yüklemek.
- Görsel içeriğini düzenlemek veya kırpmak.
- Diğer bağımsız bileşenlerin yönetimi.
- Sayfa navigasyonu ve yönlendirme.
- Üst kapsayıcının yüksekliğini belirlemek.

**Tasarım ilkeleri:**
- Bağımsız ve yeniden kullanılabilir olmalıdır.
- Kendi sorumluluk sınırlarını korumalıdır.
- Merkezi tasarım değişkenleriyle uyumlu olmalıdır.
- Başka bileşenlerin varlığına zorunlu olarak bağlı olmamalıdır.
- Dış yerleşim sorumluluklarını ilgili Shell bileşenlerine bırakmalıdır.
- Görsel sunumuna ait varyasyonlar sınıf kombinasyonlarıyla yönetilmelidir.

## 9. Sürüm Geçmişi

| Version | Date | Description |
|---|---|---|
| 1.0.0 | 2026-11-10 | İlk sürüm |
