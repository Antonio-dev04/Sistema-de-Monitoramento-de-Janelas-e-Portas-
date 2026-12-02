# Sistema de Monitoramento de Janelas e Portas (IoT)

Projeto desenvolvido para a disciplina de Arquitetura de Computadores / IoT no Centro Universitário Nobre (UNIFAN - Feira de Santana/BA).

## Integrantes
- Antonio Pereira de Magalhães Filho
- Willian Gabriel
- Conrado
- Felipe

## Sobre o projeto
Sistema simples de monitoramento para portas e janelas usando ESP32, sensor fim de curso, LED RGB, buzzer e Firebase Realtime Database.

Este repositório contém a interface web (`index.html`) que recebe as atualizações do banco em tempo real e mostra o estado atual do sistema:
- **Sistema desligado:** card neutro (cinza), sem alertas ou animações.
- **Armado e fechado:** card verde indicando ambiente seguro.
- **Armado e aberto:** card vermelho com alerta visual/sonoro e registro no histórico.

## Simulação e código do ESP32
O circuito virtual e o código completo do ESP32 estão disponíveis no Wokwi:
https://wokwi.com/projects/482232725135893505
