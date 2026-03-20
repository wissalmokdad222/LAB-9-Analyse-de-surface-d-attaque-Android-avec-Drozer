# Analyse des risques - Receivers

## com.example.vulnerableapp.BootReceiver
- **Nom complet** : `com.example.vulnerableapp.BootReceiver`
- **État d'exportation** : `android:exported="true"`
- **Protections en place** : Aucune
- **Risques identifiés** : Déclenchement d'actions au démarrage via un faux intent (Broadcast Theft / Malicious Broadcast). Un attaquant pourrait envoyer un intent forgé `android.intent.action.BOOT_COMPLETED` (bien que cela soit normalement protégé par le système sur les versions récentes, si l'intent filter écoute d'autres actions sans permission, cela pose problème). Pire, un attaquant pourrait envoyer un Intent direct explicite puisqu'il est exporté, déclenchant son `onReceive` et tout traitement associé sans que l'appareil n'ait réellement redémarré.
- **Référence au code source** : `AndroidManifest.xml` (absence de permission `android.permission.RECEIVE_BOOT_COMPLETED` sur l'élément `<receiver>`).
