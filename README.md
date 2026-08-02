# Windows Wallpaper Scheduler

Automatise le changement de fond d’écran sur Windows selon l’heure de la journée.

Le projet permet d’utiliser automatiquement :

- un fond d’écran clair pendant la journée 
- un fond d’écran sombre pendant la soirée et la nuit

Il repose uniquement sur PowerShell et le Planificateur de tâches Windows. Aucun logiciel supplémentaire n’est nécessaire.

## Présentation

Un fond d’écran très lumineux peut devenir inconfortable le soir, notamment lorsque la pièce est sombre.

Windows 10 permet de créer un diaporama de fonds d’écran, mais ne propose pas directement d’attribuer une image précise à une heure donnée.

Ce projet utilise donc deux scripts PowerShell :

```text
10:00 → activation du fond d’écran de jour
20:00 → activation du fond d’écran de nuit
```

Les horaires restent entièrement personnalisables dans le Planificateur de tâches.

## Fonctionnalités

- changement automatique du fond d’écran 
- horaires personnalisables 
- exécution silencieuse de PowerShell 
- aucun logiciel tiers nécessaire 
- chemins des images modifiables 
- scripts simples et documentés 
- fonctionnement prévu pour Windows 10


## Structure du projet

```text
Windows-Wallpaper-Scheduler
│
├── scripts
│   ├── set-day-wallpaper.ps1
│   └── set-night-wallpaper.ps1
│
├── screenshots
│
├── README.md
├── LICENSE
└── .gitignore
```

## Prérequis

- Windows 10 ;
- Windows PowerShell ;
- le Planificateur de tâches Windows ;
- deux images destinées aux fonds d’écran.

## Installation

### 1. Télécharger le projet

Clonez le dépôt avec Git :

```powershell
git clone https://github.com/Tibo133/Windows-Wallpaper-Scheduler.git
```

Vous pouvez également télécharger le dépôt au format ZIP depuis GitHub.

Placez ensuite le projet dans un emplacement permanent, par exemple :

```text
C:\Windows-Wallpaper-Scheduler
```

Il est déconseillé de déplacer le dossier après avoir configuré les tâches planifiées.

### 2. Préparer les fonds d’écran

Créez un dossier :

```text
C:\Wallpapers
```

Ajoutez-y deux images :

```text
C:\Wallpapers\day.jpg
C:\Wallpapers\night.jpg
```

Vous pouvez utiliser d’autres noms ou emplacements, mais les chemins devront être modifiés dans les scripts PowerShell.

### 3. Configurer le script de jour

Ouvrez :

```text
scripts\set-day-wallpaper.ps1
```

Modifiez le chemin suivant si nécessaire :

```powershell
$wallpaperPath = "C:\Wallpapers\day.jpg"
```

### 4. Configurer le script de nuit

Ouvrez :

```text
scripts\set-night-wallpaper.ps1
```

Modifiez le chemin suivant si nécessaire :

```powershell
$wallpaperPath = "C:\Wallpapers\night.jpg"
```

## Tester les scripts

Ouvrez PowerShell dans le dossier du projet.

Pour tester le fond d’écran de jour :

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File ".\scripts\set-day-wallpaper.ps1"
```

Pour tester le fond d’écran de nuit :

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File ".\scripts\set-night-wallpaper.ps1"
```

Le fond d’écran doit changer immédiatement.

## Configuration du Planificateur de tâches

Ouvrez le menu Démarrer, puis recherchez :

```text
Planificateur de tâches
```

Deux tâches distinctes doivent être créées.

### Tâche du fond d’écran de jour

Paramètres du déclencheur :

```text
Nom : Wallpaper Day
Déclenchement : tous les jours à 10:00
```

Dans l’onglet **Actions**, utilisez les valeurs suivantes.

Programme ou script :

```text
C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe
```

Ajouter des arguments :

