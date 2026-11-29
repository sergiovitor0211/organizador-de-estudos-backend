# organizador-de-estudos-preparacao
Sistema para organização de disciplinas, atividades acadêmicas e materiais de estudo. 
#  Organizador de Estudos

Sistema desenvolvido para auxiliar estudantes na organização de disciplinas, atividades acadêmicas, prazos e materiais de estudo.

O projeto utiliza uma API REST desenvolvida com **Python e FastAPI**, banco de dados **SQLite** e ORM **SQLModel**. O frontend será desenvolvido com **React e Vite**.

##  Objetivo

Facilitar o gerenciamento da rotina acadêmica, permitindo que estudantes organizem suas disciplinas, acompanhem atividades e armazenem materiais de estudo em PDF.

##  Funcionalidades

### Disciplinas
- Cadastrar disciplinas.
- Listar disciplinas cadastradas.
- Consultar disciplina por ID.
- Atualizar informações.
- Excluir disciplinas.

### Atividades
- Cadastrar atividades acadêmicas.
- Definir título, descrição, tipo, prazo e status.
- Vincular atividades a disciplinas.
- Listar atividades cadastradas.
- Consultar atividades por disciplina.
- Atualizar e excluir atividades.

### Materiais de estudo
- Enviar arquivos PDF.
- Associar materiais a disciplinas.
- Listar materiais cadastrados.
- Consultar materiais por ID.
- Baixar arquivos PDF.
- Excluir materiais.

**Validações de upload:**
- Somente arquivos PDF.
- Tamanho máximo de 20 MB.
- Verificação do conteúdo do arquivo.

## 🛠️ Tecnologias utilizadas

| Tecnologia | Utilização |
|---|---|
| Python | Linguagem do backend |
| FastAPI | Desenvolvimento da API REST |
| SQLite | Banco de dados |
| SQLModel | ORM e modelagem dos dados |
| Uvicorn | Servidor da aplicação |
| React | Desenvolvimento do frontend |
| Vite | Ferramenta de desenvolvimento frontend |
| Docker | Containerização |
| Docker Compose | Gerenciamento dos containers |
| Git e GitHub | Versionamento e colaboração |

##  Estrutura do projeto

```text
organizador-de-estudos/
│
├── backend/
│   ├── shared/
│   │   ├── __init__.py
│   │   └── models.py
│   │
│   ├── modules/
│   │   ├── disciplinas/
│   │   │   ├── models.py
│   │   │   ├── schemas.py
│   │   │   ├── service.py
│   │   │   └── routes.py
│   │   │
│   │   ├── atividades/
│   │   │   ├── models.py
│   │   │   ├── schemas.py
│   │   │   ├── service.py
│   │   │   └── routes.py
│   │   │
│   │   └── materiais/
│   │       ├── models.py
│   │       ├── schemas.py
│   │       ├── service.py
│   │       └── routes.py
│   │
│   ├── data/
│   ├── uploads/
│   ├── database.py
│   ├── main.py
│   ├── requirements.txt
│   └── Dockerfile
│
├── frontend/
│
├── docker-compose.yml
├── .gitignore
└── README.md
```

##  Como executar o backend localmente

### Pré-requisitos

- Python 3.15 ou compatível com as dependências do projeto.
- pip.

### 1. Clone o repositório

```bash
git clone URL_DO_REPOSITORIO
```

Entre na pasta do projeto:

```bash
cd organizador-de-estudos
```

### 2. Entre na pasta do backend

```bash
cd backend
```

### 3. Crie um ambiente virtual

No Windows:

```powershell
py -3.15 -m venv .venv
```

Ative o ambiente:

```powershell
.\.venv\Scripts\Activate.ps1
```

### 4. Instale as dependências

```bash
py -m pip install -r requirements.txt
```

### 5. Execute a aplicação

```bash
py -m uvicorn main:app --reload
```

O backend estará disponível em:

http://localhost:8000

### 6. Acesse a documentação da API

A documentação interativa do FastAPI pode ser acessada em:

http://localhost:8000/docs

##  Como executar com Docker

Na pasta raiz do projeto, execute:

### Construir e iniciar o container

```bash
docker compose up -d --build
```

### Verificar os containers

```bash
docker compose ps
```

### Visualizar os logs

```bash
docker compose logs -f backend
```

### Parar os containers

```bash
docker compose down
```

A API ficará disponível em:

http://localhost:8000

O Docker Compose utiliza volumes para preservar os dados do banco SQLite e os arquivos enviados, mesmo após a recriação do container.

##  Endpoints da API

A API possui os seguintes endpoints:

### Disciplinas

| Método | Endpoint | Descrição |
|---|---|---|
| POST | `/disciplinas/` | Criar disciplina |
| GET | `/disciplinas/` | Listar disciplinas |
| GET | `/disciplinas/{disciplina_id}` | Consultar disciplina |
| PUT | `/disciplinas/{disciplina_id}` | Atualizar disciplina |
| DELETE | `/disciplinas/{disciplina_id}` | Excluir disciplina |

### Atividades

| Método | Endpoint | Descrição |
|---|---|---|
| POST | `/atividades/` | Criar atividade |
| GET | `/atividades/` | Listar atividades |
| GET | `/atividades/{atividade_id}` | Consultar atividade |
| GET | `/atividades/disciplina/{disciplina_id}` | Listar atividades de uma disciplina |
| PUT | `/atividades/{atividade_id}` | Atualizar atividade |
| DELETE | `/atividades/{atividade_id}` | Excluir atividade |

### Materiais

| Método | Endpoint | Descrição |
|---|---|---|
| POST | `/materiais/` | Enviar material PDF |
| GET | `/materiais/` | Listar materiais |
| GET | `/materiais/{material_id}` | Consultar material |
| GET | `/materiais/{material_id}/download` | Baixar PDF |
| DELETE | `/materiais/{material_id}` | Excluir material |

##  Relacionamento entre os dados

O sistema utiliza um relacionamento **1:N (um para muitos)** entre disciplinas e atividades.

Isso significa que:

- Uma disciplina pode possuir várias atividades.
- Cada atividade pertence a uma única disciplina.

Os materiais também são associados a uma disciplina por meio de uma chave estrangeira.

## 📄 Upload de arquivos

O envio de materiais utiliza `multipart/form-data`, com os seguintes campos:

- `nome`: nome do material.
- `disciplina_id`: UUID da disciplina associada.
- `arquivo`: arquivo PDF.

O tamanho máximo permitido é de 20 MB.

## Tratamento de dados

O projeto utiliza exclusão lógica (*soft delete*).

Em vez de remover definitivamente um registro do banco de dados, o sistema registra a data da exclusão no campo `deleted_at`.

Os registros excluídos deixam de aparecer nas listagens comuns.

##  Integração com o frontend

O frontend será desenvolvido utilizando React e Vite.

A API permite comunicação com aplicações executadas nas seguintes origens:

- `http://localhost:5173`
- `http://127.0.0.1:5173`

A configuração de CORS está habilitada no backend.

##  Desenvolvimento

Projeto acadêmico desenvolvido em colaboração, com divisão entre backend e frontend.

**Backend:** Python, FastAPI, SQLite e SQLModel.

**Frontend:** React e Vite.

---

**Organizador de Estudos** — Organização e praticidade para a rotina acadêmica.
