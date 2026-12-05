# smart-home-solutions

<img width="727" alt="SmartHome home page: hero with the headline “Come home. The house already knows.”" src="./docs/screenshot.webp">

# Home Automation Website

A sample website for a luxury residential home automation studio. Dark-first, minimal design, bilingual (Spanish by default, English via the ES / EN switch).

> This is a demo site. The contact form does not send anything: on submit it shows a notice instead.

Live: [smart-home-solutions.evelynr.dev](https://smart-home-solutions.evelynr.dev)

## Pages

- **Home** (`index.html`): hero with an interactive light dimmer, the six services, and a call to action.
- **What is** (`theme.html`): home automation told through three moments of the day, each linking to its service.
- **Services** (`services.html`): the six services, each row linking to its own page.
- **Service pages**: `automatizacion.html`, `seguridad.html`, `energia.html`, `iluminacion.html`, `voz.html`, `clima.html`. Each has a photo hero, a scroll story, links to the other services, what's included, and an FAQ.
- **Contact** (`contact.html`): demo form (visible at first glance), contact details, and key figures.

## Structure

```
css/styles.css    design tokens and site-wide styles
css/service.css   service page styles
css/motion.css    intro and scroll animations
js/i18n.js        ES / EN strings (every visible string has a data-i18n key)
js/motion.js      reveals, dimmer, count-up, services submenu
js/service.js     scroll story on service pages
img/              WebP images
```

CSS and JS links carry a `?v=` version query for cache busting; bump it when those files change.

## Technologies

- HTML5 and CSS3, no build step
- Bootstrap 5.0 and Bootstrap Icons
- Vanilla JavaScript

## Run locally

Open `index.html` in a browser, or serve the folder:

```
python3 -m http.server
```

Deployed with GitHub Pages from `main`.
