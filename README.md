# Custom WordPress / Astra Child Themes — Showcase

<p>
  <img src="https://img.shields.io/badge/WordPress-custom%20theme-21759B?style=flat-square&logo=wordpress&logoColor=white" />
  <img src="https://img.shields.io/badge/WooCommerce-custom-96588A?style=flat-square&logo=woocommerce&logoColor=white" />
  <img src="https://img.shields.io/badge/PHP-templates-777BB4?style=flat-square&logo=php&logoColor=white" />
  <img src="https://img.shields.io/badge/CSS-design%20system-1572B6?style=flat-square&logo=css3&logoColor=white" />
  <img src="https://img.shields.io/badge/JS-animations-F7DF1E?style=flat-square&logo=javascript&logoColor=black" />
</p>

Two production websites built as **custom Astra child themes** with hand-built design systems, custom page templates, bespoke WooCommerce layouts, and JS-driven animations. Frontend/WordPress engineering showcase by [Juan Perez](https://github.com/Juanllenato).

> 🔐 Showcase only — this repo documents the engineering and design with illustrative snippets. Full theme source, WordPress core, and `wp-config` are **not** published.

---

## 🌿 PrevenSalud Perú — `prevensalud.pe`

A health-startup site for a preventive-health company. Custom child theme with a green clinical-but-modern identity and GSAP-powered motion.

**Engineering:**
- **Custom page templates** built from scratch (not page-builder): home, treatments catalog, *agendamiento* (booking), "quiénes somos", privacy/terms.
- **Design-token CSS** — a single source of truth for color, typography (Inter), spacing.
- **Modular CSS architecture** — one stylesheet per page/section (`main.css`, `catalogo.css`, `agendamiento.css`, `nuestros-tratamientos.css`, …) for maintainability and per-template loading.
- **100% responsive, mobile-first**, with GSAP scroll/entrance effects and a layered hero (parallax leaf assets).

```css
:root {
  --color-primary:      #11998e;  /* health-startup green */
  --color-primary-dark: #007a6a;  /* hover state */
  --color-text-dark:    #0f172a;
  --color-text-muted:   #64748b;
  --bg-clean:           #ffffff;
}
```

---

## 💧 Grupo Alianza Vital — `grupoalianzavital.com`

A premium corporate/commerce site built on a hand-designed **"Vibrant Liquid Glass"** design system (Apple-style, glassmorphism), with a **WhatsApp-first conversion** model instead of a traditional cart.

**Engineering:**
- **Section-based modular architecture** — each section is an isolated triplet: `template-parts/section-*.php` + `assets/css/section-*.css` + `assets/js/section-*.js`. Add/remove/reorder sections without side effects.
- **Bespoke components:** floating-island header with `backdrop-filter` glass blur, liquid hero, bento specialties grid, product slider, testimonials slider, FAQ accordion, animated value bar with CSS masks, text-reveal on scroll.
- **Custom WooCommerce layer** — storefront restyled and the cart/checkout flow **replaced by a WhatsApp ordering flow** (`wa.me` deep links with prefilled messages, persistent floating CTA with pulse animation).
- **Design system in CSS variables** — navy/electric-blue palette, glass opacities, blur tokens.

```css
:root {
  --ps-color-navy:           #001A33;
  --ps-color-electric:       #0057FF;
  --ps-color-electric-light: #4D8BFF;
  --ps-color-white-80:       rgba(255, 255, 255, 0.80);
  /* floating-island header: #002FD9 @ 0.85 + backdrop-filter: blur(15px) */
}
```

---

## What this demonstrates

- Building **custom WordPress themes** (child of Astra) — PHP templates, `functions.php` enqueue pipelines, WooCommerce hooks — not just page builders.
- A **maintainable, modular front-end architecture** (per-section CSS/JS, design tokens).
- **Conversion-focused UX** tailored to the business model (WhatsApp-first sales, booking flows).
- **Performance & responsiveness** — mobile-first, scoped asset loading, accessible color contrast (AA/AAA on colored backgrounds).

## Stack

`WordPress` · `Astra (child theme)` · `PHP` · `WooCommerce` · `Custom CSS design systems` · `Vanilla JS` · `GSAP` · `Glassmorphism` · `Mobile-first responsive`

---

> *Author: Juan Perez — [github.com/Juanllenato](https://github.com/Juanllenato). Live sites: [prevensalud.pe](https://prevensalud.pe) · [grupoalianzavital.com](https://grupoalianzavital.com). Showcase only; full source kept private.*
