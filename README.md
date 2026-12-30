# Portfolio Quentin BRARD : V1 (v1.23, 30/12/2026)

Site d'une page. Deux fichiers à mettre en ligne, dans le même dossier :

- `index.html` : tout le site (HTML, CSS, JS et police JetBrains Mono intégrée)
- `og-image.png` : image d'aperçu du lien (WhatsApp, LinkedIn). Son adresse complète est écrite en haut de `index.html` : `https://quentinb.live/og-image.png`

## À ne pas casser

- Un seul fichier HTML, sans dépendance externe
- Interface en anglais, strictement en noir et blanc, sans arrondis
- 59 projets (27 / 21 / 11). Leur ordre est voulu : les plus importants d'abord, avec un peu de chronologie
- L'e-mail n'est jamais écrit en clair dans le code

## Comportements

- Arrivée : glitch du logo une seule fois (environ 0,75 s), strobe d'environ 15 Hz (pas de 28 ms), logo noir
- Descente : le strobe s'éteint définitivement
- Remontée : logo blanc sur noir, en fondu, sans strobe. Recharger la page en haut relance tout
- Catégories : le survol inverse les couleurs, le clic ouvre avec glitch, `Escape` ferme
- Glitch ASCII : 2 à 4 endroits au hasard, rythme irrégulier, plus une rafale de 5 lignes toutes les 30 s environ
- « Réduire les animations » activé : ni strobe ni glitch, logo blanc

## Modifier

- Ajouter un projet : copier une ligne `<li class="project-row">`. Les compteurs se recalculent seuls
- Régler le glitch du texte : bloc `AMBIENT GLITCH` dans le script
- Régler le glitch du logo : `POWER`, `DURATION`, `HOLD` dans le bloc `LOGO GLITCH`

## Décisions prises

- Pas d'images de projets, pas de détail des rôles, pas d'indicateur `SCROLL`, pas d'écran d'avertissement avant le strobe
- Strobe à 18 Hz exact essayé puis rejeté : irrégulier à l'écran
- Signal régulier sur la ligne `+-----+` essayé puis rejeté
