# NileVanguard Consultants Website

A responsive, multi-page website for NileVanguard Consultants, an IT consultancy specialising in website design and development alongside broader digital solutions and technical support.

## Design rules
- Flat colours only: no CSS gradients or gradient fills.
- Brand palette: navy `#102747`, blue `#1769AA`, gold `#D6B65D`, white and light grey.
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
The website currently references Unsplash images by URL. Check current Unsplash licence terms and image availability before production launch. For reliability, download approved images and store them in `assets/images/`, then update the image paths.

## Deployment
This is a static website and can be deployed with GitHub Pages. No build command or server-side service is required.
