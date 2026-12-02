# Afiş Kartı · `banner-card.css`

**Component:** `banner-card`  
**Project:** Uruz - Web Design Architecture  
**Category:** Card  
**Author:** Uruz · Utku Ün · Kurt  
**Created:** 2026-10-28  
**Version:** 1.0.0

---

## 1. Bileşen Tanımı

`banner-card`, başlık ve açıklama içeriklerini afiş düzeninde sunmak için oluşturulmuş bağımsız bir kart bileşenidir.

Başlık ve açıklama alanlarının tipografik görünümünü düzenler. İsteğe bağlı alt çizgi görünümüyle içerik bölümlerini görsel olarak birbirinden ayırabilir.

## 2. Amaç ve Kullanım Alanları

Bileşenin hangi amaçlarla ve hangi durumlarda kullanılabileceği açıklanır.

**Temel kullanım amacı:**

- Başlık ve açıklama içeriklerini belirgin bir tipografik düzende sunmak.

**Kullanım alanları:**
- Sayfa giriş başlıkları.
- İçerik bölüm başlıkları.
- Tanıtım ve açıklama alanları.
- Afiş biçiminde düzenlenen metin içerikleri.

## 3. Mimari Yapı ve Sorumluluklar

Bileşen, kendi içerisinde başlık ve açıklama alanlarının görsel biçimlendirmesini yönetir.

### 3.1. Başlık ve Açıklama Yönetimi

- Başlık metninin rengini ve tipografik özelliklerini belirler.
- Başlık için birincil ve ikincil boyut seçenekleri sunar.
- Açıklama metninin rengini ve tipografik özelliklerini belirler.
- Açıklama için birincil ve ikincil boyut seçenekleri sunar.
- Metinlerin maksimum genişliğini sınırlandırır.

### 3.2. Görsel Çerçeve Yönetimi

- Ana bileşenin dış ve iç boşluklarını sıfırlar.
- İsteğe bağlı alt çizgi görünümünü oluşturur.
- Alt çizginin rengini ve maksimum genişliğini belirler.
- Bileşenin temel yazı tipini merkezi tasarım değişkeninden alır.

## 4. Alt Bileşenler ve Sınıf Yapısı

| CSS Class | Görevi |
|---|---|
| `.banner-card` | Ana bileşen |
| `.banner-underline` | Alt çizgi varyasyonu |
| `.banner-title` | Başlık alanı |
| `.banner-soft-title` | Alternatif başlık rengi |
| `.primary-banner-title` | Birincil başlık görünümü |
| `.secondary-banner-title` | İkincil başlık görünümü |
| `.banner-description` | Açıklama alanı |
| `.primary-banner-description` | Birincil açıklama görünümü |
| `.secondary-banner-description` | İkincil açıklama görünümü |

### 4.1. Banner Title

**Görevi:** Bileşen içerisindeki başlık metnini biçimlendirmek.

**Sorumlulukları:**
- Başlık metninin maksimum genişliğini `680px` ile sınırlandırmak.
- Başlık rengini `--color-` değişkeninden almak.
- Başlık boyutunu ve ağırlığını varyasyon sınıflarıyla düzenlemek.
- Satır yüksekliği ve harf aralığını belirlemek.

### 4.2. Banner Description

**Görevi:** Bileşen içerisindeki açıklama metnini biçimlendirmek.

**Sorumlulukları:**
- Açıklama metninin maksimum genişliğini `780px` ile sınırlandırmak.
- Açıklama rengini `--color-` değişkeninden almak.
- Açıklamanın alt iç boşluğunu `20px` olarak belirlemek.
- Birincil ve ikincil tipografik görünüm seçenekleri sunmak.

### 4.3. Banner Underline

**Görevi:** Bileşenin alt kısmında dekoratif bir çizgi oluşturmak.

**Sorumlulukları:**
- `::after` sözde elementi aracılığıyla çizgi oluşturmak.
- Çizgiyi bileşenin alt kısmına konumlandırmak.
- Çizgi genişliğini en fazla `780px` ile sınırlandırmak.
- Çizgi rengini `--color-line` değişkeninden almak.

## 5. Temel Kullanım

Bileşenin HTML içerisinde bağımsız olarak nasıl oluşturulacağı gösterilir.

### 5.1. HTML Yapısı

```html
<section class="banner-card">

    <h1 class="banner-title primary-banner-title">
        Sayfa Başlığı
    </h1>

    <p class="banner-description primary-banner-description">
        Sayfa veya bölüm hakkında açıklayıcı metin.
    </p>

</section>
```

