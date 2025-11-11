#Projeto que monitora o ambiente de trabalho usando um ESP32,esse workplace mede temperatura, umidade, luz e ruído, e aciona luz, ventilador e pausas automáticas pra melhorar o bem-estar do funcionário.

Em muitos ambientes de trabalho, fatores como calor, ruído, pouca luz ou umidade alta passam despercebidos — mas afetam diretamente o conforto, foco e produtividade dos funcionários.
Não existe um jeito simples de detectar e reagir automaticamente a essas condições no dia a dia.

O que ele faz:
-Lê temperatura e umidade (DHT22)
-Liga a luz se o ambiente estiver escuro
-Mede ruído e detecta desconforto sonoro
-Aciona o ventilador se estiver quente ou úmido
-Ativa pausa automática quando há 2+ desconfortos
-Envia tudo pra uma API via HTTP (ex: webhook.site)

Tudo isso para contribuir para o desemepnho e bem-estar dos funcionários.


#Projeto Local -> Tudo acontece só no ESP32 (Mostra as leituras e alertas no Serial Monitor e não envia dados pra lugar nenhum, uso offline)
Link Wokwi: https://wokwi.com/projects/447285483010819073
#Projeto HTTP  -> Envia os dados pra internet, requisições HTTP (POST) pra mandar as medições pra um servidor/site webhook, e permite monitorar remotamente do dashboard online
Link Wokwi: https://wokwi.com/projects/447285465608643585

OBS:
os resultados da API JSON, chegam aqui: https://webhook.site/6352a503-137e-4adf-a31d-c2100e34e7e1


Simulação do diagrama:
<img width="831" height="660" alt="image" src="https://github.com/user-attachments/assets/69309c83-cf19-4fd9-8a49-846a4bd53f1a" />

Imagem da API:
<img width="1481" height="658" alt="image" src="https://github.com/user-attachments/assets/0059c298-2b46-464e-be6d-f2ca68c8ee06" />


Dependências do projeto (Arduino IDE / Wokwi):
-DHT sensor library
-Servo
-ESP32Servo


Projeto realizado por:
-Daniel Duarte -> RM: 562508
-Yasmin Amorim -> RM: 563645
-Nuno -> RM: 562438
