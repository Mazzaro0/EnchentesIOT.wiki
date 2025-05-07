# Análise de Operações Candidatas e Cenários de Reuso

Este documento apresenta a análise dos serviços candidatos, suas respectivas operações e a existência (ou não) de cenários de reuso. As operações identificadas estão relacionadas aos processos de monitoramento de chuva, pressão e alertas em sistemas distribuídos com dispositivos IoT.

---

## Serviço: Pluviômetro

### Operações Candidatas

- Captar informações da chuva  
- Medir a pressão da água  
- Validar dados de captação da chuva  
- Validar dados de pressão  

**Cenário de Reuso**:  
> Todas as operações já são realizadas por um serviço.

---

## Serviço: Envio de Informações da Placa IoT

### Operações Candidatas

- Obter informações da chuva  
- Validar e corrigir valores incomuns de chuva  
- Serializar informações da chuva  
- Acessar dados da chuva  
- Calcular probabilidade de enchente  
- Enviar relatório de chuva  
- Enviar relatório de enchente  
- Enviar alerta de enchente  

**Cenário de Reuso**:  
> Todas as operações são novas e **não possuem reuso existente**.

---

## Serviço: Login

### Operação Candidata

- Solicitar autenticação pelo domínio “.gov”  

**Cenário de Reuso**:  
> Operação já realizada por um serviço.

---

## Serviço: Enviar Ajuda

### Operação Candidata

- Enviar aviso de ajuda para os cidadãos  

**Cenário de Reuso**:  
> Operação não existente.

---

## Serviço: Chuva

### Operações Candidatas

- Registrar chuva  
- Buscar relatório de chuva por área  

**Cenário de Reuso**:  
> Operações não existentes.

---

## Serviço: Área

### Operação Candidata

- Obter áreas com alerta de enchente  

**Cenário de Reuso**:  
> Operação não existente.
