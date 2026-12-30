[English](README.md)

# Accordeur de guitare

Un accordeur qui écoute le micro et s'installe sur iPhone et iPad comme une petite app. Il marche hors ligne après la première ouverture.

<img src="screenshot-fr.png" width="260" alt="L'accordeur avec un La trop bas de 18 cents">

## Ce qu'il fait

- Trouve la corde tout seul, ou reste sur celle que tu choisis
- 7 accordages : standard, drop D, demi-ton plus bas, un ton plus bas, DADGAD, open G, open D
- Diapason réglable de 430 à 450 Hz
- En français ou en anglais, avec un bouton pour changer
- Joue la note de référence quand tu touches une mécanique

Le son est analysé sur l'appareil. Rien n'est enregistré ni envoyé.

## L'installer sur iPhone ou iPad

1. Ouvre l'adresse GitHub Pages du projet dans Safari.
2. Partager > Sur l'écran d'accueil.
3. Lance l'app, appuie sur Démarrer, autorise le micro.

## Comment ça marche

Tout est dans `index.html`, sans dépendance. La hauteur de la note est trouvée avec une version simplifiée de l'algorithme YIN.

- `manifest.json` et `icon-*.png` : le nom et l'icône de l'app
- `sw.js` : le mode hors ligne

Pour tester sur un ordi : `python3 -m http.server`, puis http://localhost:8000. Le micro demande https ou localhost.
