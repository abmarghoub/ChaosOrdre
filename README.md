# TP 4: Du chaos à l’ordre: découverte de structures par apprentissage non supervisé
---

### Réalisé par

**Abla MARGHOUB**

### Encadré par

**Pr. Oumaima STITINI**

### Module

**Inteligencia Artificial**

### Établissement

**École Normale Supérieure - Université Cadi Ayyad**

---
 ## 1. Objectifs pédagogiques

* Appliquer K-Means pour regrouper les données.
* Visualiser les clusters.
* Évaluer la qualité du clustering.
* Expérimenter avec différents nombres de clusters et comparer l’effet de la normalisation.

---

## 2. Chargement des données

* Le dataset Iris est chargé depuis `sklearn.datasets`.

<img width="797" height="187" alt="image" src="https://github.com/user-attachments/assets/704ff7dd-54b0-45be-afb5-f5ef25caecde" />
---

## 3. Prétraitement

* Vérification des valeurs manquantes → aucune valeur manquante détectée.
  
  <img width="397" height="212" alt="image" src="https://github.com/user-attachments/assets/ce0aac48-2ed5-42a3-9698-e38a4cbf5928" />

* Normalisation avec **StandardScaler** pour que chaque feature ait le même poids dans le clustering.

---

## 4. Visualisation exploratoire

* Création de scatter plots 2D pour observer la distribution des données.
* Observation des regroupements
  <img width="986" height="1023" alt="image" src="https://github.com/user-attachments/assets/7583bb87-7a5e-4c57-90b4-0ecbd5b91d26" />

---

## 5. Application de K-Means

* **Nombre de clusters choisi :** k = 3.
* K-Means appliqué sur les données normalisées.
* **Centres des clusters :** positions des centroïdes calculées.
* **Étiquettes attribuées aux points :** chaque point appartient à un cluster.
<img width="532" height="201" alt="image" src="https://github.com/user-attachments/assets/602de7ac-aedb-4cd6-aca8-90cdeeef5200" />

---

## 6. Évaluation

* Scatter plot coloré selon les labels prédits, avec les centres indiqués en rouge.
  
  <img width="612" height="470" alt="image" src="https://github.com/user-attachments/assets/312aebc3-a2fa-4055-8cf0-f642a56abbdf" />

* **Silhouette Score :**
  
<img width="518" height="91" alt="image" src="https://github.com/user-attachments/assets/09de3950-c70c-495b-9432-868fe2eb861d" />

* Silhouette Score : 0.480 → indique une séparation correcte mais pas parfaite des clusters..

---

## 7. Expérimentations

### 7.1. Variation de k

* Tests avec k = 2, 4, 5 :

  * k =2
Les clusters sont plus compacts et bien séparés, mais le regroupement ne reflète pas exactement les 3 espèces réelles.

    <img width="717" height="572" alt="image" src="https://github.com/user-attachments/assets/2bc0f8bf-f770-4111-8b1c-71ed90d5bc12" />

  * k=4
Les clusters sont moins cohérents.

    <img width="742" height="585" alt="image" src="https://github.com/user-attachments/assets/a7021ffb-43dc-4b31-a0bc-de1801952ea0" />


* k=5
Clusters encore moins cohérents.
  <img width="730" height="597" alt="image" src="https://github.com/user-attachments/assets/d97f7db6-d746-45ad-a368-fa454e650368" />

* Observation : la séparation visuelle et le Silhouette Score aident à évaluer la qualité du clustering.

### 7.2. Impact de la normalisation

* Sans normalisation : certaines features dominent le clustering → moins cohérent.
* Avec normalisation : toutes les features ont le même poids → clusters mieux équilibrés, silhouette score amélioré.

<img width="557" height="80" alt="image" src="https://github.com/user-attachments/assets/d6dbb53f-aaa5-4a15-b85b-1b7bc80bb8f4" />

---

## 8. Réponses aux questions

### 8.1. Différences entre clusters et classes réelles

* K-Means ne connaît pas les étiquettes réelles.
* Comparaison avec les classes réelles (espèces) :

  * **Setosa** est parfaitement identifié par K-Means.
  * **Versicolor et Virginica** se chevauchent → certains points sont mal assignés, ce qui explique des différences entre clusters et classes réelles.

### 8.2. Impact de la normalisation

* La normalisation est **cruciale** : elle empêche les features avec grande échelle de dominer le clustering.
* Après normalisation, les clusters sont plus équilibrés et mieux séparés.

### 8.3. Choix du nombre optimal de clusters (k)

* Méthode du **coude (elbow method)** :

  * Calculer l’**inertia** (somme des distances au carré au centre le plus proche) pour plusieurs k.
  * Tracer l’inertia en fonction de k → le **“coude”** indique le k optimal.
* Silhouette Score peut aussi aider à confirmer le choix de k.

---


