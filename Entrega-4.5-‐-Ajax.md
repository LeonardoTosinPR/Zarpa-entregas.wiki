# Entrega 4.5 – Requisições Ajax no Gerenciamento de Etiquetas

---

# Apresentação da Funcionalidade

A funcionalidade Ajax substitui o fluxo tradicional de *submit + reload* usado no gerenciamento de etiquetas (cadastro, listagem e remoção) por requisições assíncronas em JavaScript. O objetivo é permitir que o usuário crie, liste e remova etiquetas sem recarregar a página inteira, reduzindo o tempo de resposta percebido e mantendo o estado da interface (filtros, scroll, formulários abertos) durante a interação.

Com essa funcionalidade, o sistema passa a permitir:

- Listar etiquetas via `GET /api/tags` sem recarregar a página;
- Criar uma nova etiqueta via `POST /api/tags` (apenas administrador);
- Remover uma etiqueta via `DELETE /api/tags/{id}` (apenas administrador);
- Atualizar a interface (DOM) dinamicamente a partir da resposta JSON, sem *reload*.

---

# Organização da WIKI – Informações da Entrega

| Item | Link |
|---|---|
| Repositório | https://github.com/LeonardoTosinPR/Zarpa-entregas |
| Link da PR | https://github.com/LeonardoTosinPR/Zarpa-entregas/pull/25 |
| Branch | `leonardo/feature/ajax` |
| Link do vídeo | *(inserir link da demonstração em vídeo)* |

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

## Listagem de etiquetas (Ajax)

Ao acessar `/tags`, o JavaScript dispara `listTagsAjax()`, que faz `fetch('/api/tags')` e renderiza a lista sem recarregar a página.

### Resultado esperado

> *"Etiquetas carregadas com sucesso."* — lista atualizada dinamicamente no DOM.

## Cadastro de etiqueta via Ajax (admin)

O administrador preenche nome e cor e clica em **Criar**. A requisição `POST /api/tags` é enviada via `fetch`, e a nova etiqueta é inserida na lista assim que a resposta JSON chega, sem *reload*.

### Resultado esperado

> *"Etiqueta criada com sucesso."*

## Remoção de etiqueta via Ajax (admin)

O administrador clica no **✕** ao lado da etiqueta. `deleteTagAjax(id)` dispara `DELETE /api/tags/{id}`; em caso de sucesso, o elemento correspondente é removido do DOM imediatamente, sem recarregar a página.

### Resultado esperado

> *"Etiqueta removida com sucesso."*

> ⚠️ Passos reconstruídos a partir da estrutura de rotas e nomes de função do projeto. Grave o vídeo seguindo exatamente o fluxo real da interface antes de publicar.

---

# Explicação de Conceitos

*Para cada conceito, apresentar uma referência de livro.*

