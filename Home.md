# **Enchentes IOT**

![](https://github.com/Mazzaro0/EnchentesIOT/blob/ba50e2eac937e50ecfdca8dbf57da33234f498b1/Canvasenchentesv2.png)

# Visão Geral

O projeto **Enchentes IoT** busca reduzir os danos causados por enchentes no Brasil por meio de um sistema inteligente composto por uma placa IoT para medições de níveis de chuva e um aplicativo mobile que recebe e processa essas informações. O objetivo é proporcionar maior segurança à população e auxiliar agentes públicos na gestão de riscos.

# Objetivos

* Reduzir perdas causadas por enchentes com um protótipo de baixo custo.
* Utilizar cálculos e métricas para previsão de alagamentos.
* Desenvolver e testar o sistema em 5 meses.
* Alertar cidadãos e agentes públicos sobre riscos iminentes.

# Software

* Placa IoT para medir e enviar informações sobre níveis de chuva.
* Aplicativo mobile para usuários acompanharem a situação das chuvas em tempo real.
* Integração com API do Climatempo para validação dos dados coletados.

# Requisitos Funcionais (RF)

* RF01 - A placa deve medir os níveis de chuva.
* RF02 - A placa deve enviar informações do nível da chuva para o servidor.
* RF03 - A placa deve alertar níveis alarmantes de chuva para os usuários.
* RF04 - O sistema deve emitir um sinal quando ajuda estiver a caminho.
* RF05 - O aplicativo deve permitir o cadastro de usuários.
* RF06 - O aplicativo deve permitir login dos usuários.
* RF07 - Após um temporal, as informações devem ser armazenadas.
* RF08 - A placa deve conferir dados com a API do Climatempo.

# Requisitos Não Funcionais (RNF)

* RNF01 - Apenas agentes de segurança pública podem emitir um sinal de pedido de ajuda.
* RNF02 - A placa enviará informações somente em caso de chuvas moderadas ou fortes.

# Lista de Itens de Configurações

Os principais Itens de Configuração (ICs) são os elementos fundamentais que serão versionados, controlados e monitorados ao longo do projeto. Eles incluem:

**Hardware:**

Placa IoT (ESP32)
Pluviômetro
Microcontrolador para leitura e envio de dados
Sensores de pressão de água

**Software:**

Aplicativo mobile para usuários (frontend e backend)
API de integração (ex: Climatempo)
Sistema de alertas (backend)
Banco de dados para armazenamento de históricos climáticos

**Documentação:**

Documento de planejamento do projeto
Documento de requisitos
Análise de riscos
Plano de gerenciamento

**Canvas**

Modelos de negócio
Artefatos de Desenvolvimento:
Código-fonte (firmware do dispositivo e app
JSONs gerados para relatório de chuvas e enchentes
Scripts de teste e automação

# Cronograma de Desenvolvimento

![](https://github.com/Mazzaro0/EnchentesIOT/blob/98ba0458db8791f2cbff740acad6362895edbd44/CronogramaEnchentes.png)

# Conclusão

O **Enchentes IoT** é uma solução inovadora para mitigar os impactos das chuvas intensas no Brasil. Com um sistema acessível e eficiente, buscamos oferecer alertas em tempo real e melhorar a segurança da população. O sucesso do projeto depende do comprometimento da equipe e da colaboração entre cidadãos, agentes públicos e prefeituras.

# Equipe do Projeto

**Thiago Monteiro Tinoni** - Product Owner (P.O.)

**Angelo Gabriel Vasconcelos Baptista** - Desenvolvedor Frontend / Mobile

**Juan Caio Paronitti Galera** - Desenvolvedor Backend

**Giulliano Mazzaro de Camargo** - Desenvolvedor IoT / Firmware



