# Kenarlık Efekti · Border Effect

**Component:** `border-effect`  
**Project:** Uruz - Web Design Architecture  
**Category:** Effects  
**Author:** Uruz · Utku Ün · Kurt  
**Created:** 2026-12-03  
**Version:** 1.0.0

---

## 1. Bileşen Tanımı

`border-effect`, bir HTML elementinin kenarlık rengini hover durumunda değiştirmek için oluşturulmuş bağımsız bir CSS efekt bileşenidir.

Kullanıcı elementin üzerine geldiğinde kenarlık rengi, tanımlanan hover rengine doğru geçiş yapar. Renk değişimi `transition` özelliğiyle yumuşatılır.

## 2. Amaç ve Kullanım Alanları

Bileşenin temel amacı, kullanıcı etkileşimine bağlı olarak kenarlık renginde görsel geri bildirim sağlamaktır.

**Temel kullanım amacı:**
- Hover durumunda kenarlık rengini değiştirmek.
- Kenarlık renk değişimini yumuşak bir geçişle gerçekleştirmek.

**Kullanım alanları:**
- Kart bileşenleri.
- Butonlar.
- Bağlantı alanları.
- Kenarlık kullanan diğer arayüz elementleri.

## 3. Mimari Yapı ve Sorumluluklar

`border-effect`, uygulandığı elementin kenarlık rengi üzerindeki hover geçişini yönetir.

### 3.1. Geçiş Efekti

- `transition` özelliğiyle kenarlık rengi değişimini düzenler.
- Geçiş süresi `0.2s` olarak belirlenmiştir.
- Geçiş zamanlaması `ease` fonksiyonuyla gerçekleştirilir.
- Geçiş yalnızca `border-color` özelliğine uygulanır.

### 3.2. Hover Efekti

- `.border-effect:hover` seçicisiyle çalışır.
- Hover durumunda `border-color` değerini `--color-border-hover` değişkenine atar.
- Kullanıcı elementin üzerinden ayrıldığında kenarlık rengi önceki CSS değerine geri döner.

## 4. Alt Bileşenler ve Sınıf Yapısı

Bileşen, tek bir ana sınıftan ve bu sınıfın hover durumunu tanımlayan bir seçiciden oluşur.

| CSS Class / Selector | Görevi |
|---|---|
| `.border-effect` | Efektin uygulandığı ana sınıf |
| `.border-effect:hover` | Hover durumundaki kenarlık rengini tanımlar |

### 4.1. Border Effect

**Görevi:** Uygulandığı elementte kenarlık rengi geçişini etkinleştirmek.

**Sorumlulukları:**
- Kenarlık rengi geçişini tanımlamak.
- Geçiş süresini ve zamanlama fonksiyonunu belirlemek.
- Hover durumunda kenarlık rengini değiştirmek.

## 5. Temel Kullanım

### 5.1. HTML Yapısı

```html
<div class="border-effect">
    Element İçeriği
</div>
```

### 5.2. CSS Gereksinimi

Bileşen kendi başına kenarlık oluşturmaz. Uygulandığı elementte başka bir CSS kuralıyla tanımlanmış bir kenarlık bulunmalıdır.

Örnek:

```css
.example-element {
    border: 1px solid var(--color-border);
}
```

### 5.3. Kullanım Kuralları

- Efektin uygulanacağı elemente `.border-effect` sınıfı eklenir.
- Kenarlık tanımı ilgili elementin kendi stilinde yapılır.
- Hover rengi `--color-border-hover` değişkeni üzerinden belirlenir.
- Kenarlık renginin geçişi bileşen tarafından yönetilir.

## 6. Yerleşim ve Mimari İlişki

**Yerleşim sorumluluğu:**

`border-effect`, sayfa yerleşimi, boyutlandırma veya element konumlandırmasıyla ilgilenmez. Yalnızca kenarlık rengi geçişini yönetir.

**Bağımsızlık:**

- Herhangi bir Card veya Shell bileşenine zorunlu bağımlılığı bulunmaz.
- Farklı HTML elementlerine uygulanabilir.
- Başka bileşenlerin HTML yapısını değiştirmesini gerektirmez.

**Birlikte kullanım:**

İhtiyaç duyulduğunda Card, Button veya diğer kenarlık kullanan elementlerle birlikte kullanılabilir.

Bu kullanım, efekt bileşeninin ilgili bileşenlere bağımlı olduğu anlamına gelmez.

## 7. Tasarım Sistemi ve Görsel Standartlar

Bileşen, merkezi tasarım sistemindeki renk değişkenlerinden yararlanır.

| Özellik | Değer / Değişken |
|---|---|
| Kenarlık rengi | Uygulandığı elementin mevcut `border-color` değeri |
| Hover kenarlık rengi | `--color-border-hover` |
| Geçiş özelliği | `border-color` |
| Geçiş süresi | `0.2s` |
| Zamanlama fonksiyonu | `ease` |

## 8. Kapsam Dışı Sorumluluklar ve Tasarım İlkeleri

**Kapsam dışı sorumluluklar:**
- Kenarlık oluşturmak veya kenarlık kalınlığını belirlemek.
- Elementin boyutlarını ve konumunu düzenlemek.
- Arka plan rengini değiştirmek.
- Elementin içerik yapısını yönetmek.
- Sayfa yerleşimini ve hizalamayı yönetmek.
- Hover dışında farklı etkileşim durumları oluşturmak.

**Tasarım ilkeleri:**
- Bağımsız ve yeniden kullanılabilir olmalıdır.
- Yalnızca tanımlanan efekt sorumluluğunu üstlenmelidir.
- Merkezi tasarım değişkenleriyle uyumlu olmalıdır.
- Başka bileşenlerin varlığına zorunlu olarak bağlı olmamalıdır.
- Mevcut bileşenlerin görsel özelliklerini gereksiz yere değiştirmemelidir.

## 9. Sürüm Geçmişi

| Version | Date | Description |
|---|---|---|
| 1.0.0 | 2026-12-03 | İlk sürüm |
