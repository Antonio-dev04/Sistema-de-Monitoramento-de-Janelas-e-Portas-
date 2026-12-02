# 🔒 Sistema de Monitoramento Inteligente de Portas e Janelas (IoT)

Painel web em tempo real (`index.html`) conectado ao **Google Firebase Realtime Database** via **WebSockets**, integrado ao protótipo com **ESP32** e **LED RGB**.

**Instituição:** Centro Universitário Nobre (UNIFAN – Feira de Santana/BA)  
**Equipe:** Antonio Pereira de Magalhães Filho, Willian Gabriel, Conrado e Felipe.

---

## 🌐 Simulação Virtual no Wokwi (Circuito + Código ESP32)
Acesse o circuito completo e o código-fonte do ESP32 diretamente no simulador Wokwi:
- 🔗 **Wokwi:** https://wokwi.com/projects/482232725135893505

---

## 💻 Painel Web (`index.html`)
- Sincronização instantânea em tempo real com o Firebase (`on('value')` via WebSockets).
- Espelha os **3 estados do hardware**:
  1. **Sistema Desligado:** Card cinza neutro estático (sem animações).
  2. **Alarme Armado + Porta Fechada:** Card verde seguro.
  3. **Alarme Armado + Porta Aberta:** Card vermelho pulsante + alerta sonoro (*Web Audio API*) + registro no histórico de eventos.
