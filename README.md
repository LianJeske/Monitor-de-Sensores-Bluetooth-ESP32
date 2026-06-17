# Monitor-de-Sensores-Bluetooth-ESP32
Aplicativo Android desenvolvido em Kotlin para monitoramento em tempo real dos sensores de movimento do dispositivo (Acelerômetro e Giroscópio) com transmissão de dados via Bluetooth para um microcontrolador ESP32.

## Sobre o projeto

Este projeto foi desenvolvido com o objetivo de integrar o ecossistema Android a sistemas embarcados e Internet das Coisas (IoT). O aplicativo realiza a leitura contínua dos dados físicos de movimento do smartphone e estabelece uma comunicação sem fio via Bluetooth Classic ou BLE para enviar essas informações a uma placa ESP32.

A interface exibe os valores instantâneos dos eixos X, Y e Z de ambos os sensores e gerencia o estado da conexão ("Conectado" / "Desconectado"), permitindo que o usuário inicie o emparelhamento e o fluxo de dados através de um botão centralizado.

## Funcionalidades

- **Leitura de Sensores de Movimento:** Captura contínua dos dados do Acelerômetro (`Sensor.TYPE_ACCELEROMETER`) e do Giroscópio (`Sensor.TYPE_GYROSCOPE`) em três eixos (X, Y, Z);
- **Comunicação Bluetooth:** Protocolo de comunicação pareado para envio de strings ou pacotes de dados formatados para a ESP32;
- **Interface de Monitoramento:** Exibição clara e em tempo real dos eixos de medição e do status atual da conexão com o dispositivo externo;
- **Controle de Conexão:** Botão interativo para gerenciar o estado da conexão dinâmica com o módulo Bluetooth.

## Tecnologias utilizadas

- Kotlin
- Android Studio
- Android SDK (SensorManager, SensorEventListener e BluetoothAdapter)
- Microcontrolador ESP32 (Sistemas Embarcados)

## Contexto acadêmico

Projeto prático desenvolvido durante o Curso Técnico em Eletrônica do Instituto Federal Sul-rio-grandense (IFSul) – Campus Pelotas, com foco na integração entre o desenvolvimento de software corporativo/mobile e o controle de hardware embarcado.

## Objetivos de aprendizagem

Durante o desenvolvimento deste projeto foram praticados conceitos como:

- Manipulação conjunta de múltiplos sensores físicos de movimento no Android;
- Implementação de comunicação serial/sem fio via Bluetooth API;
- Formatação e transmissão reativa de pacotes de dados de telemetria;
- Gerenciamento de permissões de conectividade e pareamento no ecossistema Android;
- Desenvolvimento de interfaces voltadas para o monitoramento técnico e depuração de hardware.

### Interface do Monitor de Sensores

Tela principal do aplicativo exibindo o status de desconexão e os parâmetros de leitura do acelerômetro e giroscópio prontos para transmissão.

<img width="720" height="1547" alt="WhatsApp Image 2026-06-16 at 22 16 10" src="https://github.com/user-attachments/assets/8170c348-3e0c-4ea5-9c0b-6d6563ebbc9b" />

## Observações

Este projeto possui caráter educacional, servindo como demonstração prática de conceitos de Internet das Coisas (IoT) e automação utilizando sistemas Android integrado à eletrônica.
