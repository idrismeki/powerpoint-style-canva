---
name: "powerpoint-style-canva"
description: "Créer une présentation dans Canva à partir des modèles d'Idris. À utiliser dès qu'il demande un PowerPoint, un diaporama, des slides ou un support de soutenance."
---

# Présentations Canva d'Idris

## Règle principale
Construire la présentation DANS Canva (connecteur Canva) en partant d'un design existant, puis exporter en .pptx. Ne pas la redessiner avec pptxgenjs ou python-pptx : des formes natives ne remplacent pas les photos, textures et illustrations qui font le rendu Canva. Idris a rejeté un deck fait de cette façon.

Si le connecteur Canva est absent, le dire et demander à l'activer au lieu de produire une imitation.

## Principes visuels
- Un univers visuel tiré du sujet. Chaque diapo ressemble à une affiche, pas à un document.
- 3 ou 4 couleurs en grands aplats, un motif qui revient.
- Environ 40 mots par diapo. Le détail va dans les notes orateur.

## Pourquoi copier un modèle
- L'édition par connecteur ne permet pas de choisir la police (ni dans format_text, ni dans add_text). Les polices viennent donc du modèle.
- Les décors sont des images et des graphismes déjà placés dans le modèle.
- Remplacer un texte conserve la mise en page.

## Choisir le modèle
Si Idris donne un modèle, le prendre. Sinon choisir ci-dessous et vérifier avec search-designs qu'il existe encore.

| Sujet | design_id | Univers |
|---|---|---|
| Économie, droit, société, actualité | DAHceuWsLvs (Inflation) | Collage : texture papier et bleu 194176, rouge FF3131, titres Anton géants, photos noir et blanc, étiquettes inclinées, trombones, carreaux |
| Soutenance technique avec une histoire ou un lieu | DAHX_i8hHlU (Barber Shop) | Rouge D22630, blanc, bleu 0F3EA7, grande courbe, objet du sujet répété, illustrations, schémas |
| Projet client, outil de gestion, sujet élégant | DAHbE0TCsS8 (CRM Event) | Crème, brun foncé, olive, Playfair italique, petites capitales espacées, photos noir et blanc, captures de l'appli |
| Jeu, appli ludique | DAGqCIV3YkM (SAE 2.01) | Pixel art, dégradé rose et bleu |
| Entreprise, stage, produit | DAHceuQcZKQ | Bleu nuit, crème, jaune, arches, photos |
| Soutenance de stage avec captures | DAG99ToXZvU (DashMed) | Référence de structure : blanc, bleu vif, cartes, captures plein cadre, logos école et entreprise |

Ne jamais modifier ces originaux. Ne pas reprendre leur contenu (noms, chiffres, logos) s'il ne concerne pas le nouveau sujet.

## Mesures relevées (page 1920 x 1080)
- Marge gauche : environ 108.
- Titre de couverture : 180 à 290 px, interligne 0,83 à 0,97, lettres resserrées.
- Titre de diapo : 80 à 125 px (jusqu'à 280 px en collage).
- Texte de carte : 37 à 53 px. Les petites étiquettes du collage descendent à 21 px : en soutenance, viser 28 px minimum.
- Auteurs : 33 px. Encadrant : 40 px.
- Cartes : coins très arrondis, bandeau d'en-tête coloré d'environ 92 px, bordure 4 px, grille 2 x 2.
- Décors coupés par le bord, parfois en opacité 0,7. Étiquettes et photos inclinées de 1 à 6 degrés.

## Structure d'une soutenance
1. Titre : code matière, titre géant, auteurs, encadrant, logos si Idris les a.
2. Sommaire ou problématique illustrée.
3. Une idée par diapo : schéma illustré, avant / après, deux acteurs face à face, grille de 4 cartes, capture d'écran grand format avec une phrase.
4. Conclusion en 3 cartes.
5. Merci, avec les noms.
Numéroter en bas à droite. Pas deux mises en page identiques de suite, sauf une série numérotée. Ne jamais inventer un nom, une date ou un chiffre. Pas de tiret long dans les textes.

## Déroulé
Charger les schémas des outils Canva avant de les appeler.

1. **Contenu d'abord** : plan diapo par diapo avec les textes définitifs, courts.
2. **Lire le modèle** : read-design avec thumbnails sur toutes les pages. Noter pour chaque page sa mise en page et sa capacité (nombre de blocs, longueur des textes).
3. **Associer** chaque diapo du plan à la page du modèle la plus proche. Adapter le texte à la page, pas l'inverse.
4. **Créer la copie** : copy-design (design_id, page_numbers). Pour répéter ou réordonner des pages : merge-designs, qui demande l'accord explicite d'Idris sur les opérations exactes avant chaque appel.
5. **Éditer page par page** : read-design avec open_transaction pour obtenir les locator_id, puis edit-design avec finalize keep_open :
   - replace_text ou find_and_replace_text pour les textes
   - update_fill pour changer une photo, insert_fill pour en ajouter
   - position_element, resize_element (texte : largeur seulement), rotate_element, layer_element
   - recolor_element, insert_shape pour les cartes manquantes
   - delete_element pour ce qui ne sert pas (aucun texte d'exemple ou en anglais ne doit rester)
   - replace_speaker_notes
6. **Contrôler** la miniature de chaque page modifiée : débordement, mot coupé, chevauchement, décor sur le texte, contraste, orthographe. Corriger avant de passer à la suite.
7. **Montrer l'aperçu à Idris et attendre son accord**, puis finalize commit. Sans accord, ne pas enregistrer. Pour une simple lecture d'un design, fermer avec finalize cancel.
8. **Livrer** le lien Canva. Exporter en .pptx avec export-design (vérifier d'abord get-export-formats). Prévenir que PowerPoint peut remplacer des polices Canva.

## Images
Dans cet ordre :
1. Captures et photos d'Idris (indispensables pour un projet applicatif : les lui demander si elles manquent).
2. Images déjà présentes dans ses designs : réutiliser leur mediaId, vérifiable avec get-assets.
3. generate-image pour une illustration ou une photo manquante, dans le même style que le modèle.
4. upload-asset-from-url pour une image publique libre de droits.
Une photo doit parler du sujet : remplacer la lune, le riz ou les billets du modèle quand ils n'ont plus de rapport. Ne pas fabriquer de logo ni de personnage de marque.

## Quand utiliser create-design
Seulement si aucun modèle ne convient ou si Idris veut un style neuf. Passer le plan dans outline et un de ses designs dans references, puis relire et corriger chaque page comme ci-dessus. Ne pas appeler generate-design.
