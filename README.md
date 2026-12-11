# ECE — Boostcamp Design System

Référentiel de mise en forme et atelier de génération HTML/CSS pour les parcours pédagogiques ECE sur Boostcamp (Moodle). Version 1.1.0 de l’outil, issue du travail sur Operating Systems: Linux (ING3 · S6 · 2026–2027), réutilisable pour d’autres cours.

## Démarrage

Ouvrir `index.html` dans un navigateur. Aucun serveur, compte, paquet ou service externe n’est nécessaire. Les données restent dans la page ; exporter les codes avant de la fermer. Le site ne modifie pas Boostcamp directement.

## Déploiement GitHub Pages

1. Créer un dépôt `ece-boostcamp-design-system` dans votre espace GitHub.
2. Ajouter `README.md` et `index.html` à la racine de la branche `main`.
3. Dans Settings → Pages, choisir Deploy from a branch, `main`, `/ (root)`, puis Save.
4. Ouvrir l’URL affichée par GitHub Pages (généralement `https://<compte>.github.io/ece-boostcamp-design-system/`).

La disponibilité de Pages dépend du plan, de la visibilité du dépôt et des règles de l’organisation. Ne pas publier de documents internes, logos ou polices sans autorisation. L’outil ne contient aucun fichier de police, logo ni donnée étudiante.

## Charte graphique

Source : ECE, Charte Graphique 2026, pages 7 (primaire), 9 (tertiaire), 13 (Ingénieur), section Typographie. Couleurs utilisées dans le parcours :

| Couleur | Hex | Origine / usage |
|---|---|---|
| Vert primaire | `#005157` | Charte ECE, titres et onglet actif |
| Sombre tertiaire | `#002124` | Charte ECE, bandeaux et parents |
| Turquoise | `#40B7BF` | Charte ECE, accents |
| Orange Ingénieur | `#FFA64D` | Charte ECE, échéances et mise en évidence |
| Blanc inverse | `#FDFDFB` | Charte ECE |
| Primaire clair | `#DEF3F0` | Charte ECE |
| Fond UI | `#F0F6F6` | Adaptation Boostcamp |
| Contour UI | `#C8DEDF` | Adaptation Boostcamp |
| Index UI | `#E0F4F5` | Adaptation Boostcamp |
| Alerte UI | `#FFF3E5` | Adaptation Boostcamp |
| Désactivé | `#EEF1F2` / `#718083` | Adaptation Boostcamp |

Typographies : Funnel Display pour les titres, Funnel Sans pour le texte ; Arial en secours. Aucun téléchargement de police n’est intégré. L’orange est associé au cursus Ingénieur dans la charte ; pour un autre cursus, vérifier la couleur dédiée avant adaptation.

## Navigation — référentiel v1.0

Technique validée dans Boostcamp :

```css
border:2px solid transparent;
background-clip:padding-box;
border-radius:8px;
box-shadow:inset 0 0 0 1px #C8DEDF;
margin:0 0 2px 0;
```

Ne pas revenir au rayon de 5 px, ne pas supprimer la bordure transparente ou le contour intérieur, ne pas modifier le conteneur parent ni introduire `!important` sans nécessité démontrée.

Les huit CSS ci-dessous sont les valeurs exactes fournies pour le référentiel ECE. Ils sont chargés au démarrage et restent modifiables dans l’atelier.

### Par défaut

```css
background-color:#F0F6F6;
color:#005157;
font-family:'Funnel Sans',Arial,sans-serif;
font-size:13px;
font-weight:500;
line-height:1.4;
padding:8px 12px;
text-decoration:none;
border:2px solid transparent;
background-clip:padding-box;
border-radius:8px;
box-shadow:inset 0 0 0 1px #C8DEDF;
margin:0 0 2px 0;
transition:background-color 0.2s ease,color 0.2s ease;
```

### Actif

```css
background-color:#005157;
color:#FDFDFB;
font-family:'Funnel Sans',Arial,sans-serif;
font-size:13px;
font-weight:700;
line-height:1.4;
padding:8px 12px;
text-decoration:none;
border:2px solid transparent;
background-clip:padding-box;
border-radius:8px;
box-shadow:inset 0 0 0 1px #005157;
margin:0 0 2px 0;
transition:background-color 0.2s ease,color 0.2s ease;
```

### Parent

```css
background-color:#002124;
color:#FDFDFB;
font-family:'Funnel Sans',Arial,sans-serif;
font-size:13px;
font-weight:600;
line-height:1.4;
padding:8px 12px;
text-decoration:none;
border:2px solid transparent;
background-clip:padding-box;
border-radius:8px;
box-shadow:inset 0 0 0 1px #002124;
margin:0 0 2px 0;
transition:background-color 0.2s ease,color 0.2s ease;
```

### Mis en évidence

```css
background-color:#FFA64D;
color:#002124;
font-family:'Funnel Sans',Arial,sans-serif;
font-size:13px;
font-weight:700;
line-height:1.4;
padding:8px 12px;
text-decoration:none;
border:2px solid transparent;
background-clip:padding-box;
border-radius:8px;
box-shadow:inset 0 0 0 1px #FFA64D;
margin:0 0 2px 0;
transition:background-color 0.2s ease,color 0.2s ease;
```

### Désactivé

