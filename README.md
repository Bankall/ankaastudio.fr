# Ankaa Studio

Site vitrine React JavaScript pour Ankaa Studio, photographe canine basée dans la Marne,
et système de galeries clients privées (espace admin, partage par e-mail,
téléchargements, archives). Le site est construit avec Vite et servi depuis S3
derrière CloudFront ; les galeries reposent sur des Lambdas, sans serveur. Toute
l’infrastructure est décrite dans [`infra/README.md`](infra/README.md).

## Lancer le projet

```bash
npm install
npm run dev
```

Le serveur de dev ne sert que le site : `/api/*`, `/media/*`, `/instagram/*` et
`/video/*` (la vidéo de la page d’accueil) sont relayés vers
la distribution CloudFront déployée (voir `vite.config.js`). Les galeries, l’admin
et les envois de photos fonctionnent donc en local, mais sur les vraies données de
production. Pour viser une autre distribution, poser `DEV_ORIGIN` dans `.env`.

Seul l’envoi de photos échappe au proxy : le formulaire présigné part directement
vers le bucket S3, qui doit donc autoriser l’origine du serveur de dev. Le
paramètre `DevUploadOrigin` de la stack l’autorise par défaut sur
`http://localhost:5173` ; sur un autre port, poser `DEV_UPLOAD_ORIGIN` dans
`infra/.env.deploy` et redéployer (`infra/deploy.sh`).

## Vérifications

```bash
npm test       # node:test — lambda/**/*.test.mjs et src/**/*.test.js
npm run lint   # ESLint
```

## Production

```bash
npm run build
npm run preview
```

Le build de production est généré dans `dist/`.

## Structure

- `src/pages/` — pages du site vitrine (dont `pages/pricing/` pour le détail des tarifs).
- `src/components/` — blocs réutilisables.
- `src/data/` — contenus éditables (`siteData.js`).
- `src/gallery/` — galeries clients (`/gallery/:slug/:setSlug?`) et archives (`/archive/:token`).
- `src/admin/` — espace admin (`/admin/*`) : galeries, envois, sets, partage.
- `src/utils/` — client de l’API des galeries, reCAPTCHA, modèles d’e-mails de partage.
- `public/` — fichiers statiques, SEO et page de secours `404.html`.
- `lambda/` — sources des Lambdas : `gallery-api`, `gallery-processor`,
  `gallery-zipper`, `instagram-feed` (déployées par la pile) et `contact-mailer`
  (déployée à part, voir `lambda/contact-mailer/README.md`).
- `infra/` — pile CloudFormation et scripts de déploiement. `infra/build.sh`
  regroupe les Lambdas dans `build/` (ignoré par git).
- `media/` — fichiers sources servis depuis le bucket média (la vidéo d’accueil),
  ignorés par git ; publiés avec `infra/upload-video.sh`.

## Routing

Le site utilise React Router. En production, une CloudFront Function réécrit
les routes côté client (chemins sans extension) vers `/index.html` ; `/api/*` et
`/gallery/*` partent vers la Lambda `gallery-api`, qui sert les pages de galerie
avec leurs balises d’aperçu de lien.

Le fichier `public/404.html` redirige aussi les routes inconnues vers l’application
avec la route d’origine conservée dans l’URL.

## SEO

Les pages incluent des titres, descriptions, balises canoniques, données
structurées et une sitemap (`public/sitemap.xml`). Les galeries, archives, l’admin
et la page 404 sont marquées `noindex`. `BlogPage` existe mais n’est pas encore
routée.

## Déploiement

Le workflow `.github/workflows/deploy.yml` tourne à chaque push sur `master` (ou
à la main). Il lint, build et publie `dist/` sur le bucket du site, puis invalide
les documents d’entrée sur CloudFront. Il attend les secrets suivants :

- `AWS_ACCESS_KEY_ID`
- `AWS_SECRET_ACCESS_KEY`
- `S3_BUCKET_NAME`
- `CLOUDFRONT_DISTRIBUTION_ID` si CloudFront est utilisé

La région n’est pas un secret: elle est déclarée dans `AWS_REGION` au niveau du
workflow. La pile CloudFormation n’est pas déployée par CI — utilisez
`./infra/deploy.sh` depuis un poste de travail (premier déploiement et
opérations courantes : voir `infra/README.md`).

## Logo

Le logo est rendu par le composant `BrandLogo` (`src/components/BrandLogo.jsx`),
à partir de `public/favicon-dark.png`. Pour le changer, remplacer ce fichier ou
le composant.
