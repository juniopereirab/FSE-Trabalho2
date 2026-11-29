[English](README.md) · **Português**

# FSE - Trabalho 2

**Um exercício de MODBUS sobre UART e um controlador de aquecimento com timer na Raspberry Pi, com PID, LCD e comandos vindos da placa.**

![Status: concluído](https://img.shields.io/badge/status-conclu%C3%ADdo-16a34a)
![UnB · FSE · 2022](https://img.shields.io/badge/UnB%20%C2%B7%20FSE%20%C2%B7%202022-003366)

## Objetivo

Exercício 2 e trabalho 2 da disciplina *Fundamentos de Sistemas Embarcados*, Universidade de Brasília (UnB), Engenharia de Software, agosto–setembro de 2022. O objetivo era conversar com o microcontrolador da placa do laboratório usando um protocolo no estilo MODBUS e, com isso, controlar a temperatura de uma câmara de aquecimento com timer, como uma pequena air fryer.

## O que faz

**`Exercicio2-MODBUS`**: solicita um inteiro, um float e uma string à placa, e envia de volta, por `/dev/serial0`. Cada mensagem tem o endereço do dispositivo (`0x01`), um código de função (`0x23` para ler, `0x16` para escrever), um subcódigo, quatro bytes de identificação e um **CRC16** no final.

**`Trabalho`**: o controlador de aquecimento.

1. Um laço lê o comando do usuário na placa a cada 500 ms: ligar, desligar, iniciar, cancelar, adicionar um minuto e remover um minuto.
2. Ao iniciar, uma thread separada cuida do aquecimento: lê a temperatura interna e a referência via UART, e a temperatura ambiente de um sensor BME280 via I2C.
3. O resistor e a ventoinha são acionados com PWM por software. O sinal de controle é enviado de volta para a placa.
4. O LCD 16x2 mostra "Aquecendo!" até a temperatura interna chegar à referência. Aí o timer começa e o LCD mostra a temperatura e o tempo restante.
5. Quando o tempo acaba, a ventoinha liga para resfriar. `Ctrl + C` desliga tudo e zera o estado na placa.

![Temperaturas e sinal de controle durante 4 minutos de execução](grafico.png)

## O que aprendi

- Montar mensagens no estilo MODBUS na mão e validá-las com CRC16.
- Dividir o trabalho entre um laço de comandos e uma thread de controle com pthreads.
- Ajustar um controlador PID e ler o resultado em gráficos reais de temperatura e sinal de controle.
- Controlar um LCD I2C e um sensor BME280 a partir de C.

## Olhando para trás

- A saída do PID é calculada e aplicada, mas logo depois uma regra ON/OFF coloca o resistor ou a ventoinha em 100%. Na prática o sistema é liga-desliga: o sinal de controle no gráfico só alterna entre -100% e 100%, e a temperatura termina acima da referência.
- O `seconds` é compartilhado entre o laço de comandos e a thread de aquecimento sem lock. O "remover um minuto" também pode deixá-lo negativo quando falta menos de um minuto, e aí a condição de parada `seconds == 0` nunca acontece.
- O menu pré-configurado (comando 7) ficou só como marcador.

## Stack

C · Raspberry Pi · wiringPi · MODBUS sobre UART · CRC16 · BME280 (I2C) · LCD 16x2 I2C · pthreads · Make

## Rodando localmente

Precisa de uma Raspberry Pi com wiringPi e a placa e os sensores da disciplina conectados.

```bash
cd Trabalho
make
bin/bin
```

Para o exercício: `cd Exercicio2-MODBUS && make && bin/bin`.
