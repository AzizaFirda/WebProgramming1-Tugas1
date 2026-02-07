# LUXORA - Premium E-Commerce Website

![LUXORA Preview](assets/pict1.png)

---
![LUXORA Preview](assets/pict2.png)

## 📋 Deskripsi

LUXORA adalah website e-commerce premium yang menampilkan desain modern, elegan, dan profesional. Website ini dibangun dengan HTML5, CSS3, dan JavaScript vanilla untuk memberikan pengalaman berbelanja yang mewah dan sophisticated.

## ✨ Fitur Utama

### 🎨 Desain & Tampilan
- **Modern Dark Theme** - Desain gelap yang elegan dengan aksen emas (gold)
- **Responsive Design** - Tampilan optimal di desktop, tablet, dan mobile
- **Smooth Animations** - Animasi halus dan micro-interactions yang meningkatkan user experience
- **Premium Typography** - Kombinasi font Playfair Display (serif) dan Urbanist (sans-serif)

### 🧭 Navigasi
- **Fixed Navbar** - Menu navigasi yang tetap di atas saat scroll
- **Smooth Scrolling** - Navigasi halus antar section
- **Icon-based Actions** - Search, account, dan shopping cart icons
- **Cart Badge** - Penanda jumlah item di keranjang

### 🏠 Section Website

1. **Hero Section**
   - Layout grid 2 kolom dengan content dan featured image
   - Call-to-action buttons (Shop Collection & Explore More)
   - Floating badge dengan discount indicator
   - Gradient overlay dan hover effects

2. **Stats Section**
   - Display statistik perusahaan (10K+ Customers, 500+ Products, dll)
   - Grid layout dengan animasi fade-in
   - Visual yang menarik untuk membangun trust

3. **Featured Products**
   - Grid showcase untuk 3 produk unggulan
   - Product cards dengan:
     - High-quality product images
     - Category labels
     - Product name & description
     - Pricing
     - Add to Cart button dengan animation
   - Hover effects untuk meningkatkan interaktivitas

4. **Footer**
   - 4-column layout dengan informasi lengkap
   - Social media links
   - Quick links untuk navigasi
   - Copyright information

## 🎯 Struktur Layout

```
├── Navbar (Fixed)
│   ├── Logo (LUXORA)
│   ├── Navigation Menu (Home, Shop, Collections, About, Contact)
│   └── Action Icons (Search, Account, Cart)
│
├── Hero Section
│   ├── Content Area (Left)
│   │   ├── Subtitle
│   │   ├── Main Title
│   │   ├── Description
│   │   └── CTA Buttons
│   └── Image Area (Right)
│       ├── Featured Product Image
│       └── Floating Discount Badge
│
├── Stats Section
│   └── 4 Stat Items (Grid)
│
├── Featured Products Section
│   ├── Section Header
│   └── Product Grid (3 Cards)
│       ├── Product Card 1
│       ├── Product Card 2
│       └── Product Card 3
│
└── Footer
    ├── About Column
    ├── Shop Links
    ├── Company Links
    └── Support Links
```

## 🎨 Color Palette

| Color Name | Hex Code | Usage |
|------------|----------|-------|
| Primary Gold | `#D4AF37` | Accents, highlights, CTAs |
| Accent Bronze | `#CD7F32` | Secondary accents, gradients |
| Dark Background | `#0A0A0A` | Main background |
| Off White | `#F8F6F3` | Alternative backgrounds |
| Text Light | `#E8E8E8` | Primary text color |
| Text Dark | `#1A1A1A` | Dark text when needed |

## 🔤 Typography

- **Display Font**: Playfair Display (Headers, Titles)
  - Weights: 400, 700, 900
  - Usage: Logo, hero title, product names, section titles
  
- **Body Font**: Urbanist (Body text, UI elements)
  - Weights: 300, 400, 600, 700
  - Usage: Navigation, descriptions, buttons, general content

## 🎭 Animasi & Interaksi

### Entrance Animations
- `slideDown` - Navbar entrance
- `fadeInUp` - Content sections
- `fadeInRight` - Hero image
- `float` - Floating badge

### Hover Effects
- Navbar links dengan underline animation
- Product cards dengan lift & shadow effect
- Images dengan scale transform
- Buttons dengan gradient sweep & lift

### Interactive Elements
- Smooth scroll navigation
- Add to cart dengan status feedback
- Navbar background change on scroll
- Icon hover states

## 📱 Responsive Breakpoints

- **Desktop**: > 1024px (Full layout)
- **Tablet**: 768px - 1024px (2-column grids)
- **Mobile**: < 768px (Single column, stacked layout)

## 🛠️ Teknologi yang Digunakan

- **HTML5** - Struktur semantik
- **CSS3** - Styling, animations, grid, flexbox
- **JavaScript (Vanilla)** - Interactivity, smooth scrolling
- **Google Fonts** - Typography (Playfair Display & Urbanist)
- **Unsplash Images** - High-quality product imagery

## 🚀 Cara Menggunakan

1. **Clone atau Download Repository**
   ```bash
   git clone [repository-url]
   ```

2. **Buka File**
   - Cukup buka file `index.html` di browser modern
   - Tidak memerlukan build process atau dependencies

3. **Customization**
   - Edit CSS variables di bagian `:root` untuk mengubah color scheme
   - Ganti images dengan produk Anda sendiri
   - Modify content di HTML sesuai kebutuhan

## 🎯 Best Practices yang Diimplementasikan

✅ **Semantic HTML** - Penggunaan tag HTML yang tepat  
✅ **CSS Variables** - Konsistensi warna dan easy maintenance  
✅ **Accessible** - Aria labels dan semantic structure  
✅ **Performance** - Optimized animations dengan CSS  
✅ **Mobile-First** - Responsive di semua devices  
✅ **Clean Code** - Well-organized dan commented  
✅ **Modern CSS** - Grid, Flexbox, Custom Properties  

## 🎨 Design Highlights

- **Premium Aesthetic** - Dark luxury theme dengan gold accents
- **Visual Hierarchy** - Clear typography scale dan spacing
- **Consistency** - Cohesive design system throughout
- **Attention to Detail** - Refined animations dan interactions
- **Professional Quality** - Production-ready code
