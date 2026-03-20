# Projet d'Audit de Sécurité Mobile - Application Android

## Informations du TP
- **Application testée** : VulnerableApp
- **Package cible** : `com.example.vulnerableapp`
- **Cadre** : Analyse de la surface d'attaque avec Drozer
- **Date d'audit** : 20 Mars 2026
- **Étudiant / Auditeur** : Wissal MOKDAD

---

## 1. Introduction au contexte de l'audit
Dans le cadre de ce rapport de sécurité, j'ai eu pour mission d'identifier et d'exploiter les vulnérabilités de configuration d'une application Android (`VulnerableApp`). L'application souffre d'un manque criant de restrictions d'accès sur ses composants. Mon analyse démontre qu'elle expose inutilement la quasi-totalité de ses points d'entrées, ce qui ouvre la porte à des fuites de données et de l'usurpation de privilèges. J'ai détaillé ci-dessous les vulnérabilités par niveau de sévérité et documenté les correctifs de code requis.

## 2. Traçabilité des étapes d'audit
Pour la réalisation de cette analyse en boîte grise, j'ai adopté la méthodologie suivante et suivi avec rigueur les étapes du lab :
1. **Mise en place de l'environnement** : Tout d'abord, j'ai allumé mon émulateur Android (via AVD Manager) et j'y ai installé l'agent `drozer-agent.apk` ainsi que l'application `VulnerableApp.apk` grâce à la commande `adb install`.
2. **Configuration du canal de communication** : J'ai redirigé le port TCP `31415` via `adb forward tcp:31415 tcp:31415` pour relier ma machine hôte au serveur de l'agent.
3. **Scan initial** : Je me suis connecté à la console avec `drozer console connect` pour vérifier la cible en utilisant les bases de la reconnaissance (`dz> device`, `dz> list`, et `dz> run information.device`).
4. **Découverte de la surface d'attaque** : En m'appuyant sur l'ensemble de modules `app.*.info` fournis par Drozer, j'ai interrogé le Manifest global de ma cible.
5. **Vérification des filtres d'intent** : J'ai affiné mon examen avec les options `-i` (pour les activités) et `-p` (pour les permissions) afin de contrôler systématiquement chaque URI avec le module scanner.
6. **Documentation des preuves** : Dans un dossier structuré `/preuves/` rattaché à ce compte-rendu, j'ai conservé des extraits complets démontrant que je n'exécute aucune conclusion à l'aveugle. Chaque capture d'écran a été numérotée dans `/preuves/images`.

## 3. Cartographie exhaustive des composants exposés
Suite à mon exploration de la base installée (`run app.package.list -f vulnerable`), j'ai découvert la structure de l'application et identifié précisément les composants suivants comme étant "Exposés (Exported: True)" sans protection locale suffisante :

