<h1 align="center">GameBoxd</h1>

<p align="center"><strong>Seu catálogo pessoal de jogos — registre experiências, avalie títulos e descubra novos games.</strong></p>

<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/Python-202024?style=for-the-badge&logo=python&logoColor=A78BFA">
  <img alt="Flask" src="https://img.shields.io/badge/Flask-202024?style=for-the-badge&logo=flask&logoColor=A78BFA">
  <img alt="SQLite" src="https://img.shields.io/badge/SQLite-202024?style=for-the-badge&logo=sqlite&logoColor=A78BFA">
  <img alt="HTML5" src="https://img.shields.io/badge/HTML5-202024?style=for-the-badge&logo=html5&logoColor=A78BFA">
  <img alt="CSS" src="https://img.shields.io/badge/CSS-202024?style=for-the-badge&logo=css&logoColor=A78BFA">
  <img alt="RAWG API" src="https://img.shields.io/badge/RAWG_API-7C3AED?style=for-the-badge">
</p>

<p align="center">
  <a href="#funcionalidades">Funcionalidades</a> ·
  <a href="#arquitetura">Arquitetura</a> ·
  <a href="#como-executar-localmente">Executar localmente</a> ·
  <a href="#demonstração">Demonstração</a>
</p>

---

![Página inicial do GameBoxd](fotos/telainicial.png)

## Sobre o projeto

O **GameBoxd** é uma aplicação web full stack inspirada no conceito do Letterboxd, aplicada ao universo dos videogames. Cada jogador pode criar sua conta, registrar experiências, atribuir notas e acompanhar seu histórico de avaliações. A comunidade também pode descobrir jogos populares a partir das avaliações registradas na plataforma.

Desenvolvido em dupla por **Breno Redusino e Arthur**, como projeto acadêmico do curso de Ciência da Computação do UNIVEM, o sistema reúne autenticação, persistência relacional, integração com uma API externa e renderização de páginas no servidor.

> **Status do projeto:** a versão anteriormente publicada foi descontinuada. Os antigos endereços públicos não estão mais disponíveis. O projeto permanece acessível neste repositório para execução local, seguindo o guia abaixo.

## Funcionalidades

| Recurso | Implementação |
| --- | --- |
| Cadastro e autenticação | Registro de usuários, login, logout e sessões. |
| Avaliações | Cadastro, consulta, edição e exclusão de avaliações com nota de 0 a 10, comentário, valor e local de aquisição. |
| Dashboard pessoal | Histórico de avaliações, quantidade de jogos avaliados e média das notas. |
| Descoberta na comunidade | Ranking de popularidade por quantidade de avaliações e média de notas. |
| Integração RAWG | Busca de jogos, sugestões de nomes, capas e consulta de metadados. |
| Persistência | SQLite, inicialização automática do banco e restrição de avaliações duplicadas por usuário e jogo. |

## Tecnologias utilizadas

| Área | Tecnologias |
| --- | --- |
| Backend | Python, Flask |
| Frontend | HTML, CSS, templates renderizados pelo Flask |
| Banco de dados | SQLite, consultas SQL parametrizadas |
| Integração externa | RAWG Video Games Database API, Requests |
| Autenticação | Sessões Flask, hashing de senhas com Werkzeug |
| Configuração | python-dotenv, variáveis de ambiente |
| Servidor | Flask para desenvolvimento; Gunicorn listado nas dependências |

## Arquitetura

A aplicação utiliza uma estrutura monolítica: o Flask recebe as requisições, executa a lógica de aplicação, consulta o SQLite ou a RAWG API quando necessário e renderiza os templates HTML. O navegador também consulta a rota de sugestões de jogos.

```mermaid
flowchart LR
    U[Navegador] --> F[Flask]
    F --> T[Templates HTML e CSS]
    F --> D[(SQLite)]
    F --> C[Cache em memória]
    C --> R[RAWG API]
```

### Decisões técnicas

- **Persistência local:** o banco é criado automaticamente, sem instalação de um servidor de banco de dados.
- **Autenticação:** as senhas são armazenadas como hashes; rotas de avaliações e dashboard exigem sessão autenticada.
- **Controle de acesso:** edição e exclusão de avaliações consultam também o identificador do usuário da sessão.
- **Integridade:** o banco impede múltiplas avaliações do mesmo jogo pelo mesmo usuário.
- **Integração externa:** consultas à RAWG utilizam cache em memória com duração de uma hora e timeouts; em caso de indisponibilidade, a aplicação utiliza dados locais e tenta apresentar capas alternativas.

### Modelo de dados

| Tabela | Responsabilidade |
| --- | --- |
| `usuarios` | Identificação, nome de usuário e hash da senha. |
| `jogos` | Catálogo de jogos identificados pelo nome normalizado. |
| `avaliacoes` | Relação entre usuário e jogo, nota, comentário, valor e local de aquisição. |

## Como executar localmente

### 1. Pré-requisitos

