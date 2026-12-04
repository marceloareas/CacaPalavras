# WordHunt: Manual do Desenvolvedor e Implantação
Projeto da disciplina **Projeto e Construção de Sistemas** (CEFET/RJ).
Equipe: Clara Ribeiro Barreto, Julia Iacovellis Pinho e Kaio da Silva dos Santos.

## Status do projeto

O WordHunt está com os dois lados funcionando de ponta a ponta: o **lado do professor** (criar, editar, excluir, visualizar e jogar para testar) e o **lado do aluno** (filtrar ou buscar por código, jogar, pontuar, perfil e histórico). O login vem da **plataforma Lúdica**. Ainda **não existem** o modo aleatório (RN05) e o envio real da pontuação para a Lúdica (a pontuação já é montada, mas o envio está comentado no código, esperando o endereço da API deles). Este manual separa o que já funciona do que falta.

**Repositório Git:** https://github.com/marceloareas/CacaPalavras

---

# Manual do Desenvolvedor e Implantação

## 1. Visão geral

Jogo educativo de caça-palavras. O professor cadastra pares de **dica + resposta (uma palavra)** e o sistema monta a grade de letras sozinho. O aluno encontra o jogo (por filtros ou pelo código), marca as palavras na grade ligando cada uma à dica certa e a pontuação fica no histórico. Aplicação web cliente-servidor, rodando em Docker com três containers:

| Container | Tecnologia | Função |
|---|---|---|
| `wordhunt_frontend` | HTML, CSS e JavaScript puro, servidos pelo Nginx (`nginx:alpine`) | Interface do professor e do aluno |
| `wordhunt_backend` | Python 3.10 + FastAPI (Uvicorn) | API REST, regras de negócio, geração da grade, partidas e integração com a Lúdica |
| `wordhunt_db` | PostgreSQL 15 | Persistência |

Não há framework de frontend nem etapa de build: o Nginx só entrega a pasta `frontend/`.

## 2. Arquitetura (diagrama de implantação)

O navegador pega a página no Nginx (porta 80) e faz as chamadas da API **direto** no backend (porta 8000). O Nginx não faz proxy. O endereço da API está fixo no `script.js` (`http://localhost:8000/api`).

A **Plataforma Lúdica** (sistema externo) se liga ao WordHunt de duas formas: (1) ela abre o WordHunt no navegador do usuário com os dados dele na URL, e o frontend manda esses dados para `POST /api/auth/ludica`, onde o backend valida a hash; (2) no fim da partida do aluno, o backend monta a pontuação para a Lúdica, mas o envio ainda não está ativo.

```mermaid
flowchart LR
    NAV["Navegador do usuário<br/>(Aluno ou Professor)"]
    LUD["Plataforma Lúdica<br/>(sistema externo)"]

    subgraph HOST["Servidor ou máquina do desenvolvedor (Docker Compose)"]
        subgraph NET["Rede Docker: wordhunt-net"]
            FE["wordhunt_frontend<br/>nginx:alpine<br/>porta 80"]
            BE["wordhunt_backend<br/>Python 3.10 + FastAPI<br/>porta 8000"]
            DB[("wordhunt_db<br/>PostgreSQL 15<br/>porta 5432")]
        end
        PASTA["pasta ./frontend"]
        INIT["arquivo ./init.sql"]
        VOL[("volume wordhunt_db_data")]
    end

    LUD -- "abre o WordHunt com nametag, e-mail,<br/>perfil, data e hash na URL" --> NAV
    NAV -- "HTTP :80 (HTML, CSS, JS)" --> FE
    NAV -- "fetch JSON :8000/api" --> BE
    BE -- "psycopg2 :5432" --> DB
    PASTA -. "montada no Nginx" .-> FE
    INIT -. "roda só na 1ª criação do banco" .-> DB
    DB --- VOL
    BE -. "pontuação (envio ainda não ativo)" .-> LUD
```

Componentes do diagrama:

| Nó | O que roda | Porta | Observação |
|---|---|---|---|
| Dispositivo do usuário | Navegador web (aluno ou professor) executando o frontend | | Fala com o Nginx e com a API |
| `wordhunt_frontend` | `nginx:alpine` | 80 (host 80:80) | A pasta `./frontend` é montada em `/usr/share/nginx/html` |
| `wordhunt_backend` | `python:3.10-slim` + FastAPI (Uvicorn) | 8000 (host 8000:8000) | Acessa o banco pela rede Docker (`db:5432`, via `psycopg2`) |
| `wordhunt_db` | `postgres:15` | 5432 (host 5432:5432) | O `./init.sql` roda só na 1ª criação do banco; dados no volume `wordhunt_db_data` |
| Rede `wordhunt-net` | Rede Docker (bridge) | | Liga os três containers |
| Plataforma Lúdica | Sistema externo | | Login (hash SHA-256); envio de pontuação ainda não ativo |

