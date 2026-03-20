# Analyse des risques - Content Providers

## com.example.vulnerableapp.UserDataProvider
- **Nom complet** : `com.example.vulnerableapp.UserDataProvider`
- **État d'exportation** : `android:exported="true"`
- **Protections en place** : Aucune permission en lecture ni en écriture.
- **Risques identifiés** : Accès et altération de données en base de données SQLite sous-jacente ou autre stockage. Une application tierce, voire depuis adb shell, peut soumettre des requêtes `query()`, `insert()`, `update()`, ou `delete()` sur les URI exposées `content://com.example.vulnerableapp.provider.userdata/...`. Fuite de données critiques. Il y a potentiellement aussi un risque d'injection SQL si les paramètres du URI ne sont pas échappés.
- **Référence au code source** : `AndroidManifest.xml` (absence de permissions), code du `UserDataProvider` (`query()` ne vérifie pas l'appelant).
