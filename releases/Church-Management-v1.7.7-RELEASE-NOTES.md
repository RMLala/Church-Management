# Church Management — v1.7.7

## Objet de la livraison
Version standalone HTML issue de la correction du dossier Church Management.

## Changements fonctionnels
- Suppression de l'ancien module autonome « Dons & dépenses » au profit d'un journal financier unifié.
- Rattachement des dons et dépenses aux membres, projets, campagnes ou ministères ; responsabilité obligatoire pour les dépenses.
- Migration non destructive des anciennes écritures financières, avec identification des lignes à rattacher.
- Conservation du 35e anniversaire comme dossier spécial autonome et récurrence quinquennale : création d'éditions indépendantes (+5 ans), avec remise à zéro des réalisations et des montants.
- Simplification de la gestion centrale avec un sélecteur de rubrique.
- Sauvegarde/restauration étendue aux données centrales et export CSV du journal financier.

## Contrôles effectués
- Syntaxe JavaScript : 9/9 blocs contrôlés.
- Contrôles statiques : 13/13.
- Archive ZIP : intégrité vérifiée.
- Empreinte SHA-256 HTML : `18ab21f5cf6bf5effc9ca7ea9240dd6c8241d3c7b64f3fffa9ea39683e906526`.
- Empreinte SHA-256 ZIP : `e10df6259cd670dd09b6fc64613a2081c5092b0e53ba227349cc48fe56a8c568`.

## Limites connues
- Test navigateur réel non validé : Chromium ne démarre pas dans l'environnement de contrôle.
- APK Android Debug/Release non générés : Android SDK, Gradle et clé de signature non disponibles.
- Synchronisation Cloud V3 des données centrales non vérifiée.

## Source de livraison
La version HTML et l'archive complète sont déposées dans Dropbox :
`/APPFORGE STUDIO/Church Management/Releases/`

Cette PR ajoute les notes de version et les résultats d'audit. Le binaire HTML standalone et l'archive ZIP ne sont pas joints à cette PR.
