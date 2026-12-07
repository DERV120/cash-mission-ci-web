# CASH MISSION CI — Site web V1

Ce ZIP contient une première version web responsive : accueil, inscription/connexion Firebase, affichage des missions actives et financées, soumission de preuves (texte/photo), consultation du solde et demande de retrait Wave/Orange Money.

## Important
Ce dossier est un site web autonome à héberger, pas un projet FlutterFlow importable. Il faut ajouter la configuration Web Firebase avant utilisation. Les demandes de retrait sont enregistrées en attente : aucun transfert Wave/Orange Money n'est effectué automatiquement. Les récompenses ne doivent être proposées que si les missions sont réellement financées. Le navigateur ne doit jamais modifier les soldes. L'approbation des preuves et le crédit des gains doivent être faits par un processus serveur sécurisé.

## Configuration Firebase
1. Firebase Console > Authentication > Sign-in method : activer Email/Password.
2. Vérifier que Firestore Database est activée.
3. Activer Storage si les preuves photo sont utilisées.
4. Project settings > General > Your apps : créer une application Web si nécessaire et copier la configuration.
5. Copier `firebase-config.example.js` sous le nom `firebase-config.js`, puis remplacer les valeurs par la configuration Web de votre projet `cash-mission-ci`.

## Champs Firestore attendus
`users`: document ID = UID Auth; `uid` String, `email` String, `display_name` String, `phone_number` String, `role` String, `wallet_balance` Integer, `total_earned` Integer, `is_active` Boolean, `created_time` DateTime.
`missions`: `title`, `description`, `category`, `reward_fcfa` Integer, `slots_remaining` Integer, `status` String (`active`), `funding_status` String (`funded`), `instructions`.
`submissions`: `user_ref` Doc Reference(users), `mission_ref` Doc Reference(missions), `proof_text`, `proof_image_url`, `status`, `reward_fcfa` Integer, `submitted_at`, `admin_note`.
`withdrawals`: `user_ref`, `amount_fcfa` Integer, `method` (`wave` ou `orange_money`), `phone_number`, `status` (`pending`), `requested_at`, `admin_note`.

## Règles
Les fichiers `firestore.rules` et `storage.rules` sont des bases de départ à relire et publier dans Firebase Console. L'administration utilise un custom claim `admin=true` attribué uniquement côté serveur avec Firebase Admin SDK. Ne créez pas un utilisateur administrateur en modifiant simplement le champ `role` depuis le navigateur.

## Déploiement gratuit avec GitHub Pages
1. Créer un dépôt GitHub public `cash-mission-ci-web`.
2. Déposer tous les fichiers à la racine du dépôt.
3. Copier `firebase-config.example.js` en `firebase-config.js` et renseigner les valeurs Web Firebase.
4. GitHub > dépôt > Settings > Pages > Deploy from a branch > `main` > `/ (root)` > Save.
5. Attendre l'URL publiée dans Settings > Pages.

La configuration Web Firebase est prévue pour être utilisée côté navigateur; protégez les données avec les règles Firebase et les restrictions appropriées de clé API. Ne publiez jamais de clé privée ou de fichier de compte de service.
