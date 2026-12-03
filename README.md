# Church Management Premium

Version 1.7.8 — HTML standalone + Android Capacitor.

## Source
- `Church-Management-v1.7.8.html` est la source HTML autonome versionnée dans ce dépôt.
- Aucun PWA/Service Worker n’est livré.
- Convention Pro 3.4.0 est embarquée comme module séparé avec stockage distinct.

## Vérifications locales
```bash
node scripts/verify-html.mjs
TZ=Africa/Antananarivo node --test tests/*.test.mjs
```

## Android
Le workflow GitHub Actions crée quatre APK :
- Debug API23
- Debug API29
- Release signée API23
- Release signée API29

La Release est contrôlée avec apksigner. Les secrets de signature doivent exister au niveau de l’organisation GitHub : KEYSTORE_BASE64, KEYSTORE_PASSWORD, KEY_ALIAS, KEY_PASSWORD.

## Limites de recette
Une compilation réussie ne remplace pas l’installation sur téléphone réel. Il reste à valider PIN/biométrie, notifications, sauvegarde Android et activation Cloud/D1 avec les services réels.
