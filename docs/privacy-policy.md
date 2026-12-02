# Privacy policy / Politique de confidentialité

My Finance Health, desktop (macOS, Windows, Linux), iOS and Android.

Effective date: 2 December 2026. Date d'effet : 2 décembre 2026.

[English](#english) · [Français](#français)

---

## English

My Finance Health is a personal finance tracker that works offline. There is no account, no server of ours that holds your data, no advertising and no analytics.

### What the app stores

Everything you enter (accounts, transactions, categories, recurring rules, investments, settings) is stored in a workspace file **on your device**. The workspace is encrypted with SQLCipher using a key derived from the passphrase you choose. We never see this passphrase or this data, and we cannot recover them.

The app also keeps a few non-sensitive preferences on the device: language, theme, the list of recently opened workspaces and a random identifier for the device, used to keep the workspace's change history consistent. None of it leaves the device.

### Where your data can go, only when you choose

- **Export and import.** When you export a workspace, the encrypted file is written to the folder you pick (for example a USB key, a cloud drive or your Downloads folder). That destination is managed by you and its provider.
- **iCloud (iPhone and iPad only).** If you choose to keep a workspace in iCloud Drive, the encrypted file is synchronised by Apple under your Apple account.
- **Android.** Automatic Google backup of the app's data is turned off.

### What the app sends over the network

The app makes no request that contains your financial data. The only network requests are update checks:

- **Mobile (iOS and Android):** at launch the app asks Expo's update service (`u.expo.dev`, operated by 650 Industries, Inc.) whether a newer version of the app's code is available. The request includes the platform, the app version and a random identifier generated for this installation, used only to deliver updates. It is deleted when you uninstall the app.
- **Desktop:** the app checks GitHub Releases (`github.com`) for a newer version.

As with any connection, these services see your device's IP address. Their own privacy policies apply: [Expo](https://expo.dev/privacy) and [GitHub](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).

### Face ID, Touch ID and fingerprint

Biometric unlock is handled entirely by your device's operating system. The app never receives your fingerprint or face data; it only learns whether the check succeeded. The secret that unlocks your workspace stays in the system's secure storage (Keychain or Android Keystore).

### Permissions

- Internet: update checks only.
- Biometrics: optional unlock of your workspace.
- Files: only the folders you pick through the system file picker.

### Sharing, selling, tracking

We do not collect, sell or share personal data, we do not track you across apps or websites, and the app contains no third-party advertising or analytics SDK.

### Children

The app is intended for adults and is not directed at children.

### Deleting your data

Your data lives only on your devices and in the places you exported it to. Deleting a workspace file, or uninstalling the app, deletes it. There is no account to close.

### Changes

If this policy changes, the new version is published at this address with a new effective date.

### Contact

Questions or requests: open an issue at <https://github.com/Tit0u4N/my-finance-health/issues>.

---

## Français

My Finance Health est une application de suivi de finances personnelles qui fonctionne hors ligne. Il n'y a pas de compte, pas de serveur de notre part qui détienne vos données, pas de publicité et pas de mesure d'audience.

### Ce que l'application stocke

Tout ce que vous saisissez (comptes, transactions, catégories, règles récurrentes, investissements, réglages) est enregistré dans un fichier d'espace de travail **sur votre appareil**. Cet espace est chiffré avec SQLCipher, à partir d'une clé dérivée de la phrase secrète que vous choisissez. Nous ne voyons jamais cette phrase secrète ni ces données, et nous ne pouvons pas les récupérer.

L'application conserve aussi sur l'appareil quelques préférences non sensibles : langue, thème, liste des espaces ouverts récemment et un identifiant aléatoire de l'appareil, qui sert à garder cohérent l'historique des modifications de l'espace. Rien de cela ne quitte l'appareil.

### Où vos données peuvent aller, uniquement si vous le choisissez

- **Export et import.** Quand vous exportez un espace, le fichier chiffré est écrit dans le dossier que vous choisissez (clé USB, stockage en ligne, dossier Téléchargements, etc.). Cette destination est gérée par vous et par son fournisseur.
- **iCloud (iPhone et iPad uniquement).** Si vous choisissez de garder un espace dans iCloud Drive, le fichier chiffré est synchronisé par Apple, sous votre compte Apple.
- **Android.** La sauvegarde automatique Google des données de l'application est désactivée.

### Ce que l'application envoie sur le réseau

L'application n'envoie aucune requête contenant vos données financières. Les seules requêtes réseau servent à vérifier les mises à jour :

- **Mobile (iOS et Android) :** au lancement, l'application demande au service de mise à jour d'Expo (`u.expo.dev`, exploité par 650 Industries, Inc.) si une nouvelle version de son code est disponible. La requête contient la plateforme, la version de l'application et un identifiant aléatoire créé pour cette installation, utilisé uniquement pour livrer les mises à jour. Il est supprimé à la désinstallation.
- **Ordinateur :** l'application consulte GitHub Releases (`github.com`) pour savoir si une nouvelle version existe.

Comme pour toute connexion, ces services voient l'adresse IP de votre appareil. Leurs propres politiques de confidentialité s'appliquent : [Expo](https://expo.dev/privacy) et [GitHub](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).

### Face ID, Touch ID et empreinte digitale

Le déverrouillage biométrique est entièrement géré par le système de votre appareil. L'application ne reçoit jamais votre empreinte ni les données de votre visage : elle sait seulement si la vérification a réussi. Le secret qui déverrouille votre espace reste dans le stockage sécurisé du système (Trousseau ou Keystore Android).

### Autorisations

- Internet : vérification des mises à jour uniquement.
- Biométrie : déverrouillage facultatif de votre espace.
- Fichiers : uniquement les dossiers que vous choisissez avec le sélecteur du système.

### Partage, vente, suivi

Nous ne collectons, ne vendons et ne partageons aucune donnée personnelle, nous ne vous suivons pas d'une application ou d'un site à l'autre, et l'application ne contient aucun SDK tiers de publicité ou de mesure d'audience.

### Enfants

L'application s'adresse aux adultes et n'est pas destinée aux enfants.

### Supprimer vos données

Vos données se trouvent uniquement sur vos appareils et aux endroits où vous les avez exportées. Supprimer un fichier d'espace, ou désinstaller l'application, les supprime. Il n'y a aucun compte à fermer.

### Modifications

Si cette politique change, la nouvelle version est publiée à cette adresse avec une nouvelle date d'effet.

### Contact

Questions ou demandes : ouvrez un ticket sur <https://github.com/Tit0u4N/my-finance-health/issues>.
