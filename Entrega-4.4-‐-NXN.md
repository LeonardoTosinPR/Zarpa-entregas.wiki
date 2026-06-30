<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Entrega N:N – Etiquetas em Pedidos (Relação Muitos-para-Muitos)</h1>
<hr>
<h1>Objetivo da Funcionalidade</h1>
<p>A funcionalidade de etiquetas (tags) permite classificar pedidos com marcadores como "urgente", "frágil" ou "presente". Um pedido pode ter várias etiquetas, e uma mesma etiqueta pode estar vinculada a vários pedidos — uma relação N:N, resolvida com uma tabela associativa (pivot).</p>
<p>Com essa funcionalidade, o sistema permite:</p>
<ul>
<li>Cadastrar e remover etiquetas (administrador);</li>
<li>Vincular uma ou mais etiquetas a um pedido;</li>
<li>Visualizar as etiquetas vinculadas diretamente na página do pedido;</li>
<li>Remover o vínculo entre uma etiqueta e um pedido.</li>
</ul>
<hr>
<h1>Organização da Wiki</h1>
<h2>Informações da Entrega</h2>

Item | Link
-- | --
Repositório | https://github.com/LeonardoTosinPR/Zarpa-entregas
Link da PR | https://github.com/LeonardoTosinPR/Zarpa-entregas/pull/24
Link do video | https://youtu.be/wpdc5e_cvb8

</body></html><!--EndFragment-->
</body>
</html>


### Comando para popular o banco
 
```bash
docker compose exec db mysql -u root -e "DROP DATABASE IF EXISTS zarpa_development; CREATE DATABASE zarpa_development CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;"
docker compose exec db mysql -u root zarpa_development < database/schema.sql
docker compose exec php php database/Populate/populate.php
```
 
### Dados de acesso após popular
 
| Usuário | E-mail | Senha |
|---|---|---|
| Admin | admin@zarpa.com | admin123 |
| Cliente | joao@zarpa.com | password123 |
| Entregador | william@zarpa.com | password123 |
 
---
 
# Demonstração Prática no Sistema
 
## Cadastro de etiqueta (admin)
 
O administrador acessa o menu **Etiquetas**, preenche nome e cor, e clica em **Criar**.
 
### Resultado esperado
 
> *"Etiqueta criada com sucesso."*
 
A etiqueta aparece listada em `/tags`.
 
---
 
## Vincular etiqueta a um pedido
 
O cliente dono do pedido (ou o admin) acessa a página do pedido, seleciona uma etiqueta disponível no campo **Vincular etiqueta** e clica em **Adicionar**.
 
### Validações implementadas
 
- Usuário precisa ter permissão sobre o pedido (`canManageTagsBy`);
- `tag_id` precisa existir;
- A etiqueta não pode já estar vinculada ao pedido (checagem com `exists()` antes do `attach()`).
### Resultado esperado
 
> *"Etiqueta vinculada ao pedido."*
 
A etiqueta aparece como badge colorido na seção "Etiquetas" do pedido e some da lista de etiquetas disponíveis para aquele pedido.
 
---
 
## Visualização das etiquetas
 
As etiquetas vinculadas são exibidas como badges na página do pedido, visíveis para cliente, admin e entregador.
 
---
 
## Remoção do vínculo
 
O usuário autorizado clica no **✕** ao lado da etiqueta e confirma o popup.
 
### Resultado esperado
 
> *"Etiqueta removida do pedido."*
 
A seção exibe:
 
> *"Nenhuma etiqueta vinculada."*
 
---
 
## Remoção da etiqueta (admin)
 
O administrador remove a etiqueta na tela `/tags`.
 
### Resultado esperado
 
> *"Etiqueta removida. Os vínculos com os pedidos também foram apagados."*
 
---
 
# Demonstração da Integridade das Relações
 
*(Pode ser demonstrado diretamente no banco de dados)*
 
