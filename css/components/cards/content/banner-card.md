# Afiş Kartı · `banner-card.css`

## 1. Bileşen Tanımı

`banner-card`, içerikleri görsel ve yapısal açıdan düzenleyen, kendi boyutlandırma, boşluk ve tipografi özelliklerini yöneten bir içerik bileşenidir.

Başlık, açıklama ve dekoratif alt çizgi gibi alt bileşenleri barındırabilir.

## 2. Sorumluluklar

`banner-card` aşağıdaki görsel ve yapısal özelliklerden sorumludur:

### 2.1. Boyutlandırma
- Genişlik ve yükseklik.
- Minimum ve maksimum boyutlar.
- Kutu boyutlandırma davranışı.

### 2.2. Boşluk Yönetimi
- İç boşluklar (`padding`).
- Dış boşluklar (`margin`).

### 2.3. Tipografi Yönetimi
- Yazı tipi ailesi (`font-family`).
- Yazı rengi (`color`).
- Yazı boyutu (`font-size`).
- Yazı kalınlığı (`font-weight`).
- Harf aralığı (`letter-spacing`).
- Satır yüksekliği (`line-height`).

## 3. Alt Bileşenler

`banner-card` aşağıdaki alt bileşenleri destekler:

### 3.1. Banner Title
Kartın ana başlığını temsil eder.

Sorumlulukları:
- Başlık metninin görsel hiyerarşisi.
- Başlık tipografisi.
- Başlık metninin biçimlendirilmesi.

### 3.2. Banner Description
Kartın açıklama veya bilgilendirme metnini temsil eder.

Sorumlulukları:
- Açıklama metninin tipografisi.
- Metin okunabilirliği.
- Başlık ile açıklama arasındaki görsel hiyerarşi.

### 3.3. Banner Underline
Kartın alt çizgi dekorasyonunu temsil eder.

Sorumlulukları:
- Kartın alt bölümünde görsel ayraç oluşturmak.
- Kartın görsel bütünlüğünü desteklemek.
- İçerik grupları arasında görsel vurgu sağlamak.

## 4. İsimlendirme Standardı

Bileşen ve alt bileşenlerinde aşağıdaki CSS sınıf isimleri kullanılır:

| Sınıf | Açıklama |
|---|---|
| `.banner-card` | Ana kart bileşeni |
| `.banner-title` | Başlık bileşeni |
| `.banner-description` | Açıklama bileşeni |
| `.banner-underline` | Alt çizgi dekorasyonu |

Görsel varyasyonlar için aşağıdaki yardımcı sınıflar kullanılır:

| Sınıf | Açıklama |
|---|---|
| `.primary-banner-title` | Birincil başlık görünümü |
| `.secondary-banner-title` | İkincil başlık görünümü |
| `.primary-banner-description` | Birincil açıklama görünümü |
| `.secondary-banner-description` | İkincil açıklama görünümü |
| `.banner-soft-title` | Başlık içerisinde ikincil görsel vurgu |

## 5. Kullanım Standardı

- `banner-card`, sayfa içerisinde bağımsız bir içerik bloğu oluşturmak için kullanılır.
- Başlık ve açıklama bileşenleri ihtiyaca göre birlikte veya ayrı kullanılabilir.
- **Alt çizgi dekorasyonu isteğe bağlıdır.**

Örnek kullanım:

```html
<section class="banner-card banner-underline">

    <h1 class="banner-title primary-banner-title">
        Başlık
    </h1>

    <p class="banner-description primary-banner-description">
        Açıklama metni.
    </p>

</section>
```

## 6. Tasarım İlkeleri

- Kart kendi görsel sunumundan sorumludur.
- İçerik hiyerarşisi başlık ve açıklama bileşenleriyle sağlanır.
- Alt çizgi dekoratif bir özelliktir ve içerik düzenini etkilememelidir.
- Tipografik özellikler merkezi tasarım değişkenleriyle uyumlu olmalıdır.
- Duyarlı tasarım kuralları kartın kullanılacağı ekran boyutlarına göre uygulanmalıdır.
- **Kart, dış yerleşim ve konumlandırma sorumluluklarını shell bileşenlerine bırakmalıdır.**

## 7. Kapsam Dışı Sorumluluklar

`banner-card` aşağıdaki işlemlerden sorumlu değildir:

- Sayfa genelindeki yerleşim düzeni.
- İçeriklerin yatay veya dikey hizalanması.
- Grid ve Flexbox tabanlı dış yerleşim mimarisi.
- Sayfa genelindeki responsive yerleşim kararları.
- İçerik verilerinin yönetimi.
- Sayfa navigasyonu ve yönlendirme işlemleri.

Bu sorumluluklar ilgili shell, sayfa veya işlevsel bileşenler tarafından yönetilir.
