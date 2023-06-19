Vous retrouverez ici les différents montages possible avec ou sans alimentation\
Vous retrouverez aussi les détails de chaque option

**Dans le cas où vous n'utilisez pas d'alimentation, donc par port Usb, veillez à ne pas utiliser trop de Leds (6 à 8) afin de ne pas surcharger la sortie 5V de la carte et risquer de la griller**

Voici quelques exemples de montage :
1. [Led Strip WS2812B sans alimentation (6/8 Leds) | par Usb uniquement](https://github.com/Demande-A-Fred/L3D/wiki/Les-montages-possibles/_edit#led-strip-ws2812b-sans-alimentation-68-leds--par-usb-uniquement)
2. [Led Strip WS2812B uniquement | avec alimentation](https://github.com/Demande-A-Fred/L3D/wiki/Les-montages-possibles/_edit#led-strip-ws2812b-uniquement--avec-alimentation)
3. [DFMiniPlayer uniquement | avec alimentation](https://github.com/Demande-A-Fred/L3D/wiki/Les-montages-possibles/_edit#dfminiplayer-uniquement--avec-alimentation)
4. [HC-SR04 uniquement | avec alimentation](https://github.com/Demande-A-Fred/L3D/wiki/Les-montages-possibles/_edit#hc-sr04-uniquement--avec-alimentation)
5. [Nema 17 et DRV8825 | avec alimentation (5v & 12V)](https://github.com/Demande-A-Fred/L3D/wiki/Les-montages-possibles/_edit#nema-17-et-drv8825--avec-alimentation-5v--12v)
6. [Leds Strip WS2812B, DFMiniPlayer, HC-SR04 | avec alimentation](https://github.com/Demande-A-Fred/L3D/wiki/Les-montages-possibles/_edit#leds-strip-ws2812b-dfminiplayer-hc-sr04--avec-alimentation)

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

### Nema 17 et DRV8825 | avec alimentation (5v & 12V)
ESP
- Pin 27 vers RST DRV8825
- Pin 26 vers SLP DRV8825
- Pin 25 vers STP DRV8825
- Pin 33 vers DIR DRV8825
- Pin GND vers GND DRV8825

DRV8825
- Pin 1A & 1B vers bobine 1 du NEMA
- Pin 2A & 2B vers bobine 2 du NEMA

**Attention : il est impératif d'utiliser un condensateur 100µF sur l'alimentation du moteur**
![stepper_bb](https://github.com/Demande-A-Fred/L3D/assets/101208787/675f9dd0-dac8-4c8c-8500-d408405eebdd)


### Leds Strip WS2812B, DFMiniPlayer, HC-SR04 | avec alimentation
Carte SD de 32Go maximum, les fichiers doivent être numérotés à 4 chiffres 0001.mp3, 0002.mp3, ....
- Pin 2 utilisée pour le signal Data vers le Led Strip
- Pin 16 vers TX du DFMiniPlayer
- Pin 17 vers RX du DFMiniPlayer
- Pin 12 vers Trig du capteur HC-SR04
- Pin 14 vers Echo du capteur HC-SR04
![alt](https://github.com/Demande-A-Fred/L3D/blob/main/Img/all_bb.jpg)