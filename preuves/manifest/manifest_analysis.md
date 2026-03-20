# Analyse du Manifeste (AndroidManifest.xml)

## Observations Globales
- **Permissions requises** : L'application demande des permissions courantes mais n'implémente pas correctement le blocage inverse (permissions personnalisées pour l'accès entrant).
- **Problèmes d'exportation de composants** : 
  L'application définit `android:exported="true"` (ou omet l'attribut avec un intent-filter) sur de multiples composants non destinés à une interface externe :
  - `LoginActivity`
  - `UserProfileActivity`
  - `DataSyncService`
  - `BootReceiver`
  - `UserDataProvider`

## Protections Manquantes
L'application ne fait aucun usage des permissions système avancées, pas de restriction par niveau de signature (`protectionLevel="signature"`) sur le partage de données ou de tâches de fond.

## Conséquences
La combinaison de ces composants exposés offre une très grande surface d'attaque pour un attaquant local ou via une autre application installée sur le même appareil (Privilege Escalation, Data Leakage).
