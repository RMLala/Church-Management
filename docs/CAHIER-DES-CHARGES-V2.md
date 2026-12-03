# Cahier des charges — Church Management Premium v1.7.8

## 1. Finalité
Application de gestion d’église, offline-first, utilisable en HTML autonome et sous Android. Elle doit gérer les activités courantes, les membres, les événements, les projets spéciaux, les finances, les équipes et les rapports. Le portefeuille de projets ne doit pas être confondu avec le dossier d’un anniversaire.

## 2. Identité et ergonomie
- Nom d’affichage personnalisable dans l’interface.
- Symbole représentatif et logo de l’église personnalisables.
- Image de couverture de l’église.
- Thèmes clair, sépia et sombre.
- Navigation responsive, tactile, lisible sur PC, tablette et téléphone.
- Guide utilisateur accessible dans l’application.
- Icône Android intégrée à l’APK ; le libellé du lanceur reste « Church Management ».

## 3. Membres, familles et vie communautaire
- Fiches membres, familles, groupes/ministères et rattachements.
- Événements, cultes, réunions et activités.
- Calendrier avec vues Jour, Semaine, Mois et Année.
- Récurrence hebdomadaire, mensuelle et annuelle.
- Reprise d’un événement antérieur comme modèle, sans altérer la source.
- Rappels paramétrables avant l’événement.
- Présences enregistrées par occurrence et par date, même pour un événement récurrent.
- Suivis et relances pastorales datés.

## 4. Gestion des projets — principe central
Chaque projet possède son propre tableau de bord, ses propres indicateurs, ses responsables, son planning, ses commissions, ses réunions, ses actions, ses documents, son budget, ses engagements et ses écritures financières rattachées.

Les KPI doivent provenir des données sources. Chaque indicateur doit pouvoir choisir son mode d’agrégation : somme, moyenne, dernière valeur, maximum ou minimum. Une valeur en pourcentage ne doit pas être additionnée automatiquement sans règle explicite.

### Types de projets
- Anniversaire / commémoration.
- Campagne d’évangélisation.
- Action sociale.
- Construction / infrastructure.
- Conférence / formation.
- Jeunesse, mission ou autre projet.

Les projets ordinaires ne doivent pas hériter automatiquement du modèle « anniversaire ». Une campagne d’évangélisation possède ses propres zones, équipes, contacts et relances. Une action sociale suit ses bénéficiaires et distributions. Une construction suit ses lots, devis, fournisseurs, montants et avancement. Un anniversaire suit son programme, ses invitations, sa restauration et sa logistique.

## 5. Anniversaires quinquennaux
- Le 35e anniversaire est un projet autonome, pas une convention.
- La commande d’édition suivante permet de créer 40e, 45e, 50e, etc., par pas de cinq ans.
- Chaque édition reçoit un identifiant et des données de suivi propres.
- Les structures utiles peuvent être reprises, mais les réalisations, paiements, contributions et résultats de l’édition précédente ne doivent pas être reportés comme des résultats acquis.
- La modification d’une fiche projet doit préserver les métadonnées de série et les KPI personnalisés.

## 6. Convention Pro
Convention Pro 3.4.0 reste un module autonome distinct du projet anniversaire et du portefeuille de projets. Son stockage local garde sa propre clé `convention-pilotage-v2`. Il n’y a pas de fusion silencieuse ni de double saisie automatique. Une passerelle d’import/export JSON avec détection de doublons, archivage et non-écrasement des sources reste une évolution séparée à réaliser et tester avant toute intégration réelle.

## 7. Finances et pilotage
- Journal financier unifié pour les dons et dépenses.
- Dépenses engagées séparées des dépenses effectivement payées.
- Objectifs de collecte séparés des promesses et des encaissements.
- Les KPI de portefeuille doivent provenir des budgets, engagements et écritures sources, pas d’un champ « dépensé » saisi manuellement.
- Les cartes KPI ouvrent le détail correspondant, filtré par projet.
- Gestion des divisions par zéro, valeurs nulles, montants et périodes.

## 8. Démonstration et intégrité
- Données de démonstration identifiées par marqueur.
- Chargement possible sur une base vierge, avec membres/groupes fictifs marqués Démo si nécessaire.
- Suppression limitée aux données Démo.
- Refus de suppression si une donnée réelle dépend d’un élément Démo.
- Une modification d’un enregistrement existant doit conserver ses métadonnées non visibles dans le formulaire.

## 9. Sauvegarde, restauration et Cloud
- Sauvegarde complète : notes, annuaire, événements, présences, suivis, projets, KPI, finances et copie locale de Convention Pro séparée.
- Restauration avec validation avant remplacement et retour arrière en cas d’erreur.
- Sauvegarde Android dans `Download/Backup/Church Management`.
- Offline-first : les opérations locales continuent sans réseau.
- AppForge Worker V3 : synchronisation du dossier communautaire, des notes et de la base centrale projets/finances. Une absence de licence ou de réponse Worker ne doit jamais être présentée comme une synchronisation réussie.

## 10. Sécurité et Android
- PIN à 4 chiffres, hashé et stocké chiffré avec Android Keystore.
- Biométrie Android prioritaire si disponible, PIN comme solution de repli.
- Échec de lecture du stockage sécurisé : verrouillage fermé, pas de réinitialisation automatique.
- Notifications locales Android pour les rappels, avec permission système et restauration après redémarrage.
- Données métier locales : le PIN ne signifie pas que tout le contenu localStorage est chiffré au repos.
- APK Debug et Release signées pour les variantes API 23 et API 29.
- HTML standalone ; PWA non demandée.

## 11. Critères de recette
1. Créer et modifier un membre, un groupe et une famille ; vérifier la conservation des rattachements.
2. Créer des événements ponctuels et récurrents ; vérifier les vues Jour/Semaine/Mois/Année.
3. Reprendre un événement passé ; vérifier qu’il n’est pas modifié.
4. Enregistrer les présences à deux occurrences différentes d’un même événement récurrent ; vérifier qu’elles restent distinctes.
5. Programmer et recevoir un rappel Android avec permission accordée ; vérifier la persistance après redémarrage.
6. Créer un projet de chaque type ; vérifier que ses registres métier et KPI sont isolés.
7. Vérifier les KPI avec Somme, Moyenne, Dernière valeur, Maximum et Minimum.
8. Créer le 35e puis le 40e anniversaire ; vérifier l’incrément de cinq ans et l’absence de report des réalisations.
9. Ouvrir Convention Pro ; vérifier son stockage séparé et ses données.
10. Comparer objectifs, promesses, encaissements, engagements et paiements.
11. Charger puis supprimer les données Démo ; vérifier que les données réelles sont conservées et que les dépendances réelles bloquent la suppression.
12. Exporter puis restaurer une sauvegarde complète ; vérifier chaque section.
13. Synchroniser la base centrale avec un Worker/D1 réellement activé ; vérifier les conflits et le maintien du local en cas d’échec.
14. Installer et tester les APK API23/API29 sur appareils Android réels ; vérifier PIN, biométrie, notifications, partage et sauvegarde.
