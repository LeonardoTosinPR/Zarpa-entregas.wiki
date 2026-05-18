# Entrega 4.2 – CRUD de Pedidos

---

# Objetivo da Funcionalidade

A funcionalidade de CRUD de pedidos foi desenvolvida para permitir o gerenciamento completo das entregas dentro da plataforma Zarpa Entregas.

Com essa funcionalidade, o sistema permite:

- Criar pedidos;
- Visualizar pedidos cadastrados;
- Atualizar informações;
- Excluir pedidos;
- Aceitar entregas;
- Recusar entregas;
- Controlar permissões por tipo de usuário;
- Gerenciar status das entregas;
- Gerar notificações automáticas.

Além disso, o CRUD foi integrado diretamente ao sistema de autenticação e autorização desenvolvido anteriormente.

---

# Organização da Wiki

## Informações da Entrega

| Item | Link |
|---|---|
| Repositório | https://github.com/LeonardoTosinPR/Zarpa-entregas |
| Vídeo de Demonstração | *https://youtu.be/7Db4HXHEJ3U* |
| Link da PR | https://github.com/LeonardoTosinPR/Zarpa-entregas/pull/21 |

---

# Demonstração Prática no Sistema

## Tentativa de cadastro com dados incorretos

O sistema realiza validações antes de salvar um pedido.

### Validações implementadas

- Campos obrigatórios;
- Status válidos;
- Método de pagamento válido;
- Distância maior ou igual a zero;
- Tamanho de pacote válido;
- Restrição de entregador sem pedido aceito.

### Exemplo

```php
[
    "pickup_address" => "",
    "delivery_address" => "",
    "distance_km" => -5
]
```

### Resultado esperado

O sistema impede o cadastro e exibe mensagens de erro.

---

## Tentativa de cadastro bem-sucedida

### Exemplo

```php
[
    "pickup_address" => "Rua A",
    "delivery_address" => "Rua B",
    "package_size" => "medio",
    "distance_km" => 15,
    "payment_method" => "pix"
]
```

### Resultado esperado

O pedido é salvo corretamente no banco de dados.

---

## Tentativa de atualização com dados incorretos

### Exemplo

```php
[
    "status" => "inexistente"
]
```

### Resultado esperado

A atualização é bloqueada pelo sistema.

---

## Tentativa de atualização bem-sucedida

### Exemplo

```php
[
    "status" => "em rota"
]
```

### Resultado esperado

O pedido é atualizado corretamente.

---

## Listagem de todos os registros

A funcionalidade permite:

- Visualização de pedidos;
- Controle de acesso por usuário;
- Listagem personalizada;
- Ordenação por data de criação.

---

## Remoção de registro

Pedidos podem ser removidos por administradores ou pelo próprio cliente.

### Resultado esperado

O pedido é removido corretamente.

---

## Fluxo de aceite de pedido

Entregadores podem aceitar pedidos pendentes.

### Resultado esperado

O pedido passa para o status:

```text
aceito
```

e recebe o ID do entregador responsável.

---

## Fluxo de recusa de pedido

Entregadores podem devolver pedidos para a fila de pendentes.

### Resultado esperado

O pedido volta para:

```text
pendente
```

---

## Finalização de entrega

Quando um pedido é marcado como entregue:

- O cliente recebe uma notificação;
- O pedido é removido automaticamente.

---

# Explicação do Conceito

## Definição de CRUD

CRUD representa quatro operações fundamentais:

| Operação | Descrição |
|---|---|
| Create | Criar registros |
| Read | Ler registros |
| Update | Atualizar registros |
| Delete | Excluir registros |

---

## Definição de MVC

O projeto utiliza arquitetura MVC (Model-View-Controller).

### Model

Responsável pela lógica de negócio e acesso ao banco de dados.

### View

Responsável pela interface visual.

### Controller

Responsável pelo fluxo da aplicação e tratamento das requisições.

---

## Comparação com MVP, MVVM e HMVC

| Arquitetura | Característica |
|---|---|
| MVC | Separação em Model, View e Controller |
| MVP | Presenter controla a View |
| MVVM | Comunicação via Data Binding |
| HMVC | Estrutura modular baseada em MVC |

---

## Vantagens do MVC

- Organização do projeto;
- Reutilização de código;
- Facilidade de manutenção;
- Escalabilidade;
- Separação de responsabilidades.

---

# Demonstração do Banco de Dados

## Estrutura principal do model Order

```php
protected static array $columns = [
    'client_id',
    'courier_id',
    'pickup_address',
    'delivery_address',
    'package_size',
    'is_fragile',
    'distance_km',
    'status',
    'payment_method',
    'shipping_fee',
    'confirmation_code',
    'created_at'
];
```