## 3. Estrutura de pastas

```
CacaPalavras-dev/
├── docker-compose.yml
├── init.sql
├── README.md
├── backend/
│   ├── main.py
│   ├── requirements.txt
│   └── Dockerfile
└── frontend/
    ├── index.html
    ├── script.js
    ├── style.css
    └── sons/
        ├── correto.wav
        └── incorreto.wav
```

O Dockerfile do backend parte de `python:3.10-slim`, instala o `requirements.txt`, copia o `main.py` e sobe o Uvicorn na porta 8000. A pasta `sons/` guarda os efeitos de acerto e de erro que o `script.js` toca durante o jogo.

## 4. Instalação e execução

**Pré-requisitos:** Docker Desktop (Windows/Mac) ou Docker Engine com Compose (Linux), aberto e com "Engine running". E Git. Não precisa instalar Python nem Postgres.

```bash
git clone https://github.com/marceloareas/CacaPalavras.git
cd CacaPalavras-dev
docker compose up --build
```

Quando os logs mostrarem `database system is ready to accept connections` e `Uvicorn running on http://0.0.0.0:8000`:

| Endereço | O que é |
|---|---|
| http://localhost | O jogo |
| http://localhost:8000/docs | Documentação da API (Swagger) |

Para parar: `Ctrl+C` ou `docker compose down` (os jogos continuam salvos no volume). Para subir de novo: `docker compose up`.

| Situação | O que fazer |
|---|---|
| Mudou só `frontend/` | Recarregar a página (`Ctrl+F5`) |
| Mudou `main.py` ou `requirements.txt` | `docker compose up --build` |
| Mudou `init.sql` ou `docker-compose.yml`, ou quer o banco limpo | `docker compose down -v` e depois `docker compose up --build` |

> Obs: O `-v` apaga o volume: **todos os jogos salvos localmente somem**. Isso é necessário porque o `init.sql` só roda quando o banco é criado do zero. Já a coluna `codigo` (código do jogo) é criada pelo próprio backend quando ele sobe (função `preparar_banco`), então um banco que já existia continua funcionando sem o `down -v`.

Para entrar no banco: `docker exec -it wordhunt_db psql -U admin -d wordhunt` (a porta 5432 também está aberta no host).

### Como entrar no sistema sem a Lúdica (testes)

O WordHunt não tem mais tela de escolher usuário: o acesso depende dos dados que a Lúdica manda. Para testar sozinho, é preciso montar esses dados. A **hash** é o SHA-256 do texto `LUD1C@-` + `nametag` + `-` + `data_str` (a data em DDMMAAAA). Exemplo para gerar a hash:

```bash
python -c "import hashlib; print(hashlib.sha256('LUD1C@-Maria-04122026'.encode('utf-8')).hexdigest())"
```

Com a hash, há duas formas de entrar:

1. **Pela URL:** abrir `http://localhost/?nametag=Maria&email=aluno1@teste.com&tipo_perfil=Aluno&data_str=04122026&hash=HASH_GERADA`. O frontend manda esses dados para o backend e entra no painel do perfil informado (`Professor` ou `Aluno`).
2. **Pelo Swagger ou Thunder Client:** enviar `POST http://localhost:8000/api/auth/ludica` com o JSON abaixo e depois recarregar a página (F5). O frontend pergunta ao backend quem foi autenticado por último (`GET /api/sessao`).

```json
{
  "nametag": "Maria",
  "email": "aluno1@teste.com",
  "tipo_perfil": "Aluno",
  "data_str": "04122026",
  "hash_recebida": "HASH_GERADA"
}
```

O usuário é procurado pelo e-mail: se não existe, é cadastrado; se existe, o nome e o perfil são atualizados. O `init.sql` cadastra dois usuários de teste (*Prof. João*, `joao@ludica.com`, Professor; e *Aluno Maria*, `maria@ludica.com`, Aluno), que podem ser usados pelo e-mail.

## 5. Configurações