- Excluir a etiqueta. A exclusão de uma `Tag` deve remover automaticamente os vínculos em `order_tags` (cascata via `ON DELETE CASCADE`), sem lançar erro nem deixar registros órfãos na tabela pivot.
- Tentar vincular uma etiqueta inexistente a um pedido (`tag_id` inválido) e mostrar que o sistema rejeita com mensagem de erro, sem quebrar.
- Tentar vincular a mesma etiqueta duas vezes ao mesmo pedido e mostrar que a constraint `UNIQUE (order_id, tag_id)` garante a integridade mesmo se a checagem da aplicação fosse contornada.
---
 
# Banco de Dados
 
## Nova tabela: `tags`
 
```sql
CREATE TABLE tags (
    id         INT AUTO_INCREMENT PRIMARY KEY,
    name       VARCHAR(100) NOT NULL UNIQUE,
    color      VARCHAR(20) NOT NULL DEFAULT 'secondary',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
) ENGINE=InnoDB;
```
 
## Nova tabela (pivot): `order_tags`
 
```sql
CREATE TABLE order_tags (
    order_id    INT NOT NULL,
    tag_id      INT NOT NULL,
    created_at  TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE KEY uk_order_tags_order_tag (order_id, tag_id),
    CONSTRAINT fk_order_tags_order
        FOREIGN KEY (order_id) REFERENCES orders(id) ON DELETE CASCADE,
    CONSTRAINT fk_order_tags_tag
        FOREIGN KEY (tag_id) REFERENCES tags(id) ON DELETE CASCADE
) ENGINE=InnoDB;
```
 
> ⚠️ Estrutura reconstruída por inferência (comportamento observado + commit). Confirme contra o `schema.sql` real antes de publicar.
 
### Relacionamento
 
Um pedido pode ter **zero ou muitas** etiquetas, e uma etiqueta pode estar em **zero ou muitos** pedidos (`N:N`). O vínculo é representado pela tabela `order_tags`. Ao deletar uma `Tag` ou um `Order`, os vínculos correspondentes são removidos em cascata (`ON DELETE CASCADE`).
 
---
 
# Explicação de Conceitos
 
*Para cada conceito, apresentar uma referência de livro (ex.: Elmasri & Navathe, "Sistemas de Banco de Dados"; ou Silberschatz, Korth & Sudarshan, "Sistema de Banco de Dados").*
 
- **Relação N:N**: segundo Elmasri e Navathe, relacionamentos N:N no modelo relacional são implementados por uma relação associativa (tabela intermediária) contendo as chaves das duas entidades. Aqui, essa tabela é `order_tags`, com `order_id` e `tag_id`.
- **Chave Estrangeira (FK)**: coluna que referencia a chave primária de outra tabela, garantindo que o valor armazenado corresponda a um registro existente. `order_tags.order_id` referencia `orders.id`, e `order_tags.tag_id` referencia `tags.id`.
- **Constraint UNIQUE (índice único composto)**: restrição que impede a existência de duas linhas com a mesma combinação de valores. Em `order_tags`, a `UNIQUE (order_id, tag_id)` impede que o mesmo par pedido+etiqueta seja inserido mais de uma vez.
- **ON DELETE CASCADE**: ação automática do banco que remove as linhas dependentes quando o registro referenciado é apagado. Ao deletar uma `Tag`, todos os vínculos em `order_tags` somem junto — por isso exclusões precisam ser intencionais.
- **Tabela associativa (pivot)**: tabela que não representa uma entidade do mundo real; existe só para guardar os pares de FKs das duas entidades relacionadas em N:N.
---
 
# Explicação do Código
 
## Fluxo de execução do código (Relação N:N)
 
```text
Vinculação da etiqueta:
OrdersController::attachTag()
  → valida permissão (canManageTagsBy)
  → busca a Tag pelo tag_id
  → verifica duplicidade com $order->tags()->exists($tagId)
  → $order->tags()->attach($tagId)
```
 
```text
Visualização das etiquetas:
orders/show.phtml chama $order->tags()->get()
  → dispara JOIN com a pivot order_tags
  → devolve os objetos Tag vinculados ao pedido
```
 
```text
Remoção do vínculo:
OrdersController::detachTag()
  → valida permissão (canManageTagsBy)
  → $order->tags()->detach($tagId)
  → remove apenas a linha em order_tags (não apaga a Tag nem o Order)
```
 
