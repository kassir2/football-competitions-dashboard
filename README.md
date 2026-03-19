# football-competitions-dashboard
Dashboard BI sur les compétitions internationales de football (1872–2026) - Projet Business Intelligence
# ⚽ Dashboard BI – Analyse des compétitions internationales de football (1872–2026)

**Auteur : Kassir Tidjani**  
**Outil BI utilisé : Google Looker Studio**  
**Formation : Business Intelligence – Projet Dashboard**  

---

## 📌 1. Présentation du projet

L’objectif de ce projet est de créer un _Dashboard Business Intelligence_ interactif permettant d’analyser les compétitions internationales de football depuis 1872 jusqu’à 2026.  
Le travail inclut :

- Importation, nettoyage et préparation des données  
- Création d’un dashboard respectant les bonnes pratiques BI  
- Mise en place de filtres interactifs  
- Analyse visuelle des compétitions (matchs, buts, pays…)  
- Livraison d’une documentation professionnelle

---

## 📌 2. Choix de la source de données

La source de données utilisée provient de Kaggle :  
👉 **International Football Results from 1872 to 2026**  
Ce dataset contient plus de **49 000 matchs internationaux** avec les informations suivantes : date du match, équipes, scores, pays, villes, et surtout le nom de la **compétition** (tournament).  
[1](https://imieparis-my.sharepoint.com/personal/kassir_tidjani_imie-paris_fr/Documents/Fichiers%20Microsoft%20Copilot%20Chat/Projet-Business_Intelligence.pdf)

Ce dataset a été choisi car :

- Il couvre plus de 150 ans de compétitions internationales  
- La colonne *tournament* permet d’analyser les compétitions en profondeur  
- Les données sont propres, bien structurées et complètes  
- Il est parfaitement adapté à une analyse BI multi-dimensionnelle  

---

## 📌 3. Méthode d’ingestion des données

### 🟦 Étape 1 — Téléchargement du dataset  
Téléchargé depuis Kaggle puis extrait dans un dossier local contenant :  
- results.csv  
- goalscorers.csv  
- shootouts.csv  
- former_names.csv  

Le fichier principal utilisé pour le dashboard est : **results.csv**

### 🟦 Étape 2 — Import dans Google Sheets  
1. Ouvrir Google Sheets  
2. Fichier → Importer  
3. Importer `results.csv`  
4. Paramètres d’import :  
   - Séparateur automatique  
   - Convertir les nombres  
   - Convertir les dates  

### 🟦 Étape 3 — Connexion à Looker Studio  
1. Ouvrir Looker Studio  
2. Créer un rapport  
3. Ajouter une source → Google Sheets  
4. Sélectionner le fichier + l’onglet *results*

### 🟦 Étape 4 — Création des champs calculés  
Création d’un champ pour calculer les buts totaux :
