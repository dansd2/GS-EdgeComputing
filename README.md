# IoT Workplace Monitor com ESP32

Projeto que **monitora o ambiente de trabalho** usando um **ESP32**.  
O sistema mede **temperatura**, **umidade**, **luminosidade** e **ruído**, e aciona **luz**, **ventilador** e **pausas automáticas** para melhorar o bem-estar dos funcionários.  

---

## Motivação

Em muitos ambientes de trabalho, fatores como calor, ruído, pouca luz ou alta umidade passam despercebidos — mas afetam diretamente o conforto, foco e produtividade.  
Este projeto busca **detectar e reagir automaticamente** a essas condições, tornando o local de trabalho mais saudável e eficiente.

---

## Funcionalidades

- Leitura de **temperatura e umidade** (sensor DHT22)  
- Acionamento da **luz** quando o ambiente está escuro  
- Medição de **ruído** para detectar desconforto sonoro  
- Controle do **ventilador** quando estiver quente ou úmido  
- **Pausa automática** quando há dois ou mais desconfortos  
- Envio de dados para uma **API via HTTP (POST)**  
- Exibição local no **Serial Monitor** (modo offline)

---

## Estrutura dos Projetos:

### Projeto Local
- Executa tudo diretamente no ESP32  
- Mostra leituras e alertas apenas no **Serial Monitor**  
- Funciona **offline**  
🔗 [Wokwi](https://wokwi.com/projects/447285483010819073)

---

### Projeto HTTP
- Envia dados do ambiente para a **internet** via HTTP (POST)  
- Permite **monitoramento remoto** através de um dashboard online  
🔗 [Wokwi](https://wokwi.com/projects/447285465608643585)

**Exemplo de API (JSON):** 
(https://webhook.site/6352a503-137e-4adf-a31d-c2100e34e7e1)

---

## Ilustrações

**Diagrama de simulação:**  
<img width="700" src="https://github.com/user-attachments/assets/69309c83-cf19-4fd9-8a49-846a4bd53f1a" />
<img width="462" height="209" alt="image" src="https://github.com/user-attachments/assets/68d1d4d7-90ce-4f78-8647-149f76f87c10" />
<img width="894" height="170" alt="image" src="https://github.com/user-attachments/assets/4ad861d6-fe07-4539-bf23-b2454d7dbab8" />

**Códigos**
<img width="1726" height="844" alt="image" src="https://github.com/user-attachments/assets/b4886a9e-e733-4502-9030-0dc70b5b37fe" />
<img width="803" height="775" alt="image" src="https://github.com/user-attachments/assets/7446d0c4-163b-415e-8aac-655b4e51a280" />


**Visualização da API:**  
<img width="900" src="https://github.com/user-attachments/assets/0059c298-2b46-464e-be6d-f2ca68c8ee06" />

---

## Dependências (Arduino IDE / Wokwi)

- `DHT sensor library`  
- `Servo`  
- `ESP32Servo`

---

## Resumo

Esse projeto resolve o problema da **falta de monitoramento ambiental no trabalho**, oferecendo um sistema simples e acessível que reage automaticamente para garantir **conforto e produtividade**.

---

## Projeto realizado por:
-Daniel Duarte -> RM: 562508
-Yasmin Amorim -> RM: 563645
-Nuno -> RM: 562438
