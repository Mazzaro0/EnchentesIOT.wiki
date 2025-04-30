
### UC01 – Captar Níveis de Chuva

**Descrição:**  
Esse caso de uso descreve como o Pluviômetro capta o nível da água da chuva.

**Ator:**  
Pluviômetro

**Pré-condição:**  
- Não especificado.

**Pós-condição:**  
- Não especificado.

**Fluxo principal:**  
1. O pluviômetro é ativado automaticamente pela chuva.  
2. O sensor do pluviômetro mede continuamente a precipitação em milímetros.  
3. O sensor valida se a captação é válida, evitando captações com anomalias.

**Fluxo alternativo:**  
- Não especificado.

---

### UC02 – Detectar Pressão da Água

**Descrição:**  
Esse caso de uso descreve como o Pluviômetro detecta a pressão da água da chuva.

**Ator:**  
Pluviômetro

**Pré-condição:**  
O pluviômetro deve ter sido ativado pela água da chuva.

**Pós-condição:**  
- Não especificado.

**Fluxo principal:**  
1. O pluviômetro mede continuamente a pressão da água em libras.  
2. O sensor valida se a captação é válida.

**Fluxo alternativo:**  
- Não especificado.

---

### UC03 – Criar JSON para Relatório da Chuva

**Descrição:**  
Esse caso de uso descreve como o microcontrolador irá criar o relatório da chuva.

**Ator:**  
Microcontrolador ESP32

**Pré-condição:**  
O pluviômetro deve ter captado informações da chuva.

**Pós-condição:**  
O JSON criado deve ser utilizado no relatório de enchente.

**Fluxo principal:**  
1. O microcontrolador requisita informações da chuva ao pluviômetro.  
2. O microcontrolador valida e corrige valores incomuns de chuva.  
3. O microcontrolador organiza as informações em um JSON e armazena para o relatório de enchente.

**Fluxo alternativo:**  
- Não especificado.

---

### UC04 – Criar JSON para Relatório de Enchente

**Descrição:**  
Esse caso de uso descreve como o microcontrolador irá criar o relatório e enviar para os usuários.

**Ator:**  
Microcontrolador ESP32

**Pré-condição:**  
O relatório da chuva em JSON deve estar criado.

**Pós-condição:**  
- Não especificado.

**Fluxo principal:**  
1. O microcontrolador acessa o JSON com dados da chuva salvo em buffer.  
2. O microcontrolador adiciona informações de possível enchente.  
3. O microcontrolador envia para o sistema o JSON.

**Fluxo alternativo:**  
- Não especificado.

---

### UC05 – Realizar Login

**Descrição:**  
Esse caso de uso descreve como o usuário (Agente de segurança ou cidadão) realizará login na plataforma.

**Ator:**  
Cidadão

**Pré-condição:**  
O cidadão deve possuir conta no site ".gov".

**Pós-condição:**  
- Não especificado.

**Fluxo principal:**  
1. O cidadão interage e é redirecionado para a página de autenticação ".gov".  
2. O cidadão realiza login no site ".gov".  
3. A API do governo o autentica, dando um token de autenticação para o mesmo.  
4. O usuário é logado na plataforma.

**Fluxo alternativo:**  
- Não especificado.

---

### UC06 – Buscar Áreas com Alerta de Enchente

**Descrição:**  
Esse caso de uso descreve como o usuário irá acessar dados sobre áreas com alerta de enchente.

**Ator:**  
Cidadão

**Pré-condição:**  
O usuário deve estar autenticado na plataforma.

**Pós-condição:**  
- Não especificado.

**Fluxo principal:**  
1. O cidadão acessa a área de “enchentes” no aplicativo.  
2. O sistema filtra as áreas para as próximas ao cidadão.  
3. O cidadão analisa se sua área irá encher.

**Fluxo alternativo:**  
- Não especificado.

---

### UC07 – Registrar Alerta de que Ajuda Está Chegando

**Descrição:**  
Esse caso de uso descreve como o agente de segurança pública irá alertar aos cidadãos em perigo de que a ajuda está chegando.

**Ator:**  
Agente de segurança e Cidadão

**Pré-condição:**  
O agente deve estar autenticado na plataforma.

**Pós-condição:**  
- Não especificado.

**Fluxo principal:**  
1. O agente executa o caso de uso **Buscar áreas com alerta de enchente**.  
2. O agente seleciona a área próximo a ele que irá prestar ajuda.  
3. O agente emite o alerta de que a ajuda está chegando.

**Fluxo alternativo:**  
- Não especificado.

---

### UC08 – Analisar Relatórios de Chuva

**Descrição:**  
Esse caso de uso descreve como o cidadão poderá analisar relatórios de chuva perto de sua região, para se preparar para próximas chuvas fortes.

**Ator:**  
Cidadão

**Pré-condição:**  
O cidadão deve estar autenticado na plataforma.

**Pós-condição:**  
- Não especificado.

**Fluxo principal:**  
1. O cidadão acessa a área de “relatórios” no aplicativo.  
2. O sistema filtra relatórios perto de sua região.  
3. O cidadão analisa os relatórios.

**Fluxo alternativo:**  
- Não especificado.
