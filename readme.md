# Sistema de Monitorização e Previsão para Hidroponia (IoT + IA)

Código-fonte de uma API simples para registrar informações eviadas dos IoT's de monitoramento de fazendas hidroponicas

## 📖 Sobre o Projeto

Em sistemas hidropónicos tradicionais, a correção da solução nutritiva ocorre de forma reativa, o que pode causar stress nas plantas e desperdício de insumos. Este projeto propõe um controlo preditivo capaz de alertar o operador e antecipar desvios antes que eles ocorram. O sistema foi concebido como um Trabalho de Conclusão de Curso em Ciência da Computação pela UNIP.

O núcleo analítico utiliza o histórico para prever os valores de pH e CE nos 15, 30 e 60 minutos seguintes, comparando o modelo estatístico ARIMA, uma rede neural LSTM multivariada e um modelo de persistência.

## 🏗️ Arquitetura do Sistema

O projeto está dividido em quatro pilares fundamentais:

### 1. Camada de Perceção (Hardware IoT)
* **Microcontrolador:** ESP32 DevKit v1.
* **Sensores:**
    * **TDS/CE:** Módulo TDS Meter V1.0.5 (ligado ao GPIO 34).
    * **pH:** Liquid PH 0-14 Value Detection Regulator (ligado ao GPIO 32).
    * **Temperatura da Água:** DS18B20 (ligado ao GPIO 4, interface OneWire).
    * **Temperatura e Humidade do Ar:** Athenix DHT22 (ligado ao GPIO 15).
* **Operação:** O dispositivo lê os parâmetros a cada faixa de tempo pre-definidas e transmite-os via Wi-Fi. 
O Wi-Fi só é ligado após a recolha dos dados para reduzir interferências no ADC e diminuir o consumo energético.

### 2. Camada de Registros
* **Back-end:** API REST em FastAPI para receber as leituras do ESP32. Modelos preditivos construídos com statsmodels (ARIMA) e TensorFlow/Keras (LSTM).

### 3.Camada de Visualização e IA
* **IA & Front-end:** Modelos preditivos construídos com statsmodels (ARIMA) e TensorFlow/Keras (LSTM).
* **Front-end:** Interface web desenvolvida em Python, que fornece painéis de indicadores, ecrãs de registo e gráficos interativos para visualização das trajetórias previstas.

### 4. Camada de Persistência
* **Base de Dados:** SQLite com SQLAlchemy para garantir a integridade do histórico temporal


## 🚀 Instalação e Execução

### Pré-requisitos (Software)
* Python 3.14
* Ambiente virtual

### Executar a Aplicação Web (Streamlit)

1. Clone este repositório e instale as dependências:
   ```bash
   python -m pip install -r requirements.txt