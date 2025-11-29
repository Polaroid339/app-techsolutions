# TechSolutions TaskManager 🛡️🎓

![Status](https://img.shields.io/badge/Status-Development-blue)
![Python](https://img.shields.io/badge/Backend-Flask-green)
![Security](https://img.shields.io/badge/Security-JWT%20%2B%20Bcrypt-red)
![License](https://img.shields.io/badge/License-MIT-lightgrey)

Aplicativo seguro de gerenciamento de tarefas acadêmicas. O **TechSolutions TaskManager** foi desenvolvido com foco em segurança da informação, arquitetura limpa (MVC) e conformidade com padrões de governança (LGPD/ISO 27001).

---

## 📋 Tabela de Conteúdos
1. [Sobre o Projeto](#-sobre-o-projeto)
2. [Tecnologias Utilizadas](#-tecnologias-utilizadas)
3. [Estrutura do Projeto](#-estrutura-do-projeto)
4. [Instalação e Execução](#-instalação-e-execução)
5. [Segurança e Compliance](#-segurança-e-compliance)
6. [Documentação da API](#-documentação-da-api)

---

## 💡 Sobre o Projeto

O TaskManager é uma aplicação **Single Page Application (SPA)** onde o frontend consome uma API RESTful. Ele resolve o problema de organização de estudantes universitários, garantindo que suas informações acadêmicas e credenciais estejam protegidas.

**Principais Funcionalidades:**
*   🔐 **Autenticação Segura:** Registro e Login com tokens JWT.
*   ✅ **Gerenciamento de Tarefas:** Criar, Listar, Concluir e Deletar tarefas.
*   📅 **Controle de Prazos:** Identificação visual de tarefas atrasadas.
*   💾 **Privacidade:** Usuários acessam apenas seus próprios dados (Data Isolation).

---

## 🛠 Tecnologias Utilizadas

**Backend:**
*   **Python 3.x**
*   **Flask:** Framework Web principal.
*   **Flask-SQLAlchemy:** ORM para interação com o banco de dados.
*   **Flask-JWT-Extended:** Gestão de autenticação via Tokens.
*   **Flask-Bcrypt:** Hashing seguro de senhas.
*   **Dotenv:** Gestão de variáveis de ambiente.

**Frontend:**
*   **HTML5, CSS3, JavaScript (Vanilla):** Single Page Application servida pelo Flask.

---

## 📂 Estrutura do Projeto

O projeto segue padrões de **Clean Architecture**, separando responsabilidades em Controladores, Repositórios e Rotas.

```bash
/techsolutions-taskmanager
│
├── app.py                # Ponto de entrada da aplicação
├── index.html            # Interface do usuário (SPA)
├── requirements.txt      # Dependências do Python
├── .env                  # Variáveis de ambiente (Segredos)
│
└── src/
    ├── __init__.py       # Application Factory e Configuração
    ├── models.py         # Modelos do Banco (User, Task)
    ├── extensions.py     # Instâncias do DB, JWT e Bcrypt
    ├── routes.py         # Definição das Rotas e Endpoints
    ├── controllers.py    # Lógica de Negócio e Regras
    └── repositories.py   # Camada de Acesso a Dados
```

---

## 🚀 Instalação e Execução

### Pré-requisitos
*   Python 3.8 ou superior instalado.
*   Git instalado.

### Passo 1: Clone o Repositório
```bash
git clone https://github.com/seu-usuario/techsolutions-taskmanager.git
cd techsolutions-taskmanager
```

### Passo 2: Instale as Dependências
Recomenda-se o uso de um ambiente virtual (venv).
```bash
# Windows
python -m venv venv
venv\Scripts\activate

# Linux/Mac
python3 -m venv venv
source venv/bin/activate

# Instalação
pip install -r requirements.txt
```

### Passo 3: Configurar Variáveis de Ambiente
Crie um arquivo chamado `.env` na raiz do projeto e configure suas chaves de segurança:

```ini
# Arquivo: .env
PORT=8000
FLASK_ENV=development
DATABASE_URL=sqlite:///tasks.db
JWT_SECRET_KEY=sua-chave-super-secreta-mude-isso
SECRET_KEY=outra-chave-aleatoria-para-flask
```

### Passo 4: Rodar a Aplicação
Como é a primeira vez, o sistema criará o banco de dados `tasks.db` automaticamente.
```bash
python app.py
```
Acesse no seu navegador: 👉 **http://localhost:8000**

---

## 🔒 Segurança e Compliance

Este software implementa controles alinhados às práticas da **OWASP** e **ISO/IEC 27001**:

1.  **Injection Flaws:** Prevenção total via ORM (SQLAlchemy).
2.  **Broken Authentication:** Sessões Stateless via JWT; Senhas com Hash+Salt (Bcrypt).
3.  **Sensitive Data Exposure:** Segredos movidos para variáveis de ambiente (.env), fora do controle de versão.
4.  **Broken Access Control:** Verificação de propriedade do recurso (`user_id`) antes de qualquer operação de escrita ou leitura no banco.

---

## 📡 Documentação da API

Todas as rotas da API são prefixadas com `/api`. O corpo das requisições deve ser JSON.

### Autenticação

| Método | Endpoint | Descrição |
| :--- | :--- | :--- |
| `POST` | `/api/register` | Cria novo usuário `{email, password}` |
| `POST` | `/api/login` | Retorna Token de Acesso `{access_token}` |

### Tarefas (Requer Token Bearer no Header)

| Método | Endpoint | Descrição |
| :--- | :--- | :--- |
| `GET` | `/api/tasks` | Lista tarefas do usuário logado |
| `POST` | `/api/tasks` | Cria tarefa `{title, due_date}` |
| `PUT` | `/api/tasks/<id>` | Atualiza status `{completed: boolean}` |
| `DELETE` | `/api/tasks/<id>` | Remove uma tarefa |

---

## 📄 Licença

Este projeto está licenciado sob a licença MIT - veja o arquivo [LICENSE.md](LICENSE.md) para detalhes.

---
**TechSolutions** - *Innovating Education Security*
