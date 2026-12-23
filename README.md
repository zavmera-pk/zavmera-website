# ZAVMERA Store

Static site — works on GitHub Pages and Netlify. Cash on delivery, delivery included.

## GitHub Pages (primary)
Upload this folder's contents to the repo root (`index.html`, `assets/`, `.nojekyll`), then Settings > Pages > Deploy from a branch > `main` / (root).
Orders: GitHub Pages has no form backend, so checkout copies the full order details (products, total, name, mobile, city, address) to the customer's clipboard and opens Instagram DM (@zavmera.pk). The customer pastes and sends — that DM is the order. If copying fails, the details are shown in a selectable box with a copy-again button.

## Netlify (fallback)
Same files deploy to Netlify; on a `*.netlify.app` host checkout automatically switches back to Netlify Forms (form name `orders`, enable form detection; submissions in Netlify dashboard > Forms).
