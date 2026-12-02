# Tanvir Ahamed Raju — Personal Portfolio

## Files
- `index.html` — website structure and content
- `style.css` — dark theme, responsive layout, box model and hover/focus styles
- `script.js` — mobile navigation, current year and contact form submission
- `images/profile.webp` — your profile photo used in the hero section

## Run in VS Code
1. Extract `tanvir-portfolio.zip`.
2. Open the extracted `tanvir-portfolio` folder in Visual Studio Code.
3. Install the **Live Server** extension if it is not already installed.
4. Right-click `index.html` and choose **Open with Live Server**.

## Contact form setup
The form is configured for `251-35-255@diu.edu.bd` using FormSubmit's AJAX endpoint.
The first submission may trigger an activation email. Open the email from FormSubmit and
activate the form, then submit a test message again.

The form needs an internet connection. The website itself can be viewed locally without
a backend, but the external form service and Google Fonts need internet access.

## Personalize further
- Your uploaded profile photo is already added as `images/profile.webp` and displayed in the circular profile area.
- Add your own individual GitHub repository URLs to the project cards when those repositories are public.
- Verify your LinkedIn profile URL. It is currently set to `https://www.linkedin.com/in/tanvirraju/`.


## Animaster animation library
The portfolio now loads Animaster v1.2.0 from jsDelivr, plus its documented GSAP, ScrollTrigger, SplitType, Lenis and Matter.js dependencies. The `data-animate="fade-up"` attributes enable scroll reveal effects on the hero, profile, about, skill, project and contact content. Lenis smooth scrolling and Animaster effects are skipped when the visitor has enabled the operating system's reduced-motion preference.

The animation library is loaded from a CDN, so an internet connection is required for these effects. The page remains readable if the CDN is unavailable.
Official project: https://github.com/k23webagency/animations-lib
