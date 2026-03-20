# Analyse des risques - Activities

## com.example.vulnerableapp.LoginActivity
- **Nom complet** : `com.example.vulnerableapp.LoginActivity`
- **État d'exportation** : `android:exported="true"`
- **Protections en place** : Aucune
- **Risques identifiés** : Un attaquant pourrait lancer directement cette activité interne (Intent Spoofing), contournant potentiellement l'étape logicielle de vérification de l'authentification et accédant à l'application.
- **Référence au code source** : `AndroidManifest.xml` (intent-filter MAIN sans validation d'état ultérieure).

## com.example.vulnerableapp.UserProfileActivity
- **Nom complet** : `com.example.vulnerableapp.UserProfileActivity`
- **État d'exportation** : `android:exported="true"`
- **Protections en place** : Permission personnalisée faible (`protectionLevel="normal"` ou `dangerous`).
- **Risques identifiés** : Accès à des données utilisateur sensibles. Une application malveillante demandant la même permission pourrait forcer le lancement de cette activité et visualiser les données du profil utilisateur (PII).
- **Référence au code source** : `AndroidManifest.xml`
