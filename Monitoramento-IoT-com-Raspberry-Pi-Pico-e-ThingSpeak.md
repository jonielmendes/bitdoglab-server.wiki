# 💡 Ideia do Projeto

O projeto nasceu com o objetivo de explorar o uso do Raspberry Pi Pico (BitDogLab) em aplicações de IoT. A proposta era:

- Monitorar **botões físicos** e **joystick**
- Medir a **temperatura interna**
- Exibir os dados via **servidor local**
- Como desafio extra: **enviar os dados para a nuvem foi escolhido o (ThingSpeak) por ser grátis e fácil de usar**

Além da leitura bruta dos sensores, foi implementado um sistema de **interpretação de direção (rosa dos ventos)** com o joystick, e visualizações gráficas em tempo real.

O código foi escrito todo em **C**, sem bibliotecas de alto nível, utilizando diretamente o SDK oficial do RP2040 e a pilha TCP/IP LWIP.
# 🌐 Visualização Local com Página HTML

A primeira versão do projeto implementa um servidor local. A cada 1 segundo, os dados dos sensores são atualizados e exibidos em uma página HTML acessível via navegador.

## Sensores Monitorados:
- 🟢 Botões físicos (estado pressionado ou solto)
- 🌡️ Temperatura interna (°C)
- 🎮 Joystick (X, Y e direção interpretada)

## Resultado:



![Captura de tela 2025-05-10 024441](https://github.com/user-attachments/assets/1d2dff7f-5d6c-4439-af52-ae107869bd86)


