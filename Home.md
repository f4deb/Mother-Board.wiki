MOTHER_BOARD

# 1 Présentation

La carte Mother_Board a pour but d'aller vers une simplification de la connectique des cartes précédentes. Nous en profiterons pour évoluer vers deux gammes de micro-controleurs de chez Microchip. Le premier sera orienter contrôle des moteurs avec un PIC32-MK. Les autres seront des PIC32-MZ.


# 2 Cahier des charges

## - Mécanique de la carte : 

  La carte aura une forme rectangulaire ayant pour dimension : 20cm x 25cm.
  Les trous de fixation seront des trous métallisés isolé avec un perçage de 5mm et un contour de 9mm.

## - Définition de la connectique

  Nous utiliserons les connecteurs - kk-254 pour des tensions de travail de 5V
                                   - JST PH2.0 pour des tensions de travail de 3.3V
                                   - Weidmuller SL 3.5 pour les sorties moteurs
                            
## - Définition des Bus de transfert

###      * UART

N° | Definition | |N° | Definition |
------------- | --------------| - |------------- | --------------|
1 | GND | |1 | GND |
2 | TX | |2 | TX |
3 | +5V | |3 | +3.3V |
4 | RX | |4 | RX |
 |  ![](https://github.com/f4deb/cen-electronic-schema/blob/master/img/KK-4-V.png)| | |  ![](https://github.com/f4deb/cen-electronic-schema/blob/master/img/JST-PH2-4-V.png)|

###      * I2C

N° | Definition | |N° | Definition |
------------- | --------------| - |------------- | --------------|
1 | GND | |1 | GND |
2 | +5V | |2 | +3.3V|
3 | SCL | |3 | SCL |
4 | SDA | |4 | SDA|
 |  ![](https://github.com/f4deb/cen-electronic-schema/blob/master/img/KK-4-V.png)| | |  ![](https://github.com/f4deb/cen-electronic-schema/blob/master/img/JST-PH2-4-V.png)|

###      * SPI

N° | Definition |
------------- | --------------|
1 | GND |
2 | +5V |
3 | SCLK |
4 | MISO |
5 | MOSI |
6 | SS |
 |  ![](https://github.com/f4deb/cen-electronic-schema/blob/master/img/KK-6-V.png)|


## - Définition des ports Entrèes/Sorties

###      * Servomoteurs


N° | Definition |
------------- | --------------|
1 | GND |
2 | +5V |
3 | Signal |
 |  ![](https://github.com/f4deb/cen-electronic-schema/blob/master/img/KK-3-V.png)|

###      * IO

N° | Definition |                | N° | Definition |
------------- | -------------- |-------------| ------------- | --------------|
1 | GND | |1 | GND |
2 | +5V | |2 | +3.3V |
3 | Signal | |3 | Signal |
 |  ![](https://github.com/f4deb/cen-electronic-schema/blob/master/img/KK-3-V.png)| | |  ![](https://github.com/f4deb/cen-electronic-schema/blob/master/img/JST-PH2-3-V.png)|

###      * Codeurs

N° | Definition |
------------- | --------------|
1 | GND |
2 | +12V |
3 | I |
4 | B |
5 | A |
 |  ![](https://github.com/f4deb/cen-electronic-schema/blob/master/img/KK-5-V.png)|

