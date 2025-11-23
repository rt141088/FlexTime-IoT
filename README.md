📘 FlexTime IoT – Monitoramento Inteligente do Ambiente de Trabalho

Projeto da disciplina Disruptive Architectures: IoT, IoB & Generative IA

📌 1. Descrição Geral do Projeto

O FlexTime IoT é uma solução desenvolvida para demonstrar como tecnologias IoT podem apoiar o Futuro do Trabalho, oferecendo monitoramento inteligente de ambiente, tomada de decisão e visualização em tempo real.

A solução utiliza:

Sensores no Wokwi (ESP32)

MQTT via Broker público (HiveMQ/EMQX)

Dashboard no Node-RED

Arquitetura IoT completa (sensing → processing → visualization)

O sistema monitora variáveis essenciais do ambiente de trabalho:

Temperatura

Umidade

Luminosidade

Presença (PIR)

Evento gerado por botão (ação do usuário)

E exibe tudo em uma dashboard clara para análise.

👥 2. Integrantes
Nome	RM
Rafael Terra Teodoro	560955
Enzo Elia Tarraga	560901
Otoniel Arantes Barbado	560112
🔗 3. Links do Projeto
🟦 Wokwi (ESP32 – Circuito IoT)

https://wokwi.com/projects/new/esp32

🟥 Vídeo de Apresentação (3 minutos)

(coloque o link aqui depois de subir no YouTube)

🟧 Repositório GitHub

https://github.com/rt141088/FlexTime-IoT

🛠️ 4. Tecnologias Utilizadas

ESP32 (Wokwi)

Sensor DHT22 (Temperatura / Umidade)

LDR (Luminosidade)

PIR (Presença)

Botão físico

MQTT (HiveMQ / EMQX)

Node-RED + Dashboard

JSON para troca de dados

🌡️ 5. Funcionalidades do Sistema
📌 ESP32 (Wokwi)

Envia via MQTT:

Temperatura

Umidade

Luminosidade

Presença detectada

Estado de botão (simulação de ação humana)

Publicação no tópico:

/flextime/iot/sensores

📌 Node-RED

Recebe dados via MQTT

Processa mensagens

Exibe gráficos e indicadores

Dashboard em tempo real com:

Gauge de temperatura

Gauge de umidade

Gráfico de luminosidade

Indicador de presença

Linha do tempo de eventos do botão

📦 6. Arquitetura do Sistema
[ Sensores (ESP32 - Wokwi) ]
            |
            v
[ MQTT Broker (HiveMQ ou EMQX) ]
            |
            v
[ Node-RED ]
            |
            v
[ Dashboard Web ]

🖼️ 7. Prints da Solução
<img width="1599" height="770" alt="image" src="https://github.com/user-attachments/assets/db2d4609-e914-468b-abbb-4091fe7ed48b" />


<img width="1599" height="743" alt="image" src="https://github.com/user-attachments/assets/7dbf4048-01c5-4ad4-983c-337eabd54475" />


<img width="1599" height="757" alt="image" src="https://github.com/user-attachments/assets/f573b918-050d-45b2-9619-41332e36d377" />


▶️ 8. Como Executar
1. Abra o Wokwi

Link acima

Clique em Play

Ele começará a publicar mensagens MQTT

2. Configure o Node-RED

Importar flow (arquivo JSON ou manual)

Ajustar credenciais MQTT

Rodar dashboard em:

http://localhost:1880/ui

✔️ 9. O que foi entregue (checklist da disciplina)

✔ Circuito IoT funcionando no Wokwi

✔ Sensores simulados funcionando

✔ Envio MQTT em tempo real

✔ Processamento no Node-RED

✔ Dashboard funcional

✔ GitHub com README

✔ Vídeo de apresentação (3 minutos)

📈 10. Possíveis Melhorias Futuras

Adicionar inteligência artificial para prever condições do ambiente

Enviar alertas para WhatsApp/Telegram

Criar API para integrar com a API FlexTime já desenvolvida

Adicionar atuadores (ventilador, iluminação automática, etc.)

🧩 11. Objetivo Geral da Entrega

Demonstrar, com clareza, o uso de:

Sensores

IoT

MQTT

Processamento

Visualização
Aplicados ao Futuro do Trabalho e ambientes inteligentes.
