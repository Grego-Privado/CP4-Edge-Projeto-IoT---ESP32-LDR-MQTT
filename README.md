# Projeto IoT - ESP32 + LDR + MQTT (Azure/Helix)

## Autores
- Pedro Henrique Silva Gregolini  
- Azor Tartuci  
- Ben-Hur Ferreira  
- Victor Altieri  
- Rafael Falaguasta  

---

## Video
- https://youtu.be/5XUSGq4tzRU

---

## Descrição
Este projeto demonstra o uso do **ESP32** integrado a um **sensor LDR** e a um **Broker MQTT** (Azure/Helix) para:
1. **Controle remoto do LED onboard** (ligar e desligar via mensagens MQTT).  
2. **Monitoramento da luminosidade ambiente** com envio contínuo ao broker.  

O sistema integra hardware, rede sem fio e protocolo MQTT para possibilitar aplicações em **IoT, automação residencial, monitoramento ambiental** e integração com plataformas em nuvem.

---

## Arquitetura

**Fluxo de funcionamento:**
1. O ESP32 conecta-se ao **Wi-Fi** configurado.  
2. Estabelece conexão com o **Broker MQTT**.  
3. O LED onboard pode ser controlado via mensagens no tópico `/TEF/lamp001/cmd`.  
4. O estado do LED é publicado em `/TEF/lamp001/attrs`.  
5. O valor da luminosidade (0–100%) é lido pelo LDR e publicado em `/TEF/lamp001/attrs/l`.  
6. O **Helix** (FIWARE) interpreta e registra os dados, permitindo visualização e automação.  

---

## Configurações do Sistema

### Hardware
- **ESP32**
- **Sensor LDR** conectado ao pino analógico `GPIO34`

### Software
- [Arduino IDE](https://www.arduino.cc/en/software) 
- Bibliotecas:
  - `WiFi.h`
  - `PubSubClient.h`

### MQTT (Broker Azure)
- **Broker**: `20.163.23.245`  
- **Porta**: `1883`  
- **ID MQTT**: `fiware_001`  

---

## Funcionamento do Código

1. **Conexão Wi-Fi**  
   - Reconexão automática.  
   - Impressão do IP obtido no Serial Monitor.  

2. **Conexão MQTT**  
   - Reconexão em caso de falha (tentativas a cada 2 segundos).  
   - Inscrição automática no tópico de comandos.  

3. **Controle do LED**  
   - Mensagem recebida:  
     - `"lamp001@on|"` → Liga o LED.  
     - `"lamp001@off|"` → Desliga o LED.  
   - Estado reportado ao broker (`s|on` ou `s|off`).  

4. **Leitura de Luminosidade (LDR)**  
   - Conversão do valor analógico (0–4095) para escala de 0–100%.  

---

## Exemplo de Saída (Serial Monitor)

```
------Conexao WI-FI------
Conectando-se na rede: Wokwi-GUEST
Aguarde
Conectado com sucesso na rede 
IP obtido: 192.168.0.15

* Tentando se conectar ao Broker MQTT: 20.163.23.245
Conectado com sucesso ao broker MQTT!
Valor da luminosidade: 42
- Led Ligado
- Estado do LED onboard enviado ao broker!
```

---

## Como Executar

1. Configure o **SSID** e a **senha** do Wi-Fi no código.  
2. Ajuste o IP do broker MQTT, se necessário.  
3. Conecte o ESP32 via USB e faça upload do código (Arduino IDE).  
4. Abra o **Serial Monitor** (115200 baud).  
5. Interaja com o dispositivo enviando comandos MQTT e observe o LED e os dados publicados.  

---

## Licença
Uso educacional e acadêmico. Livre para modificações e extensões.  

---