- [Python 3](https://www.python.org/downloads/) com pip (Python 3.11 ou 3.12 é uma opção recomendada).
- [Git](https://git-scm.com/downloads).
- Uma chave própria da [RAWG API](https://rawg.io/apidocs), para consultar capas e sugestões de jogos. O registro de avaliações locais pode funcionar sem a integração.
- Acesso à internet para instalar dependências e consultar a RAWG.

### 2. Baixar o projeto

```bash
git clone https://github.com/yBreno/GameBoxd.git
cd GameBoxd
```

Alternativamente, baixe o ZIP em **Code → Download ZIP**, extraia os arquivos e abra um terminal na pasta que contém `GameBoxd.py`.

### 3. Criar o ambiente virtual e instalar dependências

**Windows (PowerShell):**

```powershell
py -3 -m venv .venv
.\.venv\Scripts\python.exe -m pip install --upgrade pip
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

**Linux/macOS:**

```bash
python3 -m venv .venv
./.venv/bin/python -m pip install --upgrade pip
./.venv/bin/python -m pip install -r requirements.txt
```

Os comandos usam diretamente o interpretador do ambiente virtual, sem exigir sua ativação.

### 4. Configurar variáveis de ambiente

Na raiz do projeto, crie ou substitua o arquivo local `.env` com suas próprias configurações:

```dotenv
FLASK_SECRET_KEY=SUBSTITUA_POR_UMA_CHAVE_ALEATORIA
RAWG_API_KEY=SUBSTITUA_PELA_SUA_CHAVE_RAWG
```

Gere a chave de sessão com o interpretador do ambiente virtual, usando o comando correspondente ao seu sistema:

```powershell
# Windows
.\.venv\Scripts\python.exe -c "import secrets; print(secrets.token_hex(32))"
```

```bash
# Linux/macOS
./.venv/bin/python -c "import secrets; print(secrets.token_hex(32))"
```

Copie o resultado para `FLASK_SECRET_KEY`. Caso queira testar sem a RAWG, deixe `RAWG_API_KEY=` vazio.

**Não reutilize credenciais antigas nem publique suas chaves.** O arquivo de configuração local não deve ser enviado ao GitHub. O servidor embutido do Flask está em modo de desenvolvimento e não deve ser exposto à internet.

### 5. Executar a aplicação

**Windows (PowerShell):**

```powershell
.\.venv\Scripts\python.exe GameBoxd.py
```

**Linux/macOS:**

```bash
./.venv/bin/python GameBoxd.py
```

Abra **http://127.0.0.1:5000/** no navegador. O arquivo `banco.db` é criado automaticamente na primeira execução, na pasta de trabalho. Não é necessário instalar ou configurar um servidor SQL.

### 6. Experimentar o sistema

1. Abra a página inicial e crie uma conta de teste.
2. Faça login e acesse a opção para avaliar um jogo.
3. Informe um jogo, uma nota e os demais detalhes; salve a avaliação.
4. Confira o dashboard, edite uma avaliação e veja a lista de jogos populares da comunidade.

O banco começa sem avaliações se for recém-criado. As capas e sugestões dependem da disponibilidade e da chave da RAWG.

### Solução de problemas

| Situação | O que verificar |
| --- | --- |
| Python não encontrado | Instale o Python e confirme que o comando utilizado está disponível no terminal. |
| Módulo não encontrado | Execute novamente a instalação das dependências usando o mesmo interpretador do ambiente virtual. |
| Porta 5000 ocupada | Encerre o processo que utiliza a porta ou execute o Flask em outra porta local com `python -m flask --app GameBoxd run --port 5001` usando o interpretador do ambiente virtual. |
| Jogos sem capas ou sugestões | Confira a chave da RAWG, a conexão com a internet e a disponibilidade da API externa. |
| Página inicial sem jogos populares | Cadastre uma conta e registre avaliações para preencher o ranking. |

## Organização do repositório

```text
GameBoxd/
├── GameBoxd.py             # Aplicação Flask, rotas, banco e integração
├── templates/              # Páginas HTML
├── static/                 # Recursos estáticos
├── fotos/                  # Capturas reais da aplicação
├── requirements.txt        # Dependências Python
├── cleanup_clean_jogos.py  # Script auxiliar
├── render.yaml             # Configuração histórica de deploy
└── README.md
```

## Demonstração

As imagens abaixo mostram telas reais do projeto.

### Dashboard e avaliações

![Dashboard pessoal e avaliações](fotos/dashboard.png)

### Registro de uma avaliação

![Formulário de avaliação](fotos/avaliacao.png)

### Autenticação

| Login | Cadastro |
| --- | --- |
| ![Login](fotos/login.png) | ![Cadastro](fotos/registro.png) |

## Autoria

Projeto acadêmico desenvolvido por **[Breno Redusino](https://github.com/yBreno)** e **Arthur** — Ciência da Computação, UNIVEM.

Dados e imagens de jogos integrados por meio da RAWG API. O GameBoxd é um projeto acadêmico independente.
