# Installation de Java version 21 LTS (Long Term Support)

## Choix de l'implémentation  

Il existe plusieurs implémentation de java, l'une des plus utilisée est open-jdk, qui est open-source. C'est cette implémentation que nous allons installer.  
Utiliser ce lien pour aller sur la page des téléchargements pour le JDK (Java Development Kit) version 21 (choisir le fichier qui correspond à son système d'exploitation): [https://jdk.java.net/21/](https://jdk.java.net/21/)  

## Installation de java (pour Windows)

### Extraire et choisir l'emplacement d'installation

Extraire le contenu de l'archive téléchargée à l'emplacement de votre choix. Par exemple, dans un dossier `C:\Instal`.  
Si tout c'est bien passé, vous devriez avoir un dossier `jdk-21.x.x` (les x sont a remplacés par les numéros de version) à l'emplacement `C:\Instal\openjdk-21.0.1_windows-x64_bin` (ou dans le dossier d'installation de votre choix)

### Mettre à jour les variables d'environnement

Maintenant, il faut dire à Windows où se trouve java.exe lorsque l'on rentrera la commande `java` dans le terminal PowerShell.  
Pour ce faire, il suffit de lui indiquer son emplacement dans les variables d'environnement.  
  
Appuyez sur la touche "Windows" de votre clavier pour accéder au menu démarrer et recherchez "environnement".  
Vous devriez voir apparaître l'option "Modifier les variables d'environnement système" :  

<img alt="Image de la recherche d'environnement dans le menu démarrer" src="images/sys-var.png" width="500">
  
Dans la fenêtre qui s'est ouverte, cliquez sur "Modifier" dans le panneau "Variables système" en bas (**Surligné en jaune**)

<img alt="Image du bouton modifier dans le menu des variables d'environnement" src="images/modify-sys-var.png" width="500">

# Installation d'IntelliJ Ultimate

## Créer un compte JetBrains avec une licence étudiant  

Remplissez ce formulaire pour créer un compte avec votre adresse en @utbm pour avoir accès gratuitement à la suite d'outils JetBrains, en particulier Intellij Ultimate : [https://www.jetbrains.com/shop/eform/students](https://www.jetbrains.com/shop/eform/students)  

## Télécharger JetBrains ToolBox  

JetBrains ToolBox est un utilitaire qui facilite l'installation des différents IDE proposé par JetBrains. Votre nouvelle licence étudiante vous donne accès à tous les outils conçu par JetBrains (IntelliJ pour java, PyCharm pour python, WebStorm pour javascript, etc.)  

Lien pour télécharger ToolBox : [https://www.jetbrains.com/fr-fr/toolbox-app/](https://www.jetbrains.com/fr-fr/toolbox-app/)  

## Installer IntelliJ Ultimate avec ToolBox  

Lancer **JetBrains ToolBox**, une fenêtre devrait apparaître en bas à gauche de votre écran :  
  
<img alt="Image de la fenêtre ToolBox" src="images/toolbox-view.png" width="300">
  
Dans la liste, chercher IntelliJ IDEA Ultimate et **cliquer sur installer** (éviter Community Edition, votre licence étudiant vous donne accès à Ultimate qui présente plus de fonctionnalités) :  
  
<img alt="Image de l'élément qui permet l'installation d'Intellij" src="images/installer-intellij.png" width="400">