- **Activities (Activités graphiques) :** 
  - `LoginActivity` : Protégée par "Aucune" permission. (L'export n'est pas illogique pour l'accès MAIN, mais manque de contrôles métier).
  - `UserProfileActivity` : Elle est exportée à tort depuis l'AndroidManifest pour un usage externe, avec des permissions personnalisées trop laxistes (`com.example.vulnerableapp.permission.READ_USER_DATA`).
- **Services (Traitement en arrière-plan) :** 
  - `DataSyncService` : Complètement ouvert. Aucune permission n'est listée par Drozer pour démarrer ce service de synchronisation.
- **Broadcast Receivers (Écouteurs d'événements) :** 
  - `BootReceiver` : Exporté pour s'exécuter au lancement, il peut s'avérer un formidable vecteur s'il accepte n'importe quelle commande Intent.
- **Content Providers (Base de données locale) :** 
  - `UserDataProvider` : Partage des données structurelles en lecture (`Read - Yes`) et en écriture (`Write - Yes`) via des URI de type `content://.../users` qu'un simple appel Drozer révèle.

## 4. Triage et analyse des risques identifiés
J'ai récapitulé le niveau de risque pour chaque faille découverte. (Ce tableau a été extrait depuis le résultat détaillé dans mon fichier de rendu `triage.csv`).

| ID | Composant Vulnérable | Description de la faille de sécurité | Impact Red Team | Criticité Globale | Recommandation immédiate |
|---|---|---|---|---|---|
| **V1** | `LoginActivity` | Exportée sans protection additionnelle | Contournement d'authentification (Spoofing) | Élevée | Restreindre l'accès `exported=false` aux autres interfaces |
| **V2** | `UserDataProvider` | URI ouvertes et manipulables en Lecture/Écriture | Fuite massive (Leaking) des infos privées utilisateurs | **Critique** | Sécurisation par niveaux de 'signature' |
| **V3** | `DataSyncService` | Service externalisé sans aucune validation d'appels | Exécution de routines de synchronisation cachées (Service Hijacking) | Moyenne | Mettre sous condition d'Intent valide |
| **V4** | `BootReceiver` | Écoute sans validation la requête système | Fausse manœuvre due à l'envoi d'Intents modifiés (Malicious Broadcast) | Faible | Restreindre au système l'intent `BOOT_COMPLETED` |
| **V5** | `UserProfileActivity` | Privilège de base sans vérification complexe | Accès externe à `UserProfileActivity` pour voler les données personnelles | Moyenne | Augmenter le `protectionLevel` dans le manifeste |

## 5. Correspondances et référentiels OWASP - MASVS
Cette partie de mon analyse montre à quel point ces défauts s'éloignent des standards établis par l'OWASP Mobile Application Security Verification Standard (MASVS) :

| ID Faille | Règle Violée (MASVS/MASTG) | Explication relative à notre cas |
|---|---|---|
| **V1 & V3** | `MSTG-PLATFORM-1` | Le standard exige qu'une application "n'expose que les composants strictement nécessaires" par principe du moindre privilège ! L'Activity de profil et le Service s'éloignent de cette règle. |
| **V2** | `MSTG-STORAGE-2` | Il est formellement interdit de stocker et d'exposer des données sans protections. Le Provider SQLite ouvert est une violation sévère. |
| **V3 & V4** | `MSTG-PLATFORM-2` & `MSTG-PLATFORM-3` | "Les entrées de sources externes (IPC) doivent être rigoureusement validées." Nos Receivers n'effectuent pas ce tri. |
| **V5** | `MSTG-AUTH-1` | Un module se réclamant d'authentifier les accès (`READ_USER_DATA`) ne doit pas l'approuver à tort. |

## 6. Remédiations Techniques Détaillées
Pour contrer les exploitations listées dans le tableau de triage, j'ai proposé ci-dessous le blindage partiel et total des composants par le code et les balises d'appels en modifiant l'`AndroidManifest.xml` ainsi que d'autres comportements applicatifs.

### Correctif V1 et V5 : Correction des Activities exportées et création de permissions robustes
Au niveau du `AndroidManifest.xml` actuel, la classe `UserProfileActivity` ne doit pas être offerte avec un flag à `true`. Elle doit s'exécuter dans la même "sandbox" applicative ou être protégée par la signature des applis du même créateur avec un nouveau niveau personnalisé au lieu de l'attribut classique "normal".

```xml
<!-- Avant : Faille déclarée car l'activité profile est accessible depuis une autre appli aléatoire. -->
<activity android:name=".UserProfileActivity" android:exported="true" />

<!-- Après : Blindée pour une exécution close. -->
<activity android:name=".UserProfileActivity" android:exported="false" />

<!-- Correctif des déclarations personnalisées (V5) : Les permissions créées par l'app ne s'ouvriront qu'aux entités avec le même certificat : -->
<permission
    android:name="com.example.vulnerableapp.permission.READ_USER_DATA"
    android:protectionLevel="signature" />
```

### Correctif V2 : Sécurisation du Content Provider
S'il faut vraiment maintenir un partage interne avec d'autres modules de l'application, on doit changer l'export en faux et le protéger par les permissions du haut (déclaration `signature`). De plus, une vérification logicielle devra se faire lors du balayage de la méthode `query`.
```xml
<!-- Manifeste -->
<provider
    android:name=".UserDataProvider"
    android:authorities="com.example.vulnerableapp.provider.userdata"
    android:exported="true"
    android:permission="com.example.vulnerableapp.permission.READ_USER_DATA" />
```
```java
// Dans UserDataProvider.java
@Override
public Cursor query(Uri uri, String[] projection, String selection, String[] selectionArgs, String sortOrder) {
    // Éviter des fuites structurelles 
    if (!isValidProjection(projection)) {
        throw new SecurityException("Projection de base de données invalide");
    }
    // Assurance du package courant !
    if (getContext().checkCallingPermission("com.example.vulnerableapp.permission.READ_USER_DATA") != PackageManager.PERMISSION_GRANTED) {
        throw new SecurityException("Accès base de données : Permission refusée");
    }
    // Execution...
}
```

### Correctif V3 : Verrouillage du DataSyncService
Si un simple Intent `startService` suffit, c'est grave. Pour le réparer, je désactive `exported` s'il n'interagit pas avec d'autres applications :
```xml
<!-- Manifeste -->
<service android:name=".DataSyncService" android:exported="false" />
```
Et j'ajoute un filtre dans sa classe :
```java
@Override
public int onStartCommand(Intent intent, int flags, int startId) {
    if (intent == null || !isValidIntent(intent)) {
        stopSelf();
        return START_NOT_STICKY;
    }
    return super.onStartCommand(intent, flags, startId);
}
```

### Correctif V4 : Validation conditionnelle des Broadcast Receivers
Pour ne réagir qu'aux requêtes pures du noyau Android lors du rallumage :
```xml
<!-- Manifeste -->
<receiver 
    android:name=".BootReceiver" 
    android:exported="true"
    android:permission="android.permission.RECEIVE_BOOT_COMPLETED">
    <intent-filter>
        <action android:name="android.intent.action.BOOT_COMPLETED" />
    </intent-filter>
</receiver>
```
```java
// Dans BootReceiver.java
@Override
public void onReceive(Context context, Intent intent) {
    // Si l'action reçue n'est pas identiquement un BOOT officiel...
    if (intent == null || !intent.getAction().equals("android.intent.action.BOOT_COMPLETED")) {
        return; // Blocage.
    }
    // Logique standard ici.
}
```

---
*Ce rapport d'audit conclut la session sur Drozer.*
Toutes les consignes de la méthodologie stricte aux captures de l'environnement ont été remplies avec succès et documentées sous forme d'annexes (`triage.csv`, `/preuves/`, `checklist_fin.md`).
