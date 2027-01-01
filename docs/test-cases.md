# Test Cases Documentation | Documentação de Casos de Teste

[🇺🇸 English](#english) | [🇧🇷 Português](#português)

---

## English

### API Under Test
- **Name:** JSONPlaceholder (Public Mock/Sandbox API)
- **Base URL:** `https://jsonplaceholder.typicode.com`
- **Authentication:** None required

> **Important Note:** JSONPlaceholder simulates write operations (`POST`, `PATCH`, `DELETE`) without permanently persisting changes in its database. Assertions validate HTTP status codes, response time, data types, and echoed payloads.

### Test Cases Matrix

| ID | Scenario | Method | Endpoint | Expected Status | Validations (`pm.test`) |
|----|----------|--------|----------|-----------------|-------------------------|
| TC-01 | Get post by valid ID | `GET` | `/posts/{{postId}}` | `200 OK` | Response time `< 1000ms`; contract (`userId` number, `id` matches `postId`, `title` string, `body` string) |
| TC-02 | Create a new post | `POST` | `/posts` | `201 Created` | Response time `< 1000ms`; `id` is a number; `title`, `body`, and `userId` match sent payload |
| TC-03 | Partially update post title | `PATCH` | `/posts/{{postId}}` | `200 OK` | Response time `< 1000ms`; `id` matches `postId`; `title` updated to `"QA Title Updated"`; `body` is a string |
| TC-04 | Delete post by ID | `DELETE` | `/posts/{{postId}}` | `200 OK` | Response time `< 1000ms`; response body is an empty JSON object (`{}`) |
| TC-05 | Get non-existent post (Negative) | `GET` | `/posts/999999` | `404 Not Found` | Response time `< 1000ms`; response body is an empty JSON object (`{}`) |

---

## Português

### API Testada
- **Nome:** JSONPlaceholder (API Pública de Mock/Sandbox)
- **Base URL:** `https://jsonplaceholder.typicode.com`
- **Autenticação:** Não requer autenticação

> **Observação Importante:** A JSONPlaceholder simula operações de escrita (`POST`, `PATCH`, `DELETE`) sem gravar alterações permanentemente no banco de dados. As validações verificam status codes HTTP, tempo de resposta, tipos de dados e o retorno dos campos enviados.

### Matriz de Casos de Teste

| ID | Cenário | Método | Endpoint | Status Esperado | Validações (`pm.test`) |
|----|---------|--------|----------|-----------------|------------------------|
| TC-01 | Buscar post por ID válido | `GET` | `/posts/{{postId}}` | `200 OK` | Tempo de resposta `< 1000ms`; contrato (`userId` número, `id` igual a `postId`, `title` texto, `body` texto) |
| TC-02 | Criar um novo post | `POST` | `/posts` | `201 Created` | Tempo de resposta `< 1000ms`; `id` é número; `title`, `body` e `userId` batem com o payload enviado |
| TC-03 | Atualizar título do post parcialmente | `PATCH` | `/posts/{{postId}}` | `200 OK` | Tempo de resposta `< 1000ms`; `id` igual a `postId`; `title` atualizado para `"QA Title Updated"`; `body` é texto |
| TC-04 | Remover post por ID | `DELETE` | `/posts/{{postId}}` | `200 OK` | Tempo de resposta `< 1000ms`; corpo da resposta é um objeto JSON vazio (`{}`) |
| TC-05 | Buscar post inexistente (Negativo) | `GET` | `/posts/999999` | `404 Not Found` | Tempo de resposta `< 1000ms`; corpo da resposta é um objeto JSON vazio (`{}`) |
