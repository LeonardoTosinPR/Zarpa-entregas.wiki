# 4.1 – Autenticação: Área Administrativa e Área do Usuário

---

## Apresentação da Funcionalidade

### 1. Propósito e importância no sistema

Autenticação é o processo de confirmar **quem é o usuário** antes de permitir acesso a recursos protegidos. Sem ela, qualquer pessoa poderia acessar diretamente rotas como `/home` só digitando a URL.

No sistema, rotas protegidas ficam dentro de um grupo `middleware('auth')`. Toda requisição a essas rotas passa primeiro pelo middleware `Authenticate`, que verifica se existe uma sessão ativa. Se não existir, o usuário é bloqueado e redirecionado para `/login`.

O sistema também suporta login por **e-mail ou CPF**, tornando o acesso mais flexível.

### 2. Diferença entre tipos de usuários

Neste sistema existe um único tipo de usuário (tabela `users`). O controle de acesso é baseado em **autenticação simples**: logado ou não-logado. Não há perfis de permissão diferenciados (ex: admin vs. comum) nesta entrega.

---

## Demonstração Prática no Sistema

> Os fluxos abaixo valem tanto para admin quanto para usuário comum, pois há um único tipo de usuário.

### 1. Tentativa de acesso à área restrita sem autenticação

- Acessar `/home` sem sessão ativa
- `Authenticate::handle()` chama `Auth::check()` → retorna `false`
- Sistema redireciona para `/login` com mensagem de erro

**Arquivo:** `app/Middleware/Authenticate.php`
```php
if (!Auth::check()) {
    FlashMessage::danger('Você precisa estar logado para acessar esta página.');
    header('Location: ' . route('users.login'));
    exit;
}
```

### 2. Tentativa de autenticação com dados incorretos

- Preencher e-mail/CPF ou senha errados em `/login`
- `findByEmailOrCpf()` não encontra o usuário **ou** `password_verify()` retorna `false`
- Flash de erro exibido, usuário permanece no login

**Arquivo:** `app/Controllers/AuthenticationsController.php`
```php
$user = User::findByEmailOrCpf($params['identifier']);

if ($user && $user->authenticate($params['password'])) {
    // ...
} else {
    FlashMessage::danger('E-mail e/ou senha inválidos.');
    $this->redirectTo(route('users.login'));
}
```

### 3. Autenticação bem-sucedida

- Credenciais corretas → `password_verify()` retorna `true`
- `Auth::login($user)` grava `$_SESSION['user']['id']`
- Redireciona para `/home` com mensagem de boas-vindas

**Arquivo:** `lib/Authentication/Auth.php`
```php
public static function login($user): void
{
    $_SESSION['user']['id'] = $user->id;
}
```

### 4. Logout

- Acessar `/logout`
- `Auth::logout()` remove o id da sessão
- Redireciona para `/login`

```php
public static function logout(): void
{
    unset($_SESSION['user']['id']);
}
```

---

## Explicação de Conceitos

> Cada conceito possui referência de livro indicada.

### 1. Definição de Autenticação

Autenticação é o processo de **verificar a identidade** de um usuário com base em credenciais (e-mail/CPF + senha). O sistema confirma que o usuário é quem afirma ser antes de liberar qualquer acesso.

> **Referência:** TANENBAUM, A. S.; WETHERALL, D. *Redes de Computadores*. 5. ed. Pearson, 2011. Cap. 8.

---

### 2. Diferença entre Autenticação e Autorização

| | Autenticação | Autorização |
|---|---|---|
| **Pergunta** | Você é quem diz ser? | Você tem permissão? |
| **Quando ocorre** | Antes | Depois da autenticação |
| **No sistema** | Login com CPF/e-mail e senha | Middleware bloqueando rotas |

Autenticação confirma identidade. Autorização define o que o usuário pode fazer.

> **Referência:** STALLINGS, W. *Criptografia e Segurança de Redes*. 6. ed. Pearson, 2014. Cap. 1.

---

### 3. Funcionamento de cookies e sessões

- **Sessão:** dados ficam no servidor (`$_SESSION`). O PHP cria um arquivo de sessão com um ID único.
- **Cookie:** o navegador recebe e armazena esse ID (`PHPSESSID`) e o envia automaticamente em cada requisição.

