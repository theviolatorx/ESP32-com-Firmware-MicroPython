# Dados do ESP32

# ESP32 DevKit V1 — Relatório Técnico de Hardware

## Identificação da Placa

Placa de desenvolvimento baseada no microcontrolador ESP32 da Espressif Systems.

Modelo identificado:

```text
ESP32 DevKit V1
ESP-WROOM-32

Fabricante
Espressif Systems

Família do Chip

O módulo pertence à família:

ESP32 Clássico

Não é:

ESP32-C3
ESP32-S2
ESP32-S3

Características do Microcontrolador

| Característica | Informação                  |
| -------------- | --------------------------- |
| Arquitetura    | Tensilica Xtensa LX6        |
| Núcleos        | Dual Core                   |
| Frequência     | até 240 MHz                 |
| SRAM           | ~520 KB                     |
| Memória Flash  | normalmente 4 MB            |
| Wi-Fi          | 802.11 b/g/n 2.4 GHz        |
| Bluetooth      | Bluetooth v4.2 BR/EDR + BLE |
| Alimentação    | 5V USB ou 3.3V              |
| GPIOs          | até 34 GPIOs                |
| PWM            | Sim                         |
| ADC            | Sim                         |
| DAC            | Sim                         |
| UART           | Sim                         |
| SPI            | Sim                         |
| I2C            | Sim                         |
| Touch Sensor   | Sim                         |
| Deep Sleep     | Sim                         |

Interface USB

A placa utiliza:

Micro USB

Funções:

alimentação elétrica
comunicação serial
upload de firmware
programação MicroPython

Botões da Placa
BOOT

Função:

modo gravação
upload do firmware
recovery do ESP32
EN

Função:

reset/reinicialização do ESP32
Sistema Operacional/Firmware

A placa pode executar:

Firmware Arduino
MicroPython
ESP-IDF
CircuitPython

Neste projeto está sendo utilizado:

MicroPython

Organização da Pinagem

Lado Esquerdo
| Pino | Função     |
| ---- | ---------- |
| 3V3  | Saída 3.3V |
| GND  | Terra      |
| D15  | GPIO15     |
| D2   | GPIO2      |
| D4   | GPIO4      |
| RX2  | UART2 RX   |
| TX2  | UART2 TX   |
| D5   | GPIO5      |
| D18  | GPIO18     |
| D19  | GPIO19     |
| D21  | GPIO21     |
| RX0  | UART0 RX   |
| TX0  | UART0 TX   |
| D22  | GPIO22     |
| D23  | GPIO23     |

Lado Direito
| Pino | Função              |
| ---- | ------------------- |
| VIN  | Entrada alimentação |
| GND  | Terra               |
| D13  | GPIO13              |
| D12  | GPIO12              |
| D14  | GPIO14              |
| D27  | GPIO27              |
| D26  | GPIO26              |
| D25  | GPIO25              |
| D33  | GPIO33              |
| D32  | GPIO32              |
| D35  | GPIO35              |
| D34  | GPIO34              |
| VN   | GPIO39              |
| VP   | GPIO36              |
| EN   | Enable/Reset        |

GPIOs Seguros para Uso Geral

GPIOs recomendados:

2
4
5
18
19
21
22
23
25
26
27
32
33

GPIOs que Devem Ser Evitados Inicialmente
| GPIO  | Motivo         |
| ----- | -------------- |
| 0     | Boot Mode      |
| 1     | UART TX        |
| 3     | UART RX        |
| 6-11  | Flash interna  |
| 34-39 | Apenas entrada |

GPIOs Somente Entrada

Os GPIOs abaixo não funcionam como saída digital:
34
35
36
39

São utilizados apenas como:

entrada digital
ADC
sensores

Estrutura de Arquivos do MicroPython

O MicroPython utiliza normalmente:
| Arquivo | Função                   |
| ------- | ------------------------ |
| boot.py | Inicialização do sistema |
| main.py | Programa principal       |


Fluxo de execução:
ESP32 liga
↓
boot.py
↓
main.py


## ESP32 rodando Python = MicroPython

Você não instala o Python “normal” no ESP32. Você grava um firmware MicroPython dentro dele. Depois disso, o ESP32 passa a aceitar scripts .py.

# Procedimento geral

1. Instalar Python no computador

    No Windows, instale o Python 3 e marque a opção Add Python to PATH.

2. Instalar o esptool

    !pip install esptool

O esptool é a ferramenta usada para apagar e gravar o firmware no ESP32. A documentação oficial atual informa que as versões recentes exigem Python 3.10 ou superior.

3. Baixar o firmware MicroPython do ESP32

[Download](https://micropython.org/download/ESP32_GENERIC/)

Baixe o .bin no site oficial do [MicroPython](https://micropython.org/), escolhendo o modelo correto: ESP32 comum/WROOM, ESP32-C3, ESP32-S3 etc. O firmware genérico do ESP32/WROOM funciona na maioria das placas com 4 MB ou mais de flash.

4. Conectar o ESP32 no USB

Veja a porta COM no Gerenciador de Dispositivos.

5. Apagar a memória flash

´´´´
    python -m esptool --chip esp32 --port COM3 erase_flash
´´´
6. Gravar o firmware MicroPython

´´´
    python -m esptool --chip esp32 --port COM3 --baud 460800 write_flash -z 0x1000 firmware.bin
´´´

Troque _firmware.bin_ pelo nome real do arquivo baixado.

7. Abrir uma IDE para programar

Opção mais simples: Thonny

[Download](https://thonny.org/)

No Thonny:

´´´
    Executar > Configurar interpretador > MicroPython (ESP32)
    E na mesma tela escolha a porta do ESP32
´´´

8. Testar no terminal REPL

No Thonny, digite:

´´´
    print("Olá, ESP32!")
´´´

9. Testar LED piscando

Normalmente o LED interno fica no GPIO 2:

´´´
from machine import Pin
from time import sleep

led = Pin(2, Pin.OUT)

while True:
    led.value(1)
    sleep(1)
    led.value(0)
    sleep(1)
´´´

## Arquivos importantes no ESP32

´´´
    boot.py
    main.py
´´´

O boot.py roda primeiro.
O main.py roda depois e é onde geralmente colocamos o programa principal.

