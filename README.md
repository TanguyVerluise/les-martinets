# Les Martinets

Page de présentation du domaine pour les architectes et les artisans : le lieu, les trois bâtiments (l'aile, la vinaigrerie, la Grand'Maison), le calendrier et le contact.

Un seul fichier HTML, sans outil de construction : `index.html` contient le texte, la mise en page (CSS) et un petit script (galerie, agrandissement des images). Les photos sont dans `img/`.

## Modifier la page

1. Modifier `index.html` (directement sur GitHub avec le crayon, ou en local).
2. Enregistrer par un commit sur la branche `main`.
3. Vercel met le site à jour tout seul, en une minute environ.

Pour tester une modification sans toucher au site en ligne, travailler sur une autre branche : Vercel en fait une adresse de prévisualisation.

Pour voir la page en local : ouvrir `index.html` dans un navigateur.

## Ajouter ou remplacer une photo

- Format JPEG (pas de HEIC), 1 400 px de large au plus, autour de 300 Ko.
- La déposer dans `img/`, puis la référencer dans `index.html` : `<img src="img/nom.jpg" alt="description de la photo" loading="lazy">`.
- Ajouter `data-zoom` sur la balise `img` pour qu'elle s'agrandisse au clic.
- Pas de photo où l'on reconnaît une personne de la famille.

## Typographie

Le texte suit la typographie française. Dans le HTML, les espaces insécables s'écrivent en entités, pour rester visibles à la relecture :

- `&nbsp;` avant `:` et à l'intérieur des guillemets : `mot&nbsp;: suite`, `«&nbsp;citation&nbsp;»`
- `&#8239;` (espace fine) avant `;` `!` `?` `%`
- entre un nombre et son unité : `21,5&nbsp;m`, `40&nbsp;k€`

## Ce que la page ne dit pas

La page est publique (non référencée par les moteurs de recherche, mais lisible par toute personne qui a le lien). Elle ne mentionne ni les propriétaires, ni les prix, ni le financement, ni le montage juridique, ni la succession. Pour l'aile, on parle d'« accueillir des hôtes », sans qualification juridique (la destination n'est pas tranchée).
