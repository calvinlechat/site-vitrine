# Medjed — site vitrine

Site statique de Medjed (Calvin Lechat, EI), publié sur https://medjed.fr avec GitHub Pages.
HTML et CSS uniquement, sans JavaScript ni dépendance externe : les polices sont dans `fonts/`.

## Pages

- `index.html` : accueil
- `boutiques-2027.html` : offre pour les boutiques en ligne (rétractation en ligne, facturation électronique 2027)
- `facturation-electronique.html` : mise en place de la facturation électronique
- `services.html`, `a-propos.html`, `mentions-legales.html`, `404.html`

## Fichiers utiles

- `style.css` : thème « papier découpé égyptien » (variables de couleur en tête de fichier)
- `og-*.png` : images d'aperçu (1200×630) quand on partage un lien
- `favicon.svg`, `favicon-48.png`, `apple-touch-icon.png` : icônes
- `robots.txt`, `sitemap.xml` : référencement
- `fonts/` : Anton et Inter (licence SIL Open Font License 1.1)

## Tester en local

`python -m http.server` à la racine, puis http://localhost:8000.
