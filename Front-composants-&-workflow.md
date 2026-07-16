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
↓  on ajoute l'interactivité si besoin (recherche, filtres, AJAX)
Contrôleurs Stimulus → app/javascript/controllers/  +  Turbo Frames
```
 
## Le pont Figma ↔ Bootstrap

Les couleurs Figma sont des variables SCSS, elles-mêmes branchées sur les couleurs Bootstrap. Donc une classe Bootstrap standard rend automatiquement la bonne couleur du Figma. Les couleurs du projet `(config/_colors.scss)` :
 
| Rôle                       | Token SCSS       | Valeur    | Classe Bootstrap                 |
| -------------------------- | ---------------- | --------- | -------------------------------- |
| Navy (marque)              | `$brand`         | `#16324D` | `.text-dark` / `.bg-dark`        |
| Orange (CTA, accents)      | `$primary`       | `#F08424` | `.text-primary` / `.btn-primary` |
| Texte secondaire           | `$secondary`     | `#5A6B7C` | `.text-secondary`                |
| Texte tertiaire / captions | `$tertiary`      | `#8A97A5` | `.caption`                       |
| Succès / états             | `$success`       | `#0F6E56` | `.text-success` / `.bg-success`  |
| Fond d'écran               | `$background`    | `#FDFBF3` | `body`                           |
| Fond des cards             | `$white`         | `#FFFFFF` | —                                |
| Bordures                   | `$border`        | `#EAE5D6` | —                                |
| Texte sur fond navy        | `$text-on-brand` | `#FDFBF3` | —                                |

**Variantes « subtle » (16 %)** — utilisées pour les fonds pâles (badges, rond du feedback) :
`$brand-subtle`, `$primary-subtle`, `$success-subtle` = la couleur correspondante à 16 % d'opacité.
 
## Ce qui est déjà en place sur toute les pages

Dès que vous devez créer une nouvelle vue, **sans rien faire de plus**, vous héritez via le layout (`app/views/layouts/application.html.erb`) des éléments suivants :

