# Documentation pour le Wiki GitHub

## **1. Fonctionnalités (SMART)**

### **1.1 Consolidation des fichiers CSV**
- **Objectif** : Regrouper plusieurs fichiers CSV contenant des informations sur les stocks en un fichier unique.
- **Détails** :
  - Chaque fichier doit contenir les mêmes colonnes pour que la consolidation réussisse.
  - Les fichiers consolidés sont enregistrés dans `src/resultats/fusionne.csv`.
- **Commande d’utilisation** :
  ```bash
  python main.py fusion --sources ../data/categorie1.csv ../data/categorie2.csv
  ```

### **1.2 Recherche rapide dans les stocks**
- **Objectif** : Permettre de rechercher des informations dans les stocks selon un critère donné (produit, catégorie, etc.).
- **Détails** :
  - Supporte la recherche exacte pour les types numériques et partielle (insensible à la casse) pour les chaînes de caractères.
  - Affiche les résultats directement dans la console.
- **Commande d’utilisation** :
  ```bash
  python main.py recherche --champ Produit --valeur Pomme
  ```

### **1.3 Génération d’un rapport récapitulatif**
- **Objectif** : Produire un rapport synthétique des stocks par catégorie avec des totaux globaux.
- **Détails** :
  - Calcule la quantité totale et la valeur totale par catégorie.
  - Ajoute une ligne de total global (quantité totale et valeur totale pour toutes les catégories).
  - Le rapport est enregistré dans le chemin indiqué par l’utilisateur.
- **Commande d’utilisation** :
  ```bash
  python main.py rapport --export resultats/rapport_personnalise.csv
  ```

---

## **2. Rapport sur l’utilisation des outils d’IA**

### **2.1 Outils d’IA utilisés**
- **ChatGPT** :
  - Utilisé pour générer rapidement le code des différents modules (à savoir `consolidation.py`, `recherche.py`, et `rapport.py`).
  - Aide à la structuration et à la rédaction de la documentation.

### **2.2 Expérience avec ChatGPT**
- **Points positifs** :
  - Gain de temps considérable pour la génération et l’amélioration du code.
  - Assistance précieuse dans la résolution des problèmes rencontrés lors de l’élaboration du projet.
  - Propositions pertinentes pour structurer le projet de manière modulaire.

- **Points négatifs** :
  - Certaines adaptations manuelles ont été nécessaires pour que le code fonctionne selon les besoins précis.
  - Les chemins d’accès et les noms des fichiers ont dû être ajustés manuellement.

### **2.3 Exemples concrets de l’utilisation de ChatGPT**
- **Génération initiale des modules** :
  - Le module `consolidation.py` a été créé rapidement avec une vérification automatique des colonnes des fichiers CSV.
  - ChatGPT a proposé une gestion des erreurs claire, incluant l’utilisation de logs pour chaque opération.

- **Correction de commandes** :
  - La commande de consolidation initiale proposée ne correspondait pas exactement aux besoins (problème de chemins relatifs). Une correction a été apportée suite aux tests.

---

## **Conclusion**
L’utilisation de l’IA a permis d’accélérer le développement du projet et d’assurer une documentation claire. Bien que certaines interventions humaines aient été nécessaires pour ajuster le code, l’IA s’est révélée très efficace pour produire une base solide rapidement.

