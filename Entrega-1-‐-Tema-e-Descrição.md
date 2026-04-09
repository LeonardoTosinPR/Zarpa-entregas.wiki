# Entrega 1: Definição do Projeto

## 1. Tema

**Zarpa: Sistema de Logística Last Mile Descentralizada**

O projeto aborda a organização e otimização de entregas urbanas realizadas por entregadores independentes. Atualmente, muitas entregas são gerenciadas de forma informal por meio de aplicativos de mensagens ou anotações manuais, o que dificulta o controle de pedidos, acompanhamento das entregas e gestão das rotas.

Além disso, os sistemas tradicionais de delivery normalmente operam com rotas dedicadas para cada pedido, o que pode gerar trajetos ineficientes, maior tempo de entrega e aumento dos custos operacionais. Em muitos casos, um entregador poderia realizar múltiplas entregas em um mesmo trajeto, porém a falta de organização e visibilidade das rotas impede esse tipo de otimização.

Diante desse cenário, o projeto propõe o desenvolvimento de um sistema que permita organizar entregas de forma descentralizada, possibilitando que entregadores aceitem pedidos e encaixem novas entregas ao longo de suas rotas quando houver compatibilidade de trajeto.

---

## 2. Descrição do Sistema

O **Zarpa** é uma aplicação web voltada para a gestão e organização de entregas realizadas por entregadores independentes. O sistema permite que usuários registrem pedidos de entrega e que entregadores visualizem e aceitem essas solicitações.

Um dos diferenciais do sistema é permitir o **encaixe de múltiplas entregas em um mesmo trajeto**, quando os destinos forem compatíveis com a rota do entregador. Dessa forma, busca-se aumentar a eficiência logística, reduzindo deslocamentos desnecessários e melhorando o aproveitamento das rotas.

O sistema será desenvolvido utilizando o **padrão arquitetural MVC (Model-View-Controller)**, permitindo uma separação clara entre lógica de negócio, interface do usuário e controle das requisições.

---

## 3. Funcionalidades Principais

### Controle de Acesso (ACL)

O sistema possuirá diferentes níveis de acesso para os usuários:

- **Administrador**
  - Gerenciamento geral do sistema
  - Visualização de entregas cadastradas
  - Monitoramento das atividades

- **Usuário (Solicitante de Entrega)**
  - Cadastro de pedidos de entrega
  - Acompanhamento do status da entrega
  - Histórico de pedidos

- **Entregador**
  - Visualização de entregas disponíveis
  - Aceite de pedidos
  - Visualização da rota atual
  - Possibilidade de encaixar novas entregas no trajeto

---

### Gestão de Pedidos (CRUD Completo)

O sistema permitirá a gestão completa de pedidos de entrega, incluindo:

- criação de pedidos
- visualização de pedidos
- edição de pedidos
- remoção de pedidos

Cada pedido conterá informações como:

- endereço de coleta
- endereço de entrega
- descrição do item
- valor da entrega
- status do pedido

Status possíveis:

- **Pendente**
- **Aceito**
- **Em Rota**
- **Entregue**
- **Cancelado**
- **Recusado**
- **Nova tentativa** 

---

### Encaixe de Entregas no Trajeto

O sistema permitirá que entregadores adicionem novas entregas à sua rota atual, desde que o destino seja compatível com o trajeto em andamento.

Essa funcionalidade permitirá:

- melhor aproveitamento do deslocamento do entregador
- redução de custos operacionais
- possibilidade de entregas mais baratas para os usuários

---

### Comprovantes de Entrega (Relação 1:N)

Cada entrega poderá possuir múltiplos comprovantes associados, armazenados como imagens.

Exemplos:

- foto da entrega realizada
- confirmação do recebimento
- registro do produto entregue

Esse relacionamento caracteriza uma relação **um para muitos (1:N)** entre pedidos e comprovantes.

---

### Preferências de Região (Relação N:N)

O sistema permitirá cadastrar as regiões ou bairros atendidos por cada entregador.

Relacionamento:

- um **entregador pode atender vários bairros**
- um **bairro pode ser atendido por vários entregadores**

Caracterizando uma relação **muitos para muitos (N:N)**.

---

### Atualização Dinâmica de Pedidos (AJAX)

A interface do entregador exibirá pedidos disponíveis e atualizações de rota utilizando requisições assíncronas (AJAX).

Isso permitirá:

- atualização da lista de pedidos em tempo real
- melhor experiência do usuário
- redução da necessidade de recarregar páginas

---

## 4. Arquitetura do Sistema

O sistema será desenvolvido seguindo o padrão **MVC (Model-View-Controller)**.

### Model

Responsável pela lógica de negócio e manipulação dos dados do sistema.

Exemplos:

- Usuário
- Entregador
- Pedido
- Região
- Comprovante de entrega

### View

Responsável pela interface apresentada ao usuário.

Utilizará tecnologias web como:

- HTML5
- CSS3
- JavaScript

### Controller

Responsável por intermediar as requisições entre **Model** e **View**, processando as ações do usuário e coordenando as respostas da aplicação.

---

## 5. Impacto Esperado

### Maior Eficiência Logística

A possibilidade de encaixar entregas no trajeto pode reduzir deslocamentos desnecessários e aumentar o aproveitamento das rotas.

### Redução de Custos

Ao permitir múltiplas entregas em um mesmo trajeto, o sistema pode contribuir para a redução do custo médio das entregas.

### Organização das Operações

A plataforma digital substitui processos informais, oferecendo registros estruturados das entregas realizadas.

---

## 6. Requisitos Técnicos e Tecnologias

O projeto será desenvolvido respeitando as restrições da disciplina, evitando o uso de frameworks full-stack.

| Tecnologia | Justificativa |
|---|---|
| **PHP 8** | Implementação da aplicação utilizando programação orientada a objetos e padrão MVC desenvolvido manualmente |
| **MySQL 8.0** | Persistência e gerenciamento dos dados da aplicação |
| **Docker e Docker Compose** | Padronização do ambiente de desenvolvimento |
| **HTML5 / CSS3** | Estrutura e estilização da interface |
| **JavaScript (Fetch API / AJAX)** | Atualizações dinâmicas da interface |
| **PHPUnit** | Testes unitários da lógica de negócio |
| **Codeception** | Testes de aceitação da aplicação |
| **GitHub Actions** | Integração contínua e verificação automática do código |

---

## 7. Vídeo de Apresentação

A equipe apresenta a proposta do sistema e detalha os principais aspectos do projeto no vídeo disponível no link abaixo:

📹 **[Link para o vídeo no YouTube]**

(O vídeo deve conter a participação de todos os membros da equipe.)