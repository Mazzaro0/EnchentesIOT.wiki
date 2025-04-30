# Modelo As is

![](https://github.com/Mazzaro0/EnchentesIOT/blob/839947ce63b51f85595bd767fbe998966e6ee235/tobe.drawio.png)


# Modelos To be

## Placa IOT
![](https://github.com/Mazzaro0/EnchentesIOT/blob/d38b338d7464cb79923bca9e996e9c350cc606ad/tobeplacaiot.png)

## Aviso de ajuda a camimnho
![](https://github.com/Mazzaro0/EnchentesIOT/blob/d38b338d7464cb79923bca9e996e9c350cc606ad/ajudacaminho.png)

## Leitura de alerta de enchente
![](https://github.com/Mazzaro0/EnchentesIOT/blob/d38b338d7464cb79923bca9e996e9c350cc606ad/alertaenchente.png)

# Detalhamento das Tarefas do processo

Este documento descreve as tarefas envolvidas na gestão de enchentes, incluindo o processo de emissão de alertas e interações entre os agentes de segurança e os cidadãos.

---

### 1. Criar Request de Relatório de Chuva

**Dados de Entrada:**  
- JSON contendo dados sobre a chuva  
- Informações de pressão

**Detalhamento do Passo a Passo:**  
- Realiza uma requisição para gerar um relatório sobre a chuva para o sistema.

**Dados de Saída:**  
- JSON contendo o relatório sobre a chuva.

---

### 2. Criar Request de Relatório de Enchente

**Dados de Entrada:**  
- JSON contendo dados sobre a chuva

**Detalhamento do Passo a Passo:**  
- Realiza uma requisição para gerar um relatório sobre a enchente para o sistema.

**Dados de Saída:**  
- JSON contendo o relatório sobre a enchente.

---

### 3. Registrar Informações da Chuva

**Dados de Entrada:**  
- JSON contendo o relatório da chuva

**Detalhamento do Passo a Passo:**  
- Registra informações sobre a chuva no sistema.  
- Apresenta as informações ao usuário.

**Dados de Saída:**  
- Dados sobre a chuva.

---

### 4. Emitir Sinal de Alerta

**Dados de Entrada:**  
- JSON contendo o relatório da enchente

**Detalhamento do Passo a Passo:**  
- Envia um sinal de alerta para os cidadãos, agentes de segurança e governo sobre a enchente.

**Dados de Saída:**  
- Dados sobre a enchente.

---

## Emissão de Alerta pelo Agente de Segurança

---

### 5. Efetuar Login no Sistema

**Dados de Entrada:**  
- CPF do agente de segurança

**Detalhamento do Passo a Passo:**  
- O agente de segurança insere o CPF no sistema.

**Dados de Saída:**  
- CPF do agente.

---

### 6. Autenticar Usuário

**Dados de Entrada:**  
- CPF do agente

**Detalhamento do Passo a Passo:**  
- O sistema busca o CPF do agente e, caso encontrado, retorna um token de acesso.

**Dados de Saída:**  
- Token de acesso.

---

### 7. Buscar Áreas com Alerta de Enchente

**Dados de Entrada:**  
- Não há dados de entrada.

**Detalhamento do Passo a Passo:**  
- O sistema busca todas as áreas com a tag de enchente e apresenta para o agente de segurança.

**Dados de Saída:**  
- Áreas que estão enfrentando enchentes.

---

### 8. Avisar que a Ajuda Está a Caminho do Local de Enchente

**Dados de Entrada:**  
- Não há dados de entrada.

**Detalhamento do Passo a Passo:**  
- O agente de segurança seleciona uma área e informa que a ajuda está a caminho.

**Dados de Saída:**  
- Aviso de ajuda.

---

### 9. Receber a Mensagem e Encaminhar para os Cidadãos no Local

**Dados de Entrada:**  
- Aviso de ajuda

**Detalhamento do Passo a Passo:**  
- O agente de segurança seleciona uma área e avisa os cidadãos que a ajuda está a caminho.

**Dados de Saída:**  
- Aviso de ajuda.

---

### 10. Ir ao Local de Enchente

**Dados de Entrada:**  
- Não há dados de entrada.

**Detalhamento do Passo a Passo:**  
- O agente de segurança se dirige ao local da enchente.

**Dados de Saída:**  
- Não há dados de saída.

---

## Cidadão Recebe Alerta de Enchente

---

### 11. Identificar-se

**Dados de Entrada:**  
- Não há dados de entrada.

**Detalhamento do Passo a Passo:**  
- O cidadão insere seus dados no aplicativo.  
- Caso o alerta tenha sido emitido com antecedência, o cidadão deve evacuar imediatamente.  
- Caso contrário, o cidadão deve aguardar a ajuda dos agentes de segurança.

**Dados de Saída:**  
- CPF do cidadão.

---

### 12. Autenticar Usuário

**Dados de Entrada:**  
- CPF do cidadão

**Detalhamento do Passo a Passo:**  
- O sistema busca o usuário pelo CPF e retorna um token de acesso.

**Dados de Saída:**  
- Token de acesso.

---

### 13. Enviar Mensagem de que a Ajuda Está a Caminho

**Dados de Entrada:**  
- Mensagem de aviso

**Detalhamento do Passo a Passo:**  
- O sistema encaminha a mensagem dos agentes de segurança para os cidadãos da área de risco.

**Dados de Saída:**  
- Mensagem de aviso.

---

### 14. Esperar Ajuda

**Dados de Entrada:**  
- Mensagem de aviso

**Detalhamento do Passo a Passo:**  
- O cidadão aguarda a ajuda dos agentes de segurança conforme o aviso recebido.

**Dados de Saída:**  
- Não há dados de saída.

---

### 15. Evacuar Área

**Dados de Entrada:**  
- Não há dados de entrada.

**Detalhamento do Passo a Passo:**  
- O cidadão deixa a zona de risco de enchente.

**Dados de Saída:**  
- Não há dados de saída.

---

Este é o processo completo para gestão de enchentes, desde a coleta de dados meteorológicos até a comunicação de alertas aos cidadãos. Ele envolve interação entre diferentes partes, incluindo agentes de segurança e cidadãos, e a emissão de alertas críticos para garantir a segurança pública.