---

# Explicação do Código

## Fluxo de execução do CRUD

```text
Usuário → Rotas → OrdersController → Order Model → Banco de Dados
```

---

## Tentativa de cadastro com dados corretos

O método:

```php
create(Request $request)
```

é responsável por:

1. Receber os dados do formulário;
2. Validar permissões;
3. Criar o objeto Order;
4. Persistir os dados;
5. Redirecionar o usuário.

---

## Tentativa de atualização com dados incorretos

O método:

```php
update(Request $request)
```

realiza:

- Controle de permissões;
- Atualização de atributos;
- Validação;
- Salvamento;
- Finalização automática quando entregue.

---

## Listagem de registros

O método:

```php
index()
```

realiza:

- Filtragem de pedidos visíveis;
- Controle de acesso;
- Ordenação por data;
- Renderização da View.

---

## Explicação do Controle de Permissões

As permissões são controladas pelos métodos:

```php
canBeViewedBy()
canBeEditedBy()
canBeAcceptedBy()
canBeDeletedBy()
canBeRefusedBy()
```

Esses métodos garantem segurança e isolamento dos pedidos conforme o tipo de usuário.

---

## Explicação do cálculo de frete

O valor do frete é calculado automaticamente pelo método:

```php
calculateShippingFee()
```

O cálculo considera:

- Tamanho do pacote;
- Distância da entrega;
- Taxa adicional para itens frágeis.

### Exemplo da lógica

```php
$basePrice + $fragileFee + $distanceFee
```

---

## Explicação do sistema de notificações

Quando um pedido é marcado como entregue:

- Uma notificação é criada para o cliente;
- O pedido é removido automaticamente do sistema.

Método utilizado:

```php
Notification::createFor()
```

---

# Explicação do Funcionamento do Framework

## Métodos save

Arquivo:

```text
core/Database/ActiveRecord/Model.php
```

Responsável por salvar registros no banco de dados.

---

## Métodos destroy

Arquivo:

```text
core/Database/ActiveRecord/Model.php
```

Responsável pela remoção de registros.

---

## Métodos findById

Arquivo:

```text
core/Database/ActiveRecord/Model.php
```

Responsável pela busca de registros utilizando ID.

---

## Métodos where

Arquivo:

```text
core/Database/ActiveRecord/Model.php
```

Responsável por consultas condicionais.

---

## Validações

Arquivo:

```text
lib/Validations.php
```

Utilizado para:

- Campos obrigatórios;
- Inclusão de valores;
- Valores numéricos;
- CPF;
- Email;
- Datas.

---

## FlashMessage

Arquivo:

```text
Lib/FlashMessage.php
```

Responsável pelas mensagens exibidas ao usuário.

---

# Rotas

## Uso do padrão RESTful

### Exemplo

```php
Router::get('/orders', 'OrdersController@index');

Router::get('/orders/new', 'OrdersController@new');

Router::post('/orders', 'OrdersController@create');

Router::get('/orders/{id}', 'OrdersController@show');

Router::get('/orders/{id}/edit', 'OrdersController@edit');

Router::put('/orders/{id}', 'OrdersController@update');

Router::delete('/orders/{id}', 'OrdersController@destroy');
```

---

# Testes Automatizados

## Testes de Aceitação (Codeception)

### Cenários testados

- Cadastro válido;
- Cadastro inválido;
- Atualização válida;
- Atualização inválida;
- Exclusão de pedidos;
- Aceite de pedidos;
- Recusa de pedidos;
- Controle de permissões.

---

## Testes de Acesso (Teste de controller)

Rotas privadas não podem ser acessadas por usuários sem autenticação.

### Resultado esperado

Usuários não autenticados recebem bloqueio de acesso.

---

## Testes Unitários

### Métodos testados

- Validações do model Order;
- Cálculo de frete;
- Controle de permissões;
- Métodos auxiliares;
- Métodos do controller.

---

# Pull Request (PR)

## Informações do PR

| Item | Descrição |
|---|---|
| Título do PR | feat: CRUD de pedidos |
| Nome da branch | feature/orders-crud |
| GitHub Actions | Pipeline executada com sucesso |

---

# Conclusão

A entrega 4.2 implementa um CRUD completo de pedidos utilizando arquitetura MVC e Active Record.

A funcionalidade possui:

- Controle de permissões;
- Validações;
- Fluxo completo de entregas;
- Controle de status;
- Sistema de notificações;
- Integração com autenticação;
- Organização RESTful.

O sistema garante segurança, organização e escalabilidade para o gerenciamento das entregas da plataforma Zarpa.