- la **navbar** H-Queue en haut (logo HQ, fond navy)
- le **footer** en bas (collé en bas de l'écran même si la page est courte)
- les **flashes** (messages d'alerte/succès) via `shared/_flashes`
- les **marges de page** par défaut, alignées sur Figma : **24px** en haut / gauche / droite, **48px** en bas (classe `.page` sur le `<main>`, définie dans `components/_page.scss`)

Donc il ne reste qu'à écrire le **corps** de la page en front + le back nécessaire.
 
## Le workflow pour coder une feature
1. **Ouvrir le style guide** : **`/style_guide`**. C'est la vitrine vivante de tous les composants.
2. **Repérer le composant** dont vous avez besoin (un bouton ? une carte venue ? un compteur de file ? un feedback ?).
3. **Récupérer le code**, deux cas :
   - **Composant CSS simple** (bouton, badge, form...) → copier le bloc HTML depuis le style guide (`app/views/pages/style_guide.html.erb`) et adapter le contenu.
   - **Partial** (footer, page title, venue card, counter, feedback) → **rendre la partial**, ex. : `<%= render "shared/venue_card", venue: @venue %>`.
4. **Besoin d'interactivité sans reload** (recherche live, filtres) → voir la section *Interactivité : Stimulus + Turbo Frame* plus bas.
5. Si un composant manque ou qu'un composant existant doit évoluer, en parler à l'équipe sur Slack pour qu'un développeur le rajoute (nouveau `_xxx.scss` + import dans `components/_index.scss` + ajout au style guide), plutôt que du style inline dans le HTML ou de la duplication.
 
## Les composants disponibles
 
### Partials (`app/views/shared/`) — à rendre avec `render`

| Partial       | Rôle                                                                        | Usage                                                                      |
| ------------- | --------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| `_navbar`     | Barre du haut (auto via layout)                                             | déjà en place                                                              |
| `_footer`     | Pied de page navy (auto via layout)                                         | déjà en place                                                              |
| `_flashes`    | Messages flash succès / erreur (auto via layout)                            | déjà en place                                                              |
| `_page_title` | Titre de page + sous-titre                                                  | `render "shared/page_title", title: "Find your spot", subtitle: "..."`     |
| `_venue_card` | Carte d'un établissement (image, nom, badge, attente, distance optionnelle) | `render "shared/venue_card", venue: @venue` (option : `distance: "0.5"`)   |
| `_counter`    | Card "X people ahead of you" + temps d'attente                              | `render "shared/counter", count: @position, wait: @venue.avg_wait_minutes` |
| `_feedback`   | État plein écran centré : icône + titre + sous-titre. Empty state, confirmation, etc. | `render "shared/feedback", icon: "store", title: "No venues yet", subtitle: "..."` |

> `_feedback` est mutualisé et réutilisé sur plusieurs écrans : `venues-empty-list`, `queue-joined`, `arrival-confirmation`, `arrival-confirmed`. On ne change que les locals (`icon`, `title`, `subtitle`).
 
### Composants CSS (classes à réutiliser dans le HTML)

| Composant           | Classe(s)                                                     | Pour quoi                                             |
| ------------------- | ------------------------------------------------------------- | ----------------------------------------------------- |
| Bouton              | `.btn.btn-primary`, `.btn.btn-outline-brand`, `.btn.btn-link` | CTA et actions                                        |
| Champ de formulaire | `.form-control`, `.form-label`, `.field-control` (+ icônes)   | inputs (états default / active / filled gérés en CSS) |
| Badge cuisine       | `.badge-cuisine`                                              | type de cuisine                                       |
| Card compteur       | `.counter`                                                    | gros chiffre orange                                   |
| Card               | `.card`                                                       | conteneur blanc, radius 16 + ombre légère (base Bootstrap surchargée) |
| Caption             | `.caption`                                                    | petites annotations, texte tertiaire 13px             |
| Avatar              | `.avatar`, `.avatar-large`, `.avatar-bordered`, `.avatar-square` | photo/pastille utilisateur ronde ou carrée         |
| Feedback            | `.feedback`, `.feedback-icon`                                 | bloc plein écran centré (rendu via la partial `_feedback`) |

## Interactivité : Stimulus + Turbo Frame

Pour mettre à jour une portion de page **sans recharger** (recherche live, filtres), on combine un **Turbo Frame** (zone remplaçable) et un **contrôleur Stimulus** (déclencheur JS). Les contrôleurs sont dans `app/javascript/controllers/` et auto-enregistrés (`eagerLoadControllersFrom`), rien à câbler à la main : le nom de fichier `search_controller.js` donne l'identifiant `search`.

Le pattern, illustré par la recherche de venues (`venues#index`) :

1. Un `<form>` de recherche, **hors** de la frame, ciblant la frame via `data-turbo-frame` et portant un contrôleur Stimulus.
2. Un `turbo_frame_tag "venues_results", target: "_top"` qui enveloppe le résultat (cards ou empty state).
3. Le contrôleur Stimulus soumet le form à la frappe, avec un **debounce** (~300 ms) pour ne pas envoyer une requête par caractère.

```erb
<%= form_with url: venues_path, method: :get,
      data: { turbo_frame: "venues_results", controller: "search" } do |f| %>
  <div class="field-control mb-3">
    <i class="fa-solid fa-magnifying-glass field-icon field-icon-left"></i>
    <%= f.text_field :query, value: params[:query], class: "form-control",
          placeholder: "Search a venue…", autocomplete: "off",
          data: { action: "input->search#submit" } %>
  </div>
<% end %>

<%= turbo_frame_tag "venues_results", target: "_top" do %>
  <%= render "venues/results", venues: @venues, query: params[:query] %>
<% end %>
```

```javascript
// app/javascript/controllers/search_controller.js
import { Controller } from "@hotwired/stimulus"

export default class extends Controller {
  submit() {
    clearTimeout(this.timeout)
    this.timeout = setTimeout(() => {
      this.element.requestSubmit() // soumission Turbo → remplace la frame, pas de reload
    }, 300)
  }
}
```