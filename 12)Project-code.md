#include<LiqiudCrstal.h>

int output =13;

int blue1;

int red1;

int green1;

int a=0,b=0;

unsigned int frequency = 0;

void setup() {
 Serial.begin(9600);

 lcd.begin(16,2);

 lcd.setCursor(0,0);

 lcd.setCursor(0,1);

  pinMode(8,OUTPUT);

  pinMode(9,OUTPUT);

pinMode(10,OUTPUT);

pinMode(11,OUTPUT);

pinMode(12,INPUT);

pinMode(13,INPUT);

Serial.println(IR);
}

void loop() {
int sensor=digitalRead(AO);

int read1=red();

int blue1=blue();

int green1=green();

  int IR  =  digitalRead(12);
  if(IR == 1)
 {
digitalWrite(11,HIGH);

digitalWrite(10,LOW);

digitalWrite(9,HIGH);

digitalWrite(8,LOW);

if (red1>=20 && red1<=25 && blue1 >=30 && blue1 <=35 && green1 >=30 && green1 <=35 && a == 0 && sensor == HIGH)
 
 {
  
  a = 1;
  
}
 
 else if (sensor == LOW && a == 1)
 
 {
   
 a = 0;
    
if(total>=10)
    
{
    lcd.setCursor(0, 1);
  
  lcd.print("10 Rupees!!!");
   
 total=total+10;
  
  delay(1500);
   
 lcd.clear();
    
}

  }

  if (red1 >= 25 && red1 <= 30 && blue1 >= 30 && blue1 <= 33 && green1 >= 25 && green1 <=30 && b == 0 && sensor == HIGH)
 
 {
   
 b = 1;
 
 }
 
 else if (sensor == LOW && b == 1)
 
 {
    b = 0;
 
   if(total>=50)
   
 {
    lcd.setCursor(0, 1);
   
 lcd.print("50 Rupees!!!");
   
 total=total+50;
  
  delay(1500);
 
   lcd.clear();
    
}
 
 }
 
 lcd.setCursor(0, 0);
 
 lcd.setCursor(11, 0);
 
 lcd.print(total);
 
 delay(1000);

}

 else
  {
digitalWrite(11,LOW);
digitalWrite(10,LOW);
digitalWrite(9,LOW);
digitalWrite(8,LOW);
  }
}

int red()

{
  digitalWrite(11, LOW);
 
 digitalWrite(12, LOW);
 
 frequency = pulseIn(OutPut, LOW);
 
 return frequency;

}

int blue()

{
  digitalWrite(11, HIGH);
 
 digitalWrite(12, HIGH);
  
frequency = pulseIn(OutPut, LOW);
 
 return frequency;

}

int green()

{
  digitalWrite(11, LOW);
  
digitalWrite(12, HIGH);
  
frequency = pulseIn(OutPut, LOW);
 
 return frequency;


}
  }
