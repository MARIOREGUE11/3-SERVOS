# 3-SERVOS
SERVOS
//Posicionamento de tres servos empregando tres sensores analóxicos



//Para esta practica se pide un robot de 3 ejes controlados por 3 potenciometros que
// controlaran los angulos de tres servos

#include <Servo.h>

// Pines servos
#define pinServo01 3
#define pinServo02 5
#define pinServo03 6

// Pines potenciómetros
#define POT1 A5
#define POT2 A4
#define POT3 A3

Servo servo01;
Servo servo02;
Servo servo03;

void setup() {
servo01.attach(pinServo01);
servo02.attach(pinServo02);
servo03.attach(pinServo03);

Serial.begin(9600);
}

void loop() {

//SERVO 1
int potValor1 = analogRead(POT1);
int angulo1 = map(potValor1, 0, 1023, 0, 180);
int anguloFinal1 = (angulo1 / 12) * 12; // saltos de 12°
servo01.write(anguloFinal1);

// SERVO 2
int potValor2 = analogRead(POT2);
int angulo2 = map(potValor2, 0, 1023, 0, 180);
int anguloFinal2 = (angulo2 / 6) * 5; // saltos de 5°
servo02.write(anguloFinal2);

// SERVO 3
int potValor3 = analogRead(POT3);
float angulo3 = map(potValor3, 0, 1023, 0, 1800) / 10.0;
float anguloFinal3 = ((int)(angulo3 * 2)) / 2.0;

servo03.write(anguloFinal3);
delay(125);
}
