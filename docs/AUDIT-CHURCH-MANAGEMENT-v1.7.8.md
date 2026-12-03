# Audit technique et contrôle de conformité — Church Management v1.7.8

Date de préparation : 3 décembre 2026  
Branche : `release/church-management-v1.7.8`  
Base : version source 1.7.7 et demandes de projet précédentes.

## 1. Défauts identifiés dans la base 1.7.7
- Action d’une carte KPI financière construite avec une référence `p.id` hors portée : risque de ReferenceError à l’ouverture du tableau de bord projet.
- Édition d’une fiche centrale reconstruisant la ligne uniquement depuis les champs visibles : perte de métadonnées invisibles, marqueurs Démo, série anniversaire et KPI manuels.
- Synchronisation AppForge V3 ne transportant que l’annuaire et les notes : projets, KPI, finances et registres centraux exclus du snapshot.
- Restauration incomplète : sections notes/base centrale/Convention séparée non restaurées de façon complète et transactionnelle.
- Présences indexées seulement par identifiant d’événement : les occurrences récurrentes pouvaient se remplacer.
- Absence de calendrier complet Jour/Semaine/Mois/Année et de reprise d’événement antérieur avec rappel.
- Absence de personnalisation intégrée complète (nom d’affichage, symbole, thèmes, logo, couverture) et de guide Church Management.
- Convention Pro 3.4.0 n’était plus accessible dans la version 1.7.7 alors que la règle projet exige un module distinct, pas une composante du dossier anniversaire.
- Démonstration bloquée si la base ne contenait pas déjà deux membres et un groupe ; le projet exemple était incorrectement libellé « anniversaire ».
- KPI de portefeuille fondé sur un champ manuel « dépensé » et agrégation des relevés toujours en somme.
- Sauvegarde Android utilisait le téléchargement navigateur au lieu du pont natif Download.

## 2. Corrections intégrées dans le code 1.7.8
- Action KPI financière rattachée à l’identifiant du projet actif.
- Fusion des champs édités dans la ligne existante pour conserver les métadonnées.
- Registres métier isolés par projet : évangélisation, action sociale, construction et anniversaire.
- Agrégation des KPI configurable : somme, moyenne, dernière valeur, maximum, minimum.
- Dépenses engagées et payées séparées ; objectifs de collecte, promesses et encaissements séparés.
- Synchronisation Cloud enrichie avec `centralData`, import central validé et signalement des modifications centrales.
- Sauvegarde complète étendue aux notes, à l’annuaire, aux projets, KPI, finances et données Convention Pro dans son espace de stockage séparé.
- Restauration étendue avec validation préalable et restauration des sections disponibles.
- Données Démo possibles sur une base vierge ; nettoyage ciblé et garde-fou contre les références réelles.
- Calendrier Jour/Semaine/Mois/Année, événements récurrents, reprise d’un événement antérieur et rappels.
- Présences enregistrées par occurrence/date.
- Personnalisation du nom d’affichage, symbole, thème, logo et couverture ; guide utilisateur intégré.
- Convention Pro 3.4.0 réintroduite comme module autonome embarqué, avec stockage séparé.
- Sauvegarde Android dirigée vers `Download/Backup/Church Management`.
- Verrou Android durci : erreur de lecture du PIN ne déclenche plus une création automatique de nouveau PIN.

## 3. Vérifications automatisées effectuées localement
- Syntaxe JavaScript : les 10 scripts intégrés ont passé `node --check`.
- Contrôle statique du HTML standalone : PASS.
- Tests métier du module pur : 7/7 PASS.
  - Validation ISO compatible fuseau Madagascar.
  - Récurrence mensuelle ancrée au jour d’origine (31 janvier → 28 février → 31 mars).
  - Récurrence hebdomadaire.
  - Récurrence annuelle incluant 29 février.
  - Cycle anniversaire de cinq ans.
  - Agrégations KPI.
  - Semaine du lundi au dimanche.
- Le fichier HTML est autonome et n’ajoute aucun Service Worker/PWA.

## 4. Contrôles qui restent obligatoires
- Compilation Android Debug et Release API23/API29 : à confirmer par le workflow GitHub de cette branche.
- Vérification cryptographique des deux APK Release avec `apksigner` : effectuée par le workflow, résultat à lire après exécution.
- Installation et recette sur un téléphone Android physique : non réalisée dans cet environnement.
- PIN, biométrie, permissions et notifications locales : le code natif est intégré au workflow, mais l’exécution réelle sur appareil reste à tester.
- Activation de la licence et synchronisation Worker/D1 : non confirmées par une réponse serveur réelle dans cet audit.
- Le PIN protège l’accès à l’interface Android ; les données métier dans le stockage WebView ne sont pas chiffrées intégralement au repos.
- Le nom et le symbole personnalisés s’appliquent à l’interface ; le libellé et l’icône du lanceur Android restent ceux de l’APK.

## 5. Statut de livraison
La source et les tests automatisés sont préparés. La livraison n’est considérée complète qu’après succès du workflow, génération des quatre APK, validation de signature des Release, création de l’archive et vérification des fichiers déposés dans Dropbox.
