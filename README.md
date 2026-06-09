Vídeo do arduíno funcionando no youtube: https://youtube.com/shorts/5eZDwtsWURg?feature=share

## Integrantes

| Nome | RM |
|------|----|
| Caio Castelão Carminato | RM563630 |
| Guilherme Vasques Tamai | RM563276 |
| Vitor Komura de Freitas | RM563694 |

---
# Transmissão de Mensagem com Laser e LDR

## Sobre o projeto

Este projeto utiliza um Arduino para realizar a transmissão de mensagens por meio de pulsos de luz. A comunicação ocorre com um módulo laser atuando como transmissor e um sensor LDR como receptor.

A mensagem inserida no Monitor Serial é transformada em sinais binários e enviada através do laser. O LDR capta esses pulsos luminosos e o Arduino reconstrói a mensagem recebida.

---

## Componentes utilizados

- Arduino Uno  
- Módulo Laser KY-008  
- Sensor LDR  
- Jumpers  
- Protoboard  

---

## Pinos utilizados

- Laser: pino digital 12  
- LDR: pino analógico A0  

---

## Funcionamento

O sistema não utiliza mais código Morse. A comunicação foi modificada para um modelo simples baseado em binário.

Cada caractere da mensagem é convertido em 8 bits. O laser é acionado em diferentes durações para representar os bits:

- Pulso curto: representa o bit 0  
- Pulso longo: representa o bit 1  

Antes do envio da mensagem, o sistema emite um pulso inicial para sinalizar o começo da transmissão. Ao final, um pulso mais longo indica o término da comunicação.

---

## Calibração do LDR

O código realiza uma calibração automática do sensor LDR no início da execução.

Primeiro, é feita a leitura do ambiente sem o laser ativado. Em seguida, o valor é medido com o laser ligado. A partir dessas duas medições, o sistema define um limiar para identificar quando há incidência do laser.

Esse processo ajuda a reduzir interferências da luz ambiente.

---

## O que aparece no Monitor Serial

Durante a execução, o Monitor Serial exibe:

- valores obtidos na calibração do LDR  
- mensagem enviada  
- início da transmissão  
- final da transmissão  
- mensagem recebida  

---

## Problemas corrigidos

Ao longo do desenvolvimento, algumas melhorias foram aplicadas:

- substituição da transmissão em código Morse por binário  
- adaptação do receptor para identificar os pulsos de luz  
- reconstrução correta da mensagem recebida  
- exibição da mensagem no Monitor Serial  
- inclusão de calibração automática para maior precisão  

---

## Limitações

O funcionamento depende do alinhamento correto entre o laser e o LDR. Caso o feixe não esteja bem direcionado ao sensor, a transmissão pode falhar.

Além disso, a iluminação do ambiente pode interferir na leitura, tornando a calibração essencial.

---

## Conclusão

O projeto demonstra uma forma simples de comunicação óptica utilizando Arduino. Ele mostra como uma mensagem pode ser convertida em bits, transmitida por pulsos de luz e depois reconstruída no receptor com auxílio de um sensor LDR.