```
Navegador                      Servidor
  |--- POST /login ------------>|
  |                             |  $_SESSION['user']['id'] = 5
  |<-- Set-Cookie: PHPSESSID --|
  |
  |--- GET /home + Cookie ----->|
  |                             |  Auth::check() → true
  |<-- 200 OK -----------------|
```

> **Referência:** NIEDERAUER, J. *Desenvolvendo Websites com PHP*. 2. ed. Novatec, 2011.

---

### 4. Cookies/Sessões vs JWT vs HTTP Authentication

| Método | Estado no servidor | Uso típico |
|---|---|---|
| **Sessão + Cookie** | Sim (stateful) | Aplicações web tradicionais — **usado aqui** |
| **JWT** | Não (stateless) | APIs REST, mobile, microsserviços |
| **HTTP Basic Auth** | Não | APIs internas, ferramentas CLI |

**Por que sessão aqui?** O sistema é PHP server-side sem API separada. Sessões são nativas no PHP, simples de implementar e seguras por padrão (dados ficam no servidor, não expostos no cliente). JWT seria indicado se houvesse um frontend desacoplado (React, Vue) consumindo uma API.

> **Referência:** FOWLER, M. *Padrões de Arquitetura de Aplicações Corporativas*. Bookman, 2006.

---

### 5. Papel do middleware na autenticação

O middleware intercepta **toda requisição antes de chegar ao controller**. Centraliza a verificação de autenticação sem repetir código em cada action.

```
Requisição HTTP
      ↓
  Route::middleware('auth')
      ↓
  Authenticate::handle()   ← verifica Auth::check()
      ↓  (se logado)
  Controller::action()
      ↓
  Resposta HTTP
```

Sem middleware, cada método de controller precisaria verificar manualmente se o usuário está logado — o middleware elimina essa repetição.

> **Referência:** GAMMA, E. et al. *Design Patterns*. Addison-Wesley, 1994. Padrão Chain of Responsibility.

---

## Demonstração do Banco de Dados

### 1. Modelagem e estrutura

**Arquivo:** `database/schema.sql`

```sql
CREATE TABLE users (
    id                 INT AUTO_INCREMENT PRIMARY KEY,
    name               VARCHAR(255) NOT NULL,
    email              VARCHAR(100) NOT NULL,
    encrypted_password VARCHAR(255) NOT NULL,
    birth_date         DATE,
    cpf                VARCHAR(14),
    avatar_name        VARCHAR(65),
    UNIQUE KEY uq_users_email (email),
    UNIQUE KEY uq_users_cpf   (cpf)
) ENGINE=InnoDB;
```

### 2. Como atende requisitos de segurança

| Requisito | Implementação |
|---|---|
| Senha protegida | `encrypted_password` armazena hash bcrypt via `password_hash()` |
| Sem duplicatas | `UNIQUE KEY` em `email` e `cpf` |
| Verificação segura | `password_verify()` compara sem expor a senha original |

**Como o hash é gerado** — `app/Models/User.php`:
```php
if ($property === 'password' && $this->newRecord()) {
    $this->encrypted_password = password_hash($value, PASSWORD_DEFAULT);
}
```
Ao setar `password`, o modelo automaticamente gera o hash bcrypt e armazena em `encrypted_password`. A senha em texto puro **nunca é salva**.

---

## Explicação do Código

### 1. Fluxos de execução

#### 1.1 Acesso à área restrita sem autenticação
```
GET /home
  → Route::middleware('auth')             config/routes.php:13
  → Authenticate::handle()               app/Middleware/Authenticate.php:13
  → Auth::check() = false                lib/Authentication/Auth.php:24
  → FlashMessage::danger(...)
  → header('Location: /login') + exit
```

#### 1.2 Login com dados incorretos
```
POST /login
  → AuthenticationsController::authenticate()
  → User::findByEmailOrCpf($identifier)
  → password_verify() = false  (ou usuário não encontrado)
  → FlashMessage::danger('E-mail e/ou senha inválidos.')
  → redirect /login
```

