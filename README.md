# Lunysse_Backend

Backend do projeto Lunysse — API em Python para gerenciamento de psicologia/clinic care.

> Este repositório contém a API backend responsável por autenticação, gerenciamento de pacientes, psicólogos, agendamentos, relatórios e análise de ML.

## Conteúdo

- `main.py` — ponto de entrada da aplicação (provavelmente FastAPI).
- `routers/` — rotas da aplicação (auth, patients, psychologists, appointments, reports, ml_analysis, requests).
- `core/` — configuração de banco de dados e infraestrutura core.
- `models/` — modelos (ORM) e definições de dados.
- `schemas/` — Pydantic schemas.
- `services/` — lógica de negócio (auth_service, ml_services, report_service).
- `requirements.txt` — dependências Python.
- `seed_data.py` — script para popular dados iniciais (se aplicável).

## Tecnologias

- Python 3.8+ (ou versão compatível)
- FastAPI (presumido)
- Uvicorn (servidor ASGI)
- SQLAlchemy / ORM (presumido)
- Outras bibliotecas listadas em `requirements.txt`

> Ajuste a seção "Tecnologias" conforme as dependências reais em `requirements.txt`.

## Pré-requisitos

- Python 3.8 ou superior instalado
- `git` (opcional)

## Instalação (Windows / PowerShell)

1. Abra o PowerShell na pasta do projeto:

```powershell
cd C:\Users\1067519\Downloads\Lunysse_backend\Lunysse_backend
```

2. Crie e ative um ambiente virtual:

```powershell
python -m venv .venv
. .venv\Scripts\Activate.ps1
```

3. Instale dependências:

```powershell
pip install --upgrade pip
pip install -r requirements.txt
```

## Executando a aplicação (desenvolvimento)

A forma mais comum é usar o `uvicorn` apontando para a aplicação FastAPI em `main.py`. Exemplo:

```powershell
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

Depois disso, abra `http://localhost:8000/docs` para a documentação automática (se FastAPI estiver configurado).

## Scripts úteis

- Rodar testes ou scripts locais:

```powershell
python test.py
python testdele.py
python seed_data.py
```

(Ajuste conforme a finalidade de cada script.)

## Rotas (visão geral)

As rotas estão implementadas em `routers/` e cobrem:

- `auth` — autenticação e gerenciamento de tokens
- `patients` — CRUD e operações de pacientes
- `psychologists` — CRUD e operações para psicólogos
- `appointments` — agendamentos e calendário
- `reports` — geração e recuperação de relatórios
- `ml_analysis` — endpoints de análise de ML
- `requests` — endpoints auxiliares/serviços

Abra `main.py` para ver como os routers são montados e os prefixos de rota reais.

## Variáveis de ambiente

Se a aplicação usar configurações sensíveis (ex.: string de conexão do DB, secret keys), defina variáveis de ambiente ou um arquivo `.env`. Exemplo de chaves comuns:

- `DATABASE_URL` — string de conexão do banco
- `SECRET_KEY` — chave para assinatura de tokens
- `DEBUG` — modo debug (true/false)

## Como contribuir

- Fork o repositório e crie uma branch de feature: `git checkout -b feature/nova-coisa`
- Faça alterações e escreva testes sempre que possível
- Abra um Pull Request descrevendo mudanças e motivação

## Licença

Licença não definida no repositório. Use uma licença apropriada (ex.: MIT) e adicione `LICENSE` se necessário.

## Contato

- Mantenedor: (adicione nome e email ou link do GitHub)