---
 
## Explicação do Funcionamento do Framework
 
### `BelongsToMany` — Arquivo: `core/Database/ActiveRecord/BelongsToMany.php`
 
| Trecho | Descrição |
|---|---|
| Construtor | Recebe o model "dono" da relação, a classe do model relacionado, o nome da tabela pivot e as duas colunas de FK (local e estrangeira) |
| `get()` | Monta um JOIN entre a tabela do model relacionado e a tabela pivot, filtrando pelo id do model atual, e devolve a coleção de objetos relacionados |
| `attach()` / `detach()` / `exists()` | Inserem, removem e verificam a existência de uma linha na tabela pivot para o par (id atual, id relacionado) |
 
### Declaração da relação nos models
 
```php
// app/Models/Order.php
public function tags(): BelongsToMany
{
    return $this->belongsToMany(Tag::class, 'order_tags', 'order_id', 'tag_id');
}
```
 
```php
// app/Models/Tag.php
public function orders(): BelongsToMany
{
    return $this->belongsToMany(Order::class, 'order_tags', 'tag_id', 'order_id');
}
```
 
---
 
## Novas rotas
 
Arquivo: `config/routes.php`
 
```php
GET    /tags                          → TagsController::index
POST   /tags                          → TagsController::create
DELETE /tags/{id}                     → TagsController::destroy
 
POST   /orders/{id}/tags              → OrdersController::attachTag
DELETE /orders/{id}/tags/{tag_id}     → OrdersController::detachTag
```
 
> ⚠️ Caminhos inferidos pelos nomes de rota usados nas views (`tags.index`, `order_tags.create`, `order_tags.destroy`). Confirme contra `config/routes.php` antes de publicar.
 
---
 
## Fluxo no controller
 
Arquivo: `app/Controllers/OrdersController.php`
 
**Vincular:**
```text
POST /orders/{id}/tags
  → verifica permissão (canManageTagsBy)
  → busca a Tag, valida existência
  → verifica duplicidade (exists)
  → $order->tags()->attach($tagId)
  → redirect com flash de sucesso ou erro
```
 
**Remover:**
```text
DELETE /orders/{id}/tags/{tag_id}
  → verifica permissão (canManageTagsBy)
  → $order->tags()->detach($tagId)
  → redirect com flash de sucesso
```
 
Arquivo: `app/Controllers/TagsController.php`
 
**Criar / Remover etiqueta:**
```text
POST   /tags       → valida se usuário é admin → cria Tag → flash de sucesso/erro
DELETE /tags/{id}  → valida se usuário é admin → Tag::destroy() → flash de sucesso
```
 
---
 
# Testes Automatizados
 
## Testes de Aceitação (Codeception)
 
| Arquivo | Cenário |
|---|---|
| `tests/Acceptance/Tags/OrderTagsCest.php` | Vincular, visualizar e remover etiqueta de um pedido (fluxo do usuário) |
| `tests/Acceptance/Tags/TagsAccessCest.php` | Valida segurança/autorização: apenas admin/dono do pedido gerencia etiquetas |
| `tests/Acceptance/Tags/TagsCest.php` | Cadastro e remoção de etiquetas pelo administrador |
 
### Rodar ao vivo
 
```bash
docker compose exec php_test ./vendor/bin/codecept run acceptance
```
 
---
 
## Testes Unitários (PHPUnit)
 
### `TagTest`
 
Arquivo: `tests/Unit/Models/TagTest.php`
 
Testa validações do model: campos obrigatórios, unicidade do nome, cor dentro da lista permitida, e o relacionamento `BelongsToMany` (attach/detach/exists).
 
### Rodar ao vivo
 
```bash
docker compose exec php_test ./vendor/bin/phpunit --colors=always
```
 
---
 
# Pull Request (PR)
 
| Item | Descrição |
|---|---|
| Título | feat: adicionar relacao N:N entre pedidos e etiquetas |
| Branch | `leonardo/feature/nxn-order-tags` |
| PR | https://github.com/LeonardoTosinPR/Zarpa-entregas/pull/24 |
| GitHub Actions | Pipeline executada com sucesso (2 checks passed) |