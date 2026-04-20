# 🌐 TP 2 : Web Sémantique - Évaluation et Transformation XML (XSLT & XPath)

![XML](https://img.shields.io/badge/XML-Standard-orange?style=for-the-badge&logo=xml)
![XSLT](https://img.shields.io/badge/XSLT-Transformation-blue?style=for-the-badge)
![XPath](https://img.shields.io/badge/XPath-Requêtes-brightgreen?style=for-the-badge)

Bienvenue dans ce dépôt ! Ce répertoire contient l'ensemble des travaux et exercices réalisés lors du **TP 2** du module de **Web Sémantique**. L'objectif central de ce TP est de mettre en pratique l'interrogation et la transformation de documents XML via les protocoles et langages standards du W3C.

---

## 🎯 Objectifs Pédagogiques

- **Structuration de données** : Comprendre et appliquer les bonnes pratiques pour construire des documents XML valides.
- **Requêtage avec XPath** : Apprendre à naviguer de manière fluide au sein de hiérarchies complexes pour extraire des chemins d'information précis.
- **Transformation avec XSLT** : Assimiler les notions de *templates* et de feuilles de style pour transposer les données brutes (XML) vers un format de présentation agréable et interprétable par les utilisateurs (HTML).

---

## 📂 Contenu du Projet et Exercices

Ce projet se divise en trois exercices distincts permettant de couvrir de multiples cas d'usage :

### 📚 1. Gestion d'une Bibliothèque (`biblio.xml` & `biblio.xsl`)
Création d'un annuaire de livres où des données structurées brutes sont transformées en un catalogue propre. 
- **Ce qui a été réalisé :** Extraction dynamique du titre, nom de l'auteur et numéro de référence. Application d'une feuille de style simple pour la présentation.

### 🍝 2. Recette de Cuisine Interactive (`spaghetti.xml` & `spaghetti.xsl`)
Mise en page riche et stylisée d'une recette détaillée de "Spaghetti Bolognese". 
- **Ce qui a été réalisé :** Ce module isole et sublime la fiche technique (temps de préparation, difficulté), génère un tableau clair listant les quantités d'ingrédients à partir d'attributs XML, et numérote de façon pertinente les étapes de préparation.

### 🎬 3. Base de données Cinématographique (`grandprix.xml`)
Document offrant une structure volontairement plus profonde (et sans mise en forme visuelle) dans le but d'y appliquer des requêtes **XPath** avancées. 
- **Ce qui a été réalisé :** Préparation du fichier pour l'exploration des balises `<cast>`, des attributs sur les rôles *leading* ou *supporting*, et de la hiérarchie de l'équipe de production.

---

## 📸 Aperçu des Résultats (Rendus HTML)

Voici les résultats visuels obtenus une fois les transformations XSLT appliquées par le navigateur aux documents XML bruts.

#### Rendu du Catalogue de la Bibliothèque :
> L'affichage épuré met en évidence la distinction entre les éléments textuels et leurs références grâce à des balises formatées dynamiquement.

![Rendu Bibliothèque](./biblio_result.png)

#### Rendu de la Recette de Spaghetti :
> Un tableau dynamique et des polices choisies soulignent la structuration hiérarchique complexe de la recette extraite depuis le XML original.

![Rendu Recette Spaghetti](./spaghetti_result.png)

---

## ⚙️ Instructions d'Exécution

En raison des règles de sécurité web récentes empêchant l'accès croisé aux fichiers locaux (*CORS*), l'ouverture d'un fichier XML faisant appel à un fichier XSLT local par simple double-clic n'est généralement plus autorisée par les navigateurs modernes. 

Pour observer par vous-même les transformations de manière fluide de façon locale :

1. **Lancez un serveur local minimaliste** dans le répertoire du projet via Python :
   ```bash
   python -m http.server 8080
   ```
2. **Accédez aux documents depuis votre navigateur** : 
   - [http://localhost:8080/spaghetti.xml](http://localhost:8080/spaghetti.xml)
   - [http://localhost:8080/biblio.xml](http://localhost:8080/biblio.xml)

---
*Travail réalisé dans le cadre de la filière Master SDIA - ENSET Mohammedia.*
