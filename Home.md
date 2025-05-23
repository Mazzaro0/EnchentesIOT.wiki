# 🌧️ Enchentes IoT

## Visão Geral do Projeto

**Enchentes IoT** é um sistema inteligente de monitoramento e alerta de enchentes com base em dispositivos IoT (Internet das Coisas), voltado à proteção da população brasileira contra desastres naturais causados por chuvas intensas. Utilizando sensores conectados a microcontroladores, o sistema detecta os níveis de precipitação e pressão da água em tempo real e envia notificações para cidadãos e agentes de segurança pública, permitindo ações rápidas de evacuação e resposta emergencial.

---

## 🎯 Objetivo

Desenvolver um aplicativo e sistema de suporte para:
- Monitoramento em tempo real de chuvas e enchentes.
- Emissão de alertas automáticos para áreas de risco.
- Apoio às autoridades públicas para coordenação de ações emergenciais.
- Acesso a dados históricos e relatórios meteorológicos por cidadãos.

---

## 🚨 Justificativa

Nos últimos anos, as enchentes no Brasil causaram **centenas de mortes** e prejuízos materiais incalculáveis. A falta de um sistema de alerta eficaz dificulta a prevenção e o salvamento de vidas. Este projeto nasce da necessidade urgente de:
- Proteger a população de zonas de risco.
- Promover a ação rápida de agentes de segurança pública.
- Melhorar a infraestrutura de resposta a desastres com tecnologias modernas.

---

## 🧠 Tecnologias e Arquitetura

- **Dispositivos IoT (ESP32 + Pluviômetro):** Monitoramento local da chuva e pressão da água.
- **API REST (Node.js + Express):** Comunicação entre o microcontrolador e o backend.
- **Firebase Authentication:** Autenticação de cidadãos e agentes via conta gov.br.
- **React Native:** Aplicativo mobile intuitivo para usuários e autoridades.
- **Climatempo API:** Apoio à previsão meteorológica.

**Padrões Utilizados:**
- **Observer Pattern** para alertas em tempo real.
- Arquitetura **cliente-servidor** orientada a serviços.

---

## 📦 Funcionalidades Principais

- Registro de chuva e pressão via sensores.
- Análise e envio de relatórios de enchente.
- Notificações push para cidadãos em regiões afetadas.
- Acesso a histórico de chuvas e alertas por região.
- Emissão de alerta “ajuda a caminho” por agentes autenticados.

---

## 🧑‍🤝‍🧑 Equipe de Desenvolvimento

| Nome                                  | RA              |
|---------------------------------------|------------------|
| **Thiago Monteiro Tinonin**           | 22.122.044-5     |
| **Angelo G. Vasconcelos Baptista**    | 22.122.081-7     |
| **Giulliano Mazzaro de Camargo**      | 22.121.024-8     |
| **Juan Caio Paronitti Galera**        | 22.122.067-6     |

---

## 📄 Documentação Relacionada

- [Planejamento do Projeto](./Planejamento-do-Projeto)
- [Modelagem de Processos e Casos de Uso](./Modelagem-de-Processos)
- [Análise de Serviços](./Analise-de-Servicos)
- [Teste e Métricas de Serviço](./Teste-e-Metricas)
- [Especificação de Requisitos](./Especificacao-de-Requisitos)

---

## 📚 Referências

- [IOTFlood (IFAL)](https://www2.ifal.edu.br/ppgtec/publicacoes/arquivos/publicacoes-2020/iotflood-uma-solucao-baseada-em-internet-das-coisas-para-monitoramento-de-enchentes-de-grandes-proporcoes-em-tempo-real.pdf)
- [Climatempo API](https://advisor.climatempo.com.br)
- [Alagou App](https://conic-semesp.org.br/anais/files/2019/trabalho-1000003062.pdf)

---

> Projeto desenvolvido para a disciplina de **Tópicos Avançados de Engenharia de Software**, do curso de **Ciências da Computação** do **Centro Universitário FEI**.
