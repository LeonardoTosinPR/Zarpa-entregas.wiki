# Entrega 1: Definição do Projeto

## 1. O Tema
**Zarpa: Sistema de Logística Last Mile Descentralizada**

O projeto foca na resolução de gargalos logísticos enfrentados por **pequenos e médios estabelecimentos gastronômicos** e **entregadores independentes**.
Atualmente, esses estabelecimentos sofrem com a gestão manual ineficiente (Whatsapp/Papel) ou com as altas taxas cobradas por grandes marketplaces, que reduzem a margem de lucro. Do outro lado, entregadores enfrentam rotas mal planejadas e ociosidade. O tema central é a **otimização operacional e redução de custos** através da tecnologia.

## 2. Descrição do Sistema
O **Zarpa** é uma aplicação web de gestão logística que conecta o estabelecimento ao entregador. O sistema deve permitir o cadastro de pedidos, despacho inteligente e prestação de contas.

### Funcionalidades Principais (Mapeamento com Requisitos da Disciplina)

* **Controle de Acesso (ACL):**
    * **Área Administrativa:** Acesso para o Gestor do Restaurante (CRUD de pedidos, gestão financeira).
    * **Área Restrita:** Acesso para o Entregador (Visualização de fila de entregas, histórico de corridas).
* **Gestão de Pedidos (CRUD Completo):**
    * O sistema permitirá criar, visualizar, editar e remover pedidos de entrega, contendo status (Pendente, Em Rota, Entregue), valores e endereços.
* **Comprovantes de Entrega (Galeria 1xN):**
    * Implementação de upload seguro de imagens. Um pedido poderá ter várias fotos associadas (ex: foto do produto entregue, foto da máquina de cartão), caracterizando a relação **Um para Muitos**.
* **Preferências de Região (Relação NxN):**
    * O sistema gerenciará quais entregadores atendem quais bairros. Um entregador pode atender vários bairros, e um bairro pode ser atendido por vários entregadores, caracterizando a relação **Muitos para Muitos**.
* **Fila de Despacho em Tempo Real (AJAX):**
    * Utilização de requisições assíncronas para atualizar a lista de pedidos disponíveis para os entregadores sem a necessidade de recarregar a página (F5), melhorando a experiência do usuário.

## 3. Impacto Esperado
* **Eficiência:** Redução do tempo ocioso dos entregadores e agilidade no despacho dos pedidos (pratos chegam mais quentes ao cliente).
* **Economia:** Eliminação de intermediários, permitindo que o restaurante mantenha sua margem de lucro e o entregador receba um valor justo.
* **Organização:** Substituição de processos informais (anotações em caderno) por um sistema auditável e seguro.

## 4. Requisitos Técnicos e Tecnologias
O projeto seguirá rigorosamente as restrições impostas pela disciplina, não utilizando frameworks full-stack (como Laravel).

| Tecnologia | Justificativa |
| :--- | :--- |
| **Linguagem PHP 8** | Implementação orientada a objetos seguindo o padrão **MVC** (Model-View-Controller) construído do zero, conforme ensinado em aula. |
| **MySQL 8.0** | Banco de dados relacional para persistência dos dados e modelagem das relações 1xN e NxN. |
| **Docker & Compose** | Padronização do ambiente de desenvolvimento, garantindo que a aplicação rode em qualquer máquina sem dependências externas. |
| **HTML5/CSS3/JS** | Front-end nativo. Uso de **JavaScript Vanilla** e **Fetch API** para as funcionalidades AJAX. |
| **Testes** | **PHPUnit** para testes unitários das classes de negócio e **Codeception** para testes de aceitação (E2E). |
| **GitHub Actions** | Pipeline de CI para verificação automática de qualidade de código. |

## 5. Vídeo de Apresentação
Abaixo, a equipe apresenta a proposta do sistema e detalha os itens acima:

[**LINK PARA O VÍDEO NO YOUTUBE AQUI**] //colocar depois
*(O vídeo deve conter a participação de todos os membros da equipe)*