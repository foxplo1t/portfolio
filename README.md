# Giannis Intzirtzis: portfolio

**Live at [intzirtzis.com](https://intzirtzis.com)**

My personal portfolio. I'm a computer engineering student at the International Hellenic University, open to internships and jobs in software, AI, hardware and cybersecurity.

> This repository is a showcase: screenshots and an overview of how the site works. The source code is private; I'm happy to walk through it in an interview.

![The home screen: project cards floating on a live liquid surface](screenshots/home.jpg)

## The idea

The screen is a live, liquid surface, and the projects float on it like ice floes. You scroll, drag or swipe to push the current, and the cards drift past, tilt and bob. Text sits only at the edges, like a record sleeve, so the work stays in the middle.

The water reacts like water: a click drops a stone and a ring spreads out, the pointer leaves a wake, and moving cards push the water as they pass.

![A click sends a ring of waves across the surface](screenshots/waves.jpg)

## What's on it

- **Five projects:**
  - Study Quest, a study game with accounts and spaced repetition
  - CalcAI, a Claude chat inside a calculator
  - Cybersecurity, my CTF competitions and write-ups
  - Medusa SMP and WoodenToast SMP
- **Each project** opens with a camera move into its own page, with the key figure, the story, the stack and a gallery.
- **About, Contact** (a postcard with a perforated stamp) **and Legal and privacy pages.**
- **English and Greek,** switchable at any time.

![Opening a project: the card zooms in before the page appears](screenshots/opening.jpg)
![A project page](screenshots/project.jpg)
![The Contact page](screenshots/contact.jpg)
![The About page](screenshots/about.jpg)
![The same site in Greek](screenshots/greek.jpg)

## On phones

The current turns vertical. A flick moves one card, a fast flick up to three, and a tap opens the card under your finger.

![Phone views: home, a project page and Contact](screenshots/phones.jpg)

## How it's built

- **No framework, no build step.** Plain HTML, CSS and JavaScript, with Three.js for the 3D scene.
- **The liquid is my own GLSL shader,** written from scratch:
  - a seeded, domain-warped height field
  - a lighting pass that makes it look like thick, wet paint
  - a small wave simulation that the pointer, clicks and moving cards disturb
- **Performance:**
  - The 3D scene loads after the page's text has already painted.
  - Shaders compile off the main thread where the browser allows it.
  - A frame-rate governor lowers the liquid's resolution on slow GPUs.
- **Accessibility:**
  - All content is real HTML, so the 3D scene is decoration, not a requirement.
  - With reduced motion, or without WebGL, the site opens as a plain list.
  - Everything works by keyboard, and there's a pause button.
  - Lighthouse accessibility, best practices and SEO all score 100.
- **Security and privacy:**
  - a strict Content Security Policy that only allows the site's own files
  - no inline scripts
  - anti-framing headers
  - HTTPS only
  - self-hosted fonts, so the site loads nothing from third parties
  - no cookies, analytics or tracking
- **Hosting:** a Plesk server, shared with Study Quest, which lives at [/study](https://intzirtzis.com/study/).

## Contact

- Through the [Contact page](https://intzirtzis.com/#contact)
- [LinkedIn](https://www.linkedin.com/in/giannis-intzirtzis/)

---

© 2026 Giannis Intzirtzis. All rights reserved. The design, code and text of the site are mine. The Minecraft server pictures come from those communities' own websites. Not an official Minecraft product. Not approved by or associated with Mojang or Microsoft. No copying or reuse without written permission: see [LICENSE](LICENSE).
