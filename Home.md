# 👴 - Version 1
_Vidéo de présentation : https://www.youtube.com/watch?v=bnIrBO5Ndsw_

La première version du module permet une connection via Bluetooth avec une porté de 5 mètres environs (module [HC-05](https://www.google.com/search?q=hc-05)). Cette version a pour inconvénient de nécessité d'être présent dans cette zone de porté pour pouvoir interagir avec le système.

# ✨ - Version 2
## 🔍 - Besoin
- Conserver les mêmes fonctionnalités que la version précédente (à l'exception de la connectivité Bluetooth).
- Pouvoir interagir avec le system depuis un réseau Wifi.
- Simplifier la connection avec un QRCode généré automatiquement.

## 🔌 - Hardware
- Un [ESP-32](https://www.amazon.fr/gp/product/B097BQT142/) : Ce microcontrôleurs intègre une puce Wifi et peu être programmé via l'IDE Arduino (Langage de développement : C).
- Un [écran E-Paper de 1.54 pouces](https://www.amazon.fr/gp/product/B07Q6V93HQ/) (format carré) : Le fabriquant fournis [une librairie](https://github.com/waveshare/e-Paper) Arduino pour simplifier l'utilisation de l'écran.
- Un [capteur PIR (HC-SR501)](https://www.amazon.fr/gp/product/B08B3L19QF/) : Le même que la version 1, simple à utiliser et pas cher.
- Deux transformateurs :
   - Un [220V vers 5V](https://www.amazon.fr/gp/product/B08SL81MQH/) : Pour alimenter le système.
   - Un [220V vers 12V](https://www.amazon.fr/gp/product/B016FBQJFW/) : Pour alimenter les bandes LED de la salle de sport.
- Un [Relai](amazon.fr/gp/product/B06XHJ2PBJ/) : Pour couper ou non l'alimentation des bandes LED de la salle de sport.
- [Un récepteur et un émetteur InfraRouge](https://www.amazon.fr/dp/B07TLBJR5J/) : Pour la télécommande universel (de la version 1).
- Une LED : Pour permettre un retour utilisateur sur l'état du système.
- Un bouton : permettre une action sans nécessiter l'utilisation de l'application.
- (Bonus) Un [TAG NFC](https://www.amazon.fr/gp/product/B08CRMH9KM/) : Pour automatiser des actions du smartphone.

## 📝 - Schéma
_[Faire un schéma]_

## 🔥 - Conception
### 🚀 - Ouverture du serveur & manipulation de l'éclairage (via interface WEB)
J'ai commencé par suivre ce tutorial qui ce rapprochait de ce que je désirais faire : https://randomnerdtutorials.com/esp32-websocket-server-arduino/

### 📨 - Protocole de communication
Le tutoriel de l'étape précédente ouvre serveur WebSocket avec une syntaxe de communication simple.
J'ai remplacé celle-ci par la suivante :
- A l'initiative du serveur (le système) :
  - `LUM [0|1]` : Informe si l'éclairage est allumé ou non.
  - `ALW [0|1]` : Informe si le système est en mode "toujours allumé" ou non.
  - `[PROTOCOL] [ADDRESS] [COMMAND]` : Informe que le système a détecté la commande [COMMAND] via InfraRouge de l'adresse [ADDRESS], dans le protocole [PROTOCOL].
- A l'initiative du client (l'application) :
  - `LUM STATE` : Demande au système si  l'éclairage est allumé ou non.
  - `ALW STATE` : Demande au système si il est en mode "toujours allumé" ou non.
  - `[PROTOCOL] [ADDRESS] [COMMAND]` : Demande au système d'envoyer la commande [COMMAND] via InfraRouge à l'adresse [ADDRESS], en utilisant le protocole [PROTOCOL].

### ❗ - Lecture de l'état du capteur PIR
...

### 🤘 - Génération / Affichage du QRCode
...