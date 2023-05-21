Vous retrouverez ici les différents montages possible avec ou sans alimentation\
Vous retrouverez aussi les détails de chaque option

**Dans le cas où vous n'utilisez pas d'alimentation, donc par port Usb, veillez à ne pas utiliser trop de Leds (6 à 8) afin de ne pas surcharger la sortie 5V de la carte et risquer de la griller**

### Led Strip WS2812B sans alimentation (6/8 Leds) | par Usb uniquement
Pin 2 utilisée pour le signal Data vers le Led Strip
![alt](https://github.com/Demande-A-Fred/L3D/blob/main/Img/Led_Usb_bb.jpg)

### Led Strip WS2812B uniquement | avec alimentation
- Pin 2 utilisée pour le signal Data vers le Led Strip
![alt](https://github.com/Demande-A-Fred/L3D/blob/main/Img/Leds.jpg)

### DFMiniPlayer uniquement | avec alimentation
Carte SD de 32Go maximum, les fichiers doivent être numérotés à 4 chiffres 0001.mp3, 0002.mp3, ....
- Pin 16 vers TX du DFMiniPlayer
- Pin 17 vers RX du DFMiniPlayer
![alt](https://github.com/Demande-A-Fred/L3D/blob/main/Img/mp3_bb.jpg)

### HC-SR04 uniquement | avec alimentation
- Pin 12 vers Trig du capteur HC-SR04
- Pin 14 vers Echo du capteur HC-SR04
![alt](https://github.com/Demande-A-Fred/L3D/blob/main/Img/hc-sr04_bb.jpg)

### Leds Strip WS2812B, DFMiniPlayer, HC-SR04 | avec alimentation
Carte SD de 32Go maximum, les fichiers doivent être numérotés à 4 chiffres 0001.mp3, 0002.mp3, ....
- Pin 2 utilisée pour le signal Data vers le Led Strip
- Pin 16 vers TX du DFMiniPlayer
- Pin 17 vers RX du DFMiniPlayer
- Pin 12 vers Trig du capteur HC-SR04
- Pin 14 vers Echo du capteur HC-SR04
![alt](https://github.com/Demande-A-Fred/L3D/blob/main/Img/all_bb.jpg)