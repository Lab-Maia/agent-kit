---
name: dessin-anime-3d
description: Créer des expériences 3D (Three.js) au style « dessin peint en 3D », dans l'esprit des décors Ghibli (gouache) et des albums illustrés français du début du XXe siècle (trait d'encre + lavis aquarelle sur papier crème). À utiliser pour tout parcours caméra, galerie d'images en 3D, scrollytelling, survol cinématique ou monde illustré à traverser. Déclencheurs : « style Miyazaki », « style Babar », « 3D dessinée », « toon », « aquarelle 3D », « voyage dans les images », « parcours caméra ».
---

# Dessin animé en 3D : parcours caméra illustré

Le but : donner l'impression de voyager **à l'intérieur d'un dessin**, pas dans une scène 3D.
Si le résultat fait « Three.js », c'est raté.

## 0. Avant de coder
1. Découper l'expérience en **chapitres-mondes** (3 à 6), chacun avec : palette, heure du jour,
   météo, couleur de brouillard, dégradé de ciel, ambiance sonore.
2. Écrire la **liste des transitions** : une par passage de chapitre, **toutes différentes**.
3. Placer les images **après** avoir tracé la trajectoire, jamais avant.

## 1. Caméra : règles absolues

### Erreurs déjà rencontrées
| Symptôme | Cause | Règle |
|---|---|---|
| La caméra dépasse l'image puis revient | Catmull-Rom par défaut (`'catmullrom'`, tension 0.5) qui crée des boucles | Toujours `'centripetal'` |
| Vitesse irrégulière, à-coups | `getPoint(t)` : vitesse liée à l'espacement des points | Toujours `getPointAt(u)` (abscisse curviligne) |
| La caméra « tourne la tête » brusquement | `lookAt()` qui saute d'une image à la suivante | Courbe de visée séparée + lissage exponentiel |
| Effet ressort / pendule | Lerp ou ressort trop souple | Amortissement critique, aucun rebond |
| La caméra passe à travers ou derrière l'image | Image posée sur un point de contrôle | Image posée **à côté** du chemin, à l'endroit où la caméra ralentit |

### Implémentation de référence
```js
const path   = new THREE.CatmullRomCurve3(camPoints,  false, 'centripetal');
const aimers = new THREE.CatmullRomCurve3(lookPoints, false, 'centripetal');
const aim = new THREE.Vector3();

// Arrêts : la progression s (0→1, issue du scroll) est convertie en u avec des plateaux
function sToU(s, stops, hold = 0.35) {
  const n = stops.length - 1, seg = s * n, i = Math.min(Math.floor(seg), n - 1);
  let f = seg - i;
  f = Math.min(Math.max((f - hold / 2) / (1 - hold), 0), 1); // plateau au début et à la fin de chaque segment
  f = f * f * (3 - 2 * f);                                  // smoothstep
  return stops[i] + (stops[i + 1] - stops[i]) * f;
}

function updateCamera(u, dt) {
  camera.position.copy(path.getPointAt(u));
  aim.lerp(aimers.getPointAt(u), 1 - Math.exp(-dt * 4)); // lissage indépendant du framerate
  camera.lookAt(aim);
}
```

### Placement des images
```js
stops.forEach((u, i) => {
  const p = path.getPointAt(u), t = path.getTangentAt(u);
  const side = new THREE.Vector3().crossVectors(t, camera.up).normalize();
  images[i].position.copy(p).addScaledVector(t, 4).addScaledVector(side, (i % 2 ? 1 : -1) * 0.6);
  images[i].lookAt(p); // face à la caméra à son arrivée
});
```
- Après un arrêt, le chemin **s'écarte latéralement** d'au moins une largeur d'image
  avant d'avancer : la caméra contourne l'image, elle ne la traverse jamais.
- Roulis maximum : ±3°. Angle de vue (FOV) constant, ou variation de 5° au plus pendant une transition.
- Tenue devant chaque image : 1,5 à 2 s d'équivalent scroll.
- Vérifier le tracé en dessinant `path` en ligne de debug vue de dessus **avant** d'habiller la scène.

