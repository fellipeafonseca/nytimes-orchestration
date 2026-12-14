# SDD - Solution Design Document: NYTimes Microservices Orchestration

## 1. Visão Geral da Arquitetura
Este repositório centraliza a infraestrutura como código (IaC) responsável por orquestrar o ecossistema de coleta, processamento e armazenamento de notícias do *The New York Times*. A solução adota uma arquitetura de microsserviços desacoplados, gerenciada via **Docker Compose**.

* **Documentação de Negócio (PDD):** Definida no repositório principal do robô ([prj_python-rpa-nytimes-scraper](https://github.com)).

## 2. Topologia e Componentes
O ambiente é composto por três serviços principais executados em rede interna isolada:

1. **Scraper (`nytimes-scraper`):** Container responsável pela automação RPA (Python + Selenium) que extrai as notícias e as envia via requisições HTTP.
2. **API (`nytimes-api`):** Serviço backend (FastAPI) que recebe os payloads JSON, aplica validações de esquema e gerencia a persistência.
3. **Banco de Dados (`PostgreSQL`):** Banco relacional responsável pelo armazenamento estruturado e durável das notícias coletadas.

### Fluxo de Comunicação
```text
[ Scraper (Selenium) ] ──(HTTP POST / JSON)──> [ API (FastAPI) ] ──(SQL)──> [ PostgreSQL ]
```

## 3. Estrutura de Diretórios Esperada
Para a resolução correta dos contextos de *build* no `docker-compose.yml`, os repositórios devem coexistir no mesmo diretório raiz:

```text
workspace/
├── nytimes-api/            # Repositório da API REST
├── nytimes-scraper/        # Repositório da automação RPA
└── nytimes-orchestration/  # Este repositório (Infraestrutura)
    ├── docs/
    │   └── SDD.md          # Documentação técnica de arquitetura
    ├── secrets/            # Credenciais locais (ignorado no Git)
    └── docker-compose.yml  # Orquestração dos containers e redes
```

## 4. Segurança e Gestão de Credenciais
* **Docker Secrets:** As credenciais sensíveis do banco de dados (`db_user.txt` e `db_password.txt`) são injetadas em tempo de execução por meio do diretório local `secrets/`, evitando a exposição de senhas no controle de versão.
* **Isolamento de Rede:** A comunicação entre Scraper, API e PostgreSQL ocorre exclusivamente através da rede bridge interna do Docker, expondo externamente apenas as portas necessárias (`8000` para a API/Swagger e `5432` para o banco).

## 5. Decisões Arquiteturais (ADRs)
* **Separação de Repositórios (Polyrepo):** Cada componente possui ciclo de vida, versionamento e deploy independentes.
* **Desacoplamento:** A API opera de forma autônoma em relação ao Scraper, permitindo que outros clientes consumam ou alimentem o banco de dados no futuro.
