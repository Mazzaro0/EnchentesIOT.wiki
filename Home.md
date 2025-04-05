# **Enchentes IOT**

![](https://github.com/Mazzaro0/EnchentesIOT/blob/ba50e2eac937e50ecfdca8dbf57da33234f498b1/Canvasenchentesv2.png)

## **Visão Geral**

O projeto **Enchentes IoT** busca reduzir os danos causados por enchentes no Brasil por meio de um sistema inteligente composto por uma placa IoT para medições de níveis de chuva e um aplicativo mobile que recebe e processa essas informações. O objetivo é proporcionar maior segurança à população e auxiliar agentes públicos na gestão de riscos.

## **Objetivos**

* Reduzir perdas causadas por enchentes com um protótipo de baixo custo.
* Utilizar cálculos e métricas para previsão de alagamentos.
* Desenvolver e testar o sistema em 5 meses.
* Alertar cidadãos e agentes públicos sobre riscos iminentes.

## **Software**

* Placa IoT para medir e enviar informações sobre níveis de chuva.
* Aplicativo mobile para usuários acompanharem a situação das chuvas em tempo real.
* Integração com API do Climatempo para validação dos dados coletados.

## **Requisitos Funcionais (RF)**

* RF01 - A placa deve medir os níveis de chuva.
* RF02 - A placa deve enviar informações do nível da chuva para o servidor.
* RF03 - A placa deve alertar níveis alarmantes de chuva para os usuários.
* RF04 - O sistema deve emitir um sinal quando ajuda estiver a caminho.
* RF05 - O aplicativo deve permitir o cadastro de usuários.
* RF06 - O aplicativo deve permitir login dos usuários.
* RF07 - Após um temporal, as informações devem ser armazenadas.
* RF08 - A placa deve conferir dados com a API do Climatempo.

## **Requisitos Não Funcionais (RNF)**

* RNF01 - Apenas agentes de segurança pública podem emitir um sinal de pedido de ajuda.
* RNF02 - A placa enviará informações somente em caso de chuvas moderadas ou fortes.

## **Lista de Itens de Configurações (IC'S)**
| **ID**  | **Categoria** | **Item**                             | **Descrição**                                   |
|---------|---------------|--------------------------------------|-------------------------------------------------|
| IC01    | Hardware      | Placa IoT (ESP32)                    | Microcontrolador para comunicação via rede Wi-Fi, Bluetooth e integração com sensores.  |
| IC02    | Hardware      | Pluviômetro                          | Sensor responsável por medir a quantidade de precipitação. |
| IC03    | Hardware      | Microcontrolador para leitura e envio de dados | Controla a leitura dos sensores e envia os dados para a nuvem ou outros dispositivos. |
| IC04    | Hardware      | Sensores de pressão de água          | Sensores que medem a pressão da água em um determinado sistema. |
| IC05    | Software      | Aplicativo mobile para usuários      | Aplicativo que permite que usuários acessem os dados e configuram alertas. |
| IC06    | Software      | API de integração (Xweather)         | API que fornece dados meteorológicos em tempo real, usada para integração no sistema. |
| IC07    | Software      | Sistema de alertas                   | Sistema que envia notificações para os usuários quando eventos críticos são detectados. |
| IC08    | Software      | Banco de dados                       | Armazena e gerencia todos os dados coletados pelos sensores e outras informações do sistema. |
| IC09    | Documentação  | Canvas                               | Diagrama visual usado para descrever o modelo de negócios e os fluxos do sistema. |
| IC10    | Documentação  | Planejamento do Projeto              | Documento que detalha as etapas, cronograma e objetivos do projeto. |
| IC11    | Documentação  | Plano de Gestão de Configuração de Software | Estratégia para gerenciar versões, mudanças e a configuração do software ao longo do tempo. |
| IC12    | Documentação  | Modelagem de Processos de Negócio     | Descrição e análise dos processos de negócios envolvidos no projeto. |

## Cronograma de Desenvolvimento

![](https://github.com/Mazzaro0/EnchentesIOT/blob/98ba0458db8791f2cbff740acad6362895edbd44/CronogramaEnchentes.png)

## Conclusão

O **Enchentes IoT** é uma solução inovadora para mitigar os impactos das chuvas intensas no Brasil. Com um sistema acessível e eficiente, buscamos oferecer alertas em tempo real e melhorar a segurança da população. O sucesso do projeto depende do comprometimento da equipe e da colaboração entre cidadãos, agentes públicos e prefeituras.

## Equipe do Projeto

**Thiago Monteiro Tinoni** - Product Owner (P.O.)

**Angelo Gabriel Vasconcelos Baptista** - Desenvolvedor Frontend / Mobile

**Juan Caio Paronitti Galera** - Desenvolvedor Backend

**Giulliano Mazzaro de Camargo** - Desenvolvedor IoT / Firmware



