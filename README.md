# 🛍️ RTL Fashion Store – Responsive E-Commerce Website

A modern and fully responsive **RTL (Right-to-Left)** e-commerce website template designed for Persian / Arabic online stores.  
Built using **HTML, CSS, Bootstrap 5, jQuery, and Owl Carousel**, this template provides a clean UI with sliders, product sections, categories, testimonials, blog showcase, accessories carousel, and more.

---

## ✨ Features

- 🌐 Full RTL support  
- 📱 100% responsive layout  
- 🎞️ Hero slider (Bootstrap Carousel)  
- 🛒 Product cards with hover actions  
- 🧩 Multi-image product sliders  
- 🧵 Fashion category banners  
- ⏳ Countdown event carousel for collections  
- 🎠 Accessories & Blog carousels (Owl Carousel)  
- ⭐ Customer testimonials  
- 📰 Latest blog posts slider  
- 🎁 Seasonal collections  
- 🎨 Custom Persian font (Vazirmatn)  
- ⚡ Smooth hover & animation effects  

---

## 🧰 Technologies Used

- **HTML5**  
- **CSS3** (Custom styles + RTL adjustments)  
- **Bootstrap 5**  
- **JavaScript**  
- **jQuery (only for Owl Carousel)**  
- **Owl Carousel**  
- **Font Awesome Icons**

---

## 📥 Installation & Usage

Clone the repository:

```bash
git clone https://github.com/reyhaneh-hadi/ecommerce-rtl-template-frontend.git
```

> 🚀 No build tools required — it’s a static front-end template.

---

## 🗂️ Main Sections Included

### 🔝 Navbar  
Responsive navigation with offcanvas menu and icons.

### 🎞️ Header Slider  
Full-width Bootstrap slider for fashion promotions.

### 🛍️ Products Section

Includes:
- New arrivals
- Multiple product card layouts
- Hover effect: product images change opacity when hovered
- Two product cards use a built-in mini-carousel (multiple images inside a single product card)
- Price, discount badge, and wishlist icon
- Smooth hover animations

### 📦 Categories  
Four category banners (Men, Women, Shoes, Bags) with hover overlays.

### ⭐ Testimonials  
Customer reviews with images and auto-slide.

### 🎁 Collections (Countdown Carousel)  
Seasonal clothing collections displayed in a **Countdown Event Carousel** (timed carousel) to showcase limited-time promotions or seasonal events.

### 🎠 Accessories Slider  
RTL Owl Carousel showcasing featured accessories.

### 📰 Blog Section  
Carousel for latest articles with image thumbnails.

### 🧭 Footer  
Includes:
- Contact info  
- Navigation lists  
- Newsletter subscription  
- Currency & language dropdowns  

---

## 🧩 Included JavaScript (Important)

### 🎠 Owl Carousel Initialization

```javascript
$(document).ready(function () {
    $("#accesories .owl-carousel").owlCarousel({
        loop: true,
        rtl: true,
        dots: true,
        margin: 20,
        dotsEach: 2,
        responsive: {
            0: { items: 1, nav: false },
            600: { items: 2, nav: false },
            800: { items: 3, nav: true },
            1000: { items: 5, nav: true }
        }
    });
});
```

Similar initialization is used for the Blog carousel too.  
The **Collections Countdown Carousel** uses a similar Owl Carousel setup with **countdown timers** per item to indicate limited-time offers.

---

