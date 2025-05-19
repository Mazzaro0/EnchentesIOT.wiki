# Políticas

## 4.1.1 Serviço Pluviômetro

- **Autenticação:** Não há, pois não é um serviço acessado diretamente por usuários.  
- **Autorização:** Não há, pois não é um serviço acessado diretamente por usuários.  
- **Criptografia:** Será utilizado AES-256 como algoritmo de criptografia para o tráfego de dados.  
- **Limites de uso:** Não possui limites de uso.  

---

## 4.1.2 Serviço Envio de Informações da Placa IOT

- **Autenticação:** Não há, pois não é um serviço acessado diretamente por usuários.  
- **Autorização:** Não há, pois não é um serviço acessado diretamente por usuários.  
- **Criptografia:** Será utilizado AES-256 como algoritmo de criptografia para o tráfego de dados.  
- **Limites de uso:** Não possui limites de uso.  

---

## 4.1.3 Serviço Login

- **Autenticação:** Será utilizado o sistema de autenticação do .gov, baseado nos protocolos OAuth 2.0 e OpenID Connect (OIDC).  
- **Autorização:** Poderá ser acessado por cidadãos e agentes de segurança.  
- **Criptografia:** RSA com SHA-256.  
- **Limites de uso:** 90 requisições por minuto.  

---

## 4.1.4 Serviço Enviar Ajuda

- **Autenticação:** Exige autenticação na plataforma.  
- **Autorização:** Poderá ser realizado por agentes de segurança.  
- **Criptografia:** Não é necessário, pois não há processamento de dados sensíveis.  
- **Limites de uso:** 10 requisições por minuto.  

---

## 4.1.5 Serviço Chuva

- **Autenticação:**  
  - Buscar relatório de chuva por área: Exige autenticação na plataforma.  
  - Registrar relatório de chuva por área: Não exige autenticação.  
- **Autorização:**  
  - Buscar relatório de chuva por área: Cidadãos e Agentes de segurança.  
  - Registrar relatório de chuva por área: Somente o sistema utilizará este recurso.  
- **Criptografia:** Não é necessário, pois não há processamento de dados sensíveis.  
- **Limites de uso:** 60 requisições por minuto.  

---

## 4.1.6 Serviço Área

- **Autenticação:**  
  - Registrar área com alerta de enchente: Não exige autenticação.  
  - Obter áreas com alerta de enchente: Exige autenticação na plataforma.  
- **Autorização:**  
  - Registrar área com alerta de enchente: Somente o sistema utilizará este recurso.  
  - Obter áreas com alerta de enchente: Cidadãos e Agentes de segurança.  
- **Criptografia:** Não é necessário, pois não há processamento de dados sensíveis.  
- **Limites de uso:** 60 requisições por minuto.  
