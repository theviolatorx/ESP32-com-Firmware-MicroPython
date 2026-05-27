## ESP32 rodando Python = MicroPython

Você não instala o Python “normal” no ESP32. Você grava um firmware MicroPython dentro dele. Depois disso, o ESP32 passa a aceitar scripts .py.

# Procedimento geral

1. Instalar Python no computador

    No Windows, instale o Python 3 e marque a opção Add Python to PATH.

2. Instalar o esptool

    !pip install esptool

O esptool é a ferramenta usada para apagar e gravar o firmware no ESP32. A documentação oficial atual informa que as versões recentes exigem Python 3.10 ou superior.

3. Baixar o firmware MicroPython do ESP32

Baixe o .bin no site oficial do MicroPython, escolhendo o modelo correto: ESP32 comum/WROOM, ESP32-C3, ESP32-S3 etc. O firmware genérico do ESP32/WROOM funciona na maioria das placas com 4 MB ou mais de flash.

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
´´´

Escolha a porta COM do ESP32.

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