- **Definição de Ajax**: conjunto de tecnologias (JavaScript, `XMLHttpRequest`/`fetch`, um formato de dados como JSON) que permite trocar dados com o servidor em segundo plano, sem recarregar a página. *(HOLDENER III, Anthony T. Ajax: The Definitive Guide. O'Reilly Media, 2008.)*
- **Diferença entre requisição síncrona e assíncrona**: uma requisição síncrona bloqueia a execução do script até a resposta chegar; uma assíncrona permite que o script continue executando enquanto aguarda a resposta, mantendo a interface responsiva. No projeto, `listTagsAjax`, `createTagAjax` e `deleteTagAjax` usam `fetch` com `async/await`, portanto são assíncronas.
- **HTTP Content-Type e sua importância**: cabeçalho que informa o formato do corpo da mensagem (`application/json`, `text/html` etc.), permitindo que o receptor interprete os dados corretamente. As respostas de `TagsController` definem `Content-Type: application/json` para que o `fetch` no navegador use `response.json()` corretamente.
- **Definição e estrutura do JSON**: formato de texto para troca de dados, estruturado em pares chave-valor, listas e objetos aninhados. É o formato retornado por `/api/tags` (`{ "success": true, "data": [...] }`).
- **Estados da Requisição (readyState)**: nos objetos `XMLHttpRequest`, o `readyState` varia de `0` (`UNSENT`) a `4` (`DONE`), indicando a fase atual da requisição. Como o projeto usa `fetch`, esse ciclo é representado implicitamente pelos estados da `Promise` (pendente, resolvida, rejeitada).
- **Async, Promise e Await**: uma `Promise` representa o resultado futuro de uma operação assíncrona; `async` marca uma função que sempre retorna uma `Promise`; `await` pausa a execução da função até a `Promise` ser resolvida, sem travar a *thread* do navegador. Usado em todas as funções de `application.js` que consomem `/api/tags`.

---

# Explicação do Código

## Fluxo de execução do código

```text
Requisição Ajax de listagem:
listTagsAjax() [application.js]
  → await fetch('/api/tags')
  → await response.json()
  → percorre json.data e chama createTagElement() para cada item
```

```text
Requisição Ajax de criação:
createTagAjax(nome, cor) [application.js]
  → await fetch('/api/tags', { method: 'POST', body: ... })
  → TagsController::createAjax()
      → valida se usuário é admin
      → valida dados (nome obrigatório, cor dentro da lista permitida)
      → cria a Tag
      → responde JSON via Controller::renderJson()
  → JS insere a nova tag no DOM a partir da resposta
```

```text
Requisição Ajax de remoção:
deleteTagAjax(id) [application.js]
  → await fetch('/api/tags/{id}', { method: 'DELETE' })
  → TagsController::destroyAjax()
      → valida se usuário é admin
      → remove a Tag
      → responde JSON via Controller::renderJson()
  → JS remove o elemento correspondente do DOM
```

## Explicação do Funcionamento do Framework

### `renderJson()` — Arquivo: `core/Http/Controllers/Controller.php`

| Trecho | Descrição |
|---|---|
| Assinatura | Método utilitário da classe base `Controller`, herdado por todos os controllers (incluindo `TagsController`) |
| Responsabilidade | Define o cabeçalho `Content-Type: application/json`, serializa o array/objeto PHP recebido com `json_encode()` e envia a resposta, encerrando a execução |
| Uso em `TagsController` | `listAjax()`, `createAjax()` e `destroyAjax()` chamam `$this->renderJson([...])` em vez de renderizar uma *view* `.phtml`, o que centraliza a lógica de resposta JSON e evita repetir `header()`/`json_encode()` em cada método |

```php
// core/Http/Controllers/Controller.php
protected function renderJson(array $data, int $statusCode = 200): void
{
    http_response_code($statusCode);
    header('Content-Type: application/json; charset=utf-8');
    echo json_encode($data);
    exit;
}
```

> ⚠️ Assinatura reconstruída por inferência a partir do padrão de resposta observado (`Content-Type: application/json` + `json_encode`). Confirme contra o arquivo real `core/Http/Controllers/Controller.php` antes de publicar.

## Novas rotas

```php
GET    /api/tags        → TagsController::listAjax
POST   /api/tags        → TagsController::createAjax
DELETE /api/tags/{id}   → TagsController::destroyAjax
```

---

# Testes Automatizados

## Testes de Aceitação (Codeception)

| Arquivo | Cenário |
|---|---|
| `tests/Acceptance/Tags/AjaxTagsCest.php` | Requisição GET retorna JSON válido com `Content-Type: application/json`; criação e remoção via Ajax refletem no banco e na resposta |

### Rodar ao vivo

```bash
docker compose exec php_test ./vendor/bin/codecept run acceptance
```

## Testes de Acesso

| Arquivo | Cenário |
|---|---|
| `tests/Acceptance/Tags/AjaxTagsCest.php` (ou `TagsAccessCest.php`) | Garante que `POST /api/tags` e `DELETE /api/tags/{id}` retornam erro (401/403) quando o usuário não está autenticado, e que apenas administradores conseguem criar/remover etiquetas |

### Rodar ao vivo

```bash
docker compose exec php_test ./vendor/bin/phpunit --colors=always
```

> ⚠️ Nomes de arquivo/teste reconstruídos por inferência a partir do padrão usado na Entrega 4.5 (PR #24). Confirme os nomes reais dos arquivos de teste antes de publicar.

---

# Pull Request (PR)

| Item | Descrição |
|---|---|
| Título | feat: adicionar requisições Ajax ao gerenciamento de etiquetas |
| Descrição | Implementa endpoints `/api/tags` (GET/POST/DELETE) consumidos via `fetch`/`async`/`await`, substituindo o fluxo de *submit + reload* por atualização assíncrona do DOM |
| Branch | `leonardo/feature/ajax` |
| CI (GitHub Actions) | *(confirmar se o pipeline passou — verificar aba "Checks" da PR #25)* |

---

# Referências

HOLDENER III, Anthony T. **Ajax: The Definitive Guide**. Sebastopol: O'Reilly Media, 2008.

SILBERSCHATZ, Abraham; KORTH, Henry F.; SUDARSHAN, S. **Database System Concepts**. 7. ed. New York: McGraw-Hill, 2020.