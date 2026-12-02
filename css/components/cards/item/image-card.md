# Görsel Kartı · `image-card.css`

**Component:** `image-card`  
**Project:** Uruz - Web Design Architecture  
**Category:** Item Card  
**Author:** Uruz · Utku Ün · Kurt  
**Created:** 2026-11-10  
**Version:** 1.0.0

---

## 1. Bileşen Tanımı

`image-card`, görselleri belirlenen alan içerisinde görüntülemek ve farklı görsel sunum seçenekleriyle biçimlendirmek için oluşturulmuş bağımsız bir Item Card bileşenidir.

Temel yapısı görselin bulunduğu alanı kaplamasını ve taşan içeriğin gizlenmesini sağlar. İsteğe bağlı sınıflarla çerçeveli, arka planlı veya etkileşimli bir kutu görünümü kazanabilir.

## 2. Amaç ve Kullanım Alanları

Bileşenin temel amacı, görselleri ortak bir yapı üzerinden farklı görsel sunum biçimleriyle kullanabilmektir.

**Temel kullanım amacı:**
- Görselleri belirlenen alan içerisinde görüntülemek.
- Görsel sunumuna ait çerçeve ve arka plan seçenekleri sağlamak.
- İsteğe bağlı hover efektiyle etkileşimli görünüm oluşturmak.

**Kullanım alanları:**
- Proje ve çalışma görselleri.
- Görsel içerik kartları.
- Fotoğraf ve illüstrasyon sunumları.
- Bağlantılı veya etkileşimli görsel alanları.
- Sayfa içerisindeki görsel grupları.

## 3. Mimari Yapı ve Sorumluluklar

Bileşen, görsel alanının boyutlandırılmasını, taşan içeriğin kontrolünü ve görsel sunumuna ait biçimlendirmeleri yönetir.

### 3.1. Temel Görsel Alanı

- Genişliği ve yüksekliği bulunduğu alanı tamamen kaplayacak şekilde tanımlar.
- Minimum genişlik ve yükseklik değerlerini sıfırlar.
- Alan dışına taşan içeriği gizler.

### 3.2. Görsel Sunum Varyasyonları

- Kutu görünümü için kenarlık, iç boşluk, köşe yuvarlama ve gölge uygular.
- İsteğe bağlı arka plan rengi sağlar.
- Etkileşimli kullanımda hover durumuna ait görsel değişiklikleri uygular.

### 3.3. Görsel İçeriği

- İçerisindeki `img` elementini blok düzeyinde görüntüler.
- Görselin genişliğini ve yüksekliğini bulunduğu alanı kaplayacak şekilde ayarlar.
- `object-fit: contain` ile görselin en-boy oranını koruyarak tamamının görünmesini sağlar.

## 4. Alt Bileşenler ve Sınıf Yapısı

| CSS Class | Görevi |
|---|---|
| `.image-card` | Ana bileşen |
| `.image-box` | Çerçeveli kutu görünümünü sağlar |
| `.image-box-bg` | Kutu görünümüne arka plan rengi ekler |
| `.image-box-effect` | Hover etkileşimini etkinleştirir |
| `.image-card img` | Görsel elementinin boyutlandırılmasını ve sunumunu yönetir |

### 4.1. Temel Bileşen · Base

**Sınıf:** `.image-card`

**Görevi:** Görselin görüntüleneceği temel alanı oluşturur.

**Sorumlulukları:**
- `width: 100%` ve `height: 100%` ile bulunduğu alanı kaplar.
- `min-width: 0` ve `min-height: 0` ile minimum boyut kısıtlamalarını sıfırlar.
- `overflow: hidden` ile alan dışına taşan içeriği gizler.

### 4.2. Kutu Görünümü · Box Variant

**Sınıf:** `.image-box`

**Görevi:** Temel görsel alanına çerçeveli kutu görünümü kazandırır.

**Sorumlulukları:**
- `box-sizing: border-box` uygular.
- `10px` iç boşluk oluşturur.
- Marka rengini kullanan `1px` kenarlık ekler.
- `5px` köşe yuvarlama uygular.
- Şeffaf arka plan ve gölge tanımlar.

### 4.3. Arka Plan Varyasyonu · Background Variant

**Sınıf:** `.image-box-bg`

**Görevi:** Kutu görünümüne arka plan rengi ekler.

**Sorumlulukları:**
- `--color-image-box-bg` değişkenini arka plan rengi olarak kullanır.
- `.image-box` sınıfıyla birlikte çalışır.

### 4.4. Etkileşimli Kutu · Effect Variant

**Sınıf:** `.image-box-effect`

**Görevi:** Kutu görünümüne hover etkileşimi ekler.

**Sorumlulukları:**
- Dönüşüm ve kenarlık rengi için geçiş tanımlar.
- Hover durumunda kenarlık ve gölge rengini değiştirir.
- Kartı `2px` yukarı taşır.

