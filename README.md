# Design System — Stitch Theme

Bu döküman, Stitch tema altyapısının tasarım sistemini tanımlar. Tüm renkler, tipografi, boşluklar ve bileşen yapıları bu referans üzerinden yönetilir.

---

## 1. Renk Sistemi

> **Not:** Tüm ana renkler (`primary`, `secondary`, `body`, `light`, `dark`, `form`) tema paneli üzerinden dinamik olarak seçilir. Aşağıdaki değerler **varsayılan (default)** değerlerdir. Panel'den seçilen renk, OKLCH renk uzayına dönüştürülerek tam bir ton skalasına (`50` → `950`) otomatik olarak genişletilir.

### Renk Değişkenleri (CSS Custom Properties)

```css
:root {
  --body:      #000000;   /* Metin ve genel zemin rengi */
  --primary:   #ff5500;   /* Marka ana rengi — CTA, vurgu */
  --secondary: #303940;   /* İkincil vurgu — nav, kartlar */
  --light:     #f8fafc;   /* Açık arka planlar, section zeminleri */
  --dark:      #303940;   /* Koyu bölümler, footer */
  --form:      #e4e6eb;   /* Form alanları, input arka planı */
}
```

### Kullanım Sınıfları (Tailwind)

Her renk için `50`'den `950`'ye kadar tam bir ton skalası oluşturulur:

| Token | Tailwind Sınıfı Örnekleri | Kullanım Alanı |
|---|---|---|
| `primary` | `bg-primary-500`, `text-primary-600`, `border-primary-300` | Butonlar, linkler, ikonlar, rozet |
| `secondary` | `bg-secondary-800`, `text-secondary-200` | Navigasyon, kart başlıkları |
| `body` | `text-body-900`, `bg-body-50` | Ana içerik metni, sayfa zemini |
| `light` | `bg-light-100`, `border-light-200` | Section arkaplanları, ayırıcılar |
| `dark` | `bg-dark-900`, `text-dark-50` | Footer, dark mode bölümler |
| `form` | `bg-form-100`, `border-form-300` | Input, select, textarea zemini |

> **OKLCH Avantajı:** Panelden seçilen herhangi bir renk OKLCH uzayında hesaplanır; bu sayede otomatik üretilen tüm tonlar algısal olarak tutarlı ve erişilebilir kontrast oranlarına sahip olur.

---

## 2. Tipografi

Fontlar panel üzerinden tanımlanır. Varsayılan olarak `Inter` kullanılır. Sistemde üç font slotu bulunur:

| Slot | CSS / Tailwind | Açıklama |
|---|---|---|
| `font-sans` | `font-sans` | Ana içerik fontu (başlıklar + paragraflar) |
| `font-secondary` | `font-secondary` | Dekoratif veya ikincil başlıklar |
| `font-rtl` | `font-rtl` | RTL dil desteği (Arapça, Farsça vb.) |

### Fallback Zinciri

```
[Panel Fontu], -apple-system, BlinkMacSystemFont, "Segoe UI", Helvetica, Arial, sans-serif
```

---

## 3. Boşluk ve Layout

### Breakpoint'ler

| İsim | Genişlik | Kullanım |
|---|---|---|
| `sm` | 640px | Küçük tablet |
| `md` | 768px | Tablet |
| `lg` | 1024px | Dizüstü |
| `xl` | 1280px | Masaüstü |
| `2xl` | 1440px | Geniş ekran |

### Container