Tudo no `docker-compose.yml`: banco `wordhunt`, usuário `admin`, senha `adminpassword`, `DATABASE_URL=postgresql://admin:adminpassword@db:5432/wordhunt`, rede `wordhunt-net`, volume `wordhunt_db_data`. Sem a variável, o `main.py` usa `localhost:5432` como padrão. São credenciais de **desenvolvimento**.

Constantes importantes no código: `CONFIG`, `MIN_PALAVRAS`, `MAX_LETRAS` e `PONTOS_ACERTO` no `main.py` (regras do jogo e da pontuação); `API_URL`, `LIMITES`, `MAX_LETRAS`, `PONTOS_ACERTO` e `PONTOS_ERRO` no `script.js`; e o texto de `CREDITOS` (tela de créditos) no `script.js`.

## 6. Banco de dados

Modelo lógico (entidade-relacionamento):

```mermaid
erDiagram
    USUARIO |o--o{ CACA_PALAVRAS : "cria (id_professor)"
    USUARIO |o--o{ PARTIDA_HISTORICO : "joga (id_aluno)"
    CACA_PALAVRAS |o--o{ PARTIDA_HISTORICO : "id_jogo"

    USUARIO {
        int id_ludica PK "SERIAL"
        varchar100 nametag "NOT NULL"
        varchar255 email UK "NOT NULL"
        perfil_enum tipo_perfil "Professor ou Aluno"
    }

    CACA_PALAVRAS {
        int id_jogo PK "SERIAL"
        int id_professor FK
        varchar100 disciplina "NOT NULL"
        varchar150 assunto "NOT NULL"
        dificuldade_enum dificuldade "Fácil, Médio ou Difícil"
        jsonb perguntas_respostas "NOT NULL"
        jsonb matriz_letras "NOT NULL"
        varchar8 codigo UK "NOT NULL"
    }

    PARTIDA_HISTORICO {
        int id_partida PK "SERIAL"
        int id_aluno FK
        int id_jogo FK
        int pontuacao_obtida "NOT NULL"
        timestamp data_conclusao "default agora"
    }
```

- `Caca_Palavras` tem **UNIQUE em (disciplina, assunto, dificuldade)**.
- `Caca_Palavras` também tem a coluna **`codigo`** (`VARCHAR(8)`, `UNIQUE`, `NOT NULL`): o código curto do jogo, que o professor divulga e o aluno digita. Ela é criada e preenchida pelo backend quando ele sobe, e por isso não aparece no `init.sql`.
- As FKs não têm `ON DELETE CASCADE`, por isso o endpoint de excluir jogo apaga o histórico antes.
- **Não existem tabelas de Disciplina nem de Assunto**: são colunas de texto, e as sugestões e os filtros vêm de `SELECT DISTINCT`. Uma disciplina só "existe" depois que um jogo dela é salvo.
- `Partida_Historico` guarda as partidas concluídas dos alunos (`POST /api/partidas`) e é lida no histórico (`GET /api/alunos/{id_aluno}/historico`).
- `id_ludica` é um `SERIAL` (gerado pelo banco). Os usuários são criados ou atualizados pelo login via Lúdica (pelo e-mail), e o `init.sql` cadastra dois usuários de teste: *Prof. João* (Professor) e *Aluno Maria* (Aluno).

**Formato dos JSONB.** `perguntas_respostas` é uma lista como `[{"pergunta": "Onde tomamos café?", "resposta": "Xícara", "posicao": {"linha": 3, "coluna": 5, "dl": 0, "dc": 1, "tamanho": 6}}]` (pergunta e resposta guardadas como o professor digitou, com acento). `matriz_letras` é uma lista de listas de letras maiúsculas sem acento (15 linhas por 17, 21 ou 25 colunas).

> Obs: **O backend guarda a posição de cada palavra** (`posicao`: linha e coluna iniciais, passo por letra `dl`/`dc` e tamanho), então o frontend não precisa procurar as palavras na matriz. Só os jogos antigos, salvos antes dessa mudança, não têm `posicao`: nesses o frontend ainda procura as palavras na matriz (`localizarPalavra` no `script.js`), e se as letras aleatórias formarem a mesma palavra em outro lugar, as duas ocorrências ficam pintadas.

## 7. Backend (`backend/main.py`)

FastAPI com CORS liberado. Cada requisição abre e fecha uma conexão com o Postgres via `psycopg2`, sem ORM (o `sqlalchemy` está no `requirements.txt`, mas o `main.py` não usa). Ao subir, o backend roda `preparar_banco()`: espera o Postgres aceitar conexões (até 40 tentativas de 1,5 s), cria a coluna `codigo` se não existir e dá um código aos jogos que ainda não têm.

