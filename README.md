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

## Contact and enquiry form
- Public email: nhialmabior350@gmail.com
- Phone / WhatsApp: +254 759 949 074
- The contact page uses a Netlify Forms HTML form; no custom API or database is required.
- Deploy the repository to Netlify with the repository root as the publish directory and leave the build command empty.
- After deployment, confirm the `nilevanguard-enquiry` form appears in Netlify Forms.
- Configure email notifications in the Netlify dashboard so new submissions are sent to the business email.
- Trigger a new deployment after any future changes to the form markup so Netlify can detect the form.

## Images
The website currently references Unsplash images by URL. Check current Unsplash licence terms and image availability before production launch. For reliability, download approved images and store them in `assets/images/`, then update the image paths.

## Deployment
This is a static website and can be deployed with GitHub Pages or Netlify.
