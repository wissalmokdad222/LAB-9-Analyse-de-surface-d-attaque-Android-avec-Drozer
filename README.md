# Analyse de Surface d'Attaque Android avec Drozer (Lab 9)

Ce dépôt contient le rapport complet et les preuves de l'audit de sécurité de l'application `VulnerableApp`, réalisé avec Drozer.

Le rapport d'audit détaillé, les recommandations et le mapping OWASP MASVS se trouvent dans le fichier [rapport_final.md](rapport_final.md).

---

## 📸 Captures d'écran et Déroulement

### 1. Configuration de l'environnement (Adb & Port Forwarding)
![Configuration Environnement](preuves/images/1_configuration_environnement.png)

### 2. Connexion à la Console Drozer
![Connexion Drozer](preuves/images/2_connexion_drozer.png)

### 3. Cartographie des Composants Exposés
![Cartographie Composants](preuves/images/3_cartographie_composants.png)

### 4. Vérification des Protections (Manifest & URIs)
![Vérification Protections](preuves/images/4_verification_protections.png)

---

## 📁 Structure du projet
- `rapport_final.md` : Rapport principal incluant vulnérabilités, correctifs et barème.
- `triage.csv` : CSV listant la criticité et l'impact des vulnérabilités (V1 à V5).
- `checklist_fin.md` : Grille d'évaluation du TP validant les conformités.
- `preuves/` : Dossier contenant l'analyse détaillée composant par composant (Activities, Services, Receivers, Providers) et le Manifest.
- `preuves/images/` : Captures d'écrans du terminal de Drozer.