| Método | Rota | O que faz |
|---|---|---|
| POST | `/api/auth/ludica` | Valida a hash da Lúdica, cadastra ou atualiza o usuário e guarda como sessão atual. Devolve `{status, usuario}` (401 se a hash for inválida, 400 se o perfil não for Professor/Aluno) |
| GET | `/api/sessao` | Devolve o usuário autenticado por último (401 se ninguém foi autenticado) |
| GET | `/api/usuarios` | Lista usuários (o `script.js` atual não chama esta rota) |
| GET | `/api/filtros` | Opções de professor, disciplina, assunto e dificuldade, em cascata (cada lista respeita os outros filtros já escolhidos). Parâmetros opcionais: `professor`, `disciplina`, `assunto`, `dificuldade` |
| GET | `/api/jogos` | Lista os jogos que combinam com os filtros (`professor`, `disciplina`, `assunto`, `dificuldade`, todos opcionais). Com `codigo`, busca só pelo código e ignora os outros. Não devolve respostas nem grade |
| GET | `/api/disciplinas` | Disciplinas distintas de todos os professores |
| GET | `/api/assuntos/{disciplina}` | Assuntos distintos daquela disciplina |
| GET | `/api/jogos/professor/{id_professor}` | Jogos de um professor (com o `codigo`) |
| GET | `/api/jogos/{id_jogo}` | Jogo completo (404 se não existir) |
| POST | `/api/jogos` | Valida, gera a grade, cria o código e salva. Devolve `{id_jogo, codigo, matriz, perguntas_respostas}` |
| PUT | `/api/jogos/{id_jogo}` | Valida, **gera grade nova** e salva (não altera o `id_professor` nem o `codigo`) |
| DELETE | `/api/jogos/{id_jogo}` | Apaga o histórico e depois o jogo |
| POST | `/api/partidas` | Grava uma partida concluída do aluno em `Partida_Historico` e monta a pontuação para a Lúdica. Devolve `{id_partida, data_conclusao}` |
| GET | `/api/alunos/{id_aluno}/historico` | Partidas do aluno, da mais recente para a mais antiga |

Configuração por dificuldade (`CONFIG` no `main.py`): mínimo de 10 palavras e resposta de até 15 letras em todos os níveis.

| Dificuldade | Grade (linhas x colunas) | Máx. palavras | Direções |
|---|---|---|---|
| Fácil | 15 x 17 | 15 | direita e baixo |
| Médio | 15 x 21 | 20 | 8 direções |
| Difícil | 15 x 25 | 25 | 8 direções |

**Validações (erro 400):** dificuldade inexistente; quantidade de pares fora de 10 até o máximo do nível; par sem pergunta ou com resposta que não seja só letras (acentos aceitos); resposta com mais de 15 letras; palavras que não couberam na grade; erro genérico do banco ao salvar (inclusive repetir disciplina + assunto + dificuldade). A resposta é guardada com acento, mas entra na grade sem acento e em maiúsculas.

**Geração da grade:** as palavras são ordenadas da maior para a menor e posicionadas por sorteio de direção/linha/coluna (até 500 tentativas por palavra, até 50 grades). Podem se cruzar se a letra do cruzamento for igual. A posição de cada palavra (`linha`, `coluna`, `dl`, `dc`, `tamanho`) é guardada junto do par. O resto é preenchido com letras aleatórias. Como é tudo sorteado, salvar de novo o mesmo jogo gera uma grade diferente.

```mermaid
flowchart TD
    A["Recebe as respostas<br/>(sem acento, MAIÚSCULAS)"] --> B["Cria matriz vazia<br/>e ordena palavras da maior pra menor"]
    B --> C["Sorteia direção, linha e coluna"]
    C --> D{"Cabe na grade e as casas<br/>estão vazias ou com a mesma letra?"}
    D -- "sim" --> E["Escreve a palavra e guarda a posição<br/>(linha, coluna, direção, tamanho)"]
    D -- "não" --> F{"Restam tentativas?<br/>(500 por palavra)"}
    F -- "sim" --> C
    F -- "não" --> G{"Restam grades?<br/>(50 no total)"}
    G -- "sim" --> B
    G -- "não" --> H["Erro 400: não coube na grade"]
    E --> I{"Faltam palavras?"}
    I -- "sim" --> C
    I -- "não" --> J["Preenche vazios com letras A-Z aleatórias"]
```

