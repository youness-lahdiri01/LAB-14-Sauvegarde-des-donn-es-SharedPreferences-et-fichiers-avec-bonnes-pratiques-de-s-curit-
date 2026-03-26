# LAB 14 — Sauvegarde des données : SharedPreferences et fichiers avec bonnes pratiques de sécurité

## Aperçu

Ce lab met en place une persistance locale complète sous Android en Java :

- `SharedPreferences`
- `EncryptedSharedPreferences`
- fichiers internes
- cache
- stockage externe app-specific

L’objectif est de produire une application exécutable **hors Internet**, en appliquant des règles strictes de sécurité :

- pas de secrets en clair
- logs contrôlés
- nettoyage des données
- séparation entre données sensibles et non sensibles

---

## Objectifs d’apprentissage

À la fin de ce lab, l’application doit permettre de :

- écrire et lire des préférences via `SharedPreferences`
- comprendre la différence entre `apply()` et `commit()`
- stocker un token chiffré avec `EncryptedSharedPreferences` et `MasterKey`
- écrire et lire des fichiers internes en UTF-8
- sauvegarder et charger une liste d’objets en JSON
- utiliser `cacheDir` pour des données temporaires
- purger le cache
- exporter un fichier vers le stockage externe app-specific
- appliquer une checklist sécurité Android

---

## Pré-requis

- Android Studio
- projet Android Java
- Min SDK recommandé : **24+**
- connaissances de base en Java :
  - classes
  - exceptions
  - fichiers
  - IO

> Remarque : aucune connexion Internet n’est requise à l’exécution.  
> La dépendance `androidx.security:security-crypto` peut nécessiter des artefacts Gradle déjà présents sur la machine.

---

## Structure du projet

Packages recommandés :

com.example.securestoragejava.ui
com.example.securestoragejava.prefs
com.example.securestoragejava.files
com.example.securestoragejava.cache
com.example.securestoragejava.external
com.example.securestoragejava.model

<img width="337" height="676" alt="Screenshot 2026-03-26 202906" src="https://github.com/user-attachments/assets/a26ce517-b277-4576-b6b5-e4cdee658c31" />
<br>
<img width="335" height="443" alt="Screenshot 2026-03-26 203325" src="https://github.com/user-attachments/assets/f0ba371b-f21e-4928-9cc5-a73eaae5291f" />
<br>
<img width="285" height="149" alt="Screenshot 2026-03-26 203012" src="https://github.com/user-attachments/assets/2a36503a-ef07-42e8-bac4-6124ae131d02" />
<br>
<img width="291" height="162" alt="Screenshot 2026-03-26 203019" src="https://github.com/user-attachments/assets/bf8dc520-9ce2-490e-8c67-d8453f081d9d" />
