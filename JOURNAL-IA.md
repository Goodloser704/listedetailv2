# Journal IA — Mini-TP 6 — Razafistialonina Tanelisoa Niaina

---

## Critique demandée à l'IA : « Fais une critique de ce ViewModel Kotlin/Compose »

Remarques produites par l'IA (sans réécriture du code) :

1. **`produits` est une liste codée en dur dans le ViewModel** — les données sont directement injectées depuis un objet statique. En production, un Repository fournirait les données.
2. **Pas d'injection de dépendances** — le ViewModel instancie lui-même ses données, ce qui le rend difficile à tester isolément.
3. **Pas de tests unitaires** — `ajouterAuPanier` ne dispose d'aucun test ; on ne vérifie jamais que `poidsPanierKg` s'incrémente correctement.
4. **`EtatUi` mélange données métier et état UI** — `produits` (données) et `poidsPanierKg` (état panier) vivent dans la même `data class` ; on pourrait les séparer.
5. **Pas de gestion d'erreur ni de cas limite** — `poidsKg` pourrait être négatif ou nul sans que le ViewModel le rejette.
6. **Pas de `asStateFlow()`** — la convention recommandée est `val uiState: StateFlow<EtatUi> = _uiState.asStateFlow()` pour garantir l'encapsulation du type.
7. **Le duo `_uiState` / `uiState` pourrait utiliser `asStateFlow()`** — sans cela, un cast `as MutableStateFlow` reste techniquement possible depuis l'extérieur.

---

## Tri des remarques

| # | Remarque | Pertinente ICI | Non pertinente ICI | Justification |
|---|----------|:--------------:|:------------------:|---------------|
| 1 | Données codées en dur | ✅ | | On voit directement pourquoi `produits` arrive dans le ViewModel — c'est observable dans le code du TP |
| 2 | Injection de dépendances | | ✅ | Hors périmètre : ce module n'aborde pas Hilt/Koin ni les Repository |
| 3 | Absence de tests unitaires | | ✅ | Hors périmètre : aucun framework de test n'est utilisé dans ce module |
| 4 | `EtatUi` mélange données et état | | ✅ | Hors périmètre : la séparation couches métier/UI relève d'une architecture avancée non traitée ici |
| 5 | Pas de validation de `poidsKg` | ✅ | | Pertinent : une valeur négative casserait silencieusement le panier — visible et corrigeable ici |
| 6 | `asStateFlow()` absent | ✅ | | Pertinent : c'est une bonne pratique Kotlin/Compose enseignable au niveau de ce module |
| 7 | Cast `MutableStateFlow` possible | ✅ | | Même raison que 6 — l'encapsulation du duo privé/public est le cœur du TODO 1 |

---

## Synthèse du tri (à recopier dans le formulaire)

L'IA a produit 7 remarques. Trois sont hors périmètre du module (injection de dépendances, Repository, tests unitaires) : ce sont des sujets réels en architecture Android, mais qui dépassent ce qui est enseigné ici. Les quatre remarques pertinentes portent sur des points directement visibles dans le code du TP : la liste codée en dur, l'absence de validation de l'argument, et l'utilisation de `asStateFlow()` pour renforcer l'encapsulation du duo `_uiState`/`uiState` qui est précisément l'objet du TODO 1.