**Código do jogo.** Tem 6 caracteres sorteados com `secrets` de um alfabeto de 31 símbolos (`ABCDEFGHJKMNPQRSTUVWXYZ23456789`, sem I, L, O, 0 e 1), o que dá cerca de 887 milhões de combinações. Se o código sorteado já existir, o backend sorteia outro (até 5 tentativas). Na busca, o backend ignora maiúsculas/minúsculas, espaços e hífen (`k7m-4qx` vira `K7M4QX`).

**Integração com a Lúdica.** Entrada: `POST /api/auth/ludica` recebe `nametag`, `email`, `tipo_perfil`, `data_str` (DDMMAAAA) e `hash_recebida`. O backend calcula o SHA-256 de `LUD1C@-{nametag}-{data_str}` e só aceita se for igual à hash recebida; ele não confere se a data é a de hoje. Saída: em `POST /api/partidas`, depois de gravar a partida, o backend monta o payload `{nametag, email, pontuacao, data, hash}` (hash calculada do mesmo jeito, com a data de hoje) e **por enquanto só imprime no log do container** (`[INTEGRAÇÃO LÚDICA]`). O envio de verdade (`urllib`) está comentado em `registrar_partida`, com o endereço `http://url-do-ludica/api/pontuacao` como exemplo, para ser ativado quando a equipe da Lúdica passar o endereço real.

**Partidas (`POST /api/partidas`).** Recebe `id_aluno`, `id_jogo` e `pontuacao_obtida`. Erros: 404 se o usuário ou o jogo não existir, 403 se o usuário não for Aluno e 400 ("Pontuação inválida para este jogo.") se a pontuação for maior que 5 vezes a quantidade de palavras do jogo (`PONTOS_ACERTO` × palavras). Não há limite para pontuação negativa.

## 8. Frontend (`frontend/`)

- `index.html`: todas as telas num arquivo só; cada uma é uma `div.screen`, e só a que tem `active` aparece. Telas: menu do professor, meus jogos, menu do aluno, filtros do aluno, perfil e histórico, configurações, créditos, passos 1 a 4 da criação e preview (a mesma tela serve para visualizar e para jogar). Há também a janela de aviso/confirmação (`modal-overlay`).
- `script.js`: toda a lógica (troca de telas, chamadas à API, validações, desenho da grade em CSS Grid, modo jogo, filtros, histórico, configurações e créditos).
- `style.css`: visual (tons de bege, bordas pretas, sombra "dura" nos botões).
- `sons/`: `correto.wav` e `incorreto.wav`.

**Entrada no sistema.** Não existe tela de login. Ao carregar a página, `iniciarSessaoLudica()` procura `nametag` e `hash` na URL; se existirem, manda os dados para `POST /api/auth/ludica` (se der erro, mostra "Acesso negado"). Se a URL não trouxer os dados, pergunta ao backend em `GET /api/sessao` (se não houver ninguém autenticado, mostra "Aguardando autenticação Lúdica"). Com o usuário em mãos, guarda o `id_ludica` e o perfil e abre direto o painel do professor ou do aluno.

**Modo jogo.** A seleção usa eventos de ponteiro (`pointerdown`, `pointermove`, `pointerup`) na grade; `selecaoAte()` encaixa o arrasto em uma das 8 direções e para na borda. A confirmação (balão ✔/✖, Enter e Esc) compara as letras selecionadas, ou elas ao contrário, com a resposta da dica escolhida. **A conferência do acerto e a soma dos pontos acontecem no navegador**: o frontend só envia a pontuação final ao backend quando o aluno termina a partida (`finalizarPartida`). Quando quem joga é o professor, é só teste e nada é enviado.

**Janelas e configurações.** `mostrarAviso()` e `confirmarAcao()` substituem o `alert` e o `confirm` do navegador (o texto entra com `textContent`, nunca como HTML). As configurações de som (ligado/desligado e volume) ficam no `localStorage` do navegador, na chave `wordhunt_config`.

**Regras duplicadas** entre frontend e backend (se mexer em uma, mexa na outra):

| Regra | Backend (`main.py`) | Frontend (`script.js`) |
|---|---|---|
| Máx. de palavras por nível | `CONFIG[...]["max_palavras"]` | `LIMITES` |
| Máx. de letras por resposta | `MAX_LETRAS` | `MAX_LETRAS` |
| Mínimo de palavras (10) | `MIN_PALAVRAS` | número fixo em `salvarJogo()` e no `index.html` |
| Pontos por acerto (5) | `PONTOS_ACERTO` | `PONTOS_ACERTO` (a perda por erro, `PONTOS_ERRO`, só existe no frontend) |
| Direções das palavras | `_tentar_gerar` | `localizarPalavra` (só para jogos antigos) |

