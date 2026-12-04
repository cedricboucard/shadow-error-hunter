# 🛰️ Shadow Error Hunter — Simulateur Support N1

Jeu éducatif en français pour apprendre à reconnaître les **codes erreur de Shadow PC** et les procédures de dépannage associées, façon technicien support niveau 1.

▶️ **Jouer : https://cedricboucard.github.io/shadow-error-hunter/**

![Mode Ticket : un message utilisateur, quatre codes au choix, puis la fiche officielle de dépannage](docs/mode-ticket.jpg)

> Projet pédagogique **non officiel**, sans lien avec Shadow. Les fiches résument les articles publics de la section [Codes erreur du Centre d'aide Shadow](https://support.shadow.tech/hc/fr/sections/32543328888465-Codes-erreur). En cas de doute, l'article officiel fait foi : chaque fiche renvoie vers sa source.

## Modes de jeu

### 🔎 Mode Devinette
Un code erreur est tiré au sort. Tu dois trouver le code exact (`S-101`, `L-111`, `R-300`, `VD-100`…) à l'aide de trois indices progressifs :

1. le **symptôme** vu côté utilisateur ;
2. la **famille** du code (préfixe et format) ;
3. la **manipulation** recommandée par le support.

Une bonne réponse rapporte 100, 60 ou 30 points selon le nombre d'indices débloqués. Chaque mauvaise réponse coûte 15 points, avec 3 essais par manche. La saisie est tolérante : `r:-1`, `s101` ou `VD 100` sont acceptés.

<img src="docs/mode-devinette.jpg" alt="Mode Devinette : indices progressifs et saisie du code" width="640">

### 🎫 Mode Ticket
Un message d'utilisateur réaliste arrive sur `#support-fr`. Tu as **15 secondes** pour choisir le bon code parmi 4. Seuls les codes sont affichés : les intitulés apparaissent après ta réponse. Plus tu réponds vite, plus tu marques. Les touches `1` à `4` du clavier fonctionnent.

### 📚 Lexique
Toutes les fiches sont consultables librement, avec une recherche par code ou par mot-clé (*BSOD*, *Netflix*, *VPN*, *pilotes*…) et un filtre par famille. Chaque fiche donne la signification, la cause technique, la procédure pas à pas et le lien vers l'article officiel.

## Score, séries et grades

<img src="docs/accueil.jpg" alt="Écran d'accueil : choix du mode et liste des grades" width="640">

- Une partie dure **10 manches**.
- Chaque bonne réponse consécutive ajoute un bonus de série de +10 points, plafonné à +100.
- Le grade dépend du score de la partie :

| Score | Grade |
|---|---|
| 0+ | Stagiaire Garde de Nuit |
| 350+ | Technicien Support N1 |
| 750+ | Sauveur de Strasbourg |
| 1150+ | Architecte Datacenter |

En fin de partie, le bouton **« Copier mon score pour Discord »** génère un résumé façon Wordle :

```
🛰️ Shadow Error Hunter · Mode Ticket ⏱️
🟩🟩🟨🟥🟩🟩🟩🟨🟩🟩
🎯 8/10 · 950 pts · série max 🔥5
🏅 Sauveur de Strasbourg
https://cedricboucard.github.io/shadow-error-hunter/
```

Les records sont enregistrés dans le navigateur (`localStorage`).

## Codes couverts

38 fiches, 99 codes, répartis en familles :

| Famille | Domaine | Exemples |
|---|---|---|
| `A-` | Authentification et compte | A-100, A-102/105/106/108, A-402, A-403, A-429, A-432, A-468, A-469, A-504, A-599 |
| `G-` | État de la machine | G-468 |
| `L-` | Launcher et lancement du flux | L-100/101, L-104/105, L-108, L-110, L-111, L-200/500, L-201/202, L-203 |
| `R-` | Rendu et réception du stream | R-1, R-2, R-101, R-103, R-105, R-108/109/110, R-113, R-200, R-300/301, R-600 à R-633, R-700 |
| `S-` | Services de streaming côté Shadow PC | S-101, S-102, S-103 |
| `U-` | Mises à jour et Recovery Mode | U-101 à U-106, U-200 à U-207, U-250 à U-254, U-299 |
| `V-` | Délai de connexion du launcher | V-100, V-101, V-201 |
| `VD-` | Communication avec le backend | VD-100 |

Les libellés de familles sont une interprétation déduite des articles : le Centre d'aide ne les définit pas lui-même.

## Technique

- Un seul fichier `index.html` (HTML, CSS et JavaScript), sans dépendance ni étape de build.
- Interface sombre responsive, pour ordinateur et mobile.
- Les données des fiches se trouvent dans le tableau `DB` du script : pour ajouter ou corriger un code, il suffit de modifier l'entrée correspondante.

Pour jouer en local, ouvre simplement `index.html` dans un navigateur.

## Mettre à jour le site

Le site est publié par GitHub Pages depuis la racine de la branche `main`. Tout push sur `main` met le site à jour en une minute environ.
