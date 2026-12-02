# Cycle de visibilité — 2 décembre 2026

## Travail réalisé

- Fiche Reality Academy relue à partir des pages officielles actuelles.
- Intégration précisée en SCORM 1.2, avec points de contrôle à tester dans le LMS.
- Hébergement, services IA déclarés et ambiguïté sur les rôles RGPD explicités sans les présenter comme audités.
- Modèle de devis, références générales et cas d’usage gestion des conflits actualisés.
- Onze notes, note globale et statut non testé inchangés.

## Sources

- https://www.reality-academy.fr/roleplay-ia
- https://www.reality-academy.fr/blog/eu-ai-act-formation-ia-conformite
- https://www.reality-academy.fr/
- https://www.reality-academy.fr/blog/soft-skills-managers-ia

## Contrôles prévus

- `npm run check:content`
- `npm run build`
- validation JSON, canoniques, sitemap, liens internes, données structurées et pages concernées
- contrôle du déploiement Vercel via le statut du commit GitHub

## Blocages et suite

- `tracking/visibility-progress.md` est un blob binaire non UTF-8 sur `main` (SHA Git `b46007d2730afacdbe5417f3e925fcd7b7ae90fc`) ; il n’a pas été écrasé. Restaurer une version texte depuis une sauvegarde ou l’historique connu avant de fusionner ce journal latéral.
- Les données Guide RH de trafic, Search Console, Bing et journaux edge/AI Crawl Control restent à connecter ou autoriser.
- Prochaine amélioration éditoriale utile : poursuivre la revue des fiches les plus anciennes, une seule à la fois, en conservant les notes tant qu’aucun protocole reproductible ne justifie un changement.