## 9. Fluxos

### Professor cria um caça-palavras

```mermaid
sequenceDiagram
    actor P as Professor
    participant F as Frontend (script.js)
    participant B as Backend (FastAPI)
    participant D as PostgreSQL

    P->>F: "Criar Novo Caça-Palavras"
    F->>B: GET /api/disciplinas
    B->>D: SELECT DISTINCT disciplina
    D-->>B: lista
    B-->>F: disciplinas (autocomplete)

    P->>F: Preenche disciplina e avança
    F->>B: GET /api/assuntos/disciplina
    B->>D: SELECT DISTINCT assunto
    D-->>B: lista
    B-->>F: assuntos (autocomplete)

    P->>F: Escolhe assunto e dificuldade
    loop Para cada par dica/resposta
        P->>F: Adicionar Par
        F->>F: Valida (letras, sem espaço, até 15, limite do nível)
    end

    P->>F: "Salvar Jogo!"
    F->>B: POST /api/jogos
    B->>B: validar_jogo() e gerar_matriz()
    alt Validação ou geração falhou
        B-->>F: 400 com detail
        F-->>P: Janela "Erro ao salvar"
    else Deu certo
        B->>B: gerar_codigo()
        B->>D: INSERT INTO Caca_Palavras
        D-->>B: id_jogo (ou erro, ex.: UNIQUE)
        B-->>F: id_jogo, código, matriz e pares (ou 400)
        F-->>P: Tela de preview com o código do jogo
    end
```

Em resumo: o frontend busca as disciplinas (`GET /api/disciplinas`) e os assuntos da disciplina escolhida (`GET /api/assuntos/{disciplina}`) para as sugestões; valida cada par digitado; ao clicar em "Salvar Jogo!", envia `POST /api/jogos`; o backend valida, gera a grade, cria o código e grava; se algo falhar, devolve 400 com a mensagem, que o frontend mostra na janela "Erro ao salvar"; se der certo, o frontend abre a tela de preview com a grade e o código do jogo.

### Entrada pela Lúdica

```mermaid
sequenceDiagram
    participant L as Plataforma Lúdica
    participant F as Frontend (script.js)
    participant B as Backend (FastAPI)
    participant D as PostgreSQL

    L->>F: Abre o WordHunt com nametag, email, tipo_perfil, data_str e hash na URL
    F->>B: POST /api/auth/ludica
    B->>B: Calcula o SHA-256 de "LUD1C@-nametag-DDMMAAAA" e compara com a hash
    alt Hash inválida
        B-->>F: 401 "Acesso negado: Hash de validação inválida."
        F->>F: Mostra a janela "Acesso negado"
    else Hash válida
        B->>D: Procura o usuário pelo e-mail (cadastra se for novo, atualiza nome e perfil se já existir)
        D-->>B: usuário (id_ludica, perfil)
        B-->>F: status e usuario
        F->>F: Abre o Painel do Professor ou do Aluno
    end
```

Em resumo:

1. A Lúdica abre o WordHunt no navegador do usuário com `nametag`, `email`, `tipo_perfil`, `data_str` e `hash` na URL.
2. O frontend envia esses dados para `POST /api/auth/ludica`.
3. O backend calcula o SHA-256 de `LUD1C@-{nametag}-{data_str}` e compara com a hash recebida. Se for diferente, responde 401 ("Acesso negado: Hash de validação inválida."); se o perfil não for Professor ou Aluno, responde 400.
4. O backend procura o usuário pelo e-mail no `Usuario`: cadastra se for novo, ou atualiza nome e perfil se já existir, e devolve `{status, usuario}`.
5. O frontend guarda o `id_ludica` e o perfil e abre o Painel do Professor ou do Aluno.

### Aluno joga uma partida

