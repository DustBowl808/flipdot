# Flip dot

Simulateur de panneau mécanique dans le navigateur, en un seul fichier HTML, en français ou en anglais.

**En ligne :** https://dustbowl808.github.io/flipdot/

## Deux panneaux
- **Flip dot** : grille de 84 × 24 pastilles qui basculent colonne par colonne, police 5×7.
- **Split-flap** : 22 × 6 palettes qui défilent dans l'ordre jusqu'au bon caractère (format Vestaboard), avec tuiles de couleur.

Le bruit de clac est synthétisé en Web Audio (touchez la page pour l'activer).

## Ce qu'il affiche
- **Texte libre** (accents retirés, majuscules)
- **Horloge** avec date en français
- **Météo** de plusieurs villes via [Open-Meteo](https://open-meteo.com/) (sans clé)
- **NASA** : image du jour (APOD), astéroïdes du jour (NeoWs), position de l'ISS ([wheretheiss.at](https://wheretheiss.at/)). Clé `DEMO_KEY` par défaut, limitée à 30 appels/heure ; une clé gratuite s'obtient sur [api.nasa.gov](https://api.nasa.gov/).
- **Passages de l'ISS** au-dessus de chez toi (calcul orbital avec [satellite.js](https://github.com/shashwatak/satellite-js) et l'orbite publiée par [CelesTrak](https://celestrak.org/)), liste des 3 prochains jours, passages visibles à l'œil nu, et **alerte** : le panneau affiche le compte à rebours, sonne et envoie une notification du navigateur, tant que la page est ouverte
- **Citations** tirées au hasard de philosophes grecs présocratiques (Héraclite, Parménide, Démocrite…) et stoïciens (Épictète, Sénèque, Marc Aurèle…), en traduction libre (20 par auteur, 320 en tout), et des pensées de **Mark Fisher** et **Philip K. Dick**, reformulées avec nos mots (signées « d'après », ce ne sont pas des citations exactes)
- **Animations** : vagues, plasma, spirale, pluie, scanner, jeu de la vie, étoiles
- **Rotation** entre les écrans, **plein écran** pour une TV

Langue français / anglais (interface, panneau et citations). Réglages (mode, langue, texte, ville, clé, couleur, vitesse, volume) gardés dans le navigateur.

## Utilisation
Ouvrir `index.html` dans un navigateur, ou la page GitHub Pages ci-dessus.

## Inspirations
[scottbez1/splitflap](https://github.com/scottbez1/splitflap), [FiestaBoard](https://github.com/Fiestaboard/FiestaBoard), [FlappyBoards](https://flappyboards.vercel.app/), [Clacker](https://github.com/NakliTechie/Clacker).
