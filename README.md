# 🎯 Quisqueya Système Quiz

Une application console interactive qui permet de tester vos connaissances à travers différents thèmes et niveaux de difficulté. Le système inclut une gestion complète des scores, un classement des meilleurs joueurs et plusieurs modes de jeu adaptés à tous les niveaux.

## 📋 Table des matières

- [Aperçu](#aperçu)
- [Fonctionnalités](#fonctionnalités)
- [Prérequis](#prérequis)
- [Installation](#installation)
- [Structure du projet](#structure-du-projet)
- [Utilisation](#utilisation)
- [Modes de jeu](#modes-de-jeu)
- [Format des questions](#format-des-questions)
- [Système de scoring](#système-de-scoring)
- [Classement des meilleurs scores](#classement-des-meilleurs-scores)
- [Conseils de navigation](#conseils-de-navigation)
- [Algorithme de sélection aléatoire](#algorithme-de-sélection-aléatoire-des-questions)
- [Licence](#licence)
- [Remerciements](#remerciements)
- [Contributeurs](#contributeurs)
- [Support](#support)

## 🎮 Aperçu

Quisqueya Système Quiz est une application console interactive qui permet de tester vos connaissances à travers différents thèmes et niveaux de difficulté.

### Caractéristiques principales

- Questions organisées par thèmes personnalisables
- 3 niveaux de difficulté (Facile, Moyen, Difficile)
- Système de scoring automatique avec classement
- Interface console colorée et intuitive
- 100% Python pur (aucune dépendance externe)

## ✨ Fonctionnalités

### Système de jeu complet

- **Questions organisées par thèmes** : Histoire, Géographie, Culture générale, Sciences, Mathématiques, Informatique, etc.
- **3 niveaux de difficulté** : Facile, Moyen, Difficile avec équilibrage intelligent
- **Modes de jeu multiples** : Mode rapide (10 questions), personnalisé par thème, ou personnalisé classique
- **Interface colorée** : Navigation intuitive avec émojis et bordures stylisées

### Gestion des scores

- Sauvegarde automatique des résultats avec statistiques détaillées
- Classement dynamique avec médailles pour le top 3
- Filtrage par thème pour comparer vos performances par domaine
- Statistiques complètes : pourcentage de réussite, durée, date et heure

### Robustesse

- Validation des entrées avec gestion d'erreurs complète
- Support multiplateforme : Windows, Linux, macOS
- Chargement flexible : support de fichiers JSON multiples ou unique
- Encodage UTF-8 pour un affichage correct des caractères spéciaux
- Aucune dépendance externe : utilise uniquement la bibliothèque standard Python

## 📦 Prérequis

### Logiciels requis

- **Python 3.7 ou supérieur** (recommandé : Python 3.11 ou 3.12)
- Terminal UTF-8 pour l'affichage des caractères spéciaux et émojis
- Système d'exploitation : Windows, Linux, ou macOS

### IDEs et environnements recommandés

- Jupyter Notebook (inclus avec Anaconda)
- PyCharm
- Visual Studio Code (VS Code)
- Spyder (inclus avec Anaconda)
- Et autres

### Dépendances Python

Ce projet utilise uniquement la bibliothèque standard Python, aucune installation de package externe n'est nécessaire :

```python
# Modules utilisés (tous inclus dans Python)
import json              # Manipulation JSON
import glob              # Recherche de fichiers
import os                # Opérations système
import random            # Génération aléatoire
import time              # Gestion du temps
import threading         # Gestion concurrence
from dataclasses import dataclass  # Python 3.7+
from datetime import datetime      # Gestion des dates
from typing import List, Optional  # Annotations de type
```

## 🚀 Installation

### Installation rapide

1. **Téléchargez le projet**

   Via Github : [https://github.com/SmaylyOps/Quisqueya-Systeme-Quiz-application-Console](https://github.com/SmaylyOps/Quisqueya-Systeme-Quiz-application-Console/tree/5323140805969a2f948baf14e293e8a4f3a7d4b4/quisqueya_quiz)

2. **Vérifiez la structure des fichiers**

   Assurez-vous que les fichiers suivants sont présents : `main.py`, `models.py`, `question_bank.py`, `quiz.py`, `storage.py`, `utils.py`, `questions.json`

3. **Lancez l'application**

   ```bash
   python main.py
   ```

## 📁 Structure du projet

```
quisqueya_quiz/
│
├── main.py              # Point d'entrée principal (OBLIGATOIRE)
├── models.py            # Modèle de données Question (OBLIGATOIRE)
├── question_bank.py     # Gestion de la banque de questions (OBLIGATOIRE)
├── quiz.py              # Logique du jeu (OBLIGATOIRE)
├── storage.py           # Persistance des scores (OBLIGATOIRE)
├── utils.py             # Fonctions réutilisables (OBLIGATOIRE)
│
├── questions/           # Dossier contenant les fichiers JSON
│   └── questions.json   # Fichier questionnaires
│
├── scores/              # Scores sauvegardés (créé automatiquement)
└── README.pdf           # Documentation du projet
```

### Description des modules

| FICHIER       | RÔLE | PEUT ÊTRE SUPPRIMÉ |
|------------------------|--------------------------------------|------------------------------------------|
| **main.py**            | Point d'entrée, menus principaux     | ❌ NON - Le programme ne démarre pas    |
| **models.py**          | Définition de la classe Question     | ❌ NON - Erreur d'import                |
| **question_bank.py**   | Chargement et gestion des questions  | ❌ NON - Erreur d'import                |
| **quiz.py**            | Déroulement d'une partie             | ❌ NON - Erreur d'import                |
| **storage.py**         | Sauvegarde et chargement des scores  | ❌ NON - Erreur d'import                |
| **utils.py**           | Fonctions d'aide (input, clear, etc.)| ❌ NON - Erreur d'import                |
| **questions.json**     | Fichier de questions                 | ❌ NON - Aucune question disponible     |
| **scores**             | Fichier des scores                   | ✅ OUI - Sera recréé automatiquement    |

> **IMPORTANT** : Tous les fichiers `.py` sont indispensables. Supprimer n'importe lequel causera un crash immédiat avec `ImportError`.

## 🎯 Utilisation

### Démarrage rapide

```bash
python main.py
```

### Navigation dans les menus

#### Écran d'accueil

```
╔═══════════════════════════════════════╗
║                                       ║
║ BIENVENUE DANS QUISQUEYA SYSTÈME QUIZ ║
║                                       ║
╚═══════════════════════════════════════╝

Appuyez sur [ENTRÉE] pour commencer
```

#### Menu Principal

```
╔═══════════════════════════════════════╗
║ QUISQUEYA SYSTÈME QUIZ - MENU PRINCIPAL ║
╚═══════════════════════════════════════╝

1) Jouer
2) Classement / Scores
3) Instructions / Aide
4) Quitter

────────────────────────────────────────
➤ Votre choix (1-4) :
```

#### Menu Jouer

```
╔════════════════════════╗
║     MENU JOUER        ║
╚════════════════════════╝

1) Mode rapide (10 questions)
2) Mode personnalisé
0) ← Retour au menu principal

────────────────────────────────────────
➤ Votre choix :
```

#### Sous-menu Mode Personnalisé

```
╔════════════════════════════╗
║    MODE PERSONNALISÉ      ║
╚════════════════════════════╝

1) Jouer par thème
2) Mode personnalisé classique (tous thèmes)
0) ← Retour

────────────────────────────────────────
➤ Votre choix :
```

## 🎲 Modes de jeu

### Mode rapide
10 questions aléatoires tous thèmes confondus

### Mode personnalisé par thème
Choisissez votre thème préféré (Histoire, Géographie, etc.)

### Mode personnalisé classique
Sélectionnez le nombre de questions et le niveau de difficulté

## 📝 Format des questions

### Exemple de question affichée

```
Question 3/10 [Histoire - Moyen]
────────────────────────────────────────
Qui a proclamé l'indépendance d'Haïti en 1804 ?

1) Toussaint Louverture
2) Dessalines
3) Henri Christophe
4) Pétion

Ta réponse (nombre) : 2

✓ Bonne réponse !
```

### Structure JSON standard

Dans le fichier `questions.json`, les questions doivent suivre ce format :

```json
[
  {
    "question": "Qui a proclamé l'indépendance d'Haïti en 1804 ?",
    "options": [
      "Toussaint Louverture",
      "Dessalines",
      "Henri Christophe",
      "Pétion"
    ],
    "correct_answer": 1,
    "theme": "Histoire",
    "difficulty": "Moyen"
  }
]
```

## 🏆 Système de scoring

### Résumé de fin de partie

```
=== Résumé de la partie ===
Joueur : Alice
Bonnes réponses : 8/10 (80.0%)
Mauvaises réponses : 2/10
Score total : 8
Durée : 125 s

Score enregistré.

Appuie sur Entrée pour revenir au menu principal...
```

## 📊 Classement des meilleurs scores

```
Combien de scores voulez-vous voir ? (1-50, défaut: 10) : 5
Filtrer par thème ? (nom exact ou vide pour tous) : Histoire

────────────────────────────────────────
Thème : Histoire
────────────────────────────────────────

🥇 Alice
   Score : 10 points
   Réussite : 10/10 (100.0%)
   Date : 2024-12-07
   Thème : Histoire

🥈 Bob
   Score : 9 points
   Réussite : 9/10 (90.0%)
   Date : 2024-12-06
   Thème : Histoire
```

## 💡 Conseils de navigation

- Tapez le numéro de votre choix et appuyez sur **Entrée**
- Le chiffre **0** permet généralement de revenir en arrière
- **Ctrl+C** annule l'opération en cours (l'application vous ramènera au menu)
- Lisez bien chaque question avant de répondre !
- Pour le classement, laissez le champ thème vide pour voir tous les scores

## 🔀 Algorithme de sélection aléatoire des questions

L'application utilise un algorithme intelligent de sélection aléatoire des questions, implémenté dans la méthode `sample_questions()` du fichier `question_bank.py`.

### Principe de fonctionnement

#### Mode Équilibré (`balanced=True`)

Répartit les questions selon les niveaux de difficulté :
- **4 questions Faciles**
- **4 questions Moyennes**
- **2 questions Difficiles**

Classification par niveau :

```python
by_level = {
    "Facile": [questions de niveau facile],
    "Moyen": [questions de niveau moyen],
    "Difficile": [questions de niveau difficile]
}
```

#### Mode Aléatoire Simple (`balanced=False`)

Sélection purement aléatoire sans considération du niveau.

Si moins de questions que demandé :

```python
if len(pool) <= count:
    random.shuffle(pool)
    return pool[:count]
```

Échantillonnage aléatoire sans remise :

```python
return random.sample(pool, count)
```

### Fonctions Python utilisées

- `random.sample(liste, n)` : Sélectionne n éléments aléatoires **SANS remise** (pas de doublon)
- `random.shuffle(liste)` : Mélange une liste en place de manière aléatoire

### Avantages de cet algorithme

- ✅ Garantit l'unicité des questions (pas de répétition dans une partie)
- ✅ Ordre totalement aléatoire à chaque nouvelle partie
- ✅ Équilibrage intelligent selon la difficulté (en mode équilibré)
- ✅ Performance optimale même avec une grande banque de questions
- ✅ Respect de la limite maximale de 10 questions par partie

## 📄 Licence

Ce projet est fourni tel quel, libre d'utilisation et de modification.

## 🙏 Remerciements

Nous tenons à remercier chaleureusement :

- **Dr Rony DUPUY** pour son cours "Introduction au Python" qui a fourni les bases solides nécessaires à la réalisation de ce projet.
- **Professeur Jean Andris Adams** pour avoir expliqué et enseigné l'algorithme de sélection aléatoire en cours, concepts fondamentaux qui ont permis l'implémentation de la fonctionnalité de sélection intelligente des questions dans ce projet.

## 👥 Contributeurs

- **Jorguinio MARCELIN** (FSGA – Génie Informatique)  
  Code étudiant: MA 245-905

- **Smayly Chrislend DUMEZIL** (FSGA – Génie Électrique)  
  Code étudiant: DU 216-309

## 📧 Support

Pour toute question ou problème, consultez :

- **Smayly Chrislend DUMEZIL** : [dumezilsmaylychrislend@gmail.com](mailto:dumezilsmaylychrislend@gmail.com)
- **Jorguinio MARCELIN** : [Jorguiniomarcelin001@gmail.com](mailto:Jorguiniomarcelin001@gmail.com)

---

**Bon Quiz ! 🎓🎉**
