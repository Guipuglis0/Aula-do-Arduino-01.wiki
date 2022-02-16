Welcome to the Aula-do-Arduino-01 wiki!

// C++ code
//
/*
  This program blinks pin 13 of the Arduino (the
  built-in LED)
*/
#define	LedVM   13
#define	LedAM   8
#define	LedVD   10
#define	ON	HIGH
#define	OFF	LOW

int	tempo	=	1000;

void setup()
{
  pinMode(LedVM, OUTPUT);
  pinMode(LedAM, OUTPUT);
  pinMode(LedVD, OUTPUT);
}

void loop()
{
  // turn the LED on (HIGH is the voltage level)
  digitalWrite(LedVM, ON);
  delay(1000); // Wait for 1000 millisecond(s)
  // turn the LED off by making the voltage LOW
  digitalWrite(LedVM, OFF);
   // turn the LED on (HIGH is the voltage level)
  digitalWrite(LedVD, ON);
  delay(1000); // Wait for 1000 millisecond(s)
  // turn the LED off by making the voltage LOW
  digitalWrite(LedVD, OFF);
   // turn the LED on (HIGH is the voltage level)
  digitalWrite(LedAM, ON);
  delay(1000); // Wait for 1000 millisecond(s)
  // turn the LED off by making the voltage LOW
  digitalWrite(LedAM, OFF);
}
