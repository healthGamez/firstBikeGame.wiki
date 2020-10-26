In this first Game I'll demonstrate how to connect a stationary mini-bike to computer use an Arduino-compatible micro-processor card, and to modify the Unity Kart microgame to use the mini-bike rotation speed as input. 

# Background 
In general, and specifically now during these Covid19 times, getting our kids to exercise can be challenging. Many kids are stuck indoor, in front of the computers. Thus the aim of this project I've started, is to let the kids exercise, in from of the the computers, with the help of the computers. 

# Hardware 
The hardware used consists of:
1. Minbike 
2. Arduino-compatible micro-processor card, Seeeduino XIAO
3. USB type-C - type A 
4. Red and white wire. 

In addition a soldering staion and solder is needed. 

## Mini-bike 
![Mini-bike](https://user-images.githubusercontent.com/2247737/97188090-cd87af00-17ab-11eb-9054-f2bc72cbc4b7.jpg)

The Min-bike used, [Mini Bike Exerciser](https://marbo-sport.co.il/Mini-Bike-Exerciser?search=Mini%20Bike%20Exerciser), was bought at https://marbo-sport.co.il/. Same or similar bikes can also be found at Amazon, https://www.amazon.com/s?k=Mini+Exercise+Bike&ref=nb_sb_noss_2 

The bike comes with a built in speed/distance/calorie meter, that uses magnetic reed-switch to meter and count distance and rpm. 


## Arduino-compatible micro-processor card, Seeeduino XIAO
![](https://user-images.githubusercontent.com/2247737/97189832-b2b63a00-17ad-11eb-920e-a2c5735b85bd.jpg)

To connect to min-bike to computer I used a [ Seeeduino XIAO](https://www.seeedstudio.com/Seeeduino-XIAO-Arduino-Microcontroller-SAMD21-Cortex-M0+-p-4426.html) microprocessor card. I chose it due to its' small footprint and low price. I bought mine at https://www.4project.co.il/product/seeeduino-xiao


## Connecting it together
As given above the bike comes with a built in speed/distance/calorie meter, that uses magnetic reed-switch to meter and count distance and rpm. The first think in order to connect the bike to computer was to cut the wires between the computer card and and the magnetic reed switch, after that I reconnected the, with added wires to connect to io-card     . Positive wire was connected to input pin 1, and negative wire to GND pin of Seeeduino XIAO.

![Bike-card](https://user-images.githubusercontent.com/2247737/97191819-eeea9a00-17af-11eb-8390-a8c9ed50baad.jpg)  # ![IOCard](https://user-images.githubusercontent.com/2247737/97192503-a1baf800-17b0-11eb-8985-c0ec49ad35b2.jpg)

Finally I put the bike computer back in place and secured the micro-processor card in place with some tape. 

![Final assembly](https://user-images.githubusercontent.com/2247737/97193152-5f45eb00-17b1-11eb-9500-30b297c50e55.jpg)

# Software 
The software's used are
1. [https://www.arduino.cc/en/main/software](Arduino IDE)
2. [Visual Studio](https://visualstudio.microsoft.com/downloads/)
3. [Unity](https://unity3d.com/get-unity/download)

## Arduino IDE, Programming the microprocessor card 

After installing the Arduino IDE, in order to program the Seeeduino XIAO it is necessary to to _File->Prefefernces->Additional Board Managers URLs:_ the url https://files.seeedstudio.com/arduino/package_seeeduino_boards_index.json

After that in tools select board _Seeeduino XIAO_

To get rpm input pulse to computer I wrote a small program with an interupt that is triggered each time there is a input (Falling edge) on input 1.

```
const int button=1;
void setup() {
  pinMode(button,INPUT_PULLUP);
  attachInterrupt(digitalPinToInterrupt(button),push,FALLING);
  Serial.begin(9600);

}
 
void loop() {
    Serial.write((byte)0x00);
    Serial.flush();
    delay(10000);
}

void push(){
    //used to measure time between pulses.
    Serial.write((byte)0x01);
    Serial.flush();
}
```