###### Welcome to the air-control wiki!

###### EQUIPE: BRUNO, CLAUS, DANIEL, SERGIO

# Relatório do projeto

### PARTE 1 - Captura de sinal

<img src="https://github.com/user-attachments/assets/d9f52516-ae66-4272-9b49-30f0989831b0" alt="im1" width="300">

A primeira etapa para a transmissão de um sinal infravermelho (IR) consiste em decodificar o sinal original. Para realizar essa captura, foi montado um circuito com um microcontrolador ESP32 conectado a um receptor IR.

O firmware, desenvolvido no ambiente Arduino, utilizou as seguintes bibliotecas:<br>
`Arduino.h`: Biblioteca padrão do framework Arduino.<br>
`IRremote.hpp`: Biblioteca especializada na decodificação e envio de sinais infravermelhos.

**Exemplo do código:**<br>
````
#include <Arduino.h>
#include <IRremote.hpp>

// pino do emissor IR
#define IR_SEND_PIN 9

// --- COLE AQUI SEUS DUMPS PRONTO ---
// Liga
const PROGMEM char ligaAC[]     = "0000 006D ... 06C3";
// Desliga
const PROGMEM char desligaAC[]  = "0000 006D ... 06C3";
// Temperaturas 16–30°C (15 strings no total)
const PROGMEM char tempCodes[][200] = {
  /*[0]=16°C*/ "0000 006D ... 06C3",
  /*[1]=17°C*/ "0000 006D ... 06C3",
  // …
  /*[14]=30°C*/ "0000 006D ... 06C3"
};

void setup() {
  Serial.begin(115200);
  IrSender.begin(IR_SEND_PIN);
  Serial.println(F("IR AC controller ready."));
  Serial.println(F("Envie pelo Serial: ON, OFF ou TEMP xx"));
}

void loop() {
  if (!Serial.available()) return;
  String cmd = Serial.readStringUntil('\n');
  cmd.trim();

  if (cmd.equalsIgnoreCase("ON")) {
    Serial.println(F("Enviando LIGA..."));
    IrSender.sendPronto(ligaAC, 3);
  }
  else if (cmd.equalsIgnoreCase("OFF")) {
    Serial.println(F("Enviando DESLIGA..."));
    IrSender.sendPronto(desligaAC, 3);
  }
  else if (cmd.startsWith("TEMP ")) {
    int t = cmd.substring(5).toInt();
    if (t >= 16 && t <= 30) {
      uint8_t idx = t - 16;
      Serial.print(F("Enviando "));
      Serial.print(t);
      Serial.println(F("°C..."));
      IrSender.sendPronto(tempCodes[idx], 3);
    } else {
      Serial.println(F("Temperatura inválida (16-30)."));
    }
  }
  else {
    Serial.println(F("Comando desconhecido. Use ON, OFF, TEMP xx"));
  }

  delay(200);
}
````

**Sinais captados:**<br>