Bu varyasyon `.image-box` sınıfıyla birlikte kullanılır.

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

### 5.3. Arka Planlı Kutu Görünümü

```html
<div class="image-card image-box image-box-bg">

    <img
        src="assets/images/example.jpg"
        alt="Görsel açıklaması"
    >

</div>
```

### 5.4. Etkileşimli Kutu Görünümü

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
- Görsel, bileşenin içerisinde bir `img` elementiyle tanımlanır.
- Kutu görünümü isteniyorsa `.image-box` eklenir.
- Arka plan rengi isteniyorsa `.image-box-bg`, `.image-box` ile birlikte kullanılır.
- Hover etkileşimi isteniyorsa `.image-box-effect`, `.image-box` ile birlikte kullanılır.
- Varyasyon sınıfları ihtiyaç doğrultusunda birleştirilebilir.
- Görselin açıklaması için `alt` niteliği kullanılmalıdır.

## 6. Yerleşim ve Mimari İlişki

**Yerleşim sorumluluğu:**

`image-card`, kendi görsel alanının boyutlandırılmasından ve görselin bu alan içerisindeki sunumundan sorumludur.

Ancak sayfa içerisindeki dış konumlandırma, hizalama ve içerik gruplandırmasını yönetmez. Bu sorumluluk ilgili Shell bileşenlerine bırakılır.

Bileşenin `width: 100%` ve `height: 100%` değerleri kullandığı unutulmamalıdır. Bu nedenle görsel alanının boyutları, bulunduğu dış yerleşim tarafından belirlenmelidir.

**Bağımsızlık:**

`image-card`, başka bir Card veya Shell bileşenine zorunlu bağımlılık taşımaz.

Kendi HTML yapısı ve CSS sınıflarıyla bağımsız olarak kullanılabilir.

**Birlikte kullanım:**

İhtiyaç duyulduğunda `column-shell`, `row-shell` veya diğer uygun Shell bileşenleriyle birlikte kullanılabilir.

Bu kullanım, bileşenin zorunlu bir bağımlılığı değildir. Shell bileşenleri dış yerleşimi, `image-card` ise kendi görsel alanını yönetir.

## 7. Tasarım Sistemi ve Görsel Standartlar

Bileşen, merkezi tasarım değişkenlerinden yararlanır.

| Özellik | Değer / Değişken |
|---|---|
| Kenarlık rengi | `--color-brand` |
| Hover kenarlık rengi | `--color-brand-2` |
| Kutu arka planı | `--color-image-box-bg` |

**Bileşene özgü ölçüler:**

| Özellik | Değer |
|---|---|
| Genişlik | `100%` |
| Yükseklik | `100%` |
| Minimum genişlik | `0` |
| Minimum yükseklik | `0` |
| Kutu iç boşluğu | `10px` |
| Kenarlık kalınlığı | `1px` |
| Köşe yuvarlama | `5px` |
| Kutu gölgesi | `0 3px 8px` |
| Hover hareketi | `translateY(-2px)` |
| Geçiş süresi | `0.2s` |
| Görsel yerleşimi | `object-fit: contain` |

**Görsel standartları:**

- Görsel, bulunduğu alanın genişliğini ve yüksekliğini kaplar.
- `object-fit: contain`, görselin en-boy oranını korur ve tamamının görünmesini sağlar.
- Görselin oranı ile kapsayıcı alanın oranı farklı olduğunda boş alanlar oluşabilir.
- `overflow: hidden`, kapsayıcı sınırlarının dışına taşan içeriği gizler.

## 8. Kapsam Dışı Sorumluluklar ve Tasarım İlkeleri

**Kapsam dışı sorumluluklar:**
- Sayfa genelindeki yerleşim ve konumlandırma.
- Dış içerik gruplandırması ve hizalama.
- Görsel dosyalarının yönetimi veya yüklenmesi.
- Görsel içeriklerin otomatik seçilmesi.
- Diğer bağımsız bileşenlerin yönetimi.
- Sayfa navigasyonu ve yönlendirme.

**Tasarım ilkeleri:**
- Bağımsız ve yeniden kullanılabilir olmalıdır.
- Kendi sorumluluk sınırlarını korumalıdır.
- Merkezi tasarım değişkenleriyle uyumlu olmalıdır.
- Görsel sunum varyasyonları temel yapıdan bağımsız biçimde seçilebilmelidir.
- Başka bileşenlerin varlığına zorunlu olarak bağlı olmamalıdır.
- Dış yerleşim sorumluluklarını ilgili Shell bileşenlerine bırakmalıdır.

## 9. Sürüm Geçmişi

| Version | Date | Description |
|---|---|---|
| 1.0.0 | 2026-11-10 | İlk sürüm |
