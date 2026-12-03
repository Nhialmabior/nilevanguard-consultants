# NileVanguard Consultants Website

A responsive, multi-page website for NileVanguard, a founder-led digital venture by Nhial Mabior Garang.

## Design rules
- Flat colours only: no CSS gradients or gradient fills.
- Brand palette: navy `#102747`, blue `#1769AA`, gold `#D6B65D`, white and light grey.
- Responsive navigation and layouts.
- SVG logo and favicon included.

## Pages
Home, About (including the founder story), Services, Projects, Industries, Insights and Contact.

## Run locally
From this folder, run:

```bash
python -m http.server 5500
```

Open http://localhost:5500

## Contact configuration
Edit `js/config.js` and add the founder-approved public email and WhatsApp number. Do not publish personal contact details without explicit confirmation.
The current enquiry form prepares an email using the visitor's email application. It is not a hosted form backend. Contact recipient details remain blank until confirmed.
Do not publish placeholder or invented contact details.

## Images
The website currently references Unsplash images by URL. Check current Unsplash licence terms and image availability before production launch. For reliability, download approved images and store them in `assets/images/`, then update the image paths.

## Deployment
This is a static website and can be deployed with GitHub Pages or Netlify.