```mermaid
sequenceDiagram
    actor A as Aluno
    participant F as Frontend (script.js)
    participant B as Backend (FastAPI)
    participant D as PostgreSQL
    participant L as Plataforma Lúdica

    A->>F: Jogar (filtros ou código do jogo)
    F->>B: GET /api/filtros e GET /api/jogos (ou /api/jogos?codigo=...)
    B->>D: SELECT DISTINCT ... e SELECT dos jogos
    D-->>B: opções e jogos
    B-->>F: opções dos filtros e lista de jogos

    A->>F: Jogar no caça-palavras escolhido
    F->>B: GET /api/jogos/id_jogo
    B-->>F: grade, dicas, respostas e posições

    loop Até achar todas as palavras
        A->>F: Escolhe a dica, arrasta na grade e confirma
        F->>F: Confere as letras: acerto +5, erro -5
    end

    F->>B: POST /api/partidas (id_aluno, id_jogo, pontuacao_obtida)
    B->>B: Confere o perfil Aluno e a pontuação máxima possível
    B->>D: INSERT INTO Partida_Historico
    D-->>B: id_partida e data_conclusao
    B-->>L: Pontuação com hash (envio ainda não ativo: só vai para o log)
    B-->>F: id_partida e data_conclusao
    F-->>A: Janela "Partida concluída!" com a pontuação final

    A->>F: Ver histórico
    F->>B: GET /api/alunos/id_aluno/historico
    B->>D: SELECT em Partida_Historico
    D-->>B: partidas
    B-->>F: partidas do aluno
```

Em resumo:

1. O aluno clica em **Jogar**. O frontend pede `GET /api/filtros` e `GET /api/jogos` (a cada mudança de filtro) ou `GET /api/jogos?codigo=...` (busca por código).
2. Ao clicar em **Jogar** num jogo, o frontend pede `GET /api/jogos/{id_jogo}` e recebe a grade, as dicas, as respostas e a posição de cada uma.
3. O aluno escolhe uma dica, arrasta na grade e confirma; o frontend confere a seleção e soma +5 ou −5.
4. Quando todas as palavras foram achadas, o frontend envia `POST /api/partidas` com `id_aluno`, `id_jogo` e `pontuacao_obtida`.
5. O backend confere o perfil do usuário e o teto da pontuação, grava em `Partida_Historico`, monta e imprime no log a pontuação para a Lúdica e devolve `{id_partida, data_conclusao}`.
6. O frontend mostra a janela "Partida concluída!" e oferece abrir o histórico (`GET /api/alunos/{id_aluno}/historico`). Se o salvamento falhar, oferece tentar de novo.

### Casos de uso

<img width="1241" height="1755" alt="Diagrama de Casos de Uso - WordHunt_page-0001" src="https://github.com/user-attachments/assets/ae4115d2-eea5-40d7-8f4d-15cb7e0c5c5c" />

Resumo: o **Aluno** seleciona jogo (extensões: modo aleatório, filtrar por dificuldade, filtrar por tema), visualiza perfil e histórico, joga e se autentica; o **Professor** mantém caça-palavras, se autentica e joga; a **Lúdica** (externa) se liga à autenticação.

## 10. Deploy

O único modo de execução presente nos arquivos é o **Docker Compose** da seção 4. Esta seção é para quem vai colocar o sistema no ar em um servidor. O que está marcado como **recomendação** não faz parte do repositório.

### 10.1 Requisitos do servidor

- Docker Engine e Docker Compose (comando `docker compose`) e Git.
- Portas **80** (site) e **8000** (API) livres no servidor e liberadas no firewall para os usuários, já que o navegador acessa as duas. A porta **5432** (Postgres) também é publicada pelo `docker-compose.yml`.
- Acesso à internet, para baixar as imagens `nginx:alpine`, `python:3.10-slim` e `postgres:15` e as dependências do `requirements.txt` na primeira subida.

### 10.2 Ajustes antes de subir

1. **Endereço da API.** Em `frontend/script.js`, trocar `const API_URL = "http://localhost:8000/api";` por `http://ENDERECO-DO-SERVIDOR:8000/api`. É o navegador do usuário que chama a API (o Nginx não faz proxy), então `localhost` apontaria para o computador dele.
2. **Senha do banco.** No `docker-compose.yml`, trocar `adminpassword` em `POSTGRES_PASSWORD` e, **igual**, em `DATABASE_URL` do backend. Atenção: o Postgres só usa `POSTGRES_PASSWORD` quando cria o banco do zero; num volume que já existe, a senha antiga continua valendo.
3. **Porta 5432.** O backend fala com o banco pela rede Docker (`db:5432`). Se não for preciso acessar o banco de fora do servidor, a linha `"5432:5432"` pode ser removida do `docker-compose.yml` (recomendação).
4. **CORS.** O `main.py` libera qualquer origem (`allow_origins=["*"]`). Em produção, restringir ao endereço do frontend (recomendação).
5. **Lúdica.** A Lúdica precisa abrir o WordHunt no endereço do servidor, com os dados e a hash na URL. Quando a equipe da Lúdica passar o endereço da API de pontuação, ativar o trecho comentado em `registrar_partida` (`main.py`) e subir o backend de novo.

