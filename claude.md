# Web Project Specifications: PHU "RAD-CARS" Radosław Glin
**Role:** Senior Software Engineer / Full-Stack Architect
**Target Stack:** Modern Node.js Ecosystem & High-Performance Frontend

---

## 1. Technical Stack & Architecture (Software Engineer's Recommendation)

### Frontend Layer
* **Framework:** **Astro 4+** — ideal for a marketing landing page, zero JS by default, perfect 100/100 Lighthouse score.
* **Styling:** **Tailwind CSS v4** with custom CSS properties for the RC theme.
* **Animations:** CSS-based scroll-reveal via IntersectionObserver (no external library needed).

### Backend & API Layer
* **Runtime:** **Node.js LTS** with TypeScript.
* **Form Handling:** Lightweight **Hono** or **Fastify** endpoint for the contact form API.

### Deployment & DevOps
* **Hosting:** **Vercel** or **Netlify** (global Edge CDN, automatic HTTPS).
* **Media:** WebP/AVIF image formats for optimal load times.

---

## 2. General Business Information

* **Company Name:** PHU "RAD-CARS" Radosław Glin
* **Industry:** Automotive Electromechanics (Elektromechanika samochodowa)
* **Address:** ul. Młodości 49, 42-215 Częstochowa
* **Phone:** +48 34 372 05 80
* **Opening Hours:**
  * Monday–Friday: 08:00–18:00
  * Saturday: 08:00–15:00
  * Sunday: Closed
* **Operating since:** 2003
* **Customer Rating:** 4.9/5 (Google Maps)

---

## 3. Brand & Visual Identity

The visual language communicates technical expertise, approachability, and 20+ years of local presence — a neighbourhood specialist with professional-grade tools.

* **Color Palette:**
    * **Dominant Background:** Deep navy-black (`#0d1117`, `#161b22`) — precise, technical, premium workshop atmosphere.
    * **Accent Color:** Warm orange (`#f97316`) — inspired by amber dashboard indicators and safety signage; energetic and trustworthy.
    * **Complementary Color:** Light gray-blue (`#e6edf3`, `#c9d1d9`) for body text; muted gray (`#8b949e`) for secondary info.
* **Typography:**
    * **Headings:** *Bebas Neue* — tall, bold, industrial numerals. Great for large section numbers and service names.
    * **Sub-headings / UI:** *Poppins* — clean geometric, approachable yet modern.
    * **Body:** *Inter* — maximum readability at small sizes.
* **Design Differentiator vs. APE site:** Where APE uses a dramatic full-screen overlay hero, RAD-CARS uses a split-screen approach — one half dark content, one half workshop photography. This creates a more modern, editorial feel.

---

## 4. Site Map & Information Architecture

### Main Page (One-Page, smooth-scroll anchors)

#### 1. Hero — Split Screen
* **Layout:** Left 55% dark panel with text + diagonal clip-path edge; Right 45% full-bleed workshop photo.
* **Left panel content:** Eyebrow tag, large *Bebas Neue* heading "RAD-CARS / Radosław Glin", subtitle, two CTA buttons, mini stats row.
* **Right panel content:** Workshop image + floating glass-morphism badge showing Google rating (4.9★, 50+ recenzji).
* **Mobile:** Right panel collapses; only dark text panel shown full-width.

#### 2. Process — "Jak działamy" *(Differentiator — not present on APE site)*
* **4-step horizontal flow:** Umów wizytę → Diagnoza pojazdu → Naprawa → Odbiór auta.
* Each step: ghost number in background, icon, title, short description.
* Connecting arrow elements between steps.
* Mobile: steps stack vertically in a compact row layout.

#### 3. About Us
* **Reversed vs. APE:** Stats grid on the LEFT, text copy on the RIGHT.
* Left: 2×2 grid of large stat cards (10+ lat, 4.9★, 2003, Pn–Sb) + address highlight card.
* Right: trust copy, bullet list of USPs, direct CTA button.

#### 4. Services
* **6 services as a 2-column numbered list** — NOT card grid (unlike APE).
* Each row: ghost number (top-right), orange icon, title, description.
* Hover effect: orange left-border slide-in + subtle background tint.
* Services: Diagnostyka elektryczna i komputerowa, Naprawa silnika i skrzyni biegów, Układ hamulcowy, Zawieszenie i układ kierowniczy, Klimatyzacja, Przeglądy i konserwacja.

#### 5. Contact & Location
* **Full-width Google Maps embed** at the top of the section (height 400px, dark-tinted filter).
* Below: 3-column grid — Address (with Maps link), Phone + Hours, Quick Inquiry Form.
* Form contained in a bordered card panel for visual separation.

---

## 5. Technical Specifications & UX/UI Requirements

1. **Mobile-First Design:** Split-screen hero collapses to single dark panel; process steps stack vertically; services grid becomes 1 column; contact grid becomes 1 column.
2. **Performance:** WebP/AVIF assets, lazy-loaded map iframe, Astro zero-JS default.
3. **Local SEO:** Content targets *"mechanik Częstochowa"*, *"elektromechanika samochodowa Częstochowa"*, *"serwis samochodowy ul. Młodości Częstochowa"*, *"naprawa samochodów Częstochowa"*.
4. **Accessibility:** Semantic HTML5, ARIA labels on all interactive elements, 4.5:1+ contrast ratio.
5. **Click-to-Call:** `<a href="tel:+48343720580">` on all phone number occurrences for instant mobile dialing.
