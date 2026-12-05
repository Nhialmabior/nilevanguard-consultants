# NileVanguard Consultants Website

A responsive, multi-page website for NileVanguard Consultants, an IT consultancy specialising in website design and development alongside broader digital solutions and technical support.

## Design rules
- Flat colours only: no CSS gradients or gradient fills.
- Brand palette: navy `#102747`, blue `#234F78`, gold `#D6B65D`, white and light grey.
- Responsive navigation and layouts.
- SVG logo and favicon included.

## Pages
Home, About, Services, Projects, Industries, Insights and Contact.

## Run locally
From this folder, run:

```bash
python -m http.server 5500
```

Open http://localhost:5500

## Contact
- Public email: nhialmabior350@gmail.com
- Phone / WhatsApp: +254 759 949 074
- The Contact page uses direct `mailto:` and WhatsApp links. There is no enquiry form, backend, database or paid form service to configure.
- Email opens the visitor's configured email application. WhatsApp opens a chat with the business number.

## Images
Portfolio visuals now use original project assets from the East Afro Hotel, Future Forwards, EduLongView and PriorProof repositories, with direct links to selected website sections where available. The EduLongView card currently uses the project's logo mark rather than a screenshot; capture and add an authentic application screenshot before treating the portfolio visuals as complete. Review remote image hosting and optimise or store approved assets locally before launch.

## Deployment
The production site is intended for GitHub Pages at `https://nhialmabior.github.io/nilevanguard-consultants/`. This is a static website; no build command or server-side service is required. Confirm the GitHub Pages publishing source and test the published pages after merging.


## Search visibility
Each page includes canonical and social-sharing metadata. `sitemap.xml` lists the public pages and `robots.txt` points crawlers to the sitemap.
