# 📌 Entrega 2 - Diagrama de Atividades

## 📖 Introdução

O **Diagrama de Atividades** é um tipo de diagrama da UML utilizado para representar o fluxo de execução de processos dentro de um sistema. Ele descreve:

- Sequência de ações  
- Pontos de decisão  
- Interações entre atores (usuário, sistema, agentes externos)

Neste projeto, os diagramas foram utilizados para modelar o fluxo completo de um sistema de entrega envolvendo cliente, sistema e motoboy.

---

## 🎯 Objetivo

Modelar as principais funcionalidades do sistema, evidenciando:

- Interações entre os atores  
- Estados do pedido  
- Fluxo de execução ponta a ponta  

---

## 👥 Atores do Sistema

- **Cliente**: responsável por criar e acompanhar pedidos  
- **Sistema**: gerencia lógica, status e comunicação  
- **Motoboy**: responsável pela coleta e entrega  

---

## 🧩 Diagramas de Atividades

<img width="879" height="885" alt="{F1996763-2E33-4B98-A37D-FD9350EE0E01}" src="https://github.com/user-attachments/assets/1e8d1ccf-33f3-4a33-ae7b-8a7af210b1a1" />


[Link](https://drive.google.com/file/d/1wo6gliX5ZLBSyC8bhMJFfr354X6YrLSz/view?usp=sharing)

---

### 1️⃣ Cadastro de Pedido

**Descrição do fluxo:**

1. Cliente cria um pedido  
2. Sistema define status como *pendente*  
3. Sistema busca um motoboy disponível  
4. Motoboy decide aceitar ou não:
   - ❌ Não: pedido é recusado  
   - ✅ Sim:
     - Sistema gera código de entrega  
     - Pedido é atribuído ao motoboy  
     - Status atualizado para *aceito*  
     - Código de confirmação é exibido  

**Pontos importantes:**
- Primeira decisão crítica do fluxo (aceite do motoboy)
- Geração de código de entrega como elemento de controle

---

### 2️⃣ Entrega do Pedido

**Descrição do fluxo:**

1. Sistema envia informações ao motoboy  
2. Motoboy pode cancelar ou continuar:
   - ❌ Cancelar: status atualizado para *cancelado*  
   - ✅ Continuar:
     - Vai até o ponto de retirada  
     - Pedido entra em status *em rota*  
     - Segue até o destino  
     - Status atualizado para *entregue*  

3. Sistema exibe confirmação de entrega  

**Pontos importantes:**
- Fluxo contempla cancelamento em tempo de execução  
- Atualização contínua de status  

---

### 3️⃣ Validação da Entrega

**Descrição do fluxo:**

1. Motoboy insere código de confirmação  
2. Sistema valida o código:
   - ❌ Inválido: retorna para inserção  
   - ✅ Válido:
     - Confirmação exibida para cliente e motoboy  
     - Status atualizado para *entregue*  

**Pontos importantes:**
- Controle de segurança via código  
- Validação garante integridade da entrega  

---

## 🎥 Vídeo Explicativo

🔗 **Link do vídeo no YouTube:**  
(cole aqui o link)

**Conteúdo esperado do vídeo:**
- Explicação de cada diagrama  
- Fluxo geral do sistema  
- Justificativa das decisões modeladas  

---

## 📚 Referência

WAZLAWICK, Raul S. *Análise e Design Orientados a Objetos para Sistemas de Informação*. 3ª ed. Rio de Janeiro: GEN LTC, 2014.

---

## ✅ Considerações Finais

Os diagramas representam o fluxo completo do sistema de entrega, desde a criação do pedido até sua validação final, garantindo:

- Clareza no processo  
- Separação de responsabilidades  
- Controle de estados do pedido  

---