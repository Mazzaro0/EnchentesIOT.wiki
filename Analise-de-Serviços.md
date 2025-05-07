# Operações Candidatas e Casos de Uso

Este documento descreve as operações candidatas mapeadas para seus respectivos modelos **To Be** e os **casos de uso** associados, considerando os fluxos principais e os processos de análise e resposta baseados em dados de sensores de chuva e pressão coletados por dispositivos IoT.

---

##  Análise e Processamento da Placa IoT

###  Captar Níveis de Chuva

- **Operações**:
  - Captar informações da chuva
  - Validar dados da captação da chuva

- **Caso de Uso**: `Captar níveis de chuva`

---

### 📍 Detectar Pressão da Água

- **Operações**:
  - Medir pressão da água
  - Validar dados de captação de pressão

- **Caso de Uso**: `Detectar pressão da água`

---

###  Criar JSON para Relatório da Chuva: Fluxo Principal

- **Operações**:
  - Obter informações da chuva
  - Validar e corrigir valores incomuns de chuva
  - Serializar informações da chuva
  - Registrar chuva
  - Enviar relatório de chuva

- **Caso de Uso**: `Criar JSON para relatório da chuva: Fluxo Principal`

---

###  Criar JSON para Relatório de Enchente: Fluxo Principal

- **Operações**:
  - Acessar dados serializados da chuva
  - Calcular probabilidade de enchente
  - Enviar relatório de enchente
  - Enviar alerta de enchente para os cidadãos próximos
  - Registrar área com alerta de enchente

- **Caso de Uso**: `Criar JSON para relatório de enchente: Fluxo Principal`

---

##  Modelo de Processo To Be — Aviso de Ajuda a Caminho

###  Buscar Áreas com Alerta de Enchente

- **Operações**:
  - Obter áreas com alerta de enchente

- **Caso de Uso**: `Buscar áreas com alerta de enchente`

---

###  Registrar Alerta de que Ajuda Está Chegando

- **Operações**:
  - Obter áreas com alerta de enchente
  - Enviar notificação de ajuda a caminho

- **Caso de Uso**: `Registrar alerta de que ajuda está chegando`

---

##  Modelo de Processo To Be — Leitura de Alerta de Enchente

###  Analisar Relatórios de Chuva

- **Operações**:
  - Buscar relatórios de chuva por área

- **Caso de Uso**: `Analisar relatórios de chuva`

---

##  Modelo de Processo To Be — Autenticação

###  Realizar Login

- **Operações**:
  - Solicitar autenticação pelo domínio “.gov”

- **Casos de Uso**:
  - `Realizar login` (utilizado nos modelos *Leitura de alerta de enchente* e *Aviso de ajuda a caminho`)

---