#### 1.3 Autenticação bem-sucedida
```
POST /login
  → AuthenticationsController::authenticate()
  → User::findByEmailOrCpf() → $user encontrado
  → $user->authenticate($password) → password_verify() = true
  → Auth::login($user) → $_SESSION['user']['id'] = $user->id
  → FlashMessage::success('Bem-vindo(a), ...')
  → redirect /home
```

#### 1.4 Logout
```
GET /logout
  → AuthenticationsController::destroy()
  → Auth::logout() → unset($_SESSION['user']['id'])
  → FlashMessage::success('Até logo!')
  → redirect /login
```

---

### 2. Funcionamento do Framework

#### 2.1 `Route::middleware('auth')->group(...)` — `config/routes.php`

```php
Route::middleware('auth')->group(function () {
    Route::get('/', [HomeController::class, 'index'])->name('root');
    Route::get('/home', [HomeController::class, 'index'])->name('home');
    Route::get('/logout', [AuthenticationsController::class, 'destroy'])->name('users.logout');
});
```

O alias `'auth'` é mapeado pelo framework para a classe `App\Middleware\Authenticate`. Todas as rotas dentro do `group()` passam pelo middleware antes de qualquer processamento. Rotas fora do grupo (`/login`, `/register`) são públicas.

#### 2.2 `FlashMessage` — `lib/FlashMessage.php`

FlashMessage é uma mensagem temporária que **existe por apenas uma requisição**. Resolve o problema de exibir feedback depois de um redirect HTTP:

1. `FlashMessage::danger('Erro!')` → grava em `$_SESSION['flash']`
2. Redirect acontece (nova requisição do browser)
3. `FlashMessage::get()` → lê e **apaga** da sessão
4. View exibe a mensagem — na próxima requisição ela não existe mais

---

## Testes Automatizados

> Os testes ainda não foram implementados. Abaixo está o mapeamento do que deve ser coberto.

### 1. Testes de Aceitação

| # | Cenário | O que verificar |
|---|---|---|
| 1.1 | Acesso sem autenticação | GET `/home` → redireciona para `/login` |
| 1.2 | Login com dados incorretos | POST `/login` com senha errada → flash de erro visível |
| 1.3 | Autenticação bem-sucedida | POST `/login` correto → sessão criada, redireciona `/home` |
| 1.4 | Logout | GET `/logout` → sessão destruída, redireciona `/login` |

### 2. Testes de Acesso

| # | Cenário | O que verificar |
|---|---|---|
| 2.1 | Rotas autenticadas | `/home` retorna 200 apenas com sessão ativa |
| 2.2 | Rotas públicas | `/login` e `/register` acessíveis sem sessão |
| 2.3 | Rotas públicas com usuário logado | `/login` deve redirecionar se já autenticado |

### 3. Testes Unitários

| # | Classe | Métodos a testar |
|---|---|---|
| 3.1 | `User` | `authenticate()`, `findByEmailOrCpf()`, hash gerado no `__set()` |
| 3.2 | `Auth` | `login()`, `logout()`, `check()` |

---

## Pull Request

| Item | Status |
|---|---|
| Título da PR | Definir ao abrir o PR |
| Descrição da PR | Descrever o que foi implementado |
| Nome da branch | `william/feature/users-autentication` |
| Commits seguindo convenção | Verificar com `git log` |
| CI no GitHub Actions | Verificar badge no repositório |

---

## Resumo dos Arquivos

| Arquivo | Responsabilidade |
|---|---|
| `config/routes.php` | Define rotas públicas e protegidas |
| `app/Middleware/Authenticate.php` | Bloqueia acesso não autenticado |
| `app/Controllers/AuthenticationsController.php` | Login, cadastro e logout |
| `app/Models/User.php` | Hash de senha, validações, busca por e-mail/CPF |
| `lib/Authentication/Auth.php` | Gerencia sessão (login, logout, check) |
| `lib/FlashMessage.php` | Mensagens temporárias entre requisições |
| `database/schema.sql` | Estrutura da tabela `users` |


---

## 🎥 Apresentação da Entrega

Confira abaixo o vídeo de apresentação demonstrando o funcionamento da autenticação nas áreas administrativa e do usuário:

[![Assistir apresentação](https://img.youtube.com/vi/__Rk_77ehfc/0.jpg)](https://youtu.be/__Rk_77ehfc)

🔗 Link direto: https://youtu.be/__Rk_77ehfc

---