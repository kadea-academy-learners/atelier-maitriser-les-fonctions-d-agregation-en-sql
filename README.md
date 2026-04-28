# 🛠️ Atelier : Maîtriser les Fonctions d'Agrégation en SQL

**Durée estimée :** 1h00 à 1h30
**Niveau :** Débutant / Intermédiaire
**Prérequis :** Connaître les bases de SQL (`SELECT`, `FROM`, `WHERE`).

---

### 🎯 Objectifs Pédagogiques
À la fin de cet atelier, les participants seront capables de :
1. Comprendre le rôle des fonctions d'agrégation en SQL.
2. Utiliser les fonctions de base (`COUNT`, `SUM`, `AVG`, `MIN`, `MAX`) pour analyser un jeu de données.
3. Regrouper des données de manière logique en utilisant la clause `GROUP BY`.
4. Filtrer des résultats agrégés grâce à la clause `HAVING`.

---

### 📊 Contexte Pratique (Jeu de données)
Pour rendre l'atelier interactif, nous utiliserons une table fictive nommée `Ventes`. Voici sa structure pour les exercices :

* **id_vente** (Entier) : Identifiant unique de la vente.
* **produit** (Texte) : Nom du produit vendu.
* **categorie** (Texte) : Catégorie du produit (ex: Électronique, Vêtement, Alimentation).
* **quantite** (Entier) : Nombre d'articles vendus.
* **chiffre_affaires** (Décimal) : Montant total de la vente en euros.
* **date_vente** (Date) : Date de la transaction.

---

## 📝 Contenu de l'Atelier

### Partie 1 : Introduction aux Fonctions d'Agrégation
**Théorie :** Une fonction d'agrégation effectue un calcul sur un ensemble de valeurs (plusieurs lignes) et retourne une valeur unique (un résumé). 

**Les 5 fonctions principales :**
* `COUNT()` : Compte le nombre de lignes.
* `SUM()` : Calcule la somme totale d'une colonne numérique.
* `AVG()` : Calcule la moyenne d'une colonne numérique.
* `MIN()` : Trouve la valeur la plus petite.
* `MAX()` : Trouve la valeur la plus grande.

**Exemples Pratiques (Démonstration) :**

```sql
-- Combien de ventes ont été réalisées au total ?
SELECT COUNT(*) AS nombre_total_ventes 
FROM Ventes;

-- Quel est le chiffre d'affaires total généré ?
SELECT SUM(chiffre_affaires) AS revenu_total 
FROM Ventes;

-- Quel est le montant moyen d'une vente ?
SELECT AVG(chiffre_affaires) AS panier_moyen 
FROM Ventes;

-- Quels sont les montants de la vente la plus faible et la plus élevée ?
SELECT MIN(chiffre_affaires) AS pire_vente, MAX(chiffre_affaires) AS meilleure_vente 
FROM Ventes;
```

---

### Partie 2 : Le regroupement de données avec `GROUP BY`
**Théorie :**
Les fonctions d'agrégation prennent tout leur sens lorsqu'on les combine avec `GROUP BY`. Cette clause permet de créer des sous-groupes de données basés sur une ou plusieurs colonnes (ex: calculer le total *par catégorie*).

> **Règle d'or à rappeler :** Toute colonne présente dans le `SELECT` qui n'est pas dans une fonction d'agrégation **doit obligatoirement** apparaître dans le `GROUP BY`.

**Exemples Pratiques (Démonstration & Exercice) :**

```sql
-- Quel est le nombre d'articles vendus PAR catégorie ?
SELECT categorie, SUM(quantite) AS total_articles_vendus
FROM Ventes
GROUP BY categorie;

-- Quel est le chiffre d'affaires moyen PAR produit ?
SELECT produit, AVG(chiffre_affaires) AS CA_moyen
FROM Ventes
GROUP BY produit;
```

---

### Partie 3 : Filtrer les groupes avec `HAVING`
**Théorie :**
Faire la distinction cruciale entre `WHERE` et `HAVING` :
* `WHERE` filtre les lignes **avant** le regroupement (avant l'agrégation).
* `HAVING` filtre les groupes **après** le regroupement (sur le résultat de l'agrégation).

**Exemples Pratiques (Démonstration) :**

```sql
-- Afficher uniquement les catégories qui ont généré plus de 10 000€ de chiffre d'affaires
SELECT categorie, SUM(chiffre_affaires) AS revenu_total
FROM Ventes
GROUP BY categorie
HAVING SUM(chiffre_affaires) > 10000;

-- Exemple combinant WHERE, GROUP BY et HAVING :
-- On ne regarde que les ventes de 2023 (WHERE), groupées par produit (GROUP BY), 
-- en ne gardant que les produits vendus plus de 50 fois (HAVING).
SELECT produit, SUM(quantite) AS total_vendu
FROM Ventes
WHERE date_vente >= '2023-01-01' AND date_vente <= '2023-12-31'
GROUP BY produit
HAVING SUM(quantite) > 50;
```

---

### Partie 4 : Cas Pratique Final / Défi

* **Le défi :** "Le directeur des ventes souhaite obtenir un rapport montrant le chiffre d'affaires total et la quantité totale d'articles vendus pour chaque catégorie. Cependant, il ne veut voir que les catégories dont le chiffre d'affaires moyen par vente dépasse 50€. Triez le résultat par chiffre d'affaires total décroissant."

* **La solution attendue :**
```sql
SELECT 
    categorie, 
    SUM(chiffre_affaires) AS CA_Total, 
    SUM(quantite) AS Articles_Totaux
FROM Ventes
GROUP BY categorie
HAVING AVG(chiffre_affaires) > 50
ORDER BY CA_Total DESC;
```

---

### 🏁 Conclusion
* **Résumé :** Rappel rapide de l'ordre d'exécution d'une requête SQL (`FROM` -> `WHERE` -> `GROUP BY` -> `HAVING` -> `SELECT` -> `ORDER BY`).
