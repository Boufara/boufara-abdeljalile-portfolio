# Comment ajouter de nouveaux visuels brand

Petit mémo pour toi, à garder ouvert quand tu reçois de nouveaux visuels d'un client.

---

## Règle d'or — combien de visuels visibles ?

| Nombre de visuels | Comportement |
|---|---|
| **1 à 6** | Tout visible, **pas de bouton** "View More" |
| **7 ou plus** | **6 visibles** + le reste caché derrière un bouton "View More" |

Pourquoi ? Parce que 6 c'est exactement 2 lignes × 3 colonnes sur desktop, ça donne un "feel" propre et complet sans noyer le visiteur. Plus de 6 = tu déplaces le scroll trop loin avant qu'il voie le brand suivant.

---

## Étape 1 — Renommer les fichiers proprement

Avant de toucher au HTML, renomme **chaque image** selon ce schéma :

```
brand_<nomdubrand>_<motcle>.jpg
```

Exemples :
- `brand_gastreeo_team.jpg`
- `brand_liadtech_seconde.jpg`
- `brand_lunaris_lumiere.jpg`

**Règles :**
- Tout en minuscules
- Pas d'espaces, pas d'accents (`é` → `e`)
- Le mot-clé décrit le contenu (pas un numéro), exemple : `_chef`, `_vitesse`, `_2026`
- Mets-les tous dans le dossier `images/`

---

## Étape 2 — Choisir le pattern selon le nombre de visuels

### CAS A — Brand avec 1 à 6 visuels (simple)

Copie ce bloc, remplace les parties en `<MAJUSCULES>` :

```html
<div class="brand-project fade-up">
  <div class="brand-project-header">
    <div class="left">
      <span class="num">CLIENT / <NUMERO></span>
      <h3><DEBUT_NOM><em><FIN_NOM></em></h3>
    </div>
    <div class="meta">
      <span><CATEGORIE></span>
      <span><NB> visuals</span>
      <span><TAG_OPTIONNEL></span>
    </div>
  </div>
  <p class="brand-project-desc"><DESCRIPTION_2_3_PHRASES></p>
  <div class="brand-grid">
    <div class="brand-card"><img src="images/brand_<X>_<Y>.jpg" alt="<X> — <Y>" class="zoomable"></div>
    <!-- répète pour chaque visuel -->
  </div>
</div>
```

### CAS B — Brand avec 7+ visuels (avec View More)

Même structure, mais tu **scinde** la grille en deux :

```html
<div class="brand-project fade-up">
  <div class="brand-project-header">
    <!-- header pareil que CAS A -->
  </div>
  <p class="brand-project-desc"><DESCRIPTION></p>

  <!-- 6 premiers visuels (les "stars" du brand) -->
  <div class="brand-grid">
    <div class="brand-card"><img src="images/brand_X_v1.jpg" alt="..." class="zoomable"></div>
    <div class="brand-card"><img src="images/brand_X_v2.jpg" alt="..." class="zoomable"></div>
    <div class="brand-card"><img src="images/brand_X_v3.jpg" alt="..." class="zoomable"></div>
    <div class="brand-card"><img src="images/brand_X_v4.jpg" alt="..." class="zoomable"></div>
    <div class="brand-card"><img src="images/brand_X_v5.jpg" alt="..." class="zoomable"></div>
    <div class="brand-card"><img src="images/brand_X_v6.jpg" alt="..." class="zoomable"></div>
  </div>

  <!-- les visuels supplémentaires, cachés au départ -->
  <div class="brand-extra" id="extra-<NOMBRAND>">
    <div class="brand-card"><img src="images/brand_X_v7.jpg" alt="..." class="zoomable"></div>
    <div class="brand-card"><img src="images/brand_X_v8.jpg" alt="..." class="zoomable"></div>
    <!-- ... ajoute autant que nécessaire ... -->
  </div>

  <!-- bouton de toggle -->
  <button class="brand-toggle" data-target="extra-<NOMBRAND>" aria-expanded="false">
    <span class="lbl-more">View <NB_CACHES> more</span>
    <span class="lbl-less">View less</span>
    <span class="count">/ <NB_TOTAL> total</span>
    <span class="arrow">↓</span>
  </button>
</div>
```

