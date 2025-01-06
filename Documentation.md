# Documentation pour le Wiki GitHub

## **1. Fonctionnalités (SMART)**

### **1.1 Consolidation des fichiers CSV**
- **Objectif** : Regrouper plusieurs fichiers CSV contenant des informations sur les stocks en un fichier unique.
- **Détails** :
  - Chaque fichier doit contenir les mêmes colonnes pour que la consolidation réussisse.
  - Les fichiers consolidés sont enregistrés dans `src/resultats/fusionne.csv`.
- **Commande d’utilisation** :
  ```bash
  cd src
  python main.py fusion --sources ../data/categorie1.csv ../data/categorie2.csv
  ```

---

### **1.2 Recherche rapide dans les stocks**
- **Objectif** : Permettre de rechercher des informations dans les stocks selon un critère donné (produit, catégorie, etc.).
- **Détails** :
  - Supporte la recherche exacte pour les types numériques et partielle (insensible à la casse) pour les chaînes de caractères.
  - Affiche les résultats directement dans la console.
- **Commande d’utilisation** :
  ```bash
  cd src
  python main.py recherche --champ Produit --valeur Pomme
  ```

---

### **1.3 Génération d’un rapport récapitulatif**
- **Objectif** : Produire un rapport des stocks par catégorie avec des totaux globaux.
- **Détails** :
  - Calcule la quantité totale et la valeur totale par catégorie.
  - Ajoute une ligne de total global (quantité totale et valeur totale pour toutes les catégories).
  - Le rapport est enregistré dans le chemin indiqué par l’utilisateur.
- **Commande d’utilisation** :
  ```bash
  cd src
  python main.py rapport --export resultats/rapport_personnalise.csv
  ```

---

## **2. Rapport sur l’utilisation des outils d’IA**

### **2.1 Outils d’IA utilisés**

- **ChatGPT** :
  - Utilisé pour générer rapidement le code des différents modules (`main.py`, `consolidation.py`, `recherche.py`, et `rapport.py`).
  - Aide à la structuration et à la rédaction de la documentation.

---

### **2.2 Expérience avec ChatGPT**

- **Points positifs** :
  - Génération rapide et efficace du code.
  - Correction complète et optimisation des modules.
  - Assistance précieuse dans la résolution des problèmes rencontrés lors de l’élaboration du projet.
  - Propositions pertinentes pour structurer le projet de manière modulaire.

- **Points négatifs** :
  - Certaines adaptations manuelles ont été nécessaires pour que le code fonctionne selon les besoins précis.
  - Les chemins d’accès et les noms des fichiers ont dû être ajustés manuellement.

---

## **Conclusion**
L’utilisation de l’IA a permis d’accélérer le développement du projet et d’assurer une documentation claire. Bien que certaines corrections aient été nécessaires pour ajuster le code, l’IA s’est révélée très efficace pour produire une base solide rapidement.

---

