# Create with Shubham — Website Files

## Structure
```
index.html      Main page (all sections: home, about, services, process, pricing, testimonials, FAQ, contact)
css/style.css   All styles
js/script.js    Nav toggle, scroll reveal, FAQ accordion, project filter, contact form handler
```

## What's already working
- Fully responsive (mobile menu, stacked grids under 900px/600px)
- Smooth-scroll nav, scroll-reveal animations, FAQ accordion
- Contact form: opens the visitor's email client pre-filled with their details (no backend needed)
- WhatsApp link wired to +91 72030 47506

## Before you publish
1. **Profile photo** — the About section currently shows a "[PROFILE PHOTO]" placeholder box (`.portrait` in the HTML). Replace it with an `<img>` tag pointing to your photo.
2. **Social links** — the footer's Instagram/LinkedIn icons (`IG`, `in`, `+`) point to `#`. Add your real profile URLs.
3. **Contact form storage** — right now, submitting the form only opens the user's email app (via `mailto:`). It doesn't save submissions anywhere. If you want entries stored online, connect a form service like Formspree, Web3Forms, or a small backend.
4. **Portfolio** — there's portfolio/project CSS in style.css (`.portfolio`, `.project`, `.filters`) but no portfolio section is currently in index.html or the nav. Add one whenever you have sample work to show — the styling is ready and waiting.

## How to publish
Upload all three files/folders (keeping the same folder structure) to any static host:
- **Netlify / Vercel**: drag-and-drop the `website` folder
- **GitHub Pages**: push to a repo, enable Pages on the main branch
- Any regular web hosting via FTP works too — just keep `css/` and `js/` as subfolders next to `index.html`
