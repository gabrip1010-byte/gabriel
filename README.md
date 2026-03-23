#include "Arduino.h"
// Definição dos pinos dos botões
const int botoes[4] = {2, 3, 4, 5};

// Definição dos pinos dos LEDs
const int leds[4] = {8, 9, 10, 11};

void setup() {
  // Configura os botões como entrada com pull-up interno
  for (int i = 0; i < 4; i++) {
    pinMode(botoes[i], INPUT_PULLUP);
  }

  // Configura os LEDs como saída
  for (int i = 0; i < 4; i++) {
    pinMode(leds[i], OUTPUT);
  }
}

void loop() {
  // Verifica cada botão e liga/desliga o LED correspondente
  for (int i = 0; i < 4; i++) {
    int estadoBotao = digitalRead(botoes[i]);

    // Como usamos INPUT_PULLUP, botão pressionado = LOW
    if (estadoBotao == LOW) {
      digitalWrite(leds[i], HIGH);
    } else {
      digitalWrite(leds[i], LOW);
    }
  }
}

