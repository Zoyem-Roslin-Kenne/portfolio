UI/UX Proposition — Refonte Professionnel Sombre

Objectif
- Moderniser la page pour mettre l'accent sur les compétences cybersecurity & dev, améliorer la lisibilité et les conversions (contact / candidatures).

Principes graphiques
- Palette sombre : background #0B0F19, accents bleus (#3B82F6) et violet (#8B5CF6) pour call-to-action.
- Typographie : Inter pour lisibilité, hiérarchie forte sur titres (48-64px) et CTAs visibles.
- Espacement généreux, cartes à ombre douce, contraste élevé pour l'accessibilité.

Améliorations fonctionnelles prioritaires
1. Modal de projet : contenu riche via `projectDetails` (titre, rôle, tech, résultat, lien repo). Ajouter un bouton « Voir demo » si applicable.
2. Navigation : ajouter sticky compact mobile menu, anchor smooth scroll, et back-to-top persistent.
3. Thème : toggle sombre/clair mémorisé en localStorage, ajouter préférences de contraste.
4. Démos / SOC : ajouter short-cuts dans le header (ex: quick-open SOC simulator) et un mode « présentation » pour démonstration live.
5. Performances : lazy-load images (déjà), minifier assets, réduire polices si nécessaire.
6. Accessibilité : vérifier pa11y et corriger erreurs critiques (labels, ARIA, ordre focus, contrastes de boutons).

Petites UX wins
- Micro-interactions : hover lift, focus outlines renforcés, transitions 100–200ms.
- Filtres sur projets (tech stack, type, année) pour recherche rapide.
- Section « Résultats » dans les projets (impact quantifiable) pour montrer la valeur.

Livrables proposés
- Maquette HTML/CSS (prototype prod) sur branche `feat/ui-ux-redesign`.
- Fichiers de spécs visuelles (couleurs, typographies, tokens CSS).
- PR avec tests pa11y et rapport Lighthouse.

Prochaine étape
- Valider les descriptions et la direction visuelle (Professionnel sombre). Après validation : implémentation et itérations.
