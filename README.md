> 🇺🇸 **English** | 🇧🇷 [Português](#-sobre-o-projeto)

## 🇺🇸 About the project

Veterinary clinic management system built as a university group project (A3 – Distributed and Mobile Systems, IBMR, 2026). It has two independent APIs that communicate over HTTP, plus a React frontend:

- **Clinic API (private):** tutors, animals, RFID microchips, appointments and vaccinations, with JWT authentication.
- **Government API (simulated):** an independent service with its own database that registers microchipped animals and receives rabies vaccination records.

The clinic API also integrates with ViaCEP, a public Brazilian postal code API.

**Stack:** Python, FastAPI, SQLAlchemy, PostgreSQL, React, Docker Compose, pytest and Postman.

### My contribution

I was responsible for the **simulated government API and the integrations** (team role P4):

- **Government API** ([`api-governo`](api-governo/)): designed and built the independent service and its database ([`db/governo`](db/governo/)), with endpoints to register and update animals, receive rabies vaccinations and look up operations by protocol number.
- **Idempotency:** each vaccination is sent with a unique key, so retries after a timeout or network failure return the same protocol and never create duplicate records.
- **Failure simulation:** an admin endpoint switches the service to unavailable, slow or validation-error mode, which made it possible to demonstrate pending records and automatic resending.
- **ViaCEP integration** ([`viacep.py`](api-clinica/app/services/viacep.py)): automatic address lookup, with handling for nonexistent postal codes, timeouts and service unavailability, plus manual fallback.
- **Species, breeds and addresses:** CRUD endpoints with logical deletion.
- **Tests:** 27 automated tests with pytest (20 for the government API and 7 for ViaCEP).

Original team repository: [Projeto-A3-Sistemas/Projeto-A3-Sistemas-IBMR](https://github.com/Projeto-A3-Sistemas/Projeto-A3-Sistemas-IBMR)

---

## 🇧🇷 Sobre o projeto

Sistema de gestão de clínica veterinária desenvolvido como projeto em grupo da faculdade (A3 – Sistemas Distribuídos e Mobile, IBMR, 2026). Ele tem duas APIs independentes que se comunicam por HTTP, além de um frontend em React:

- **API da clínica (privada):** tutores, animais, microchips RFID, consultas e vacinas, com autenticação JWT.
- **API governamental (simulada):** serviço independente, com banco de dados próprio, que registra animais com microchip e recebe as vacinações antirrábicas.

A API da clínica também se integra ao ViaCEP, API pública de CEP.

**Tecnologias:** Python, FastAPI, SQLAlchemy, PostgreSQL, React, Docker Compose, pytest e Postman.

### Minha contribuição

Fui responsável pela **API governamental simulada e pelas integrações** (papel P4 no grupo):

- **API do governo** ([`api-governo`](api-governo/)): projetei e desenvolvi o serviço independente e o seu banco de dados ([`db/governo`](db/governo/)), com endpoints para cadastrar e atualizar animais, receber vacinações antirrábicas e consultar operações pelo protocolo.
- **Idempotência:** cada vacinação é enviada com uma chave única, então reenvios após timeout ou falha de rede devolvem o mesmo protocolo e nunca criam registros duplicados.
- **Simulação de falhas:** um endpoint de administração deixa o serviço indisponível, lento ou recusando dados, o que permitiu demonstrar as pendências e o reenvio automático.
- **Integração com o ViaCEP** ([`viacep.py`](api-clinica/app/services/viacep.py)): busca automática de endereço, com tratamento de CEP inexistente, timeout e indisponibilidade, e preenchimento manual como alternativa.
- **Espécies, raças e endereços:** endpoints de CRUD com exclusão lógica.
- **Testes:** 27 testes automatizados com pytest (20 da API do governo e 7 do ViaCEP).

Repositório original do grupo: [Projeto-A3-Sistemas/Projeto-A3-Sistemas-IBMR](https://github.com/Projeto-A3-Sistemas/Projeto-A3-Sistemas-IBMR)

---

## 📘 Documentação técnica do grupo / Team technical documentation

*A partir daqui segue o README original do projeto, escrito pelo grupo, com instruções de instalação e execução (em português).*
*From here on is the team's original README, with setup and run instructions (in Portuguese).*

**SDM — Sistema de Gestão de Clínica Veterinária**

Projeto Integrador A3 — Sistemas Distribuídos e Mobile (IBMR). Entrega: 26/11/2026.

Sistema web para clínica veterinária com três serviços que se comunicam por HTTP:

| Serviço | Pasta | Endereço |
|---|---|---|
| API privada da clínica (FastAPI) | `api-clinica/` | http://localhost:8000/docs |
| API governamental **simulada** (FastAPI) | `api-governo/` | http://localhost:8001/docs |
| Frontend web (React + Vite) | `frontend/` | http://localhost:5173 |

A API da clínica também consome a API pública **ViaCEP**. Todos os dados são fictícios, e a API
governamental é simulada (não é integração oficial).

Documentação: [arquitetura](docs/arquitetura.md) · [tecnologias](docs/tecnologias.md) ·
[contrato da integração](docs/contrato-integracao-governo.md) · [fluxo no Git](docs/fluxo-git.md)

## Como rodar (Docker)

Precisa do **Docker Desktop** aberto.

```bash
# 1. Criar o arquivo de configuração (só na primeira vez)
copy .env.example .env        # Windows
# cp .env.example .env        # Linux/Mac

# 2. Subir bancos e APIs
docker compose up --build
```

Na primeira vez, os scripts de `db/clinica` e `db/governo` criam as tabelas e os dados de teste
sozinhos. Para recriar tudo do zero (apaga os dados): `docker compose down -v`.

Confira se subiu: http://localhost:8000/health e http://localhost:8001/health devem mostrar
`"banco": "ok"`.

> Já tem PostgreSQL instalado usando a porta 5432? No `.env`, troque `CLINICA_DB_PORT=5432`
> por `CLINICA_DB_PORT=5434`.


## Como abrir o frontend

Com as APIs no ar (passo acima), em outro terminal, na pasta do projeto:

```bash
cd frontend

# Usar a API de verdade (só na primeira vez)
# Windows (PowerShell):
Set-Content .env.local "VITE_CLINIC_MODE=api`nVITE_CLINIC_API_URL=http://localhost:8000"
# Linux/Mac:
# printf "VITE_CLINIC_MODE=api\nVITE_CLINIC_API_URL=http://localhost:8000\n" > .env.local

npm ci
npm run dev -- --strictPort
```

Abra http://localhost:5173 e entre com `ana@clinica.com` / `Senha@123`.
Precisa do **Node.js 24**. No PowerShell, se o `npm` for bloqueado, use `npm.cmd`.
Mais detalhes em [`frontend/README.md`](frontend/README.md).

## Como rodar sem Docker (VS Code)

1. Instale o PostgreSQL 17 ou 18. Crie dois bancos: `clinica_db` e `governo_db`.
2. Rode os scripts **em ordem**, cada um no seu banco (pgAdmin ou `psql`):
   - `clinica_db`: `db/clinica/01_criar_tabelas.sql`, `02_dados_teste.sql`, `03_sessoes.sql`, `04_senhas_teste.sql`
   - `governo_db`: `db/governo/01_schema.sql`, `02_dados_teste.sql`
3. Copie `.env.example` para `.env`. Como os dois bancos ficam no mesmo PostgreSQL, ajuste
   `GOVERNO_DATABASE_URL` para a porta `5432` e coloque a sua senha nas duas URLs.
4. Em dois terminais:

```bash
cd api-governo
python -m venv .venv && .venv\Scripts\activate      # Linux/Mac: source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --port 8001 --reload
```

```bash
cd api-clinica
python -m venv .venv && .venv\Scripts\activate
pip install -r requirements.txt
uvicorn app.main:app --port 8000 --reload
```

## Login e uso no Swagger

Todas as rotas da API da clínica exigem login, menos `/health` e `/api/auth/...`.

1. Abra http://localhost:8000/docs.
2. `POST /api/auth/login` com `{"email": "ana@clinica.com", "senha": "Senha@123"}`.
3. Copie o `access_token`, clique em **Authorize** (cadeado) e cole.

Veterinários de teste (senha `Senha@123` para todos):

| E-mail | Situação | Resultado do login |
|---|---|---|
| `ana@clinica.com` | ativa, senha confirmada | entra |
| `carlos@clinica.com` | inativo | 403 (teste 2) |
| `beatriz@clinica.com` | senha não confirmada | 403 (teste 3) até confirmar |

Para confirmar a senha da Beatriz: `POST /api/auth/solicitar-confirmacao` (o "e-mail" é simulado
e o token volta na resposta) e depois `POST /api/auth/confirmar-senha` com esse token.

Frontend: mandar o cabeçalho `Authorization: Bearer <access_token>` em todas as chamadas.

## Testes

```bash
# testes automáticos, sem banco nem Docker
cd api-clinica
pip install -r requirements.txt pytest
python -m pytest -v
cd ../api-governo
python -m pytest -v
cd ..

# teste ponta a ponta (APIs no ar e banco recém-criado)
pip install httpx
python tests/integracao/teste_ponta_a_ponta.py
```

A coleção do Postman e as evidências ficam em `tests/postman/`.

## Estrutura

```
.
├── docker-compose.yml     # sobe bancos e APIs
├── .env.example           # modelo de configuração (copie para .env)
├── db/
│   ├── clinica/           # scripts do banco da clínica (rodam sozinhos no Docker)
│   └── governo/           # scripts do banco do governo
├── api-clinica/           # API privada (FastAPI)
│   ├── app/
│   │   ├── main.py        # ponto de entrada; registra as rotas e exige login
│   │   ├── deps.py        # checagem do login (protege as rotas)
│   │   ├── core/          # configurações, senha e tokens
│   │   ├── db/            # conexão com o banco (get_db)
│   │   ├── models/        # tabelas (SQLAlchemy)
│   │   ├── schemas/       # entrada/saída (Pydantic)
│   │   ├── routers/       # endpoints
│   │   └── services/      # regras de negócio, ViaCEP, envio ao governo e reenvio
│   └── tests/
├── api-governo/           # API governamental simulada (FastAPI)
├── frontend/              # interface web (React + Vite)
├── docs/                  # requisitos, diagramas, arquitetura
└── tests/
    ├── integracao/        # teste ponta a ponta
    └── postman/           # coleção do Postman
```

## Equipe

| Papel | Responsável |
|---|---|
| P1 — Arquitetura, segurança (login) e integração entre APIs | João |
| P2 — Banco de dados | Grazzie |
| P3 — Backend da API privada | Gabriel |
| P4 — API governamental e integrações | Kailanny |
| P5 — Frontend | João V |
| P6 — QA, testes e documentação | Lili |

## Como trabalhar no Git

- `main`: versão estável (entregas)
- `develop`: integração — **crie sua branch a partir dela**
- `feature/<sua-parte>`: sua branch (ex.: `feature/tutores`)

Detalhes e checklist de revisão em [docs/fluxo-git.md](docs/fluxo-git.md).
