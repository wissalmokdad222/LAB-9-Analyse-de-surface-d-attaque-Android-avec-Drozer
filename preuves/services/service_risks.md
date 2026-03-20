# Analyse des risques - Services

## com.example.vulnerableapp.DataSyncService
- **Nom complet** : `com.example.vulnerableapp.DataSyncService`
- **État d'exportation** : `android:exported="true"`
- **Protections en place** : Aucune
- **Risques identifiés** : Exécution de fonctionnalités de synchronisation non autorisée (Service Hijacking). Un attaquant peut démarrer ce service (`startService` / `bindService`) pour effectuer des opérations privilégiées en arrière-plan, altérant ou interceptant potentiellement des données.
- **Référence au code source** : `AndroidManifest.xml`, `DataSyncService.java` (`onStartCommand` ne valide pas les Intents).
