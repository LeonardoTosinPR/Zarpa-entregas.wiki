# Entrega 4.3 – Comprovantes de Entrega (Galeria de Imagens)

---

# Objetivo da Funcionalidade

A funcionalidade de comprovantes de entrega permite que entregadores anexem fotos como prova da conclusão de uma entrega. O cliente e o administrador podem visualizar os comprovantes diretamente na página do pedido.

Com essa funcionalidade, o sistema permite:

- Fazer upload de fotos de comprovante (JPEG ou PNG, até 2 MB);
- Visualizar as fotos anexadas ao pedido;
- Remover comprovantes do pedido e do filesystem.

---

# Organização da Wiki

## Informações da Entrega

| Item | Link |
|---|---|
| Repositório | https://github.com/LeonardoTosinPR/Zarpa-entregas |
| Link da PR | https://github.com/LeonardoTosinPR/Zarpa-entregas/pull/22 |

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

## Upload de comprovante

O entregador acessa a página de um pedido aceito, seleciona uma imagem (JPEG ou PNG) e clica em **Anexar**.

### Validações implementadas

- Arquivo obrigatório;
- Tipo MIME permitido: `image/jpeg` ou `image/png`;
- Tamanho máximo: 2 MB (2.097.152 bytes).

### Resultado esperado

> *"Foto anexada com sucesso."*

A imagem aparece listada na seção de comprovantes do pedido.

---

## Visualização dos comprovantes

Após o upload, o comprovante é exibido na página do pedido para o entregador, o cliente e o administrador.

---

## Remoção do comprovante

O entregador clica no botão de remoção e confirma o popup.

### Resultado esperado

> *"Comprovante removido do pedido e do filesystem."*

A seção exibe:

> *"Nenhum comprovante anexado."*

---

# Banco de Dados

## Nova tabela: `order_delivery_photos`

```sql
CREATE TABLE order_delivery_photos (
    id          INT AUTO_INCREMENT PRIMARY KEY,
    order_id    INT NOT NULL,
    file_name   VARCHAR(120) NOT NULL,
    original_name VARCHAR(255) NOT NULL,
    mime_type   VARCHAR(30) NOT NULL,
    size_bytes  INT NOT NULL,
    created_at  TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT fk_order_delivery_photos_order
        FOREIGN KEY (order_id) REFERENCES orders(id) ON DELETE CASCADE
) ENGINE=InnoDB;
```

### Relacionamento

Um pedido pode ter **zero ou muitos** comprovantes (`1:N`). Ao deletar um pedido, os comprovantes são removidos em cascata (`ON DELETE CASCADE`).

---

# Explicação do Código

## Novo model: `OrderDeliveryPhoto`

Arquivo: `app/Models/OrderDeliveryPhoto.php`

Gerencia os registros de comprovantes no banco de dados.

```php
protected static array $columns = [
    'order_id',
    'file_name',
    'original_name',
    'mime_type',
    'size_bytes',
    'created_at'
];
```

### Métodos principais

| Método | Descrição |
|---|---|
| `publicPath()` | Retorna o caminho público da imagem (`/assets/uploads/delivery-proofs/{file_name}`) |
| `absolutePath()` | Retorna o caminho absoluto no filesystem |
| `formattedSize()` | Retorna o tamanho formatado em KB |
| `order()` | Relacionamento `belongsTo` com `Order` |

---

## Novo serviço: `DeliveryProofUploader`

Arquivo: `app/Services/DeliveryProofUploader.php`

Responsável por validar e persistir o arquivo enviado.

### Fluxo de upload

```text
Request (arquivo) → DeliveryProofUploader::upload()
  → valida tipo MIME e tamanho
  → gera nome único para o arquivo
  → move para public/assets/uploads/delivery-proofs/
  → cria registro OrderDeliveryPhoto no banco
  → retorna OrderDeliveryPhoto salvo
```

### Fluxo de remoção

```text
DeliveryProofUploader::destroy(OrderDeliveryPhoto)
  → remove arquivo do filesystem
  → deleta registro do banco
```

---

## Novas rotas RESTful

Arquivo: `config/routes.php`

```php
POST   /orders/{id}/delivery-photos              → uploadDeliveryPhotos
DELETE /orders/{id}/delivery-photos/{photo_id}   → destroyDeliveryPhoto
```

---

## Fluxo no controller

Arquivo: `app/Controllers/OrdersController.php`

**Upload:**
```text
POST /orders/{id}/delivery-photos
  → verifica permissão (canBeEditedBy)
  → DeliveryProofUploader::upload($request, $order)
  → redirect com flash de sucesso ou erro
```

**Remoção:**
```text
DELETE /orders/{id}/delivery-photos/{photo_id}
  → verifica permissão
  → DeliveryProofUploader::destroy($photo)
  → redirect com flash de sucesso
```

---

# Testes Automatizados

## Testes de Aceitação (Codeception)

Arquivo: `tests/Acceptance/Orders/DeliveryPhotosCest.php`

| Método | Cenário |
|---|---|
| `delivererUploadsViewsAndRemovesDeliveryPhoto` | Upload, visualização e remoção de comprovante |

### Rodar ao vivo

```bash
docker compose exec php_test ./vendor/bin/codecept run acceptance
```

---

## Testes Unitários (PHPUnit)

### `OrderDeliveryPhotoTest`

Arquivo: `tests/Unit/Models/OrderDeliveryPhotoTest.php`

Testa validações do model: campos obrigatórios, tipo MIME inválido, tamanho excedido, e persistência correta.

### `DeliveryProofUploaderTest`

Arquivo: `tests/Unit/Services/DeliveryProofUploaderTest.php`

Testa o serviço de upload: arquivo inválido, tipo não permitido, tamanho excedido, upload bem-sucedido e remoção do comprovante.

### Rodar ao vivo

```bash
docker compose exec php_test ./vendor/bin/phpunit --colors=always
```

---

# Pull Request (PR)

| Item | Descrição |
|---|---|
| Título | feat: add delivery photo upload and management for orders |
| Branch | `leonardo/feature/image-gallery` |
| PR | https://github.com/LeonardoTosinPR/Zarpa-entregas/pull/22 |
| GitHub Actions | Pipeline executada com sucesso |