**À ne pas oublier :**
- L'`id="extra-<NOMBRAND>"` doit être **unique** sur toute la page (pas deux fois `extra-gastreeo`)
- Le `data-target` du bouton doit **exactement matcher** cet `id`
- Met les visuels les plus forts dans les 6 premiers — c'est ce que tout le monde verra

---

## Étape 3 — Choisir quels visuels mettre dans les 6 visibles

C'est la décision la plus importante. Mes critères :

1. **Variété visuelle** — pas 3 visuels avec la même composition
2. **Lisibilité du brand** — les visuels qui montrent le plus clairement l'identité (logo + couleurs + ton)
3. **Punch line** — les headlines les plus accrocheuses passent en premier
4. **Évite la redondance** — si 2 visuels racontent la même histoire, garde-en un dans les 6, l'autre dans `brand-extra`

Exemple concret avec Liadtech (11 visuels) — j'ai choisi pour les 6 visibles :
- "première seconde décide de tout" (athlète) — punch line forte
- "vous avez une idée?" (ampoule) — message produit clair
- "laissez la technologie réfléchir" (robot mascot) — montre le mascot
- "solutions intelligentes" (médaille) — ton commercial
- "vitesse / élégance" (runner) — autre angle product
- "data à haute voix" (loupe) — encore un angle différent

Et caché dans View More : Saint-Valentin, 2026 (occasions), simplicité, design, journée des femmes — ce sont les visuels "calendrier" plutôt que "produit".

---

## Étape 4 — Mettre à jour la description du brand

Le `<p class="brand-project-desc">` est ta vraie carte de visite pour ce client. 2-3 phrases max :
1. **Quoi** — quel type de campagne, quelle plateforme
2. **Pour qui** — secteur du client, marché cible
3. **Système visuel** — ce qui rend ce brand cohérent (couleurs, mascot, format, ton)

Exemple Liadtech :
> Ongoing social ad campaign for Liadtech — B2B tech agency. Signature purple identity (light + dark variants) anchored by a recurring 3D mascot and bold typographic hooks. Each visual translates a service angle (speed, simplicity, intelligence, data) into a single feed-ready statement.

---

## Étape 5 — Numéroter les clients

Le `<span class="num">CLIENT / 01</span>` suit l'ordre d'apparition :
- 01 → Gastreeo (premier brand de la page commercial)
- 02 → ImmoHabitats
- ...
- 10 → Market Share

Quand tu ajoutes un nouveau brand, soit **tu l'insères** au bon endroit et tu re-numérotes tout ce qui vient après, soit tu **l'ajoutes à la fin** (= numéro suivant disponible).

---

## Checklist avant de pousser en ligne

- [ ] Chaque image renommée proprement et dans `images/`
- [ ] Chaque `<img>` a un `alt=""` descriptif (pas vide)
- [ ] Chaque `<img>` a la classe `zoomable` (sinon le lightbox ne marche pas dessus)
- [ ] Les `id="extra-..."` sont tous uniques
- [ ] Les `data-target=` matchent les `id`
- [ ] Le compte total dans le `meta` (`9 visuals`) correspond vraiment au nombre d'images
- [ ] Le compte dans le bouton (`View 5 more` + `/ 11 total`) est juste

---

## Bonus — si tu veux changer le seuil de 6

Le seuil n'est défini nulle part dans le CSS, c'est juste **toi qui décides** combien tu mets dans `.brand-grid` (visible) vs `.brand-extra` (caché). Donc si un jour tu préfères 4 ou 8, tu n'as qu'à déplacer les `.brand-card` d'une div à l'autre. Aucun changement de code à faire.
