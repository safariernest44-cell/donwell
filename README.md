# Donwell Cleaning — website

One page (`index.html`) plus its photos in `images/`. No build step.

## See it on your computer
Double-click `index.html` to open it in your browser.

## Put it online (Render, free)
1. Push this folder to a GitHub repository called `donwell`.
2. In Render: **New → Blueprint** → pick the `donwell` repository. Render reads `render.yaml`.
3. After a minute the site is live at `https://donwell.onrender.com` (or similar).

## Updating the live site
Change the files, commit and push to GitHub. Render republishes automatically.

## Contact form
Until Formspree is set up, the form opens the visitor's email app with the enquiry addressed to
donwellcleaningcom@gmail.com. To send directly instead, create a form at formspree.io and paste its
address into `FORMSPREE_URL` near the bottom of `index.html`.

## Own web address
Buy a domain (e.g. donwellcleaning.co.uk), then in Render → the site → **Settings → Custom Domains**
add it and copy the DNS records Render shows into your domain provider.
