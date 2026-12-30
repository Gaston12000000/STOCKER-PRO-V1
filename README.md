# STOCKER PRO

Logiciel de gestion commerciale en ligne et application Android, avec comptes utilisateurs et sauvegarde dans Supabase.

## IMPORTANT : aucun sous-dossier
Tous les fichiers sont au même niveau. Sur GitHub, **Add file → Upload files**, sélectionnez **tous les fichiers** de ce dossier (pas de dossier à créer), puis **Commit changes**.

## Fichiers
- `index.html` : toute l'application (bibliothèque Supabase incluse)
- `manifest.webmanifest`, `sw.js`, `icon-*.png` : installation et mode hors connexion
- `STOCKER-PRO-Gratuite.apk`, `STOCKER-PRO-Licence.apk` : applications Android proposées au téléchargement
- `vercel.json` : réglages Vercel
- `supabase-schema.sql` : tables de la base (déjà créées)

## Vercel
**Add New → Project**, choisissez le dépôt, **Framework Preset : Other**, **Deploy**. Chaque modification sur GitHub est republiée automatiquement.

## Parcours client
Le client ouvre votre lien, crée son compte (nom, e-mail, mot de passe) et utilise STOCKER PRO en ligne. Le bouton **Télécharger l'application Android** lui donne `STOCKER-PRO-Gratuite.apk` (pour proposer la version avec licence, remplacez ce nom par `STOCKER-PRO-Licence.apk` dans `index.html`, ligne `APK_URL`).

## Sécurité
La clé `sb_publishable_...` est publique par conception ; l'accès aux données est protégé par les règles RLS de Supabase. Ne mettez jamais la clé `service_role` ici.