```css
background-color:#EEF1F2;
color:#718083;
font-family:'Funnel Sans',Arial,sans-serif;
font-size:13px;
font-weight:400;
line-height:1.4;
padding:8px 12px;
text-decoration:none;
border:2px solid transparent;
background-clip:padding-box;
border-radius:8px;
box-shadow:inset 0 0 0 1px #DCE4E6;
margin:0 0 2px 0;
transition:background-color 0.2s ease,color 0.2s ease;
```

### Survol

```css
background-color:#40B7BF;
color:#002124;
font-family:'Funnel Sans',Arial,sans-serif;
font-size:13px;
font-weight:500;
line-height:1.4;
padding:8px 12px;
text-decoration:none;
border:2px solid transparent;
background-clip:padding-box;
border-radius:8px;
box-shadow:inset 0 0 0 1px #40B7BF;
margin:0 0 2px 0;
transition:background-color 0.2s ease,color 0.2s ease;
```

### Enfants

```css
background-color:#F0F6F6;
color:#005157;
font-family:'Funnel Sans',Arial,sans-serif;
font-size:13px;
font-weight:500;
line-height:1.4;
padding:8px 12px;
text-decoration:none;
border:2px solid transparent;
background-clip:padding-box;
border-radius:8px;
box-shadow:inset 0 0 0 1px #C8DEDF;
margin:0 0 2px 0;
transition:background-color 0.2s ease,color 0.2s ease;
```

### Index Enfant

```css
background-color:#E0F4F5;
color:#005157;
font-family:'Funnel Sans',Arial,sans-serif;
font-size:13px;
font-weight:600;
line-height:1.4;
padding:8px 12px;
text-decoration:none;
border:2px solid transparent;
background-clip:padding-box;
border-radius:8px;
box-shadow:inset 0 0 0 1px #40B7BF;
margin:0 0 2px 0;
transition:background-color 0.2s ease,color 0.2s ease;
```

### Utilisation

Sélectionner un état, modifier les champs ou le CSS complet, puis copier dans « Autres styles ». Les champs de couleur Boostcamp doivent rester cohérents avec les déclarations. Le bouton « Restaurer les 8 CSS ECE » recharge les valeurs exactes ci-dessus. Le survol et l’affichage mobile restent à vérifier dans Boostcamp.

Pour les sous-onglets : « Niveau : Descendant de l’onglet précédent » ; pour l’index : « Texte du premier onglet du sous-niveau ». Marquer manuellement la semaine courante via « Marquer la section » si cette fonction est disponible. Ne pas supposer un marquage automatique.

## Blocs pédagogiques

Renseigner l’identité du cours, choisir un modèle, modifier les textes et les cartes (une ligne `Titre | Description` par carte). Les champs vides facultatifs sont omis. L’aperçu se met à jour immédiatement. Copier le HTML dans l’éditeur source de la description Moodle, ou exporter le fragment HTML. Le fragment utilise uniquement du HTML et du CSS inline, sans JavaScript. L’application elle-même utilise JavaScript localement.

Modèles : Accueil, Planning, Consignes, Projet, Sujet, Livrables, Ressources, Dépôt, Évaluations, Libre. Ce sont des modèles génériques, pas les copies intégrales des anciens blocs du cours Linux. Ajouter les activités Moodle réelles sous les descriptions (Devoir, Fichier, URL, etc.). Ne pas dupliquer les échéances si elles peuvent être maintenues dans l’activité seule.

## Contrôle qualité avant publication

- Vérifier les couleurs, la lisibilité et la hiérarchie des titres.
- Contrôler les onglets horizontaux, verticaux, sous-niveaux et survol.
- Vérifier la vue étudiant, le mobile et la tablette.
- Vérifier que Moodle conserve les styles après enregistrement.
- Contrôler les liens, dates, modalités et droits d’accès des activités.
- Archiver les CSS exacts et les fragments HTML validés.

## Limites et maintenance

L’aperçu est une simulation, non une instance Moodle. Les filtres HTML, thèmes et versions de Boostcamp peuvent modifier le résultat. Les modifications de l’atelier ne sont pas persistées après rechargement. Aucun déploiement GitHub n’est effectué automatiquement. Ne pas considérer cet outil comme une publication officielle de l’ECE ; respecter les règles institutionnelles de diffusion et de propriété intellectuelle. Les huit styles de référence fournis sont intégrés depuis la version 1.1.0.

## Version 1.2.0 — Sections pédagogiques hebdomadaires

Ouvrir [weekly.html](weekly.html) depuis l’atelier. Sept exemples S07 à S13 sont intégrés au module autonome, avec trois variantes (standard, ZIP, interrogation sur feuille). Les textes et métadonnées sont éditables ; aperçu ordinateur/mobile, export HTML, import/export JSON et sauvegarde locale de la configuration courante. Les générateurs historiques restent inchangés et leur comportement de sauvegarde reste distinct.

Les fichiers de référence sont organisés dans [examples/operating-systems-linux/](examples/operating-systems-linux/) et [templates/weekly/](templates/weekly/). Voir [spécifications](docs/weekly-section-v1.3.md), [compatibilité](docs/boostcamp-compatibility.md) et [historique](CHANGELOG.md). Les exports HTML utilisent des styles inline. Vérifier le rendu dans Boostcamp après collage.

## Version 1.2.1

Réorganisation documentaire uniquement : modèles, exemples et documentation dans leurs dossiers dédiés. Générateurs inchangés.