## 2. Transitions : jamais deux fois la même
### Erreur rencontrée : la caméra suit des lanternes à chaque transition, ce qui devient monotone.
Règle : **chaque dispositif sert une seule fois** dans l'expérience. Catalogue :
- suivre un bateau de papier sur un ruisseau
- plonger à travers un cumulus (fondu blanc doux)
- une rafale de vent qui emporte des feuilles
- passer par une fenêtre ou une porte pour entrer dans le monde suivant
- une nuée d'oiseaux qui s'envole et entraîne le regard vers le haut
- une page qui se tourne (plan déformé par un shader)
- un train qui traverse une plaine inondée au crépuscule
- une montée verticale au-dessus des toits puis une descente dans le chapitre suivant
- un rideau de pluie, puis une éclaircie

Chaque transition doit aussi **changer l'heure du jour ou la météo**, sinon elle ne raconte rien.

## 3. Mondes multiples
### Erreur rencontrée : rester dans le même univers du début à la fin.
Chaque chapitre définit un objet de configuration :
```js
{ name, sky:[haut, bas], fog:{color, near, far}, light:{color, intensity, dir},
  shadowTint, palette:[5 couleurs max], ambience:'wind'|'birds'|'sea'|'night' }
```
Interpoler ces paramètres pendant la transition (ciel, brouillard, lumière), ne jamais couper net.
Exemples d'arcs : campagne verte du matin → petite ville pastel de midi → îles flottantes
l'après-midi → village côtier à l'heure dorée → fête de nuit au bord de l'eau.

## 4. Direction artistique : « dessin en 3D »
### Erreur rencontrée : rendu trop propre, trop « Three.js ».
Interdits : `MeshStandardMaterial` / PBR, reflets spéculaires, ombres grises dures,
noir pur, géométrie parfaitement droite, ciels HDRI photographiques.

**Ombrage toon**
```js
const g = new Uint8Array([90, 170, 255]);
const grad = new THREE.DataTexture(g, 3, 1, THREE.RedFormat);
grad.minFilter = grad.magFilter = THREE.NearestFilter; grad.needsUpdate = true;
const mat = new THREE.MeshToonMaterial({ color, gradientMap: grad });
```
**Traits d'encre**
- Coque inversée : copie du mesh en `BackSide`, extrudée le long des normales
  (0,01 à 0,03 unité), couleur brun encre `#3b2a20`.
- Passe écran : détection de contours (Sobel) sur la profondeur et les normales, épaisseur modulée par du bruit.
**Post-traitement (dans cet ordre)**
1. Assombrissement des bords façon aquarelle + granulation du pigment (bruit)
2. Légère diffusion des couleurs (flou de 1 à 2 px pondéré par la luminance)
3. Texture papier en mode multiply (grain crème)
4. Vignette douce
**« Line boil » (le trait qui frémit)** : la graine du bruit des contours change à 12 fps, pas à 60 :
```glsl
float seed = floor(uTime * 12.0);
```
**Décor**
- Ciel : dégradé peint + nuages en billboards à bords de pinceau.
- Arbres : grappes de sprites peints ou volumes ronds en toon, jamais du low-poly à facettes.
- Ombres teintées (bleu ou violet selon le chapitre).
- Couches 2D peintes à plusieurs profondeurs (effet de caméra multiplane) pour le lointain.
- Maisons légèrement penchées, bords irréguliers (petite perturbation des sommets).

## 5. Interaction et accessibilité
- Défilement au scroll ou au swipe avec inertie, plus un bouton lecture automatique.
- `prefers-reduced-motion` : remplacer les transitions par des fondus enchaînés.
- Objectif 60 fps sur un portable milieu de gamme ; pixel ratio plafonné à 1,5.
- Un seul fichier HTML autonome.

## 6. Droits
S'inspirer du **style**, jamais des personnages ou des lieux reconnaissables :
pas de Totoro, de Babar, de Château ambulant, etc. Uniquement des créations originales.

## 7. Checklist finale (à vérifier avant de livrer)
- [ ] La trajectoire vue de dessus ne présente ni boucle ni retour en arrière
- [ ] Aucune image n'est dépassée puis rattrapée par la caméra
- [ ] La visée ne saute jamais (vérifier image par image)
- [ ] Aucune transition ne se répète
- [ ] Chaque chapitre a une palette et une lumière distinctes
- [ ] Aucun matériau PBR, aucun noir pur, contours visibles et vivants
- [ ] Le rendu ressemble à une illustration sur une capture d'écran fixe
- [ ] Le mode mouvement réduit fonctionne