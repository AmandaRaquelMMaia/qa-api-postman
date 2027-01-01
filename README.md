# QA API Testing & Automation (Postman)

[🇺🇸 English](#english) | [🇧🇷 Português](#português)

---

## English

API testing and automation portfolio using **Postman** to validate RESTful endpoints, covering CRUD flows, negative scenarios, contract validation, and automated test scripts.

> **Note:** All tests run against public mock/sandbox APIs so no confidential or production data is exposed.

### Project Structure

```text
.
├── collections/      # Exported Postman collections (.json)
├── environments/     # Postman environment templates (no sensitive data)
├── docs/             # Test cases, scenarios, and API notes
└── README.md
```

### Planned Scope

- **HTTP Methods:** `GET`, `POST`, `PUT`, `PATCH`, `DELETE`
- **Test Scenarios:** Positive (happy path) and negative cases (`400`, `401`, `404`)
- **Automated Assertions (`pm.test`):**
  - HTTP status codes
  - Response body contract & required fields
  - Basic data types
  - Response time thresholds
- **Documentation:** Structured test case table in `docs/test-cases.md`

### How to Use

1. Clone this repository or download the `.json` files.
2. Open **Postman** and click **Import**.
3. Import the collection from `collections/` and the environment from `environments/`.
4. Select the imported environment in the top-right dropdown and run the requests or use the **Collection Runner**.

### Status

✅ *Completed (v1) — CRUD flows, negative scenario (404), Postman scripts, and test cases documentation published.*

---

## Português

Portfólio de testes e automação de APIs utilizando **Postman** para validar endpoints RESTful, cobrindo fluxos de CRUD, cenários negativos, validação de contrato e scripts de teste automatizados.

> **Observação:** Todos os testes são executados em APIs públicas de exemplo (mock/sandbox), sem exposição de dados confidenciais ou de produção.

### Estrutura do Projeto

```text
.
├── collections/      # Collections exportadas do Postman (.json)
├── environments/     # Templates de environment do Postman (sem dados sensíveis)
├── docs/             # Casos de teste, cenários e anotações da API
└── README.md
```

### Escopo Planejado

- **Métodos HTTP:** `GET`, `POST`, `PUT`, `PATCH`, `DELETE`
- **Cenários de Teste:** Positivos (caminho feliz) e negativos (`400`, `401`, `404`)
- **Validações Automatizadas (`pm.test`):**
  - Status codes HTTP
  - Contrato do corpo da resposta e campos obrigatórios
  - Tipos de dados básicos
  - Tempo de resposta
- **Documentação:** Tabela estruturada de casos de teste em `docs/test-cases.md`

### Como Usar

1. Clone este repositório ou baixe os arquivos `.json`.
2. Abra o **Postman** e clique em **Import**.
3. Importe a collection da pasta `collections/` e o environment da pasta `environments/`.
4. Selecione o environment importado no menu superior direito e execute as requisições ou use o **Collection Runner**.

### Status

✅ *Concluído (v1) — Fluxos de CRUD, cenário negativo (404), scripts no Postman e documentação de casos de teste publicados.*
