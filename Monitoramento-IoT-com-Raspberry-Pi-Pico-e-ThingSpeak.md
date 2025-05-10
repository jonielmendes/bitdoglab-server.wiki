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

# ☁️ Integração com o ThingSpeak

A segunda versão envia os dados para a nuvem usando o serviço ThingSpeak. A cada 15 segundos, os sensores são lidos e os dados são enviados via HTTP GET.

## Campos Enviados:
- field1: Botão A
- field2: Botão B
- field3: Temperatura 
- field4: Eixo X do Joystick
- field5: Eixo Y do Joystick

## Resultados:

- 📈 Temperatura em tempo real
- 🧭 Direção do joystick com rosa dos ventos (via Math Visualization)
- 🔴 Estado dos botões em gráfico digital
📸 *Arraste aqui imagens dos gráficos do ThingSpeak (campo temperatura, campo X/Y, rosa dos ventos etc.)*

![Captura de tela 2025-05-10 011456](https://github.com/user-attachments/assets/6a7e8436-5c3d-47bf-8fcc-efde9f7bcb26)
![Captura de tela 2025-05-10 170055](https://github.com/user-attachments/assets/31bb5f32-859b-4e70-8427-44579b367d09)
![Captura de tela 2025-05-10 172014](https://github.com/user-attachments/assets/8b04af13-7b1a-4c26-971f-90bd6241c6c6)
![Captura de tela 2025-05-10 011327](https://github.com/user-attachments/assets/c8b53752-8de7-4e22-8a0b-0731e7abdc40)
