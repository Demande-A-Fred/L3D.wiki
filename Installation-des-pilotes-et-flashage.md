**Il est impératif de fermer toutes applications qui utilisent les ports séries (Arduino IDE, Visual Studio Code, Cura) ou des onglets de navigateurs déjà ouverts qui utilisent le port série.**

# Installer les pilotes (optionnel)
Si vous n'avez jamais installé les pilotes de l'ESP32 sur votre ordinateur cette étape est nécessaire.\
Ce n'est à faire qu'une seule fois.\
Par exemple si la carte n'apparait pas dans la liste des cartes présentes sur votre ordinateur lors du flashage.
## Télécharger les pilotes
Rendez vous à l'adresse suivante :\
https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers?tab=downloads \
et téléchargez les pilotes Windows ou Mac selon votre ordinateur.
## Extraire les pilotes
Click droit sur le fichier téléchargé qui est un fichier compressé puis "Extraire tout...".
## Installer les pilotes
Dans le dossier nouvellement crée il faut faire un click droit sur le fichier "silabser.inf" et choisir "Installer".

# Flasher la carte par l'outil Web
Se rendre à l'adresse :\
https://demande-a-fred.github.io/L3D/esp.html \
Cliquer sur "Connecter"\
Choisir la carte "CP2102...."\
Puis choisir "INSTALL L3D"

**Sur certaines cartes il est parfois nécessaire d'appuyer sur le bouton BOOT pour la forcer en mode flashage. On peut lâcher l'appui du bouton quand les pourcentages de flashage progressent.**

# Régler le Wifi
À la fin du flashage le Web Tool va vous proposer de régler la carte sur votre Wifi.

Si la carte a déjà été flashée à un autre moment avec une version de L3D, il est possible de régler le wifi par cet outil avec l'option "Change Wifi". **(ne fonctionne pas si la carte n'a jamais été flashée)**\
L'autre possibilité est de se connecter à la carte par son Access Point dont le ssid est L3DAP.
