# Planejamento do Projeto: Enchentes IoT

## Índice
- [Backlog de Produto](#backlog-de-produto)
- [Estimativas de Complexidade (PUC/PA)](#estimativas-de-complexidade-pucpa)
- [Cálculo de Esforço, Prazo e Custo](#cálculo-de-esforço-prazo-e-custo)
- [Análise de Riscos](#análise-de-riscos)
- [Planos de Mitigação e Contingência](#planos-de-mitigação-e-contingência)
- [Cronograma](#cronograma)
- [Quadro Kanban](#quadro-kanban)

---

## Backlog de Produto

| ID  | História de Usuário | Priorização |
|-----|----------------------|-------------|
| H1  | Como agente de segurança pública, quero emitir um sinal de que a ajuda está chegando durante uma enchente, para que cidadãos possam se preparar. | Alta |
| H2  | Como cidadão, quero realizar login na plataforma com conta ".gov", para verificar a situação da minha região. | Alta |
| H3  | Como cidadão, quero monitorar se uma chuva fraca pode se agravar, para que eu possa evacuar com antecedência. | Baixa |
| H4  | Como cidadão, quero receber alertas de chuva média/forte, para que possa receber ajuda. | Alta |
| H5  | Como cidadão, quero acessar dados de temporais anteriores para entender tendências climáticas. | Média |
| H6  | Como agente, quero acessar níveis de chuvas fracas para identificar padrões. | Média |
| H7  | Como microcontrolador, quero captar chuva e pressão para enviar ao sistema. | Média |

---

## Estimativas de Complexidade (PUC/PA)

### Correção de Classificação
- **Entidades:** Elementos persistentes (Relatório, Área, Alerta).
- **Atores:** Cidadão, Agente, Microcontrolador (não são entidades).

| UC    | Interações | Entidades | Manipulações | Total PNA |
|-------|------------|-----------|--------------|-----------|
| UC01 | 1          | 1         | 1            | 3         |
| UC02 | 1          | 1         | 1            | 3         |
| UC03 | 2          | 2         | 2            | 6         |
| UC04 | 2          | 2         | 2            | 6         |
| UC05 | 3          | 1         | 1            | 5         |
| UC06 | 3          | 1         | 1            | 5         |
| UC07 | 3          | 2         | 2            | 7         |
| UC08 | 3          | 1         | 1            | 5         |

### Cálculo de PUC
Coeficiente: 1, DA: 18

| UC    | PNA | PUC |
|-------|-----|-----|
| UC01 | 3   | 1.5 |
| UC02 | 3   | 1.5 |
| UC03 | 6   | 3.0 |
| UC04 | 6   | 3.0 |
| UC05 | 5   | 2.5 |
| UC06 | 5   | 2.5 |
| UC07 | 7   | 3.5 |
| UC08 | 5   | 2.5 |

---

## Cálculo de Esforço, Prazo e Custo

| UC    | Esforço (h) | Prazo (dias) | Custo (R$) |
|-------|-------------|--------------|------------|
| UC01 | 40          | 5            | 2800       |
| UC02 | 40          | 5            | 2800       |
| UC03 | 70          | 8            | 4900       |
| UC04 | 70          | 8            | 4900       |
| UC05 | 60          | 7            | 4200       |
| UC06 | 60          | 7            | 4200       |
| UC07 | 90          | 12           | 6300       |
| UC08 | 70          | 9            | 4900       |

### Totais do Projeto:
- **Total de dias:** 61
- **Total de custo:** R$ 35.000,00

---

## Análise de Riscos

| ID    | Risco                                                               | Probabilidade | Impacto | Importância |
|-------|----------------------------------------------------------------------|---------------|---------|--------------|
| RISK1 | Governo não ceder dispositivos conectados                           | Média         | Alto    | Alta         |
| RISK6 | Falha de hardware dos dispositivos IoT                              | Média         | Médio   | Média        |
| RISK7 | Vandalismo em dispositivos IoT                                      | Alta          | Alto    | Alta         |
| RISK8 | Agentes com dificuldade de adaptação ao sistema                     | Média         | Médio   | Média        |

---

## Planos de Mitigação e Contingência

### Mitigação

| Risco  | Mitigação (Probabilidade)                         | Mitigação (Impacto)                                 |
|--------|---------------------------------------------------|-----------------------------------------------------|
| RISK1 | Buscar parcerias para fornecer dispositivos       | Replanejar recursos próprios                        |
| RISK6 | Utilizar sensores confiáveis                      | Usar algoritmo de correção preditiva (regressão)   |
| RISK7 | Câmeras de monitoramento nas instalações          | Campanhas de conscientização                        |
| RISK8 | Treinamento introdutório e suporte técnico        | Criação de manuais de uso                           |

### Contingência

| Risco  | Ação de Contingência                                                                 |
|--------|----------------------------------------------------------------------------------------|
| RISK1 | Substituição por dispositivos próprios desenvolvidos em laboratório                   |
| RISK6 | Estimar dados com modelos preditivos em caso de falha                                 |
| RISK7 | Aplicação de penalidades legais e substituição rápida do dispositivo danificado       |
| RISK8 | Transferência de responsabilidade para agentes já treinados de outras regiões         |

---

## Cronograma

| Sprint | Atividades                                     | Dias |
|--------|------------------------------------------------|------|
| Sprint 1 | UC01, UC02, UC05                            | 17   |
| Sprint 2 | UC03, UC04                                  | 16   |
| Sprint 3 | UC06, UC08                                  | 16   |
| Sprint 4 | UC07                                        | 12   |

### Total:
- **Dias totais:** 61 dias
- **Custo total:** R$ 35.000,00

---

## Quadro Kanban

| To Do                           | Doing                         | Done                           |
|--------------------------------|-------------------------------|--------------------------------|
| UC06 – Buscar áreas com alerta | UC03 – Criar relatório chuva  | UC01 – Captar níveis de chuva  |
| UC07 – Emitir alerta de ajuda  | UC04 – Relatório de enchente  | UC02 – Detectar pressão água   |
| UC08 – Analisar relatórios     | UC05 – Login via gov.br       |                                |
