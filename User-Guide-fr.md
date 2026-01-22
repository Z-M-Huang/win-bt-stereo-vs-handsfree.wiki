# Guide de l'Utilisateur

Bienvenue dans le Guide de l'Utilisateur du Gestionnaire de Mode Audio Bluetooth. Ce guide vous aidera à télécharger, installer et utiliser l'application.

**Autres langues:** [English](User-Guide) | [简体中文](User-Guide-zh-CN) | [繁體中文](User-Guide-zh-TW) | [Español](User-Guide-es) | [Deutsch](User-Guide-de) | [日本語](User-Guide-ja)

---

## Table des Matières

1. [Que fait cette application ?](#que-fait-cette-application)
2. [Téléchargement et Installation](#téléchargement-et-installation)
3. [Premier Lancement](#premier-lancement)
4. [Garder l'Icône Visible](#garder-licône-visible)
5. [Comprendre les Icônes](#comprendre-les-icônes)
6. [Utiliser le Menu](#utiliser-le-menu)
7. [Paramètres](#paramètres)
8. [Questions Fréquentes](#questions-fréquentes)
9. [Dépannage](#dépannage)

---

## Que fait cette application ?

### Le Problème

Lorsque vous utilisez des écouteurs Bluetooth avec Windows, vous pouvez remarquer que la qualité audio diminue soudainement quand vous :
- Rejoignez un appel vidéo (Zoom, Teams, Discord, etc.)
- Utilisez le chat vocal dans les jeux
- Enregistrez de l'audio avec une application
- Utilisez une application qui active le microphone

Cela se produit parce que les écouteurs Bluetooth ont deux modes :
- **Mode Stéréo (A2DP)** : Audio de haute qualité pour écouter de la musique et des vidéos
- **Mode Mains-Libres (HFP)** : Audio de qualité inférieure qui permet l'utilisation du microphone

Windows passe automatiquement en mode Mains-Libres chaque fois qu'une application essaie d'utiliser votre microphone, même si vous ne le souhaitez pas.

### La Solution

Cette application vous aide à :
- **Voir** dans quel mode se trouvent vos écouteurs
- **Savoir** quand le mode change
- **Identifier** quelle application a causé le changement
- **Forcer** vos écouteurs à rester en mode Stéréo de haute qualité

---

## Téléchargement et Installation

### Étape 1 : Télécharger

1. Allez sur la [**Page des Releases**](https://github.com/Z-M-Huang/win-bt-stereo-vs-handsfree/releases)
2. Trouvez la dernière version (en haut)
3. Cliquez sur le fichier `.zip` pour le télécharger (ex., `win-bt-stereo-vs-handsfree-v0.3.0-windows-x64.zip`)

### Étape 2 : Extraire

1. Trouvez le fichier `.zip` téléchargé (généralement dans votre dossier Téléchargements)
2. Cliquez droit sur le fichier et sélectionnez **"Extraire tout..."**
3. Choisissez où vous voulez mettre l'application (ex., `C:\Programs\BluetoothAudioManager`)
4. Cliquez sur **"Extraire"**

### Étape 3 : Vérifier les Fichiers

Après extraction, vous devriez avoir :
```
win_bt_stereo_vs_handsfree.exe    (l'application principale)
resources/                         (dossier avec les icônes)
  ├── app.ico
  ├── tray_stereo.ico
  ├── tray_handsfree.ico
  └── tray_unknown.ico
```

**Important :** Gardez le dossier `resources` au même endroit que le fichier `.exe`.

---

## Premier Lancement

### Démarrer l'Application

1. Double-cliquez sur `win_bt_stereo_vs_handsfree.exe`
2. L'application démarre et apparaît dans votre **zone de notification** (la zone avec les petites icônes près de l'horloge, en bas à droite de votre écran)

### Trouver l'Application

L'application s'exécute dans la **zone de notification** (aussi appelée barre d'état système). Cherchez la petite icône près de votre horloge :

- Si vous ne voyez pas l'icône, cliquez sur **^** (flèche vers le haut) dans la zone de notification pour afficher les icônes cachées
- L'icône changera selon le mode audio actuel

---

## Garder l'Icône Visible

Par défaut, Windows cache la plupart des icônes de la zone de notification. Nous recommandons de rendre l'icône de cette application toujours visible pour voir rapidement votre mode audio.

### Windows 11

1. **Cliquez droit** sur une zone vide de votre barre des tâches
2. Cliquez sur **"Paramètres de la barre des tâches"**
3. Faites défiler vers le bas et cliquez sur **"Autres icônes de la barre d'état système"** pour le développer
4. Trouvez **"Bluetooth Audio Mode Manager"** dans la liste
5. Activez l'interrupteur sur **ON**

### Windows 10

1. **Cliquez droit** sur une zone vide de votre barre des tâches
2. Cliquez sur **"Paramètres de la barre des tâches"**
3. Faites défiler vers le bas et cliquez sur **"Sélectionner les icônes à afficher dans la barre des tâches"**
4. Trouvez **"Bluetooth Audio Mode Manager"** dans la liste
5. Activez l'interrupteur sur **ON**

Maintenant l'icône sera toujours visible dans votre barre des tâches !

---

## Comprendre les Icônes

L'icône de la zone de notification change selon votre mode audio Bluetooth :

| Icône | Mode | Signification |
|-------|------|---------------|
| 🎵 (Note de musique) | **Stéréo** | Mode audio de haute qualité. Idéal pour la musique, les vidéos et les jeux. |
| 🎤 (Casque) | **Mains-Libres** | Mode audio de qualité inférieure. Le microphone est actif. |
| ❓ (Point d'interrogation) | **Inconnu** | Aucun périphérique audio Bluetooth détecté ou l'application ne peut pas déterminer le mode. |

---

## Utiliser le Menu

Cliquez droit sur l'icône de la zone de notification pour ouvrir le menu.

### Options du Menu

#### Affichage du Mode
En haut, vous verrez le mode actuel : **"Mode : Stéréo"** ou **"Mode : Mains-Libres"**

#### Options de l'Appareil
Pour chaque périphérique audio Bluetooth, vous verrez un sous-menu avec :

- **Forcer Stéréo** : Désactive le service mains-libres sur cet appareil. Vos écouteurs resteront en mode stéréo, mais vous ne pourrez pas utiliser le microphone.
- **Autoriser Mains-Libres** : Réactive le service mains-libres. Vos écouteurs peuvent à nouveau passer en mode mains-libres.
- **Reconnecter** : Déconnecte et reconnecte l'appareil Bluetooth. Utile si l'audio a des problèmes.

#### Applications utilisant HFP
En mode Mains-Libres, cela montre quelles applications utilisent le microphone et causent le changement de mode.

#### Autres Options
- **Paramètres** : Ouvrir la fenêtre des paramètres
- **Vérifier les mises à jour** : Vérifier si une nouvelle version est disponible
- **À propos** : Afficher les informations et crédits de l'application
- **Quitter** : Fermer l'application

---

## Paramètres

Cliquez sur **"Paramètres"** dans le menu pour ouvrir la fenêtre des paramètres.

### Langue
Choisissez votre langue préférée pour l'interface de l'application. Sélectionnez **"Par défaut du système"** pour utiliser automatiquement la langue de Windows.

### Lancer au démarrage de Windows
Lorsqu'activé, l'application démarrera automatiquement quand vous vous connectez à Windows.

### Afficher les notifications pour :
- **Changements de mode audio** : Recevoir une notification lorsque vos écouteurs passent entre le mode Stéréo et Mains-Libres
- **Utilisation du microphone** : Recevoir une notification lorsqu'une application commence ou arrête d'utiliser le microphone
- **Erreurs et avertissements** : Recevoir des notifications sur les problèmes ou messages importants

### Vérifier automatiquement les mises à jour
Lorsqu'activé, l'application vérifiera périodiquement les nouvelles versions et vous notifiera quand une mise à jour est disponible.

---

## Questions Fréquentes

### Q : Ai-je besoin des privilèges administrateur ?
**R :** Non. L'application fonctionne sans droits administrateur pour une utilisation normale.

### Q : Cette application utilisera-t-elle beaucoup de batterie ?
**R :** Non. L'application est très légère et utilise des ressources système minimales.

### Q : Puis-je utiliser mon microphone avec Forcer Stéréo activé ?
**R :** Non. Lorsque vous "Forcez Stéréo", le service mains-libres est désactivé, ce qui signifie que le microphone Bluetooth ne fonctionnera pas. Si vous avez besoin d'utiliser le microphone, cliquez d'abord sur "Autoriser Mains-Libres".

### Q : Pourquoi ma qualité audio baisse-t-elle pendant les appels ?
**R :** C'est un comportement normal du Bluetooth. Lorsqu'une application utilise le microphone, Windows passe en mode Mains-Libres qui a une qualité audio inférieure. C'est une limitation de la technologie Bluetooth, pas un bug.

### Q : L'application ne détecte pas mes écouteurs Bluetooth
**R :** Assurez-vous que :
1. Vos écouteurs sont connectés via Bluetooth (pas USB)
2. L'audio est en cours de lecture via l'appareil Bluetooth
3. L'appareil apparaît dans les Paramètres Son de Windows

### Q : Cette application peut-elle améliorer ma qualité audio Bluetooth ?
**R :** L'application ne peut pas améliorer la qualité audio au-delà de ce que le mode Stéréo (A2DP) fournit. Elle vous aide à rester en mode Stéréo et à éviter le mode Mains-Libres de qualité inférieure lorsque vous n'avez pas besoin du microphone.

---

## Dépannage

### L'icône n'apparaît pas dans la zone de notification
1. Vérifiez si l'application est en cours d'exécution (regardez dans le Gestionnaire des tâches)
2. Cliquez sur la flèche **^** dans la zone de notification pour voir les icônes cachées
3. Suivez les étapes dans [Garder l'Icône Visible](#garder-licône-visible) pour la rendre toujours visible

### L'application affiche le mode "Inconnu"
- Assurez-vous que votre périphérique audio Bluetooth est connecté
- Jouez de l'audio via l'appareil
- Attendez quelques secondes que l'application détecte le mode

### Forcer Stéréo ne fonctionne pas
- L'appareil peut avoir besoin d'être reconnecté après avoir changé ce paramètre
- Essayez l'option "Reconnecter" dans le menu de l'appareil
- Certains appareils peuvent ne pas supporter la désactivation de HFP

### Les notifications n'apparaissent pas
1. Vérifiez les paramètres de notification de Windows
2. Assurez-vous que "Assistant de concentration" / "Ne pas déranger" est désactivé
3. Vérifiez que les paramètres de notification sont activés dans les Paramètres de l'application

### L'application plante ou ne démarre pas
1. Assurez-vous que le dossier `resources` est au même endroit que le fichier `.exe`
2. Essayez d'exécuter l'application en tant qu'Administrateur (clic droit → Exécuter en tant qu'administrateur)
3. Vérifiez si votre antivirus bloque l'application

---

## Besoin d'Aide Supplémentaire ?

Si vous avez des questions ou des problèmes non couverts ici :

1. Consultez la page [GitHub Issues](https://github.com/Z-M-Huang/win-bt-stereo-vs-handsfree/issues) pour des problèmes similaires
2. Créez un nouveau issue si votre problème n'a pas encore été signalé

---

*Cette documentation est pour Bluetooth Audio Mode Manager v0.3.0 et ultérieur.*
