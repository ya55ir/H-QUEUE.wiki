Guide pour coder une feature front en capitalisant sur les composants et styles existants.
 
## Le principe de base
 
Dans Figma on a un **UI Kit** dans Figma sur lequel est basé le Design des écrans : des couleurs, des typos et des composants (boutons, footer, liste de cards, ...). L'objectif est de coder 1 fois les composants et les styles pour éviter la dupplication, avoir un Design proche du Figma et rester homogène. 

La logique de fonctionnement : 

```
Figma (source de vérité)
   ↓  Retranscription des valeurs
Design variables (tokens) SCSS   → app/assets/stylesheets/config/  (couleurs, typo, ...)
   ↓  on branche sur Bootstrap
Variables Bootstrap  → _bootstrap_variables.scss
   ↓  on crée et on habille les composants
Composants CSS       → app/assets/stylesheets/components/
   ↓  on assemble le HTML réutilisable
Partials ERB         → app/views/shared/
```
 
## Le pont Figma ↔ Bootstrap
 
Les couleurs Figma sont des variables SCSS, elles-mêmes branchées sur les couleurs Bootstrap. Donc une classe Bootstrap standard rend automatiquement la bonne couleur du Figma. Les principales couleurs du projet : 
 
| Rôle | Token SCSS | Valeur | Classe Bootstrap |
|------|-----------|--------|------------------|
| Navy (marque) | `$brand` | `#16324D` | `.text-dark` / `.bg-dark` |
| Orange (CTA, accents) | `$primary` | `#F08424` | `.text-primary` / `.btn-primary` |
| Texte secondaire | `$secondary` | `#5A6B7C` | `.text-secondary` |
| Texte tertiaire / captions | `$tertiary` | `#8A97A5` | `.caption` |
| Fond d'écran | `$background` | `#FDFBF3` | `body` |
| Bordures | `$border` | `#EAE5D6` | — |
| Texte sur fond navy | `$text-on-brand` | `#FDFBF3` | — |
 
> À retenir : `.text-dark` = navy de la marque (pas noir), parce que `$dark` est mappé sur `$brand`. Idem `.bg-dark`.
 
## Ce qui est déjà en place sur toute les pages
 
Dès que vous devez créer une nouvelle vue, **sans rien faire de plus**, vous héritez via le layout (`app/views/layouts/application.html.erb`) des éléments suivants :
- la **navbar** H-Queue en haut (logo HQ, fond navy)
- le **footer** en bas (collé en bas de l'écran même si la page est courte)
- les **marges de page** par défaut, alignées sur Figma : **24px** en haut / gauche / droite, **48px** en bas (classe `.page` sur le `<main>`)

Donc il ne reste qu'écrire le **corps** de la page en front + le back nécessaire.
 
## Le workflow pour coder une feature
 
1. **Ouvrir le style guide** : **`/style_guide`**. C'est la vitrine vivante de tous les composants.
2. **Repèrer le composant** dont vous avez besoin (un bouton ? une carte venue ? un compteur de file ?).
3. **Récupèrer le code**, deux cas :
   - **Composant CSS simple** (bouton, badge, form...) → copier le bloc HTML depuis le style guide (`app/views/pages/style_guide.html.erb`) et adapter le texte.
   - **Partial** (footer, page title, venue card, counter) → **rendre la partial** exemple : `<%= render "shared/venue_card", venue: @venue %>`.
4. Si un composant manque ou qu'un composant existant doit évoluer, en parler à l'équipe sur Slack pour qu'un dévelopeur le rajoute (nouveau `_xxx.scss` + import + ajout au style guide), plutôt que du style inline dans le html ou de la dupplication.
 
## Les composants disponibles
 
### Partials (`app/views/shared/`) — à rendre avec `render`
 
| Partial | Rôle | Usage |
|---------|------|-------|
| `_navbar` | Barre du haut (auto via layout) | déjà en place |
| `_footer` | Pied de page navy (auto via layout) | déjà en place |
| `_page_title` | Titre de page + sous-titre | `render "shared/page_title", title: "Find your spot", subtitle: "..."` |
| `_venue_card` | Carte d'un établissement (image, nom, badge, attente, distance optionnelle) | `render "shared/venue_card", venue: @venue` (option : `distance: "0.5"`) |
| `_counter` | Card "X people ahead of you" + temps d'attente | `render "shared/counter", count: @position, wait: @venue.avg_wait_minutes` |
 
### Composants CSS (classes à réutiliser dans le HTML)
 
| Composant | Classe(s) | Pour quoi |
|-----------|-----------|-----------|
| Bouton | `.btn.btn-primary`, `.btn.btn-outline-brand`, `.btn.btn-link` | CTA et actions |
| Champ de formulaire | `.form-control`, `.form-label`, `.field-control` (+ icônes) | inputs (états default / active / filled gérés en CSS) |
| Badge cuisine | `.badge-cuisine` | type de cuisine |
| Card Compteur | `.counter` | gros chiffre orange |
 
## Exemple concret
 
Vous devez coder la liste des venues. Vous ouvrez `/style_guide`, vous trouvez le composant **Venue card**. Dans la vue :
 
```erb
<%= render "shared/page_title", title: "Venues", subtitle: "Find a spot near you" %>
 
<% @venues.each do |venue| %>
  <%= render "shared/venue_card", venue: venue, distance: "0.5" %>
<% end %>
```