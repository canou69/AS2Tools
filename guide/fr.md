**Français** · [English](en.md) · [Deutsch](de.md) · [Русский](ru.md) · [Українська](uk.md)

# AS2Tools : réparer un mod, pas à pas

Ce guide présente la fenêtre principale, ses icônes, puis la correction complète d’un ancien mod de Men of War pour qu’il fonctionne dans Assault Squad 2. L’exemple est Pegasus Bridge.

## La fenêtre principale

![AS2Tools : réparer un mod, pas à pas](images/fr/1-carte.png)

1. **Mod de travail** : le mod que vous corrigez.
2. Lire et modifier le fichier `mod.info` (nom et description du mod).
3. Le contenu du mod : cartes, missions, fichiers.
4. Le détail de l’élément sélectionné.
5. **Rafraîchir** : relire les fichiers du mod.
6. **Dernière erreur** : expliquer le dernier arrêt du jeu ou de l’éditeur.
7. **Configuration…** : les réglages d’AS2Tools.
8. **Nouveau mod…** : créer un mod vide.

## Les icônes

| | | |
|:-:|:-:|---|
| **A** | <picture><img src="icones/E890.png" width="24" alt=""></picture> | **Ouvrir la carte** ou **Ouvrir la mission** : lire son contenu et corriger ses anomalies. |
| **B** | <picture><img src="icones/E768.png" width="24" alt=""></picture> | **Tester dans GEM** : lancer GEM, l’éditeur du jeu, et copier le chemin de la carte. Dans GEM, ouvrez la carte avec F2, puis la mission avec F3. |
| **C** | <picture><img src="icones/E73E.png" width="24" alt=""></picture> | **Vérifier dans GEM** : contrôler que la bonne carte est ouverte. Tapez d’abord `v_dumpDialogsToFile` dans la console de GEM. |
| **D** | <picture><img src="icones/E71B.png" width="24" alt=""></picture> | **Copier le chemin** de la carte ou de la mission. |
| **E** | <picture><img src="icones/E8C8.png" width="24" alt=""></picture> | **Copier la carte** ou **Copier la mission**. |
| **F** | <picture><img src="icones/E74D.png" width="24" alt=""></picture> | **Supprimer la carte** ou **Supprimer la mission** : elle part dans la corbeille du mod. |
|  | <picture><img src="icones/E72E.png" width="24" alt=""></picture> | Lecture seule : l’élément appartient au jeu et ne peut pas être modifié. |
|  | <picture><img src="icones/E767.png" width="24" alt=""></picture> | **Écouter** un son. |
|  | <picture><img src="icones/E89A.png" width="24" alt=""></picture> | **Comparer au jeu** : voir l’image du mod à côté de celle du jeu. |
|  | <picture><img src="icones/E70F.png" width="24" alt=""></picture> | Modifier ou remplacer l’élément placé à côté. |
|  | <picture><img src="icones/E72C.png" width="24" alt=""></picture> | Relancer les diagnostics de la mission. |

## Corriger un mod

> [!IMPORTANT]
> Avant de commencer, faites une copie du dossier de votre mod.

### 1. Ouvrir la mission

Choisissez votre mod dans **Mod de travail**, cliquez sur **Missions**, puis sur l’œil de la mission à corriger.

### 2. Lire les anomalies

![AS2Tools : réparer un mod, pas à pas](images/fr/2-mission.png)

1. Tout ce que la mission utilise et qui manque dans Assault Squad 2.
2. Les anomalies sont classées par priorité. Commencez par la première et cliquez sur un nom en bleu.
3. Après vos corrections, ce bouton relance les contrôles.

### 3. Remplacer ce qui manque

Si la liste est trop petite, agrandissez la fenêtre ou faites glisser les séparateurs entre les volets.

![AS2Tools : réparer un mod, pas à pas](images/fr/3-remplacer.png)

1. Choisissez un remplaçant. ✓ : il convient. ✕ : il lui manque ce qui est écrit entre parenthèses.
2. Comparez l’original et le remplaçant en 3D.
3. **Remplacer partout** : faire le changement dans toute la mission.
4. **Reprendre l’original** : copier l’élément d’origine depuis un autre jeu Men of War installé sur votre PC. Cette fonction est expérimentale.
5. **Toute la série Men of War** : chercher aussi un remplaçant dans les autres jeux.

### 4. Contrôler ou annuler

![AS2Tools : réparer un mod, pas à pas](images/fr/4-fait.png)

1. Ce qui vient d’être changé. Les fichiers d’origine sont gardés dans la corbeille du mod.
2. **Annuler la dernière modification** : revenir en arrière.

### 5. Alléger les inventaires

Ouvrez **Unités** et sélectionnez un soldat.

![AS2Tools : réparer un mod, pas à pas](images/fr/5-inventaire.png)

1. Cliquez sur un objet. Maj ou Ctrl permet d’en choisir plusieurs, à retirer avec **Supprimer**.
2. **Exemplaires** : le nombre d’objets de ce type que le soldat porte.
3. **Appliquer à** : ce soldat seulement, ou tous ceux du même type.
4. **Enregistrer** : écrire le changement dans la mission.

### 6. Essayer la mission

Cliquez sur **Tester dans GEM**. Si la mission était déjà ouverte dans GEM, rechargez-la.

Si le jeu s’arrête, revenez dans AS2Tools et cliquez sur **Dernière erreur**. La cause est expliquée et, quand c’est possible, **Ouvrir et corriger** mène directement à l’élément en faute.
