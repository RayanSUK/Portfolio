# Portfolio — Rayan Sukkarie

Site portfolio personnel présentant mon parcours, mes projets et mes compétences.

## Demo

🔗 [rayan-sukkarie.vercel.app](https://rayan-sukkarie.vercel.app) <!-- Mets à jour avec ton URL Vercel -->

## Stack

- HTML5 / CSS3 / JavaScript vanilla
- Aucune dépendance, aucun framework
- Google Fonts (Space Grotesk, Inter, JetBrains Mono)
- Animations CSS + Intersection Observer API

## Déploiement (Vercel)

1. Importer le repo sur [vercel.com](https://vercel.com)
2. Framework preset : **Other**
3. Root directory : `/`
4. Déploiement automatique à chaque push sur `main`

## Développement local

Aucune installation requise. Ouvre directement dans un navigateur ou lance un serveur local :

```bash
# Python
python -m http.server 8000

# Node.js
npx http-server
```

Puis ouvre `http://localhost:8000/index.html`.

## Ajouter un projet (modes Dev / Cyber)

La section Projets affiche les cartes selon le mode choisi avec les boutons **Dev** et **Cyber**.
Tout se règle dans le HTML, sans toucher au JavaScript.

1. Copie une carte `<article class="p-card">` existante dans `<div class="projects">`.
2. Choisis son mode avec l'attribut `data-mode` :
   - `data-mode="dev"` : visible seulement en mode Dev
   - `data-mode="cyber"` : visible seulement en mode Cyber
   - `data-mode="dev cyber"` : visible dans les deux modes
3. Le numéro (`<span class="num">`) est recalculé automatiquement (01, 02…) : laisse n'importe quelle valeur.
4. L'ordre d'affichage suit l'ordre des cartes dans le HTML.

### Mise en page de la grille (bento, 6 colonnes sur ordinateur)

- Carte normale : 2 colonnes. `tall` : 2 colonnes × 2 lignes. `featured` : 4 colonnes × 2 lignes.
- Pour mettre une carte en avant **seulement dans certains modes**, utilise `data-featured="cyber"`
  (ou `data-tall="dev"`) au lieu de la classe : le JS ajoute/retire la classe selon le mode.
- Pour un rendu idéal, place une carte `featured` suivie d'une carte `tall` en tête de mode, puis les cartes normales par 3.
  Si la dernière ligne est incomplète, ses cartes s'élargissent automatiquement pour éviter un trou.
- Sur mobile, toutes les cartes passent en pleine largeur.

### Projet sans lien GitHub

Remplace le lien `.p-link` par :

```html
<span class="p-link p-link-pending">Documentation à venir</span>
```

### Ajouter un 3e mode

Ajoute un bouton dans `.mode-switch` :

```html
<button type="button" class="mode-btn" data-mode="infra" aria-pressed="false" aria-controls="projectsGrid">
  <span class="mode-glyph" aria-hidden="true">#</span><span class="mode-name">Infra</span>
</button>
```

puis mets `infra` dans le `data-mode` des cartes concernées. Transition : effet « frappe au clavier » par défaut,
ou `data-transition="glitch"` sur le bouton pour l'effet glitch. La section reçoit `data-active-mode="infra"` :
un thème de couleurs propre au mode peut être ajouté en CSS (voir le thème `[data-active-mode="cyber"]`).

Les animations sont désactivées automatiquement si l'utilisateur a activé « réduire les animations » dans son système.

## CV

Le CV est `Sukkarie_Rayan.pdf` à la racine. Pour le mettre à jour, remplace le fichier en gardant ce nom
et incrémente le paramètre `?v=` des deux liens dans `index.html` (bouton du hero et footer) pour contourner le cache.

## Contenu

- **01 Hero** — Présentation et liens
- **02 Formation** — BUT Informatique · ESILV
- **03 Projets** — Sélecteur **Dev / Cyber** : Flask, Application Web PHP, Agenda, Graphes, Android · Mini SOC Lab
- **04 Stage** — Revolv (Avr–Juin 2025)
- **05 Alternance** — Revolv (Sept 2025–Août 2026)
- **06 Compétences** — Stack technique et soft skills
- **07 À propos** — Centres d'intérêt
- **08 Contact** — Email + liens

## Contact

[sukkarie.rayan@gmail.com](mailto:sukkarie.rayan@gmail.com) · [LinkedIn](https://www.linkedin.com/in/rayan-sukkarie-3511352b4) · [GitHub](https://github.com/RayanSUK)
