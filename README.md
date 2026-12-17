<h1 align="center">Gaëtan Moreau</h1>
 
<p align="center">
  <strong>Développeur full-stack · Vue, Nuxt, TypeScript, PHP, Symfony · orienté sécurité</strong><br>
  Bordeaux / remote
</p>
 
<p align="center">
  <a href="https://www.linkedin.com/in/gmoreau24">LinkedIn</a> ·
  <a href="https://gaetan-moreau.fr/realisations/">Réalisations</a> ·
  <a href="https://www.gaetan-moreau.fr">Site</a>
</p>
 
---
 
## À propos
 
Développeur web depuis 2020, full-stack depuis 2022 (Bac+5 en informatique). J'ai travaillé en agence à Bordeaux sur des projets grands comptes et PME, et en freelance où je prends les projets de la maquette à la mise en production.
 
Je cherche **un poste de développeur full-stack en CDI**, à Bordeaux ou en télétravail, dans une équipe où la qualité du code et la sécurité comptent.
 
Je m'intéresse particulièrement à la sécurité applicative : en-têtes et CSP, gestion des dépendances, chaîne d'approvisionnement npm, analyse statique. Je travaille au quotidien avec Claude Code, avec relecture, tests et analyse statique systématiques du code produit.
 
## Projets
 
### [Argos](https://github.com/GaetanMoreau/argos) · veille de sécurité pour sites web
 
Outil local qui inventorie les composants de chaque site (WordPress, Kirby, projets PHP et JavaScript), les croise avec les bases de vulnérabilités et surveille la configuration du site en ligne.
 
- Détection de la stack et des dépendances npm, Composer, plugins et thèmes WordPress
- Failles via OSV et WPVulnerability, failles activement exploitées (CISA KEV), fins de support (endoflife.date)
- Audit du site en ligne : TLS, en-têtes de sécurité notés de A+ à F, fichiers sensibles exposés, SPF, DKIM, DMARC
- Scan quotidien, suivi des problèmes d'un scan à l'autre, rapport de maintenance PDF pour le client
- CLI et interface web locale
- CI sur macOS, Linux et Windows, Semgrep et Gitleaks, durcissement de la chaîne npm
 
`TypeScript` `Nuxt 4` `Vue 3` `SQLite` `Drizzle` `Vitest`
 
**[Code source](https://github.com/GaetanMoreau/argos)**
 
### [Proteus](https://github.com/GaetanMoreau/proteus) · conversion et compression d'images respectueuse de la vie privée
 
Application web open source permettant de convertir, compresser et redimensionner des images directement dans le navigateur, sans aucun transfert vers un serveur.
 
- Conversion par lots en AVIF, WebP, JPEG et PNG, avec comparaison avant/après et téléchargement ZIP
- Suppression des métadonnées EXIF et des coordonnées GPS par défaut
- Traitement local via WebAssembly et Web Workers, sans bloquer l'interface
- Application PWA installable et utilisable hors ligne
- Sécurité renforcée : CSP restrictive, en-têtes HTTP sécurisés, audits automatisés et tests de bout en bout
 
`React` `TypeScript` `Vite` `WebAssembly` `Playwright` `Cloudflare`
 
**[Démo en ligne](https://proteus.gaetan-moreau.fr/)** · **[Code source](https://github.com/GaetanMoreau/proteus)**
 
### Odyssée · gestion d'activité pour freelances
 
SaaS de gestion des prospects, clients, projets et contrats récurrents, avec suivi des relances et du chiffre d'affaires. Authentification et contrôle d'accès gérés côté serveur.
 
`Nuxt` `TypeScript` `Supabase` `Prisma` `Vercel` · code privé
 
### Sites clients
 
Une dizaine de sites vitrines et e-commerce livrés en freelance : formation, événementiel, conseil, communication, associations sportives. [Voir les réalisations](https://gaetan-moreau.fr/realisations/)
 
`Kirby` `Nuxt` `Shopify` `WordPress`
 
## Expérience
 
| Période | Poste | Entreprise |
|---|---|---|
| 2021 à aujourd'hui | Développeur full-stack freelance | Indépendant |
| 2024 à 2025 | Développeur full-stack (CDI) | Agence GW, Bordeaux |
| 2022 à 2024 | Développeur full-stack (alternance) | Agence GW, Bordeaux |
| 2020 à 2021 | Développeur front-end (stage puis alternance) | VOX.fr, Périgueux |
 
En agence : application web métier pour Pernod Ricard (Symfony, Vue.js), sites Kirby avec fonctionnalités sur mesure, maintenance et évolutions e-commerce, mises en production.
 
## Stack
 
**Front** ![Vue](https://img.shields.io/badge/Vue.js-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white) ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![Nuxt](https://img.shields.io/badge/Nuxt-00DC82?style=flat-square&logo=nuxtdotjs&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Tailwind](https://img.shields.io/badge/Tailwind-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
 
**Back** ![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white) ![Symfony](https://img.shields.io/badge/Symfony-000000?style=flat-square&logo=symfony&logoColor=white) ![Node](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white) ![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=flat-square&logo=supabase&logoColor=white) ![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
 
**CMS & e-commerce** ![Kirby](https://img.shields.io/badge/Kirby-000000?style=flat-square&logo=kirby&logoColor=white) ![WordPress](https://img.shields.io/badge/WordPress-21759B?style=flat-square&logo=wordpress&logoColor=white) ![Shopify](https://img.shields.io/badge/Shopify-7AB55C?style=flat-square&logo=shopify&logoColor=white) ![PrestaShop](https://img.shields.io/badge/PrestaShop-DF0067?style=flat-square&logo=prestashop&logoColor=white)
 
**Infra & outils** ![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) ![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white) ![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white) ![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white)
 
## Certifications
 
- **SecNumacadémie**, MOOC de l'ANSSI
- **Opquast**, maîtrise de la qualité en projet web, 870 points (2023)
 
## Contact
 
Le plus simple : [LinkedIn](https://www.linkedin.com/in/gmoreau24).
