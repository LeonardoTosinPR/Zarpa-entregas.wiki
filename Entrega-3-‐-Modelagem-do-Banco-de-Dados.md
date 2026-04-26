# 🗄️ Banco de Dados

## 📌 Visão Geral

O banco de dados foi modelado para atender um sistema de entregas, contemplando o gerenciamento de clientes, entregadores, pedidos, produtos e comprovantes de entrega.

O modelo segue o paradigma relacional, garantindo integridade referencial e organização dos dados.

---

## 🧱 Modelo de Dados

O diagrama do banco pode ser acessado em:

🔗 https://dbdiagram.io/d/69e191e68089629684bb16f6

---

## 🗂️ Estrutura das Tabelas

### 👤 Clients

Tabela responsável por armazenar os dados dos clientes.

| Campo        | Tipo       | Descrição                    |
|--------------|-----------|------------------------------|
| id           | INT PK    | Identificador único          |
| name         | VARCHAR   | Nome do cliente              |
| email        | VARCHAR   | Email único                  |
| password     | VARCHAR   | Senha do usuário             |
| birth_date   | DATE      | Data de nascimento           |
| created_at   | TIMESTAMP | Data de criação              |

---

### 🚚 Couriers

Tabela que representa os entregadores do sistema.

| Campo         | Tipo       | Descrição                    |
|---------------|-----------|------------------------------|
| id            | INT PK    | Identificador único          |
| name          | VARCHAR   | Nome do entregador           |
| email         | VARCHAR   | Email único                  |
| password      | VARCHAR   | Senha                        |
| is_available  | BOOLEAN   | Disponibilidade              |
| created_at    | TIMESTAMP | Data de criação              |

---

### 📦 Orders

Tabela que armazena os pedidos realizados.

| Campo               | Tipo       | Descrição                         |
|---------------------|-----------|-----------------------------------|
| id                  | INT PK    | Identificador do pedido           |
| client_id           | FK        | Referência ao cliente             |
| courier_id          | FK        | Referência ao entregador          |
| pickup_address      | TEXT      | Endereço de coleta                |
| delivery_address    | TEXT      | Endereço de entrega               |
| status              | ENUM      | Status do pedido                  |
| payment_method      | ENUM      | Forma de pagamento                |
| shipping_fee        | DECIMAL   | Taxa de entrega                   |
| confirmation_code   | VARCHAR   | Código de confirmação             |
| created_at          | TIMESTAMP | Data de criação                   |

---

### 📸 Delivery Proofs

Tabela responsável pelos comprovantes de entrega.

| Campo        | Tipo       | Descrição                        |
|--------------|-----------|----------------------------------|
| id           | INT PK    | Identificador                    |
| order_id     | FK        | Referência ao pedido             |
| image_path   | VARCHAR   | Caminho da imagem                |
| created_at   | TIMESTAMP | Data do registro                 |

---

### 🛒 Products

Tabela que armazena os produtos disponíveis.

| Campo   | Tipo     | Descrição             |
|---------|----------|-----------------------|
| id      | INT PK   | Identificador         |
| name    | VARCHAR  | Nome do produto       |
| price   | DECIMAL  | Preço unitário        |

---

### 📑 Order_Product

Tabela associativa entre pedidos e produtos.

| Campo      | Tipo | Descrição            |
|------------|------|----------------------|
| order_id   | FK   | Referência ao pedido |
| product_id | FK   | Referência ao produto|
| quantity   | INT  | Quantidade           |

---

## 🔗 Relacionamentos

- Um cliente pode possuir vários pedidos (1:N)
- Um entregador pode estar associado a vários pedidos (1:N)
- Um pedido pertence a um cliente
- Um pedido pode estar vinculado a um entregador
- Um pedido pode conter vários produtos (N:N)
- Um produto pode estar presente em vários pedidos (N:N)
- Um pedido pode possuir vários comprovante de entrega (1:N)

---

## ⚙️ Regras de Negócio

- Emails de clientes e entregadores são únicos
- Todo pedido deve estar vinculado a um cliente válido
- O entregador pode ser atribuído posteriormente ao pedido
- O status do pedido define o andamento da entrega
- O comprovante de entrega está associado a um pedido
- A quantidade de produtos em um pedido deve ser maior que zero

---

## 📐 Decisões de Projeto

- Utilização de tabela associativa (`order_product`) para representar relacionamento N:N entre pedidos e produtos
- Separação da entidade de comprovante de entrega (`delivery_proofs`) da entidade de pedidos
- Uso de ENUM para padronização de status e métodos de pagamento
- Uso de timestamps para rastreamento de criação de registros
- Estrutura preparada para expansão com campos comentados

---

## LINK DE APRESENTAÇÃO

WILLIAM W. VEIGA - https://www.youtube.com/watch?v=x6n5gjYaxhE