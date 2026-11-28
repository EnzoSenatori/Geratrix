# Geratrix

**Registro do cuidado em Instituições de Longa Permanência para Idosos (ILPIs).**

O Geratrix é um aplicativo para o cuidador registrar, no próprio turno, tudo o que acontece com os residentes: tarefas da rotina, medições de sinais vitais, medicações, ocorrências e exercícios de reabilitação feitos com uma caneleira instrumentada. O objetivo é substituir anotações em papel e passagens de turno verbais por um registro rastreável, com autoria e horário, e que não pode ser alterado depois de gravado.

Projeto desenvolvido em grupo na disciplina de Projetos de Engenharia da Computação. A parte de IoT (caneleira) foi feita na disciplina de Desenvolvimento IoT, em parceria com o IMREA.

---

## 🚀 Acesse o projeto no ar

O mesmo servidor no Azure publica as duas versões do aplicativo:

| Versão | Link | O que é |
|---|---|---|
| **Flutter (web)** | **https://geratrix-backend-mvp.azurewebsites.net/app/** | Versão atual do aplicativo, refeita em Flutter e conectada à API do backend |
| HTML + CSS | https://geratrix-backend-mvp.azurewebsites.net/ | Versão anterior, em HTML e CSS (templates Jinja renderizados pelo Flask), mantida como referência e backup |

> **Com `/app`** → aplicativo em Flutter.
> **Sem `/app`** → aplicativo em HTML e CSS.

**Para testar:** escolha um dos três perfis de cuidador e digite o PIN de demonstração `1234`.

> ℹ️ O app está no plano gratuito do Azure: o primeiro acesso depois de um tempo parado pode demorar alguns segundos. O banco de dados de demonstração volta ao estado inicial sempre que o app reinicia ou recebe um novo deploy.

---

## 🛠️ Tecnologias

| Camada | Tecnologias |
|---|---|
| **Frontend atual** | Flutter (web) · Dart · Material Design · pacote `http` (chamadas à API) · pacote `mqtt_client` (caneleira) |
| **Frontend anterior** | HTML5 · CSS3 com metodologia **BEM** · templates **Jinja2** |
| **Backend** | Python 3.10 · **Flask** · Gunicorn · Werkzeug (hash de PIN) |
| **Banco de dados** | SQLite (schema em `schema.sql`, dados de demonstração em `seed.py`) |
| **IoT** | Caneleira instrumentada · MQTT sobre WebSocket seguro (broker EMQX Cloud) |
| **Testes** | `unittest` + `test_client` do Flask · provas automatizadas das correções OWASP · `flutter analyze` |
| **CI/CD** | GitHub Actions |
| **Hospedagem** | Azure App Service (Linux, plano F1) |

---

## 🔄 Da versão em HTML e CSS para Flutter

O Geratrix passou por três etapas:

1. **Protótipo em HTML e CSS puro** — telas estáticas de baixa fidelidade, com estilos organizados em BEM (`base/`, `layout/`, `components/`) e um wireframe PNG para cada tela. Esses arquivos continuam na raiz do repositório.
2. **Backend Flask com as telas HTML** — o protótipo virou templates Jinja (`backend/templates/`) servidos pelo Flask, com banco SQLite, login por PIN, abertura e encerramento de turno e registro de check-ins.
3. **Refatoração para Flutter** — o frontend foi reescrito em Flutter (`geratrix_flutter/`). Em vez de receber páginas prontas do servidor, o app conversa com uma **API JSON** (`/api/...`) criada no mesmo backend, com as mesmas regras de negócio e de segurança da versão HTML.

Como o Flask serve o build web do Flutter em `/app/`, as duas versões rodam juntas no mesmo servidor: a página e a API ficam na mesma origem (sem CORS) e o cookie de sessão `HttpOnly` é enviado pelo navegador sem que o código Dart tenha acesso a ele.

> **Status:** por enquanto o Flutter está publicado só na **versão web**. O projeto já tem a estrutura para Android e iOS, mas as versões mobile ainda não foram geradas nem publicadas.

---

## 📱 Funcionalidades

- Seleção de perfil do cuidador e login por PIN
- Abertura de turno, com a passagem do turno anterior
- Lista de tarefas do dia por residente, com status (pendente, atrasada, concluída)
- Registro de tarefa concluída
- Registro de medição (pressão arterial, glicemia etc.), com confirmação em duas etapas quando o valor está fora da faixa
- Conferência de medicação
- Justificativa de tarefa não realizada
- Prontuário rápido do residente
- Registro de exercício com a caneleira instrumentada
- Encerramento do turno, com resumo de pendências e observações para o próximo cuidador
- Histórico de turnos e painel do gestor

