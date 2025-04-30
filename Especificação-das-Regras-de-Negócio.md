- **RN01 - Autenticação de Usuários:**  
  Somente usuários autenticados na plataforma poderão acessar informações sobre enchentes e emitir alertas. 

- **RN02 – Autenticação de Agentes:**  
  Somente agentes de segurança pública autenticados na plataforma poderão emitir alertas. 

- **RN03 - Captação de Dados Meteorológicos:**  
  O pluviômetro deve medir continuamente a precipitação e a pressão da água da chuva, garantindo a validade dos dados antes de enviá-los ao sistema.

- **RN04 - Emissão de Alertas:**  
  Sempre que os sensores detectarem níveis críticos de precipitação ou pressão da água, o sistema deve gerar e enviar um alerta automaticamente para os usuários cadastrados e autoridades competentes.

- **RN05 - Identificação de Áreas de Risco:**  
  O sistema deve cruzar os dados coletados com informações geográficas para identificar e alertar sobre regiões com alto risco de enchentes e informar com antecedência os usuários.

- **RN06 - Notificação de Ajuda em Andamento:**  
  O agente de segurança pode emitir um alerta informando aos cidadãos que a equipe de resgate está a caminho para a sua região.

- **RN07 - Priorização de Áreas Críticas:**  
  Em caso de múltiplos alertas simultâneos, o sistema irá prever as regiões mais afetadas e informar os agentes de segurança pública sobre as regiões de maior risco, baseando-se em dados históricos e previsão meteorológica.

---

### 5.2 Especificação de Requisitos Não Funcionais

- **RNF01 – Restrição da Notificação de Ajuda:**  
  Apenas agentes de segurança pública podem emitir o sinal de chegada da ajuda, evitando alarmes falsos de assistência ou evacuação.

- **RNF02 – Restrição do Envio de Informações sobre Chuva:**  
  A placa enviará notificações apenas em casos de chuva moderada ou forte, evitando gerar preocupação desnecessária para a população.