### 10.3 Subir o sistema

```bash
git clone https://github.com/marceloareas/CacaPalavras.git
cd CacaPalavras-dev
# (fazer os ajustes da seção 10.2)
docker compose up -d --build
```

### 10.4 Conferir se subiu

```bash
docker compose ps
docker logs wordhunt_backend
```

- `docker compose ps` deve listar os três containers (`wordhunt_frontend`, `wordhunt_backend` e `wordhunt_db`) em execução.
- O log do backend deve mostrar `Uvicorn running on http://0.0.0.0:8000`.
- Abrir `http://ENDERECO-DO-SERVIDOR/` (sem os dados da Lúdica e sem ninguém autenticado antes, aparece a janela "Aguardando autenticação Lúdica", o que mostra que o site está no ar) e `http://ENDERECO-DO-SERVIDOR:8000/docs` (documentação da API).

### 10.5 Operação do dia a dia

| Tarefa | Comando |
|---|---|
| Ver logs do backend | `docker logs -f wordhunt_backend` |
| Parar (os dados continuam no volume) | `docker compose down` |
| Subir de novo | `docker compose up -d` |
| Atualizar para uma versão nova | `git pull` e depois `docker compose up -d --build` |

**Nunca use `docker compose down -v` em produção:** o `-v` apaga o volume `wordhunt_db_data`, ou seja, todos os jogos e o histórico. Como o `docker-compose.yml` não define política de reinício (`restart`), os containers não sobem sozinhos depois que o servidor reinicia: é preciso rodar `docker compose up -d` (recomendação: acrescentar `restart: unless-stopped` aos serviços).

### 10.6 Backup e restauração do banco (recomendação)

```bash
docker exec wordhunt_db pg_dump -U admin wordhunt > backup.sql
docker exec -i wordhunt_db psql -U admin -d wordhunt < backup.sql
```

O primeiro comando gera o backup; o segundo restaura um backup em um banco vazio.

### 10.7 O que o projeto não traz

O repositório não traz configuração de HTTPS, de proxy reverso, de autenticação da API nem de monitoramento. Se a infraestrutura exigir algum deles, precisa ser acrescentado por fora (por exemplo, um proxy na frente das portas 80 e 8000).

## 11. Limitações e o que falta

**Ainda não implementado:** modo aleatório (RN05); envio real da pontuação para a Lúdica (hoje só aparece no log do backend). As ideias de novos modos de jogo estão no Documento de Trabalho Futuro.

**Divergências nos documentos:**

> Obs: Algumas regras foram alteradas durante o desenvolvimento do trabalho

- **RN09** diz máximo de 25 palavras. Hoje o sistema limita por dificuldade (15, 20 ou 25), como nas RN10 a RN12.
- **RN05** fala em filtrar por professor, disciplina e assunto. O diagrama de casos de uso mostra filtrar por dificuldade e por tema. O sistema filtra pelos quatro (professor, disciplina, assunto e dificuldade) e também busca pelo código do jogo.
- **UC-02** está na lista de casos de uso mas não no diagrama desenhado.
- A **pontuação** passou a ser definida: +5 por acerto e −5 por erro (`PONTOS_ACERTO` e `PONTOS_ERRO`).

**A melhorar:**

- A API não tem autenticação por requisição: qualquer requisição altera ou exclui qualquer jogo, e `POST /api/partidas` aceita qualquer `id_aluno`.
- A sessão (`sessao_atual`) é uma variável global do backend: guarda só o último usuário autenticado e vale para todos os navegadores.
- A conferência das palavras e a soma dos pontos são feitas no navegador, e o backend só impede pontuação acima do máximo possível. O navegador do aluno também recebe as respostas em `GET /api/jogos/{id_jogo}`.
- A hash da Lúdica usa um texto fixo no código (`LUD1C@-`) e o backend não confere a data.
- A **RN07** é checada só no frontend (ignorando maiúsculas/minúsculas), e o banco só impede repetir a trinca exata disciplina + assunto + dificuldade.
- O histórico mostra os dados atuais do jogo (disciplina, assunto, dificuldade, professor e quantidade de palavras): se o professor editar o jogo, o histórico mostra a versão nova.
- Credenciais do banco no `docker-compose.yml`, CORS liberado para qualquer origem e porta do Postgres aberta (veja a seção 10.2).
---
