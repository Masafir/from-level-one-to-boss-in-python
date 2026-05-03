# 📝 Rapport de Correction — Exercice 03 : Game Score Tracker
**Date :** 03/05/2026  
**Module :** 01-ecosysteme-et-tooling  
**Note Globale :** 7.5/10  

---

## 📊 Résumé de l'évaluation

| Critère | Appréciation |
|---------|--------------|
| **Logique** | ✅ **Solide.** Tu as bien compris comment manipuler les listes et dictionnaires. |
| **Fonctionnalité** | ✅ **Complète.** Toutes les fonctions sont implémentées et la structure factorisée (`filter_scores_by_game`) est intelligente. |
| **Bugs** | ⚠️ **Présents.** Quelques erreurs critiques (division par zéro, syntaxe f-string) empêcheraient le code de tourner dans tous les cas. |
| **Style** | 🔄 **Améliorable.** Utilisation de constructions Python "old-school" alors qu'il existe des versions plus modernes et lisibles. |

---

## 🚨 Bugs Critiques à Corriger (Bloquants)

Ces points font planter le code ou produisent des résultats faux.

### 1. Division par zéro dans `get_stats`
- **Le problème :** Si aucun score n'existe, `total_games = 0`. La ligne `sum(...) / 0` lève une `ZeroDivisionError`.
- **La correction :** Vérifier si la liste est vide avant de calculer la moyenne.
  ```python
  if total_games == 0:
      return {"total_games": 0, "average_score": 0, ...}
  ```

### 2. Syntaxe F-String invalide dans `display_leaderboard`
- **Le problème :** Ligne 194 : `f"... {s["player"]} ..."`.
- **Pourquoi ça plante :** En Python, on ne peut pas utiliser des guillemets doubles à l'intérieur d'une f-string délimitée par des guillemets doubles.
- **La correction :** Utiliser des guillemets simples pour les clés du dictionnaire.
  ```python
  f"... {s['player']} ..."
  ```

### 3. Affichage "None" quand `game` est vide
- **Le problème :** Ligne 188 : `f"LEADERBOARD — {game}"`. Si `game` est `None`, ça affiche littéralement "None".
- **La correction :** Utiliser une valeur par défaut.
  ```python
  title = game if game else "Tous les jeux"
  f"LEADERBOARD — {title}"
  ```

### 4. Format JSON illisible
- **Le problème :** Ligne 59 : `json.dumps(scores)`. Le fichier `scores.json` sera écrit sur une seule ligne.
- **La correction :** Ajouter l'indentation demandée.
  ```python
  json.dumps(scores, indent=2)
  ```

---

## 💡 Améliorations de Code ("Pythonic Style")

Ces changements ne sont pas obligatoires pour que le code marche, mais ils font la différence entre un code "étudiant" et un code "pro".

| Ton Code (Actuel) | Version Améliorée (Pythonique) | Pourquoi ? |
|-------------------|--------------------------------|------------|
| `if game != None:` | `if game:` | En Python, `None` est "Falsy". C'est le standard. |
| `new_score = {}`<br>`new_score['a'] = 1` | `new_score = {'a': 1}` | Initialiser le dictionnaire directement est plus clair. |
| `Path.read_text(FILE)` | `FILE.read_text()` | `Path` est un objet orienté objet, on l'utilise comme tel. |
| `filtered_scores.sort(...)`<br>`return filtered_scores[:limit]` | `return sorted(..., reverse=True)[:limit]` | `sorted()` crée une nouvelle liste, évitant les effets de bord. |
| `list(map(...))` | `[x['score'] for x in scores]` | Les *List Comprehensions* sont souvent préférées à `map` pour la lisibilité. |

---

## 🔍 Analyse Détaillée par Fonction

### `load_scores` & `save_scores`
- **Note : 8/10**
- **Positif :** Bonne gestion du fichier manquant.
- **À faire :** Ajouter `indent=2` et `ensure_ascii=False` dans `save_scores` pour gérer les accents (ex: "Invaders" vs "Invadérs").

### `add_score`
- **Note : 8.5/10**
- **Positif :** Logique d'ajout et de timestamp correcte.
- **À faire :** Nettoyer les prints de debug avant de considérer le code comme fini.

### `filter_scores_by_game` (Ton utilitaire perso)
- **Note : 9.5/10**
- **Positif :** **Excellente idée !** Factoriser la logique de filtrage montre que tu penses à la réutilisabilité (DRY - Don't Repeat Yourself).

### `get_top_scores`
- **Note : 8/10**
- **Positif :** Logique de tri et de slicing correcte.
- **À faire :** Remplacer `game.exist()` (qui n'existe pas sur un string) par `if game:`.

### `get_stats`
- **Note : 7/10**
- **Positif :** Utilisation correcte de `set()` pour les joueurs uniques.
- **Négatif :** Le bug de division par zéro est critique ici. C'est le point principal à retenir.

### `display_leaderboard`
- **Note : 6/10**
- **Positif :** Effort de formatage visuel.
- **Négatif :** Problèmes de syntaxe F-string et gestion du `None`.

---

## 🎓 Concepts Clés à Retenir (Cheat Sheet)

1.  **Vérifier si une variable existe :**
    - ❌ `if x != None:`
    - ✅ `if x:`

2.  **Iterators vs Lists :**
    - `map()` et `filter()` retournent des **Iterators** (consommables une seule fois).
    - Pour les réutiliser, il faut les convertir : `list(map(...))`.
    - Ou utiliser une **List Comprehension** : `[... for ... in ...]`.

3.  **Tri en Python :**
    - `list.sort()` : Modifie la liste sur place, retourne `None`.
    - `sorted(list)` : Retourne une **nouvelle** liste triée.

4.  **F-Strings et Dictionnaires :**
    - Si la f-string utilise `"..."`, utilisez `'...'` pour les clés du dict.
    - ✅ `f"Bonjour {user['name']}"`

---

**Prochain exercice :** Prêt pour le suivant ? N'oublie pas d'appliquer ces corrections avant de passer à la suite pour bien ancrer les bonnes habitudes ! 🚀