### Fluxos principais

- Seleção de perfil → PIN → abertura do turno → lista de tarefas
- Lista → registro de tarefa / medição / medicação → retorno à lista
- Registro de tarefa → justificativa de não realização
- Lista → residente → histórico
- Lista → exercício com a caneleira → retorno à lista
- Lista → encerramento do turno
- Perfil gestor → painel de cuidadores

---

## 🏗️ Arquitetura

```text
                 Azure App Service (geratrix-backend-mvp)
              ┌────────────────────────────────────────────────┐
 Navegador ──►│  Flask (Gunicorn)                              │
              │   ├── /          → telas HTML + CSS (Jinja)    │
              │   ├── /app/      → build web do Flutter        │
              │   └── /api/...   → API JSON usada pelo Flutter │
              │                        │                       │
              │                     SQLite                     │
              └────────────────────────────────────────────────┘

 Caneleira (IoT) ──MQTT──► Broker EMQX ◄──WebSocket seguro── Tela de exercício (Flutter)
```

---

## 📂 Estrutura do repositório

```text
Geratrix/
├── backend/                  # Servidor Flask (o que vai para o Azure)
│   ├── app.py                # Rotas HTML, API JSON e rota /app do Flutter
│   ├── schema.sql            # Tabelas e triggers do banco
│   ├── seed.py               # Dados de demonstração
│   ├── prova_a01.py          # Prova da correção OWASP A01
│   ├── prova_a08.py          # Prova da correção OWASP A08
│   ├── templates/            # Telas HTML (Jinja)
│   ├── css/                  # Estilos BEM
│   ├── flutter_web/          # Build web do Flutter servido em /app
│   └── requirements.txt
├── geratrix_flutter/         # Código-fonte do app Flutter
│   └── lib/
│       ├── screens/          # Telas
│       ├── services/         # API, sessão e MQTT da caneleira
│       ├── models/           # Modelos de dados
│       ├── widgets/          # Componentes reutilizáveis
│       ├── main.dart         # Entrada do app
│       └── main_caneleira.dart  # Entrada de teste só da tela da caneleira
├── testes/                   # Testes automatizados da API e execução das provas OWASP
├── .github/workflows/ci.yml  # CI/CD
├── css/  *.html              # Protótipo original em HTML e CSS (estático)
└── wireframes/               # Um PNG para cada tela
```

---

## 🔌 API

Todas as rotas abaixo respondem em JSON. As que gravam dados exigem sessão (401 sem login) e corpo JSON (415 se não for JSON).

| Método | Rota | Descrição |
|---|---|---|
| GET | `/api/cuidadores` | Lista os cuidadores (sem PIN nem hash) |
| POST | `/api/login` | Login por PIN (403 PIN incorreto, 429 cuidador bloqueado) |
| GET | `/api/turno/abrir` | Dados para abrir o turno |
| POST | `/api/turno/abrir` | Abre o turno |
| GET | `/api/lista` | Tarefas do dia |
| POST | `/api/checkin/<id>` | Registra tarefa concluída (409 se já registrada hoje) |
| POST | `/api/checkin/<id>/medicao` | Registra medição (confirmação em duas etapas fora da faixa) |
| POST | `/api/checkin/<id>/nao-realizado` | Registra tarefa não realizada com justificativa |
| POST | `/api/turno/encerrar` | Encerra o turno e devolve as pendências |
| POST | `/api/sair` | Encerra a sessão |

---

## 🔒 Segurança (OWASP Top 10)

O grupo trabalhou três categorias do OWASP Top 10 no backend:

| Categoria | O que foi feito |
|---|---|
| **A01 – Quebra de controle de acesso** | A chave que assina a sessão vem de variável de ambiente (`SECRET_KEY` no Azure), nunca do código. A autoria de cada registro vem da sessão, e não de ids enviados pelo cliente. |
| **A07 – Falhas de identificação e autenticação** | PINs guardados com hash **scrypt**; bloqueio do cuidador por 5 minutos após 5 tentativas erradas seguidas; cookie de sessão `HttpOnly` e `SameSite=Lax`, que expira após 15 minutos sem uso. |
| **A08 – Falhas de integridade de dados** | Triggers no SQLite impedem alterar (`UPDATE`) ou apagar (`DELETE`) um check-in já gravado. |