ON (24°C):<br>
````
Código como array C (uint16_t em micros): uint16_t rawData[199] = {5980,7520, 430,1720, 480,1720, 480,1720, 430,1770, 430,1720, 430,1720, 480,1770, 430,1670, 480,670, 530,570, 480,620, 480,620, 480,670, 430,670, 430,670, 430,670, 480,1720, 480,1720, 480,1670, 480,1670, 530,1720, 430,1770, 480,1720, 480,1720, 430,670, 480,620, 480,620, 480,670, 480,620, 480,620, 480,670, 480,620, 480,1720, 480,1720, 480,1720, 480,1720, 480,1720, 480,1720, 430,1720, 430,1770, 430,670, 480,670, 480,670, 430,670, 480,120, 130,420, 480,620, 480,670, 430,670, 480,1720, 480,1720, 480,1720, 480,620, 480,1720, 480,1720, 480,1720, 480,1720, 480,620, 530,620, 480,670, 480,1720, 430,670, 430,620, 480,620, 480,670, 430,1770, 430,1720, 430,1720, 480,670, 430,1770, 430,1720, 480,1720, 480,1720, 480,620, 480,620, 480,620, 480,1720, 430,670, 430,670, 430,670, 480,620, 480,670, 480,1670, 530,620, 480,1670, 530,670, 430,1670, 480,720, 480,620, 480,1770, 430,670, 480,1670, 480,670, 480,1670, 480,620, 480,1670, 480,1770, 430,7470, 480}; // Protocol=UNKNOWN Hash=0xC6710EC6 100 bits (incl. gap and start) received
````
OFF:<br>
````
Código como array C (uint16_t em micros): uint16_t rawData[197] = {6030,7470, 480,1720, 480,1720, 480,1670, 530,1670, 480,1670, 530,1670, 480,1670, 530,1670, 530,620, 480,670, 480,620, 480,620, 480,620, 530,570, 530,570, 530,570, 530,1670, 530,1670, 530,1670, 530,1670, 530,1620, 530,1670, 530,1670, 480,1670, 530,620, 530,570, 530,570, 530,620, 530,620, 480,620, 480,620, 530,570, 530,1670, 530,1670, 480,1720, 480,1670, 530,1670, 480,1670, 530,1670, 530,1670, 580,570, 530,570, 530,620, 530,620, 530,570, 580,570, 480,620, 480,670, 530,1620, 580,1620, 580,1620, 480,620, 530,1670, 480,1670, 530,1670, 580,1570, 580,570, 580,520, 480,670, 580,1620, 580,570, 530,570, 480,620, 530,570, 580,1620, 580,1620, 580,1620, 480,670, 530,1670, 530,1620, 580,1620, 580,1570, 530,620, 480,620, 530,570, 580,1570, 580,570, 530,570, 480,620, 480,620, 480,620, 530,1670, 530,570, 480,1770, 480,620, 530,1620, 530,620, 530,620, 480,1720, 480,620, 480,1670, 480,620, 530,1670, 480,620, 480,1670, 480,1670, 480,7520, 430}; // Protocol=PulseDistance RawData=0xD52A08F7 97 bits LSB first Gap=3276750us Duration=180450us
````
16°C:<br>
````
Código como array C (uint16_t em micros): uint16_t rawData[197] = {6130,7370, 530,1620, 580,1620, 580,1620, 530,1670, 580,1570, 580,1620, 580,1620, 580,1620, 530,620, 480,670, 530,570, 530,570, 580,520, 580,570, 480,620, 480,670, 530,1620, 580,1620, 580,1620, 530,1620, 580,1570, 580,1620, 580,1620, 580,1570, 580,570, 580,570, 480,670, 530,570, 580,520, 580,570, 480,620, 530,570, 580,1620, 580,1570, 630,1570, 580,1620, 580,1620, 530,1670, 480,1720, 480,1670, 530,620, 580,570, 530,570, 430,670, 580,520, 580,570, 580,520, 530,620, 480,1670, 530,570, 580,1620, 530,570, 530,1620, 580,1570, 580,1620, 530,1620, 580,520, 480,1770, 480,570, 580,1620, 580,520, 580,570, 480,620, 480,620, 530,1670, 580,1620, 580,1570, 580,1620, 480,1720, 480,1670, 480,1670, 480,1720, 530,620, 530,520, 580,520, 580,570, 430,670, 480,620, 530,520, 580,570, 530,620, 480,1670, 530,620, 530,1620, 530,620, 480,1670, 480,620, 480,620, 480,1720, 530,570, 530,1620, 530,620, 480,1720, 480,570, 530,1670, 530,1670, 480,7420, 530}; // Protocol=PulseDistance RawData=0xD52A00FF 97 bits LSB first Gap=3276750us Duration=180250us
````
17°C:<br>
````
Código como array C (uint16_t em micros):
uint16_t rawData[197] = {6180,7320, 580,1620, 580,1620, 580,1620, 580,1570, 580,1620, 580,1620, 580,1620, 580,1570, 630,520, 530,570, 530,570, 480,620,
530,620, 530,570, 580,570, 530,570, 580,1620, 480,1720, 480,1720, 480,1670, 530,1620, 530,1670, 480,1670, 580,1570, 580,570, 480,620, 530,570, 580,520,
580,570, 530,620, 430,670, 480,620, 530,1620, 580,1620, 580,1620, 530,1670, 530,1620, 580,1620, 580,1620, 480,1720, 480,620, 580,520, 580,520, 580,520,
580,570, 480,620, 530,570, 580,520, 580,1620, 580,520, 530,1670, 530,570, 430,1770, 530,1620, 580,1620, 580,1620, 530,570, 480,1770, 480,570, 580,1620,
530,570, 530,620, 480,620, 480,620, 480,670, 480,1720, 480,1670, 480,1720, 480,1670, 530,1670, 530,1670, 530,1670, 480,1670, 480,670, 480,620, 530,570,
530,570, 480,670, 430,670, 480,620, 480,620, 530,1720, 430,620, 480,1720, 480,670, 480,1670, 480,620, 480,620, 480,1770, 430,620, 480,1720, 480,620, 480,1670, 480,620, 480,1720, 430,1720, 480,7470, 430}; // Protocol=PulseDistance RawData=0xD52A01FE 97 bits LSB first Gap=3276750us Duration=180150us
````
***

### PARTE 2 - Teste de sinal

***

### PARTE 3 - Desenvolvimento do código na placa HTNB32L
* MQTT:

  Conexão MQTT