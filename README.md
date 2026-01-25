# Carrefour API Automation Challenge — QA Senior

Automação de testes de API REST para o desafio de **QA Senior**, cobrindo os endpoints de gestão de usuários (CRUD) com **Postman** e **Newman**, integrados a uma pipeline de CI com geração de relatórios.

---

## Índice

- [Contexto](#contexto)
- [API utilizada](#api-utilizada)
- [Requisitos da API](#requisitos-da-api)
- [Estrutura do projeto](#estrutura-do-projeto)
- [Configuração do ambiente](#configuração-do-ambiente)
- [Execução dos testes](#execução-dos-testes)
- [Casos de teste implementados](#casos-de-teste-implementados)
- [Pipeline de CI](#pipeline-de-ci)
- [Relatórios](#relatórios)

---

## Contexto

A aplicação gerencia informações de usuários com as operações:

- **Criação** (POST)
- **Leitura** — lista e por ID (GET)
- **Atualização** (PUT)
- **Exclusão** (DELETE)

Os testes automatizados foram desenvolvidos para cobrir esses endpoints e cenários de contrato, autenticação e regras de negócio.

---

## API utilizada

Foi utilizada a API **ServeRest** ([https://serverest.dev](https://serverest.dev)), que simula uma loja virtual e expõe os recursos de usuários em `/usuarios` e autenticação em `/login`. A base URL utilizada é:

```
https://serverest.dev
```

---

## Requisitos da API

| Requisito | Descrição |
|-----------|-----------|
| **Autenticação** | JWT via endpoint `POST /login` (email e senha). O token é enviado no header `Authorization: Bearer <token>`. |
| **Rate limit** | 100 requisições por minuto. |
| **Criação de usuário (POST /usuarios)** | Body JSON com campos obrigatórios: `nome` (string), `email` (string), `password` (string), `administrador` (string). |

---

## Estrutura do projeto

```
.
├── .github/
│   ├── workflows/
│   │   ├── api-tests.yml       # CI — testes em push/PR e execução manual
│   │   └── release-report.yml  # CD — release com relatório ao criar tag v*
│   └── dependabot.yml          # Atualização automática das GitHub Actions
├── postman/
│   ├── collections/
│   │   └── Carrefour API Automation Challenge.postman_collection.json
│   ├── environments/
│   │   └── ServeRest-API.postman_environment.json
│   └── globals/
│       └── workspace.postman_globals.json
├── reports/                    # Relatórios HTML (gerados pela CI)
└── README.md
```

---

## Configuração do ambiente

### Variáveis utilizadas

A coleção usa as variáveis abaixo. Podem ser definidas em **Environment** no Postman ou em arquivo de environment para o Newman.

| Variável | Descrição | Exemplo / origem |
|----------|-----------|------------------|
| `baseUrl` / `baseURL` | URL base da API | `https://serverest.dev` |
| `token` | JWT retornado pelo `POST /login` | Preenchido automaticamente pelo request **login** |
| `userId` | ID do usuário criado em `POST /usuarios` | Preenchido automaticamente pelo request **create-users** |
| `emailCriado` | Email do usuário criado | Preenchido automaticamente pelo **create-users** |
| `emailTeste` | Email usado no login (para validação no script) | `fulano@qa.com` |

> **Nota:** A coleção usa `baseUrl` e `baseURL` em requests diferentes. Mantenha os dois com o mesmo valor no environment.

### Credenciais de teste (ServeRest)

Para `POST /login`:

- **Email:** `fulano@qa.com`
- **Senha:** `teste`

(Usuário padrão da API ServeRest.)

### Environment de exemplo

O arquivo `postman/environments/ServeRest-API.postman_environment.json` contém as variáveis iniciais. Importe no Postman ou use com Newman:

```bash
newman run postman/collections/Carrefour\ API\ Automation\ Challenge.postman_collection.json \
  -e postman/environments/ServeRest-API.postman_environment.json
```

---

## Execução dos testes

### Pré-requisitos

- [Node.js](https://nodejs.org/) (v18 ou superior) — para Newman
- Ou [Postman](https://www.postman.com/downloads/) (para execução manual)

### 1. Execução com Postman

1. Importar a **Collection** em `postman/collections/`.
2. Importar o **Environment** em `postman/environments/` (ou criar um com as variáveis acima).
3. Selecionar o environment e rodar a collection (Runner) ou os requests na ordem desejada.

Ordem recomendada para fluxo E2E:

1. **login**  
2. **create-users**  
3. **find-users**  
4. **find-users-by-id**  
5. **edit-users** (recomendado usar `{{userId}}` no path; na coleção pode estar com ID fixo)  
6. **delete-users** (idem: `{{userId}}` para encadear com o usuário criado)

### 2. Execução com Newman (linha de comando)

Instalar Newman e o reporter HTML:

```bash
npm install -g newman newman-reporter-htmlextra
```

Executar a collection com environment:

```bash
newman run "postman/collections/Carrefour API Automation Challenge.postman_collection.json" \
  -e "postman/environments/ServeRest-API.postman_environment.json" \
  --reporters cli,htmlextra \
  --reporter-htmlextra-export "reports/newman-report.html"
```

Sem environment (variáveis inline):

```bash
newman run "postman/collections/Carrefour API Automation Challenge.postman_collection.json" \
  --env-var "baseUrl=https://serverest.dev" \
  --env-var "baseURL=https://serverest.dev" \
  --env-var "emailTeste=fulano@qa.com" \
  --reporters cli,htmlextra \
  --reporter-htmlextra-export "reports/newman-report.html"
```

### 3. Execução via CI (GitHub Actions)

O workflow em `.github/workflows/api-tests.yml` é disparado em **push** e **pull_request** nas branches `main` e `master`, e pode ser executado manualmente em **Actions → API Tests (Newman) → Run workflow**. Ele:

- Instala Node.js 20, Newman e `newman-reporter-htmlextra`
- Executa a collection com o environment
- Gera o relatório HTML e publica como **artefato** `newman-report`
- Falha o job se algum teste quebrar (o relatório é sempre gerado e enviado)

Para usar: faça push do repositório e confira a aba **Actions** e o artefato `newman-report`. Para publicar uma **release** com o relatório em uma tag (ex.: `v1.0.0`), use `.github/workflows/release-report.yml` (veja [Pipeline de CI/CD](#pipeline-de-cicd)).

---

## Casos de teste implementados

### 1. `login` — `POST /login`

| Caso | Verificação |
|------|-------------|
| Login com credenciais válidas | Status `200` |
| Token JWT retornado | `json.authorization` existe |
| Persistência do token | `token` salvo no environment para os demais requests |
| Email válido | Se `emailTeste` é email válido → espera status `200` e `authorization` |
| Email inválido | Se não é email válido → espera status 4xx |

---

### 2. `create-users` — `POST /usuarios`

| Caso | Verificação |
|------|-------------|
| Criação com sucesso | Status `201` |
| Contrato do corpo | `_id` existe e é string |
| Reuso em outros requests | `userId` e `emailCriado` gravados no environment |

Body de exemplo: `nome`, `email`, `password`, `administrador` (todos obrigatórios).

---

### 3. `find-users` — `GET /usuarios`

| Caso | Verificação |
|------|-------------|
| Listagem com sucesso | Status `200` |
| Campo `quantidade` | Existe e é número |
| Campo `usuarios` | Existe e é array |
| Consistência | `usuarios.length === quantidade` |

Usa **Bearer token** (`Authorization: Bearer {{token}}`).

---

### 4. `find-users-by-id` — `GET /usuarios/{{userId}}`

| Caso | Verificação |
|------|-------------|
| Busca por ID com sucesso | Status `200` |
| Contrato do recurso | `_id`, `nome`, `email`, `password`, `administrador` presentes |
| ID correto | `_id` igual a `{{userId}}` |
| Tipos | `nome`, `email`, `_id` são string |
| Formato de email | Regex de email válido |
| Consistência com criação | Se `emailCriado` existe, `email` do retorno deve ser igual |

Usa **Bearer token**.

---

### 5. `edit-users` — `PUT /usuarios/{{userId}}` (ou ID fixo na coleção)

| Caso | Verificação |
|------|-------------|
| Atualização com sucesso | Status `200` e `message === "Registro alterado com sucesso"` |
| Criação via PUT (ID inexistente) | Status `201` e `message === "Cadastro realizado com sucesso"` e `_id` presente |
| E-mail já em uso | Status `400` e `message === "Este email já está sendo usado"` |

Usa **Bearer token**. Para fluxo E2E, recomenda-se usar `{{userId}}` no path (definido pelo **create-users**).

---

### 6. `delete-users` — `DELETE /usuarios/{{userId}}` (ou ID fixo na coleção)

| Caso | Verificação |
|------|-------------|
| Exclusão com sucesso | Status `200` e `message` em `["Registro excluído com sucesso", "Nenhum registro excluído", "Registro excluído com sucesso \| Nenhum registro excluído"]` |
| Usuário com carrinho | Status `400`, `message` contém "Não é permitido excluir usuário com carrinho" e `idCarrinho` existe e é string |

Para encadear com **create-users**, use `{{userId}}` no path. A coleção pode trazer um ID fixo para testes isolados.

---

## Pipeline de CI/CD

### Workflows (GitHub Actions)

| Arquivo | Descrição | Gatilhos |
|---------|-----------|----------|
| `api-tests.yml` | Executa a collection Newman, gera relatório e publica como artefato. Falha o job se algum teste quebrar. | `push` e `pull_request` em `main`/`master`, e `workflow_dispatch` (manual) |
| `release-report.yml` | Roda os testes e, se passarem, cria uma **GitHub Release** na tag anexando o relatório em ZIP. | `push` de tags `v*` (ex.: `v1.0.0`) |

### Configuração do CI (`api-tests.yml`)

- **Triggers:** `push` e `pull_request` em `main` e `master`; execução manual em **Actions → API Tests (Newman) → Run workflow**
- **Concorrência:** um run por branch; um novo push cancela o anterior em andamento
- **Job:** instala Node.js 20, Newman e `newman-reporter-htmlextra`, executa a collection com o environment e gera `reports/newman-report.html`
- **Artefato:** pasta `reports/` publicada como `newman-report` (retenção 30 dias)
- **Falha:** se Newman retornar falha, o job termina com erro após fazer o upload do relatório

### CD — Release com relatório (`release-report.yml`)

Para publicar uma release com o relatório de testes:

```bash
git tag v1.0.0
git push origin v1.0.0
```

O workflow executa os testes; se todos passarem, cria a release na tag e anexa `reports.zip` (contendo o relatório HTML e assets).

### Dependabot (`.github/dependabot.yml`)

Atualizações semanais das **GitHub Actions** (`actions/checkout`, `setup-node`, `upload-artifact`, etc.) via pull requests.

### Artefatos

- **CI:** `newman-report` (pasta `reports/`) — na aba **Actions**, em *Artifacts* do job.
- **CD:** `reports.zip` anexado à release na tag.

### Adaptação para outros CIs

- **GitLab CI:** use a imagem `node` e os mesmos comandos `npm install -g newman newman-reporter-htmlextra` e `newman run ...`.
- **Jenkins:** utilize o Node.js no job, instale Newman e o reporter e execute o `newman run`; publique `reports/newman-report.html` como artefato (Archive the artifacts).

---

## Relatórios

Os relatórios são gerados pelo **newman-reporter-htmlextra** em HTML.

- **Execução local:** `reports/newman-report.html` (pasta criada automaticamente se não existir).
- **CI:** artefato `newman-report` no GitHub Actions.

O relatório inclui:

- Resumo de pass/fail por request
- Status HTTP, tempo de resposta e asserções
- Detalhes de request/response para análise de falhas

---

## Resumo de cobertura

| Endpoint | Método | Request na collection | Cobertura |
|----------|--------|------------------------|-----------|
| `/login` | POST | `login` | Autenticação, token, email válido/inválido |
| `/usuarios` | GET | `find-users` | Listagem, contrato (`quantidade`, `usuarios`) |
| `/usuarios` | POST | `create-users` | Criação, `_id`, variáveis para fluxo |
| `/usuarios/:_id` | GET | `find-users-by-id` | Contrato, tipos, email, id e email consistentes |
| `/usuarios/:_id` | PUT | `edit-users` | Atualização, criação via PUT, email duplicado |
| `/usuarios/:_id` | DELETE | `delete-users` | Exclusão, regra de usuário com carrinho |

---

## Referências

- [ServeRest — API](https://serverest.dev)
- [Postman — Documentação](https://learning.postman.com/)
- [Newman — CLI](https://github.com/postmanlabs/newman)
- [newman-reporter-htmlextra](https://github.com/DannyDainton/newman-reporter-htmlextra)
