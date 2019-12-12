#include "IRLibAll.h"

//RECEOTOR INFRARROIG
IRrecvPCI myReceiver(2); //create receiver and pass pin number
IRdecode myDecoder;   //create decoder

//RECEPTOR/EMISOR WIFI
#include <SPI.h>
#include "RF24.h"

RF24 radio(9, 8);

const byte address[6] = "20001";
unsigned long t = 0;
int identificador = 6;
//int rebuts;






//IRrecv irrecv(RECV_PIN);
//decode_results results;

//EMISOR INFRARROIG
//IRsend mysend;
IRsend mySender;

int codisRebuts[10];
int nCodis = 0;


//PULSADOR QUE ENVIARA LA SENYAL INFRARROJA
const int pulsador = 7;     // the number of the pushbutton pin

//LED QUE S'ACTIVARÀ QUAN HI HAGI LIKE O MATCH
const int led = 5;      // the number of the LED pin

//VIBRADOR QUE S'ACTIVARÀ QUAN HI HAGI LIKE O MATCH
const int vibrador1 = 4;




void setup() {

  // RECEPTOR/EMISOR WIFI
  Serial.begin(115200);
  Serial.println("Start");
  radio.begin();

  radio.setPALevel(RF24_PA_MAX);
  radio.setDataRate(RF24_250KBPS);
  radio.setChannel(98);

  radio.openWritingPipe(address);        // Both radios listen on the same pipes by default, but opposite addresses
  radio.openReadingPipe(1, address);     // Open a reading pipe on address 0, pipe 1
  radio.startListening();                       // Start listening

  // RECEPTOR INFRARROIG
  myReceiver.enableIRIn(); // Start the receiver

  // INICIALITZAR EL PIN LED COM A UNA SORTIDA
    pinMode(led, OUTPUT);
    // INICIALITZAR EL PIN PULSADOR COM A UNA ENTRADA
    pinMode(pulsador, INPUT);
    // INICIALITZAR ELS PINS VIBRADORS COM A SORTIDA
    pinMode(vibrador1, OUTPUT);
   

  for ( int j = 0; j < 10; j++) {
    codisRebuts[j] = 0;
  }
}

void loop() {

  //(opcio de que tu li dones like a una persona que ja t'ha fet el like abans)
  //(en aquest cas es rebrà el missatge de la persona q reb l'infrarroig i publicarà el missatge al canal)

  //COMPROBAR RADIO
  if (radio.available()) {
    int received = 0;
    radio.read( &received, sizeof(received));
    Serial.print("Wireless data: ");
    Serial.println(received);

    addMessage(received);

    //COMPROBCIÓ SI HI HA MATCH O NO (FINAL DEL VOID LOOP)
    if (buscaMatch(received)) {
      Serial.println("MATCH-RADIO");

      //EN EL CAS QUE FOSSIN MES DE 2 PRODUCTES S'HAURIA DE MIRAR SI EL MATCH ES NOSTRE O NO
      
            //ACTIVAR LED 5 SEGONS
            digitalWrite(led, HIGH);
            //ACTIVAR VIBRACIÓ EN 5 SEGONS
            digitalWrite(vibrador1, HIGH);
            
            delay (5000);
            //DESSACTIVAR LED 5 SEGONS
            digitalWrite(led, LOW);
            //DESACTIVAR VIBRACIÓ EN 5 SEGONS
            digitalWrite(vibrador1, LOW);
           

      
    }
  }

  //COMPROBAR INFRARROIG
  if (myReceiver.getResults())
  {
    myDecoder.decode();           //Decode it
    int val = myDecoder.value;
    myReceiver.enableIRIn();
    if (val != 0 && val != identificador)
    {
      Serial.println("Infrared data: ");
      Serial.println(val);
      //myReceiver.enableIRIn();      //Restart receiver

      int data = val * 10 + identificador;
      sendMessage(data);
      addMessage(data);

      //AGAFAR INFORMACIÓ DE BUSCAR MATCH I ACTIVAR ELS ACTUADORS
      if (buscaMatch(data)) {
        Serial.println("MATCH-INFR");

               //ACTIVAR LED 5 SEGONS
               digitalWrite(led, HIGH);
               //ACTIVAR VIBRACIÓ 5 SEGONS
               digitalWrite(vibrador1, HIGH);
              
               delay (5000);
               //ACTIVAR LED 5 SEGONS
               digitalWrite(led, LOW);
               //ACTIVAR VIBRACIÓ 5 SEGONS
               digitalWrite(vibrador1, LOW);
               

      } else { //SI NO TROBA UN MATCH ES UN LIKE
        Serial.println("No Match");
               //LIKE
               //ACTIVAR LED 2 SEGONS
               digitalWrite(led, HIGH);
               //ACTIVAR VIBRACIÓ 2 SEGONS
                digitalWrite(vibrador1, HIGH);
               
               delay (500);
               //ACTIVAR LED 2 SEGONS
               digitalWrite(led, LOW);
               //ACTIVAR VIBRACIÓ 2 SEGONS
                digitalWrite(vibrador1, LOW);
               
      }
    }

    //irrecv.resume();
  }


  //AL PULSAR, ENVIAR SENYAL INFRARROIG AMB EL NUMERO DE DSPOSITIU
  if (digitalRead(pulsador)) {

    for (int i = 0; i < 3; i++) {
      //irsend.sendSony(0x2, 10);
      mySender.send(SONY, identificador, 20); //Sony DVD power A8BCA, 20 bits
      delay(40);
    }
    Serial.print("Code sent: ");
    Serial.println(identificador);
     digitalWrite(led, HIGH);
      delay(200);
      digitalWrite(led, LOW);
  }
}

//COMPROBACIÓ SI HI HA COINCIDENCIA ENTRE EL PRIMER I EL SEGON NUMERO
boolean compara(int n1, int n2) {
  if (n1 / 10 == n2 - (n2 / 10) * 10 && n2 / 10 == n1 - (n1 / 10) * 10) {
    return true;
  }
  return false;
}

//COMPARACIÓ ENTRE ELS NUMEROS REBUTS PEL CANAL
boolean buscaMatch(int n) {

  Serial.print(n);
  Serial.print(":");
  for ( int j = 0; j < nCodis; j++) {
    Serial.print(codisRebuts[j]);
    Serial.print(",");
    if (compara(n, codisRebuts[j]))
      return true;
  }
  return false;
}

void sendMessage(int data) {
  radio.stopListening();
  delay(10);
  radio.write(&data, sizeof(data));
  Serial.print("Message sent: ");
  Serial.println(data);
  delay(10);
  radio.startListening();
}

void addMessage(int m) {

  for ( int j = 0; j < nCodis; j++) {
    if (codisRebuts[j] == m)
      return;
  }
  codisRebuts[nCodis] = m;
  nCodis++;
}