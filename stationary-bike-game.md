In this first Game I'll demonstrate how to connect a stationary mini-bike to computer using an Arduino-compatible micro-processor card, and to modify the Unity Kart microgame tutorial to use the mini-bike rotation speed as input. 

# Background 
In general, and specifically now during these Covid19 times, getting ourself and our kids to exercise can be challenging. Many of us are stuck indoor, in front of the computers. Thus the aim of this project I've started, with the help of Hashem, is to let us exercise, in from of the the computers, with the help of the computers. 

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

The bike comes with a built in speed/distance/calorie meter, that uses a magnetic reed-switch to meter and count distance and rpm. 


## Arduino-compatible micro-processor card, Seeeduino XIAO
![](https://user-images.githubusercontent.com/2247737/97189832-b2b63a00-17ad-11eb-920e-a2c5735b85bd.jpg)

To connect the mini-bike to computer I used a [ Seeeduino XIAO](https://www.seeedstudio.com/Seeeduino-XIAO-Arduino-Microcontroller-SAMD21-Cortex-M0+-p-4426.html) microprocessor card. I chose it due to its' small footprint and low price. I bought mine at https://www.4project.co.il/product/seeeduino-xiao


## Connecting it together
As given above the bike comes with a built in speed/distance/calorie meter, that uses magnetic reed-switch to meter and count distance and rpm. The first thing in order to connect the bike to computer was to cut the wires between speed-meter card and and the magnetic reed switch, after that I reconnected the speed-meter-card, with added wires to connect to io-card. Positive wire was connected to input pin 1, and negative wire to GND pin of Seeeduino XIAO.

![Bike-card](https://user-images.githubusercontent.com/2247737/97191819-eeea9a00-17af-11eb-8390-a8c9ed50baad.jpg)  # ![IOCard](https://user-images.githubusercontent.com/2247737/97192503-a1baf800-17b0-11eb-8985-c0ec49ad35b2.jpg)

Finally I put the speed-meter back in place and secured the micro-processor card. Initially, as in pictures I did this with with some tape, later after seeing the is kept getting lose, and wires god disconnected I improved it with hot-glue. 

![Final assembly](https://user-images.githubusercontent.com/2247737/97193152-5f45eb00-17b1-11eb-9500-30b297c50e55.jpg)
![Final assembly imporved](https://user-images.githubusercontent.com/2247737/102353156-5c959400-3fb1-11eb-91ae-37ef7cc2082e.jpg)


# Software 
The software's used are
1. [Arduino IDE](https://www.arduino.cc/en/main/software)
2. [Visual Studio](https://visualstudio.microsoft.com/downloads/)
3. [Unity](https://unity3d.com/get-unity/download)

## Arduino IDE, Programming the microprocessor card 

After installing the Arduino IDE, in order to program the Seeeduino XIAO it is necessary to set _File->Prefefernces->Additional Board Managers URLs:_ to the url https://files.seeedstudio.com/arduino/package_seeeduino_boards_index.json

After that in tools select board _Seeeduino XIAO_

To get rpm input pulse to computer I wrote a small program with an interupt that is triggered each time there is a input (Falling edge) on input 1.

```
unsigned long lastDebounceTime = 0;  // the last time the output pin was toggled
unsigned long debounceDelay = 50;    // the debounce time; increase if the output flickers

void setup() {
  //define input pin 1 as input
  pinMode(1,INPUT_PULLUP);
  //attatch interrupt to input 1
  attachInterrupt(digitalPinToInterrupt(1),pulseCount,FALLING);
  //Open serial port, set baud-rate to 9600 bps
  Serial.begin(9600);

}

void loop() {
  //Heart beat function, send byte 0 every 10 seconds
  Serial.write((byte)0x00);
  Serial.flush();
  delay(10000);

}

//Interruptfunction 
void pulseCount(){
  //When pulse detected send byte 1
 if ((millis() - lastDebounceTime) > debounceDelay) { 
  Serial.write((byte)0x01);
  Serial.flush();
  lastDebounceTime = millis();
 }
}
```
First of all pin 1 is defined as input, then interrupt function "pulseCount" is attached to the input and serial port is configured to 9600 baud. 
In the loop() function, byte 0 is send every 10 seconds as hear-beat to computer. 
In pulseCount() interrupt function  byte 1 is sent whenever called, i.e. when magnetic reed-switch closes indicating a round. 
To remove effect of contact-bounce, a debounce if-statement is added.

The code is available in Git rep https://github.com/healthGamez/firstBikeGame/blob/main/Arduino%20sketch/bikepulse/bikepulse.ino 

Before downloading to card, we need to know which (virtual) serial port it is connected to, to find out this we can look in the device manager (here it is com4). 

![device manager](https://user-images.githubusercontent.com/2247737/97201871-99b48580-17bb-11eb-9c7b-826190e13e6c.jpg)

Finally, the Arduino IDE serial Monitor (under Tools) can be used, after downloading, to check that the setup is working. If working correctly we'll receive a "square" on each round. 

![serial monitor](https://user-images.githubusercontent.com/2247737/97202409-3c6d0400-17bc-11eb-8724-90b359bfddee.jpg)

## Unity Kart Microgame 
In Unity we'll use the Kart Microgame tutorial https://learn.unity.com/project/karting-template 
The tutorial can be accessed on installation on Unity, opened it from the Learn tab in the Unity Hub, or downloaded it from asset store https://assetstore.unity.com/packages/templates/karting-microgame-150956?_ga=2.135035826.2135848062.1603719132-633370040.1603101312 

Out of the box we have a pretty little Kart game that can be played from key-board, however, we want the speed, or more precisely the acceleration, to be controlled from the bike pedaling rather than from the keyboard. 

To do this we need to edit the [ArcadeKart.cs](https://github.com/healthGamez/firstBikeGame/blob/main/Unity/firstBikeGame/Assets/Karting/Scripts/KartSystems/ArcadeKart.cs) script (that is found in directory /Assets/Karting/Scripts/KartSystems/)

First this we do is adding support for IO system by adding at top
```C#
using System.IO.Ports;
```

Then we add a serial port object, as given above our serial port is COM4 and baudrate is 9600, so we'll add among the class objects 
```C#
public class ArcadeKart : MonoBehaviour
{
   ...
   SerialPort sp = new SerialPort("COM4", 9600);
```
Then next think we need to open the port in the _Awake()_ funiction, by adding
 ```C#
   void Awake()
   {
       ...
       sp.Open();
       sp.ReadTimeout = 1;
   }
```
Finally we want to use the serial input as replacement for keyboard for accelaration, first of all. _FixedUpdate()_ we disable the keyboard input and set accelartion to 0. 
 ```C#
   void FixedUpdate()
   {
   ...
   // gather inputs
   float accel = Input.y;
   float turn = Input.x;

   accel = 0; //Disable keyboard acceleration by setting accelaration to 0
   ...
 ```
After that we try to read acceleration from bike by the following try-catch 
 ```C#
  ...
  if (sp.IsOpen)
            {
                try
                {
                    accel = sp.ReadByte() * 20;
                    Debug.Log("Acceleration:"+accel);
                }
                catch (System.Exception)
                {
                }
            }
 ```
As we send byte 1, whenever there is a round on the pedals, the accelation well get value 20 when there is a rotation and value 0 otherwise.
For debugging we also add a debug message to console. 

Save, go back to Unity and hit play.

That's it, we're ready to pedal! 
![Go!](https://user-images.githubusercontent.com/2247737/97282684-a383ca80-1847-11eb-827a-2a544b2e8331.jpg)

All code can be found in the repository: https://github.com/healthGamez/firstBikeGame/
The modifyed code for ArcadeKart.cs can be found ate: https://github.com/healthGamez/firstBikeGame/blob/main/Unity/firstBikeGame/Assets/Karting/Scripts/KartSystems/ArcadeKart.cs

#Credits 
Special thanks to Kenneth R. Andersen at INSCOPE STUDIOS who thaught me how to setup Audurino and Connect serial output to Unity in this youtube video: https://youtu.be/of_oLAvWfSI