- Merkezi hizalı (`mx-auto`)
- Varsayılan yatay padding: `1rem` (tüm breakpoint'lerde)

### Grid Sistemi

12 kolonlu grid sistemi. Responsive sınıflar tüm breakpoint'lerde desteklenir:

```html
<!-- Örnek: Mobilde tam genişlik, masaüstünde 4 kolonlu grid -->
<div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">
  <div class="col-span-1">...</div>
</div>
```

Desteklenen sınıflar: `grid-cols-1` → `grid-cols-12`, `col-span-1` → `col-span-12`  
Tüm breakpoint varyantları: `sm:`, `md:`, `lg:`, `xl:`, `2xl:`

---

## 4. Border Radius

| Token | CSS Değişkeni | Kullanım |
|---|---|---|
| `rounded-custom` | `var(--radius)` | Kartlar, butonlar — panelden ayarlanır |
| `rounded-form` | `var(--form-radius)` | Input, select, textarea |
| `rounded-full` | `9999px` | Avatar, rozet, pill buton |

---

## 5. Form Bileşenleri

| Özellik | CSS Değişkeni | Tailwind |
|---|---|---|
| Yükseklik | `var(--form-height)` | `h-form` |
| Arkaplan | `--form` | `bg-form-100` |
| Border | `--form` | `border-form-300` |
| Border Radius | `--form-radius` | `rounded-form` |

---

## 6. Görsel Oranlar

Ürün görselleri için aspect ratio panelden ayarlanabilir:

```
aspect-product = 1 / [imageHeightWidthRatio]
```

Varsayılan oran: `1 / 1.5` (portrait, dikey ürün görseli)

---

## 7. Bileşen Sınıfları (Safelist)

Aşağıdaki sınıflar dinamik içerik tarafından kullanıldığından her zaman CSS çıktısına dahil edilir (purge korumalı):

**Layout:** `grid`, `flex`, `flex-wrap`, `flex-col`, `relative`, `block`, `hidden`, `inline-block`  
**Boyut:** `w-full`, `h-full`, `h-auto`, `w-{x}/{y}` (tüm kesirler, tüm breakpoint'ler)  
**Hizalama:** `mx-auto`, `items-center/start/end`, `justify-center/between/stretch`  
**Boşluk:** `px-1` → `px-10`, `gap-1` → `gap-10` (tüm breakpoint'ler)  
**Renk:** `text-primary`, `bg-primary`, `bg-red-500`, `bg-orange-500`, `bg-yellow-500`, `bg-lime-500`, `bg-green-500`, `text-red-500`, `text-green-500`  
**Bileşen:** `btn`, `modal`, `drawer`, `dropdown`, `notify`, `selection-dropdown`, `flag`  
**Diğer:** `animate-spin`, `cursor-pointer`, `object-cover`, `order-last`, `rounded-custom`, `rounded-full`, `border-custom`  
**Slider:** `swiper-*` (tüm Swiper sınıfları)

---

## 8. Panel Üzerinden Özelleştirme

`tailwind.custom.config.json` dosyası üzerinden aşağıdaki değerler panel arayüzünden tanımlanır:

| Ayar | Anahtar | Açıklama |
|---|---|---|
| Ana renk | `color.primary` | Marka rengi — buton, link, vurgu |
| İkincil renk | `color.secondary` | Nav, kart, footer rengi |
| Zemin rengi | `color.body` | Sayfa arka planı ve metin |
| Açık renk | `color.light` | Section zeminleri |
| Koyu renk | `color.dark` | Koyu bölümler |
| Form rengi | `color.form` | Input alanı arka planı |
| Ana font | `typography.font.family` | `font-sans` |
| İkincil font | `typography.secondaryFont.family` | `font-secondary` |
| RTL font | `typography.rtlFont.family` | `font-rtl` |
| Görsel oranı | `imageHeightWidthRatio` | Ürün görseli yükseklik/genişlik oranı |

---

## 9. Tipografi Eklentisi

`@tailwindcss/typography` eklentisi aktiftir. Blog yazıları, ürün açıklamaları ve uzun içerik alanlarında `prose` sınıfı kullanılabilir:

```html
<div class="prose prose-lg max-w-none">
  <!-- Zengin metin içeriği -->
</div>
```

---

## 10. Hover Davranışı

`hoverOnlyWhenSupported: true` ayarı aktiftir. Hover stilleri yalnızca pointer/mouse destekleyen cihazlarda uygulanır; dokunmatik ekranlarda gereksiz hover takılmaları yaşanmaz.

---

*Bu dosya `tailwind.config.js` baz alınarak oluşturulmuştur. Panel değişiklikleri `tailwind.custom.config.json` üzerinden bu sisteme yansır.*
