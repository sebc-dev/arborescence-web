# Arborescence Web — Spécification technique et fonctionnelle

**Site vitrine — Agence web pour TPE / PME**

| | |
|---|---|
| **Version** | 1.0 |
| **Date** | Mars 2026 |
| **Auteur** | Negus — Arborescence Web |
| **Statut** | Brouillon initial |

---

## 1. Contexte et objectifs

### 1.1 Présentation du projet

Arborescence Web est une agence web freelance (auto-entrepreneur) spécialisée dans la création de sites vitrines pour les TPE et PME françaises. Le présent document définit les spécifications techniques et fonctionnelles du site vitrine de l'agence elle-même.

Ce site a une double vocation : servir de vitrine pour asseoir la crédibilité de l'agence (portfolio, expertise, parcours) et générer des demandes de devis qualifiées via des éléments de conversion intégrés (formulaire, estimateur de prix, CTA directs).

### 1.2 Cible

Le public visé est constitué de dirigeants et décideurs de TPE et PME françaises, typiquement des entreprises de 1 à 50 salariés, avec des budgets web compris entre 800 € et 5 000 €. Ces prospects recherchent un prestataire de proximité capable de livrer un site professionnel, rapide et efficace, sans jargon technique excessif.

### 1.3 Objectifs mesurables

| Objectif | KPI | Cible |
|---|---|---|
| Génération de leads | Demandes de devis / mois | ≥ 5 au T2 2026 |
| Crédibilité | Taux de rebond page Accueil | < 50% |
| Performance | Lighthouse Performance score | ≥ 95 |
| SEO local | Position Google « création site web [ville] » | Top 10 |
| Conversion | Taux de clic CTA principal | ≥ 8% |

---

## 2. Identité visuelle et direction artistique

### 2.1 Ton et positionnement