As provas `prova_a01.py` e `prova_a08.py` tentam explorar as falhas e rodam no CI: se alguma delas conseguir, o pipeline falha.

---

## ⚙️ CI/CD

O workflow `.github/workflows/ci.yml` roda no GitHub Actions a cada push ou pull request nas branches `main`, `developer` e `tcm/flutter-backend`:

1. **Backend (Python 3.10)** — instala as dependências, roda os 13 testes automatizados da API (num banco temporário) e as provas OWASP A01 e A08.
2. **Flutter** — `flutter analyze` e `flutter build web --base-href /app/`.
3. **Deploy no Azure** — só em push na `main` e só se os dois jobs anteriores passarem: monta o pacote (backend + build do Flutter), confere se não falta nem sobra nada, publica no Azure App Service e faz um teste de fumaça em `/`, `/app/` e `/api/cuidadores`.

Ou seja, o que está no ar sempre vem da `main`.

---

## 💻 Como rodar localmente

### Pré-requisitos

- Python 3.10 ou superior
- Flutter SDK (o CI usa a versão 3.47.9, canal stable), só se for mexer no app Flutter

### Backend + versão HTML

```bash
cd backend
python -m venv .venv
# Windows: .venv\Scripts\activate   |   Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt
python app.py
```

- Versão HTML: http://localhost:5000/
- Versão Flutter: http://localhost:5000/app/ (usa o build que já está em `backend/flutter_web/`)

O banco `geratrix.db` é criado e populado automaticamente na primeira execução. Para voltar aos dados iniciais, apague o arquivo e rode de novo.

### Atualizar o build do Flutter

O app Flutter chama a API no mesmo endereço da página, por isso deve ser testado servido pelo Flask:

```bash
cd geratrix_flutter
flutter pub get
flutter build web --release --base-href /app/
```

Depois, copie o conteúdo de `geratrix_flutter/build/web/` para `backend/flutter_web/` e acesse http://localhost:5000/app/.

### Testar só a tela da caneleira

```bash
cd geratrix_flutter
flutter run -d chrome -t lib/main_caneleira.dart --dart-define=MQTT_SENHA=<senha do broker>
```

A senha do broker MQTT nunca vai para o código nem para o build publicado.

### Testes automatizados

Na raiz do repositório:

```bash
python -m unittest discover -s testes -v   # testes da API
python testes/rodar_provas.py              # provas OWASP A01 e A08
```

---

## 🦵 Caneleira instrumentada (IoT)

A tela de exercício se conecta à caneleira por MQTT (WebSocket seguro). A caneleira publica cada repetição do exercício e, ao fim da série, o app recebe quantas repetições foram válidas.

Tópicos usados:

| Tópico | Uso |
|---|---|
| `imrea/g01/caneleira/cmd` | Comandos do app para a caneleira |
| `imrea/g01/caneleira/estado` | Estado da caneleira |
| `imrea/g01/caneleira/ack` | Confirmação dos comandos |
| `imrea/g01/caneleira/sessao/+` | Resultados das sessões de exercício |

> No site publicado a caneleira não se conecta, porque a senha do broker não entra no build público. Para usá-la, rode localmente com `--dart-define=MQTT_SENHA=...`.

---

## ⚠️ Limitações conhecidas

- O banco SQLite do Azure é recriado a cada reinício ou deploy (registros, turnos e bloqueios voltam ao estado inicial).
- O plano gratuito F1 limita a banda diária; por isso o `canvaskit` do Flutter é carregado do CDN do Google.
- A caneleira não funciona no site publicado (ver seção acima).
- Um clique duplo pode gerar check-in duplicado (falta uma restrição `UNIQUE` no schema).
- As tarefas pertencem aos residentes: ainda não são divididas por cuidador nem filtradas por turno (previsto no backlog).
- No Flutter, o histórico de turnos e o painel do gestor ainda usam dados de exemplo.
- O cookie de sessão ainda não tem o atributo `Secure`.
- O app no Azure roda em Python 3.10, versão que já saiu da lista de versões suportadas.

---

## 🖼️ Wireframes

A pasta [`wireframes/`](wireframes) tem um PNG para cada tela do protótipo original.

---

## 👥 Equipe

- Enzo Senatori
- Rafael de Oliveira Corrêa
- Theo Casella Mendonça