```text
-NoProfile -NonInteractive -WindowStyle Hidden -ExecutionPolicy Bypass -File "C:\Windows-Wallpaper-Scheduler\scripts\set-day-wallpaper.ps1"
```

Commencer dans :

```text
C:\Windows-Wallpaper-Scheduler\scripts
```

### Tâche du fond d’écran de nuit

Paramètres du déclencheur :

```text
Nom : Wallpaper Night
Déclenchement : tous les jours à 20:00
```

Programme ou script :

```text
C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe
```

Ajouter des arguments :

```text
-NoProfile -NonInteractive -WindowStyle Hidden -ExecutionPolicy Bypass -File "C:\Windows-Wallpaper-Scheduler\scripts\set-night-wallpaper.ps1"
```

Commencer dans :

```text
C:\Windows-Wallpaper-Scheduler\scripts
```

Le champ **Commencer dans** ne doit pas contenir de guillemets.

## Paramètres recommandés

Dans l’onglet **Général**, sélectionnez :

```text
N’exécuter que si l’utilisateur est connecté
```

Dans l’onglet **Paramètres**, activez :

```text
Autoriser l’exécution de la tâche à la demande
```

```text
Exécuter la tâche dès que possible après un démarrage planifié manqué
```

Sur un ordinateur portable, vérifiez également que la tâche est autorisée à s’exécuter lorsque l’ordinateur fonctionne sur batterie.

## Tester les tâches planifiées

Dans le Planificateur de tâches :

```text
Clic droit sur la tâche → Exécuter
```

Le fond d’écran doit changer immédiatement.

Le résultat attendu dans la colonne consacrée à la dernière exécution est :

```text
L’opération a réussi. (0x0)
```

## Dépannage

### Le fond d’écran ne change pas

Vérifiez :

- que l’image existe toujours 
- que le chemin de l’image est correct dans le script 
- que le chemin du script est correct dans la tâche 
- que la tâche utilise votre compte Windows 
- que l’option « N’exécuter que si l’utilisateur est connecté » est sélectionnée

### Une fenêtre PowerShell apparaît brièvement

Ajoutez cet argument dans la tâche :

```text
-WindowStyle Hidden
```

### Erreur `0x800704C7`

Le fichier PowerShell ne doit pas être placé directement dans le champ **Programme ou script**.

Utilisez :

```text
C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe
```

Puis indiquez le chemin du fichier `.ps1` avec l’argument `-File`.

### La tâche ne se lance pas après l’arrêt de l’ordinateur

Activez l’option :

```text
Exécuter la tâche dès que possible après un démarrage planifié manqué
```

### L’image est introuvable

Vérifiez l’extension réelle du fichier.

Par exemple, assurez-vous que le fichier ne s’appelle pas accidentellement :

```text
day.jpg.jpg
```

ou :

```text
day.jpg.txt
```

L’affichage des extensions peut être activé dans l’Explorateur Windows.

## Sécurité

Les scripts modifient uniquement le fond d’écran de l’utilisateur Windows actuel.

L’argument suivant :

```text
-ExecutionPolicy Bypass
```

s’applique uniquement au processus PowerShell lancé par la tâche. Il ne modifie pas définitivement la stratégie d’exécution générale de Windows.

## Améliorations envisagées

- création automatique des tâches planifiées 
- ajout d’un script d’installation 
- utilisation d’un fichier de configuration 
- synchronisation avec le thème sombre de Windows 
- changement selon le lever et le coucher du soleil 
- prise en charge de plusieurs écrans 
- création d’une interface graphique

## Compatibilité

Le projet a été conçu et testé sous Windows 10.

Il peut également fonctionner sous Windows 11, mais cette compatibilité n’a pas encore été vérifiée dans le cadre de ce projet.

## Licence

Ce projet est distribué sous licence MIT.

Les fonds d’écran ne sont pas inclus dans le dépôt. Chaque utilisateur doit utiliser des images qu’il possède ou qu’il est autorisé à utiliser.