Le site adopte un ton mêlant proximité et expertise technique. Le langage est accessible (pas de jargon inutile), chaleureux (on s'adresse à des humains, pas à des entreprises) tout en démontrant une maîtrise technique solide. Le visiteur doit se sentir en confiance : il parle à un expert qui le comprend.

### 2.2 Dark mode élégant

L'ensemble du site est conçu en dark mode par défaut, avec une esthétique sombre et élégante. Ce choix renforce le positionnement tech-forward tout en offrant un confort visuel.

> **Palette de couleurs (indicative)**
>
> - Fond principal : `#0F0F1A` à `#1A1A2E` (sombre profond)
> - Accent primaire : `#00B894` (vert émeraude)
> - Accent secondaire : `#6C5CE7` (violet)
> - Texte principal : `#E8E8F0` (blanc cassé)
> - Texte secondaire : `#9B9BB0` (gris clair)
> - Bordures / séparateurs : `rgba(255, 255, 255, 0.08)`

La typographie privilégie une police sans-serif moderne et lisible (Inter, Geist ou équivalent). Les titres utilisent un poids semi-bold à bold, le corps de texte reste en regular pour un contraste lisible sur fond sombre.

### 2.3 Inspiration et principes visuels

- Espacement généreux entre les sections (rythme vertical aéré)
- Cards avec bordures subtiles (1px rgba blanc) et léger effet de survol
- Micro-animations au scroll (apparitions progressives, pas d'effets lourds)
- Illustrations abstraites ou icônes linéaires plutôt que photos stock
- Accent color utilisé avec parcimonie pour guider l'œil vers les CTA

---

## 3. Architecture du site

### 3.1 Structure hybride

Le site adopte une architecture hybride : une page d'accueil longue (long-scrolling) avec sections ancrées, complétée par des pages dédiées pour le contenu approfondi. La navigation principale donne accès à toutes les pages, et les sections de l'accueil servent de teasers renvoyant vers les pages complètes.

### 3.2 Arborescence

| Page | Type | Description |
|---|---|---|
| Accueil (`/`) | Long-scroll | Hero + aperçu services + témoignages + FAQ + CTA final |
| Services (`/services`) | Dédiée | Détail des offres, tarifs, processus de travail |
| À propos (`/a-propos`) | Dédiée | Parcours, valeurs, approche, compétences |
| Portfolio (`/realisations`) | Dédiée | Projets réalisés (placeholder « projets en cours » au lancement) |
| Contact (`/contact`) | Dédiée | Formulaire de contact + estimateur de prix interactif |

### 3.3 Composants globaux

| Composant | Description |
|---|---|
| Header / Navigation | Logo + liens principaux + CTA « Demander un devis ». Sticky au scroll, transparente au sommet puis fond sombre. |
| Footer | Coordonnées, liens légaux (mentions légales, CGV), réseaux sociaux, lien contact. |
| CTA flottant | Bouton WhatsApp et/ou téléphone fixé en bas à droite (mobile et desktop). |
| SEO / Meta | Balises meta, Open Graph, schema.org LocalBusiness, sitemap.xml, robots.txt. |

---

## 4. Détail des pages

### 4.1 Page d'accueil

#### 4.1.1 Section Hero

- Titre accrocheur avec proposition de valeur claire (ex : « Votre site web professionnel, clé en main »)
- Sous-titre contextualisant la cible (TPE/PME)
- CTA principal : « Estimer mon projet » ou « Demander un devis gratuit »
- CTA secondaire : « Découvrir nos services » (scroll vers la section suivante)
- Élément visuel : illustration abstraite ou animation CSS légère

#### 4.1.2 Section Aperçu services

- 3 cards présentant les offres principales (site vitrine, refonte, optimisation)
- Chaque card : icône + titre + description courte (2-3 lignes) + lien « En savoir plus »
- Lien vers la page Services complète

#### 4.1.3 Section Témoignages

- Carrousel ou grille de témoignages clients (2-3 au lancement, extensible)
- Chaque témoignage : citation, nom, entreprise, éventuellement photo
- Données placeholder au lancement si nécessaire

#### 4.1.4 Section FAQ

- 4-6 questions fréquentes en accordions (expand/collapse)
- Questions orientées conversion : prix, délais, processus, garanties
- Balisage schema.org FAQPage pour le SEO

#### 4.1.5 Section CTA final

- Bandeau pleine largeur avec fond accent ou gradient subtil
- Message d'urgence douce : « Prêt à lancer votre projet ? »
- Bouton CTA vers la page Contact

### 4.2 Page Services

Page détaillée des offres avec une présentation claire des prestations et de la grille tarifaire.

- Présentation de chaque offre : site vitrine, refonte/modernisation, optimisation SEO/performance
- Pour chaque offre : description détaillée, ce qui est inclus, fourchette de prix indicative, délai moyen
- Section « Processus de travail » : les étapes clés (découverte, design, développement, mise en ligne, suivi)
- CTA vers l'estimateur de prix ou le formulaire de contact

### 4.3 Page À propos

Page personnelle qui humanise l'agence et renforce la confiance.

- Parcours professionnel : du parcours non-traditionnel (cuisine, comptabilité, formation) à développeur
- Valeurs : transparence, proximité, qualité technique, accessibilité
- Stack technique présentée de manière accessible (pourquoi ces choix bénéficient au client)
- Photo professionnelle ou avatar stylisé

### 4.4 Page Portfolio

Au lancement, cette page affiche un message indiquant que les premiers projets sont en cours de réalisation. La structure est prévue pour accueillir des études de cas dès qu'elles seront disponibles.

- Structure prévue par projet : titre, description, capture d'écran, technologies utilisées, lien vers le site
- Filtrage par type de projet (futur)
- Message temporaire : « Premiers projets en cours — revenez bientôt ! » avec CTA contact

### 4.5 Page Contact / Devis

Page stratégique combinant un formulaire de contact classique et un estimateur de prix interactif pour qualifier les prospects.

#### 4.5.1 Formulaire de contact

| Champ | Type | Obligatoire |
|---|---|---|
| Nom / Prénom | Texte | Oui |
| Email | Email | Oui |
| Téléphone | Tel | Non |
| Nom de l'entreprise | Texte | Non |
| Type de projet | Sélecteur (site vitrine, refonte, autre) | Oui |
| Message | Textarea | Oui |
| Budget approximatif | Sélecteur (fourchettes) | Non |

#### 4.5.2 Estimateur de prix interactif

Outil interactif côté client (JavaScript) permettant au prospect d'obtenir une fourchette de prix indicative en fonction de ses besoins. Le résultat alimente le formulaire de devis.

- Critères : type de site, nombre de pages, fonctionnalités souhaitées (formulaire, galerie, blog, multilingue, etc.), besoin en contenu (rédaction, photos), maintenance
- Interface : étapes progressives (wizard) ou sliders
- Résultat : fourchette de prix affichée + bouton « Recevoir un devis détaillé » qui pré-remplit le formulaire
- L'estimateur ne remplace pas le devis personnalisé, il qualifie le prospect et ancre les attentes tarifaires

---

## 5. Éléments de conversion

Chaque page intègre au minimum un élément de conversion. La stratégie est de multiplier les points de contact sans être intrusif.

| Élément | Emplacement | Objectif |
|---|---|---|
| CTA principal (bouton devis) | Header (sticky) + Hero + fin de chaque page | Rediriger vers le formulaire/estimateur |
| Estimateur de prix | Page Contact (intégré au formulaire) | Qualifier le prospect et ancrer le budget |
| Témoignages clients | Accueil + page À propos | Preuve sociale, rassurer le prospect |
| FAQ | Accueil | Répondre aux objections courantes |
| CTA WhatsApp / Téléphone | Bouton flottant (toutes pages) | Contact direct immédiat |

---

## 6. Stack technique

### 6.1 Architecture applicative

| Couche | Technologie | Justification |
|---|---|---|
| Framework | Astro 5.x | Génération statique (SSG), zero JS par défaut, excellent score Lighthouse, idéal pour les sites vitrines |
| Styling | Tailwind CSS 4 | Utility-first, dark mode natif, purge CSS automatique, prototypage rapide |
| Hébergement | Cloudflare Pages | CDN global, déploiement Git, HTTPS automatique, performances élevées, gratuit pour les sites statiques |
| Backend léger | Cloudflare Workers | Traitement du formulaire de contact (envoi email), protection anti-spam, logique serverless |
| Estimateur | JavaScript client-side | Calcul côté client, aucune dépendance serveur, réactivité immédiate |

### 6.2 Contraintes techniques

- Score Lighthouse Performance ≥ 95 (objectif 100 en mode statique)
- Score Lighthouse Accessibility ≥ 95
- Score Lighthouse SEO = 100
- Temps de chargement < 1,5s sur mobile 4G
- Responsive : mobile-first, breakpoints standard (sm, md, lg, xl)
- Pas de framework JS lourd côté client (pas de React/Vue en bundle, uniquement des îlots Astro si nécessaire)
- Formulaire : validation côté client + côté Worker, protection honeypot + rate limiting

### 6.3 Déploiement et CI/CD

- Repository Git (GitHub ou Gitea self-hosted)
- Branch `main` → déploiement automatique Cloudflare Pages
- Preview branches pour les modifications en cours
- Domaine personnalisé : arborescenceweb.fr (ou similaire)

---

## 7. SEO et référencement

- Balises meta title et description uniques par page
- Balisage Open Graph et Twitter Cards pour le partage social
- Schema.org : LocalBusiness (agence), FAQPage (FAQ accueil), Service (offres)
- Sitemap.xml généré automatiquement par Astro
- Robots.txt configuré
- URLs propres et sémantiques (pas de hash, pas de query strings)
- Images optimisées : format WebP/AVIF, lazy loading, attributs alt descriptifs
- Stratégie de mots-clés : « création site web TPE », « agence web PME », « site vitrine professionnel », « [ville] création site internet »

---

## 8. Accessibilité

Le site respecte les bonnes pratiques d'accessibilité web (WCAG 2.1 niveau AA minimum).

- Contraste suffisant texte/fond (ratio ≥ 4.5:1 pour le corps, ≥ 3:1 pour les grands textes)
- Navigation entièrement au clavier
- Attributs ARIA pertinents (landmarks, labels, live regions pour le formulaire)
- Focus visible et ordonné logiquement
- Textes alternatifs pour toutes les images
- Formulaire : labels explicites, messages d'erreur clairs et associés aux champs

---

## 9. Planning prévisionnel

Estimation des phases de développement pour le site Arborescence Web.

| Phase | Description | Durée estimée |
|---|---|---|
| Phase 1 | Init projet, config Astro + Tailwind, layout global (header/footer/nav), système de couleurs dark mode, typographie | 2-3 jours |
| Phase 2 | Page d'accueil complète (hero, services, témoignages, FAQ, CTA) | 3-4 jours |
| Phase 3a | Pages Services + À propos + Portfolio (placeholder) | 2-3 jours |
| Phase 3b | Page Contact : formulaire + estimateur de prix interactif | 3-4 jours |
| Phase 4 | Intégration Worker (envoi formulaire), CTA flottant, SEO, responsive, tests Lighthouse | 2-3 jours |
| Phase 5 | Recette, corrections, mise en production, configuration DNS | 1-2 jours |

> **Durée totale estimée** : 13 à 19 jours de développement (temps partiel, en parallèle de l'activité salariée). Objectif de mise en ligne : avril-mai 2026.

---

## 10. Évolutions futures (hors scope v1)

Ces fonctionnalités ne sont pas incluses dans la version initiale mais sont prévues dans la roadmap.

- Blog technique (intégration Content Collections Astro) pour le SEO et la démonstration d'expertise
- Espace client léger pour le suivi de projet (futur)
- Système de prise de rendez-vous en ligne (Calendly ou solution intégrée)
- Études de cas détaillées dans le portfolio (screenshots, métriques, témoignages)
- Version anglaise du site (i18n Astro)
- Chat en direct ou chatbot de qualification

---

## Annexe A : Nomenclature des fichiers Astro

Structure de fichiers prévisionnelle du projet.

**`src/`**

- `layouts/` → `BaseLayout.astro` (layout global avec header/footer)
- `pages/` → `index.astro`, `services.astro`, `a-propos.astro`, `realisations.astro`, `contact.astro`
- `components/` → `Header.astro`, `Footer.astro`, `Hero.astro`, `ServiceCard.astro`, `TestimonialCard.astro`, `FAQ.astro`, `PriceEstimator.astro`, `ContactForm.astro`, `FloatingCTA.astro`
- `styles/` → `global.css` (Tailwind base + custom properties dark mode)
- `content/` → (futur) collections pour blog et portfolio
- `assets/` → images, icônes SVG

**`public/`**

- `favicon.svg`, `robots.txt`, `og-image.png`

**`functions/`** *(Cloudflare Workers)*

- `contact-form.js` → traitement et envoi du formulaire
