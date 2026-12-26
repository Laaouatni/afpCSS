# AFP Patronato San Vincenzo — Website Recreation
![Repository views](https://visitor-badge.laobi.icu/badge?page_id=Laaouatni/afpCSS)

This repository contains a personal front-end recreation of the AFP Patronato San Vincenzo website, built from scratch with HTML, CSS and a small amount of JavaScript. It is a historical learning project, not the institution's official website or a current source of school information.

[laaouatni.github.io/afpCSS](https://laaouatni.github.io/afpCSS)

The original page is written in Italian and presents the school's locations, courses and services. The archived screenshots below document the layout and interactions as they appeared during development; the deployed link has not been checked for current availability.

## NavBar

### Grid Navbar and responsive image
![afp patronato san vincenzo](https://user-images.githubusercontent.com/87947051/145719211-ec54a503-c356-4867-ba3b-d0b8f33357c8.png)

### Hover Effect in Nav Links
![afp patronato san vincenzo](https://user-images.githubusercontent.com/87947051/145719264-7970aca4-8cd6-41c2-82e5-857a80465722.png)

### onClick of NavLinks, automatically you are redirected to the desired section
![afp patronato san vincenzo](https://user-images.githubusercontent.com/87947051/145719292-ebf39932-816e-493e-ba2d-2719c4416663.png)

### Menu Button on mobile devices
<div style="display:flex;">
<img style="width: 49%;" src="https://user-images.githubusercontent.com/87947051/145721271-9bf0a440-5117-495d-a275-dd940055ea35.png">
<img style="width: 49%;" src="https://user-images.githubusercontent.com/87947051/145721274-eff463e9-a50f-47c7-93c4-64bc52ef9f58.png">
</div>


## Cards

### column card layout
![afp patronato san vincenzo](https://user-images.githubusercontent.com/87947051/145719558-7ac4b705-c7b3-48ba-b6d6-811702201fea.png)

### blur effect on hover (Cards)
![afp patronato san vincenzo](https://user-images.githubusercontent.com/87947051/145719449-cdbe9cb3-a010-47b4-b2e9-937937de02c6.png)

### responsive! so it work very well also in mobile
![afp patronato san vincenzo](https://user-images.githubusercontent.com/87947051/145719593-3116829a-7046-4ea2-b4bf-b14fb32477e8.png)
![afp patronato san vincenzo](https://user-images.githubusercontent.com/87947051/145721439-161c9a95-22ff-4f69-bee9-34b421d8c5e6.png)


### there is three options. (onclick of NAME_CITY link)
<div style="display:flex;">
<img style="width: 30%;" src="https://user-images.githubusercontent.com/87947051/145719683-b51016c4-7ce9-437c-a976-513454ed96d3.png">
<img style="width: 30%;" src="https://user-images.githubusercontent.com/87947051/145719687-3f75890d-6c21-43dc-90da-7efb5b94a5c9.png">
<img style="width: 30%;" src="https://user-images.githubusercontent.com/87947051/145719968-caec1971-ab61-401e-947a-f59dba959e21.png">
</div>

### another cards:

#### — section: "servizi per le aziende"
<div style="display:flex;">
  <span>hover</span>
  <img style="width: 40%;" src="https://user-images.githubusercontent.com/87947051/145720146-fb4168b1-50fe-4014-891b-4eea99dd9e5a.png">
<span> normal</span>
  <img style="width: 40%;" src="https://user-images.githubusercontent.com/87947051/145720080-e2bbf705-53b8-4428-aa12-3de1d9162abc.png">
</div>

#### — section: contattaci
##### hover
![afp patronato san vincenzo](https://user-images.githubusercontent.com/87947051/145721183-f8aeea09-3741-4f36-8bc1-29b78efd1a5e.png)

![](https://visitor-badge.glitch.me/badge?page_id=afPCSS)

## What the page contains

- **Responsive navigation:** links jump to the Open Day banner, school history, courses, services, contact section and location information. On narrow screens, a checkbox-driven CSS menu replaces the full navigation row.
- **School history and Open Day:** an introductory banner image and a short history section with decorative image animation.
- **Courses by location:** radio controls switch among three course grids for Bergamo, Clusone and Endine. JavaScript in `index.js` toggles the `on`/`off` classes; CSS animates the newly shown grid.
- **Services for businesses:** cards describe internships, company training, the Fab-Lab and apprenticeship-related services, with hover effects.
- **Contact and location information:** an embedded Google map, a contact-form mockup and information cards for the three locations, including mail links.
- **Responsive styling:** CSS media queries adjust the navigation, course grids, service cards, history section and contact layout for different screen widths.

The colors and typography are defined in CSS custom properties and external Poppins font stylesheets. Most icons are inline SVG; the logo and hero/history images are local assets.

## How it is built

- `index.html` holds all page content and the three location-specific course sections.
- `index.css` contains the visual design, animations, hover behavior and responsive breakpoints.
- `index.js` exposes `radioCheck()` to show the course grid matching the selected location.
- `afp0.png`, `afp1.jpg` and `afp2.png` are the local logo and page imagery.

There is no framework, build system, package manifest, server-side code or data layer.

## What is not implemented

- The contact form has no `action`, `method`, named fields or backend integration, so it does not deliver messages.
- The “VEDI TUTTI I CORSI” link points to a placeholder URL (`http://`).
- The Open Day banner's title suggests more detail, but the image itself is not wired to an interaction.
- Course and contact information is static content from the original mockup; it should not be treated as up to date.
- External Google Fonts and the embedded Google Map require network access.

## Run locally

Open `index.html` in a browser, or serve this directory with a static web server:

```bash
python3 -m http.server 8000
```

Then open [http://localhost:8000](http://localhost:8000). The page has no build or test commands.

## Commit history

The project began on November 17, 2021, with the HTML, CSS and JavaScript files created separately. The commits over the following days show the site taking shape in groups:

1. **Initial page and styling (November 17–18):** Established the page structure, navigation and visual system, then started documenting the layout.
2. **Content sections and responsive interactions (November 18–22):** Expanded the school-history, course, services and contact sections; added location selection, menu behavior, hover states and responsive layouts. The work is primarily iterative HTML/CSS refinement, with JavaScript only for switching the course grids.
3. **Final content and release marker (December 5):** Updated the page content and tagged the repository at `v1`.
4. **Documentation updates (December 12, 2021–May 29, 2022):** README-only commits preserved screenshots and the hosted-page reference.

The history captures a substantial single-page recreation and a series of visual refinements, rather than a maintained production site.

## License

This repository includes no `LICENSE` file, so no open-source license is specified.