Alt çizgi varyasyonu için:

```html
<section class="banner-card banner-underline">

    <h1 class="banner-title secondary-banner-title">
        Bölüm Başlığı
    </h1>

    <p class="banner-description secondary-banner-description">
        Bölüm hakkında açıklayıcı metin.
    </p>

</section>
```

### 5.2. Kullanım Kuralları

- Ana bileşen `.banner-card` sınıfıyla oluşturulur.
- Başlık alanında `.banner-title` kullanılır.
- Açıklama alanında `.banner-description` kullanılır.
- Başlık ve açıklama varyasyonları ilgili sınıflarla belirlenir.
- `.banner-soft-title`, başlıkla birlikte alternatif renk görünümü için kullanılabilir.
- `.banner-underline`, ana bileşene eklenerek alt çizgi görünümünü etkinleştirir.
- Başlık ve açıklama alanlarının birlikte kullanılması zorunlu değildir.

## 6. Yerleşim ve Mimari İlişki

Bileşenin sayfa içerisindeki konumlandırılması ve diğer bağımsız mimari parçalarla ilişkisi açıklanır.

**Yerleşim sorumluluğu:**

`banner-card`, kendi başlık ve açıklama alanlarının görsel biçimlendirmesinden sorumludur. Dış yerleşim, hizalama ve içerik gruplandırma işlemleri ilgili Shell bileşenlerine bırakılır.

**Bağımsızlık:**

`banner-card`, başka bir card veya shell bileşenine zorunlu bağımlılık taşımaz. Kendi HTML yapısıyla bağımsız olarak kullanılabilir.

**Birlikte kullanım:**

İhtiyaç duyulduğunda `column-shell` gibi Shell bileşenleriyle birlikte kullanılabilir. Shell bileşenleri dış yerleşimi düzenler; `banner-card` ise kendi görsel sorumluluğunu korur.

Bu kullanım zorunlu bir bağımlılık değildir.

## 7. Tasarım Sistemi ve Görsel Standartlar

Bileşenin kullandığı merkezi tasarım değişkenleri ve görsel özellikleri açıklanır.

| Özellik | Değer / Değişken |
|---|---|
| Başlık rengi | `--color-` |
| Alternatif başlık rengi | `--color-` |
| Açıklama rengi | `--color-` |
| Alt çizgi rengi | `--color-line` |
| Yazı tipi | `--font-family-base` |
| Birincil başlık boyutu | `--font-size-4xl` |
| İkincil başlık boyutu | `--font-size-3xl` |
| Birincil açıklama boyutu | `--font-size-lg` |
| İkincil açıklama boyutu | `--font-size-base` |
| Başlık yazı kalınlığı | `--font-weight-bold` |
| Açıklama yazı kalınlığı | `--font-weight-regular` |
| Başlık satır yüksekliği | `--line-height-heading` |
| Açıklama satır yüksekliği | `--line-height-normal` |
| Başlık harf aralığı | `--letter-spacing-tight` |
| Açıklama harf aralığı | `--letter-spacing-wide` |

**Bileşene özgü ölçüler:**

| Özellik | Değer |
|---|---:|
| Başlık maksimum genişliği | `680px` |
| Açıklama maksimum genişliği | `780px` |
| Alt çizgi maksimum genişliği | `780px` |
| Açıklama alt iç boşluğu | `20px` |
| Alt çizgi kalınlığı | `1px` |

## 8. Kapsam Dışı Sorumluluklar ve Tasarım İlkeleri

**Kapsam dışı sorumluluklar:**
- Sayfa genelindeki yerleşim ve konumlandırma.
- Dış içerik gruplandırması ve hizalama.
- Diğer bağımsız bileşenlerin yönetimi.
- Sayfa navigasyonu ve yönlendirme.

**Tasarım ilkeleri:**
- Bağımsız ve yeniden kullanılabilir olmalıdır.
- Kendi görsel sorumluluk sınırlarını korumalıdır.
- Merkezi tasarım değişkenleriyle uyumlu olmalıdır.
- Başka bileşenlerin varlığına zorunlu olarak bağlı olmamalıdır.
- Dış yerleşim sorumluluklarını ilgili Shell bileşenlerine bırakmalıdır.

## 9. Sürüm Geçmişi

| Version | Date | Description |
|---|---|---|
| 1.0.0 | 2026-11-01 | İlk sürüm |
