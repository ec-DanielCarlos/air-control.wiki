###### Welcome to the air-control wiki!

###### EQUIPE: BRUNO, CLAUS, DANIEL, SERGIO

# Relatório do projeto

### PARTE 1 - Captura de sinal

<img src="https://github.com/user-attachments/assets/d9f52516-ae66-4272-9b49-30f0989831b0" alt="im1" width="300">

Para poder enviar o sinal atravez de um emissor IR primeiro é necessários saber qual é o sinal correto, por isso foi utilizado uma esp32 juntamente co um receptor do sensor IR, as bibliotecas utilizadas foram: 

Exemplo do código: 
`#include <Arduino.h>`

`#include <IRremote.hpp>`

`// pino do emissor IR`

`#define IR_SEND_PIN 9`

`// --- COLE AQUI SEUS DUMPS PRONTO ---`

`// Liga`

`const PROGMEM char ligaAC[]     = "0000 006D ... 06C3";`
`// Desliga`
`const PROGMEM char desligaAC[]  = "0000 006D ... 06C3";`
`// Temperaturas 16–30°C (15 strings no total)`
`const PROGMEM char tempCodes[][200] = {`
  `/*[0]=16°C*/ "0000 006D ... 06C3",`
  `/*[1]=17°C*/ "0000 006D ... 06C3",`
  `// …`
  `/*[14]=30°C*/ "0000 006D ... 06C3"`
`};`

`void setup() {`
  `Serial.begin(115200);`
  `IrSender.begin(IR_SEND_PIN);`
  `Serial.println(F("IR AC controller ready."));`
  `Serial.println(F("Envie pelo Serial: ON, OFF ou TEMP xx"));`
`}`

`void loop() {`
  `if (!Serial.available()) return;`
  `String cmd = Serial.readStringUntil('\n');`
  `cmd.trim();`

  `if (cmd.equalsIgnoreCase("ON")) {`
    `Serial.println(F("Enviando LIGA..."));`
    `IrSender.sendPronto(ligaAC, 3);`
  `}`
  `else if (cmd.equalsIgnoreCase("OFF")) {`
    `Serial.println(F("Enviando DESLIGA..."));`
    `IrSender.sendPronto(desligaAC, 3);`
  `}`
  `else if (cmd.startsWith("TEMP ")) {`
    `int t = cmd.substring(5).toInt();`
    `if (t >= 16 && t <= 30) {`
      `uint8_t idx = t - 16;`
      `Serial.print(F("Enviando "));`
      `Serial.print(t);`
      `Serial.println(F("°C..."));`
      `IrSender.sendPronto(tempCodes[idx], 3);`
    `} else {`
      `Serial.println(F("Temperatura inválida (16-30)."));`
    `}`
  `}`
  `else {`
    `Serial.println(F("Comando desconhecido. Use ON, OFF, TEMP xx"));`
  `}`

  `delay(200);`
`}``

***

### PARTE 2 - Teste de sinal

***

### PARTE 3 - Desenvolvimento do código na placa HTNB32L
* MQTT:

  Conexão MQTT