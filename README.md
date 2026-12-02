# FireShield — Interface Web pour Abri Anti-Incendie Connecté

Interface web de supervision et de gestion d'alertes réalisée dans le cadre du projet de **Baccalauréat Technologique STI2D (spécialité SIN — Systèmes d'Information et Numérique)** au Lycée Polyvalent Antoine-Bourdelle (Montauban).

## Objectif du projet

Concevoir une interface web claire et réactive pour suivre en temps réel l'état d'un **abri anti-incendie connecté** (capteurs sur microcontrôleur Arduino / ESP32) :
- visualisation des mesures environnementales (température, fumée, état des capteurs),
- localisation sur carte interactive (**Leaflet.js**),
- graphiques de suivi (**Chart.js**),
- interface dédiée au déclenchement et au suivi d'alertes par zones.

## Structure du projet

| Fichier | Rôle |
|---|---|
| `index.html` & `accueil.css` | Page d'accueil, présentation du dispositif, carte Leaflet et aperçu des indicateurs |
| `tableau-de-bord.html` & `tableau-de-bord.css` | Tableau de bord détaillé avec graphiques Chart.js et historique d'alertes |
| `alerte.html` & `alerte.css` | Panneau de déclenchement et gestion des alertes par zone (incendie, sécurité, secours) |
| `assets/abri-incendie.png` | Visuel d'illustration de l'abri |

## Technologies utilisées

- **Front-end** : HTML5, CSS3, JavaScript
- **Bibliothèques** : [Chart.js](https://www.chartjs.org/), [Leaflet.js](https://leafletjs.com/)
- **Contexte matériel (projet complet STI2D SIN)** : capteurs environnementaux, Arduino / ESP32 (C), stockage et interface web

## Aperçu en local

Ouvrir directement `index.html` dans un navigateur, ou lancer un serveur statique local :

```bash
python3 -m http.server 8000
```

Puis consulter `http://localhost:8000`.
