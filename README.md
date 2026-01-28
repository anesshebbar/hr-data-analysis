# Analyse avancée des données RH hospitalières

##  Contexte du projet

Ce projet vise à **analyser et visualiser les données de ressources humaines** d’un établissement hospitalier (données anonymisées) sur la période **septembre 2024 – août 2025**.
L’objectif principal est de **mesurer le taux d’absentéisme** et d’identifier les tendances temporelles et catégorielles influençant la performance du personnel.

## Objectifs

1. Calculer le **taux d’absentéisme global et segmenté** (catégorie, service, période)
2. Identifier les **patterns temporels** (saisonnalité, pics d’absence)
3. Produire des **visualisations professionnelles** pour la communication des résultats
4. Formuler des **recommandations opérationnelles** à partir des analyses

##  Compétences et techniques utilisées

* Manipulation avancée de **DataFrames** avec `pandas`
* Réalisation de **jointures multi-tables** complexes
* Calcul d’**indicateurs RH** agrégés et pondérés
* **Visualisation de données** avec `matplotlib`
* Traitement efficace de **volumes de données importants**

##  structure des données

le projet s’appuie sur **6 tables principales** :

| Table            | Description                              |
| ---------------- | ---------------------------------------- |
| `personnes`      | Informations démographiques des employés |
| `contrats`       | Historique des contrats de travail       |
| `emplois`        | Référentiel des postes et catégories     |
| `absences`       | Périodes d’absence enregistrées          |
| `absences_types` | Typologie des absences                   |
| `conges_rtt`     | Gestion des congés et RTT                |

### Volume : 

* **Personnes** : 3 000 lignes
* **Contrats** : 4 450 lignes
* **Emplois** : 299 lignes
* **Absences** : 2 586 lignes
* **Types d’absence** : 23 lignes
* **Congés/RTT** : 9 769 lignes

##  Méthodologie 

1. **Importation et nettoyage des données**

   * conversion des dates au format `datetime`
   * normalisation des identifiants et contrôle de cohérence

2. **jointures multi-tables**

   * fusion des informations des employés, contrats et absences
   * gestion des doublons et filtrage des valeurs manquantes

3. **calcul des indicateurs RH**

   * taux d’absentéisme :
     [
     \text{Taux absentéisme} = \frac{\text{Temps dû pendant absence}}{\text{Temps dû total}} \times 100
     ]
   * agrégations par période, service et catégorie d’emploi

4. **visualisations**

   * graphiques temporels (évolution mensuelle du taux d’absentéisme)
   * diagrammes comparatifs entre services et type d’absence

##  résultats attendus

* indicateurs clairs sur la dynamique de l’absentéisme hospitalier
* mise en évidence de facteurs influençant les absences
* une base analytique pour des décisions RH 

##  environnement et exécution

### prérequis

Assurez-vous d’avoir **Python ≥ 3.8** et `pip` installés.


### Bibliothèques principales

 **pandas**
 **numpy**
 **matplotlib.pyplot**
 **datetime, timedelta**
 **os, glob**


## Auteur

Projet réalisé par **Aness HEBBAR**
*Analyse avancée de données RH – 2024–2025*


