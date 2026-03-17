# TopHawks - Protocolo Genesis (parte 2)


Sistema completo de agente conversacional com LangChain 1.0, suporte a múltiplos modelos via OpenRouter, busca web com Tavily, e deploy em produção. Este repositório representa a evolução da Parte 1 (execução local via LangGraph Studio) para um sistema pronto para produção com API própria, autenticação, persistência em banco de dados e deploy na Railway e Vercel.

![Tela de Login](./img/login.png)

## Licença e Termos

O projeto é licenciado sob a **LICENÇA DA COMUNIDADE TOPHAWKS** (arquivo `LICENSE` na raiz).

### Resumo dos Termos

- Apenas membros verificados podem usar/alterar o código
- Membros podem criar soluções próprias (inclusive comerciais) com atribuição
- É proibido reempacotar como curso/material concorrente
- É proibido remover avisos de atribuição
- Violação implica rescisão imediata e possibilidade de indenização/tutela judicial
- Repositórios derivados devem permanecer privados ou com acesso restrito a membros

### Página de Termos

O frontend inclui página pública de termos em `/termos`, acessível mesmo sem autenticação.

## Sobre o Curso

Este projeto é a base prática da **Parte 2** do curso de sistemas de IA da comunidade TopHawks. A Parte 1 focou em execução local com LangGraph Studio; aqui expandimos para:

- API FastAPI customizada substituindo o LangGraph Studio
- Sistema de autenticação com passkey e JWT
- Persistência de conversas em PostgreSQL
- Streaming Server-Sent Events (SSE) real
- Deploy do backend na Railway
- Frontend Next.js 15 com React 19
- Deploy do frontend na Vercel

Após completar este curso, você terá:

- Sistema de IA completo em produção
- Conhecimento de deploy e infraestrutura
- Base para criar seus próprios agentes customizados
- Experiência com LangChain, LangGraph e FastAPI

## Visão Geral do Sistema

### Backend (`backend/`)
- Agente LangChain 1.0 usando `create_agent` com suporte a ferramentas
- API FastAPI e compatibilidade com LangGraph Studio para desenvolvimento isolado
- Middleware customizado para seleção dinâmica de modelo e Tavily
- Middleware de sumarização de threads
- Checkpointer PostgreSQL para persistência de threads
- Autenticação JWT com passkey compartilhada
- Streaming SSE para respostas em tempo real

### Frontend (`frontend/`)
- Next.js 15 com App Router e React 19
- Interface de chat com histórico de conversas
- Seleção dinâmica de modelos via `models.yaml`
- Sistema de autenticação integrado
- Suporte a streaming de respostas

### Recursos Principais

**Seleção de Modelos**

![Seleção de Modelos](./img/selecao_modelos.png)

Interface para escolher entre diversos modelos LLM via OpenRouter, com configuração de busca web Tavily.

**Gerenciamento de Threads**

![Seleção de Thread](./img/selecao_thread.png)

Criação e navegação entre múltiplas conversas persistentes.

**Autenticação**

![Tela de Login](./img/login.png)

Sistema de autenticação com passkey compartilhada e JWT.

**Interface de Chat**

![Chat em Ação](./img/chat.png)

Interface conversacional com suporte a markdown, code highlighting e streaming.

## Pré-requisitos

### Ferramentas Necessárias
- **Node.js** ≥ 18 (LTS recomendado)
- **npm** ≥ 9 (incluído com Node.js)
- **Python** ≥ 3.11
- **LangGraph CLI** 1.0+ (`pip install langgraph-cli`)
- **make** (macOS/Linux; Windows: Git Bash/MSYS2/WSL)

### Contas e Chaves de API
- Conta no [OpenRouter](https://openrouter.ai/) com créditos
- Chave API do [Tavily](https://tavily.com/) (opcional, para busca web)
- Conta no [LangSmith](https://langsmith.com/) (opcional, para observabilidade)
- Conta na [Railway](https://railway.app/) (para deploy do backend em produção)
- Conta na [Vercel](https://vercel.com/) (para deploy do frontend em produção)
- Domínio personalizado (opcional)

## O que precisamos para o desenvolvimento e deploy

1.  **Langsmith**: [https://smith.langchain.com/](https://smith.langchain.com/)
2.  **Railway**: [https://railway.com/](https://railway.com/) ou se quiser use meu código [https://railway.com?referralCode=WO6hQi](https://railway.com?referralCode=WO6hQi) (Não sou patrocinado. Apenas acredito que o produto é bom)
3.  **Vercel**: [https://vercel.com/](https://vercel.com/)
4.  **Namecheap** para domínios: [https://www.namecheap.com/](https://www.namecheap.com/)
5.  **Dbeaver**, cliente SQL: [https://dbeaver.io/](https://dbeaver.io/)
6.  **Docker Desktop** para nosso container: [https://www.docker.com/products/docker-desktop/](https://www.docker.com/products/docker-desktop/)

## Configuração Inicial

### 1. Clonar o Repositório

```bash
git clone <url-do-repositorio>
cd fastapp
```

### 2. Configurar Backend

#### Criar Ambiente Virtual Python

```bash
cd backend
python -m venv .venv
source .venv/bin/activate  # Windows: .\.venv\Scripts\Activate.ps1
pip install --upgrade pip
pip install -r requirements.txt
```

#### Configurar Variáveis de Ambiente

Copie o arquivo de exemplo e configure suas credenciais:

```bash
cd backend
cp .env.example .env
# Edite .env com suas credenciais reais
```

**Configuração mínima obrigatória no `.env`:**

```bash
# Banco de dados PostgreSQL (Supabase ou outro provedor)
DATABASE_URL=postgresql://postgres.xxxxxxxxxxxxxxxxxxxx:password@aws-0-sa-east-1.pooler.supabase.com:5432/postgres

# Autenticação simples
PASSKEY=your-secure-passkey-here

# API Key para modelos LLM
OPENROUTER_API_KEY=sk-or-v1-your-openrouter-key

# CORS para desenvolvimento
ALLOW_ORIGINS=*
ALLOW_CREDENTIALS=true
```

**APIs opcionais:**

```bash
# Busca web (opcional)
TAVILY_API_KEY=your-tavily-api-key

# Observabilidade (opcional)
LANGSMITH_TRACING=true
LANGSMITH_API_KEY=your-langsmith-api-key
LANGSMITH_PROJECT=coach-ai-project
```

### Configurar Banco de Dados

O sistema requer PostgreSQL via DATABASE_URL. **NÃO é necessário instalar PostgreSQL localmente**.

**Opções recomendadas:**

1. **Supabase** (Recomendado): [supabase.com](https://supabase.com)
   - Plano gratuito disponível
   - PostgreSQL gerenciado
   - Configuração automática

2. **Railway** (Para deploy): [railway.app](https://railway.app)
   - Adicione PostgreSQL como service
   - URL automática interna

3. **Neon** (Alternativa): [neon.tech](https://neon.tech)
   - PostgreSQL serverless
   - Plano gratuito

### 3. Configurar Frontend

Copie o arquivo de exemplo e ajuste conforme necessário:

```bash
cd frontend
cp .env.local.example .env.local
```

Conteúdo do `frontend/.env.local`:

```bash
# langgraph dev
LANGGRAPH_API_BASE=http://127.0.0.1:8000

# Endpoint prod
#LANGGRAPH_API_BASE=https://fastapp-......
```

#### Instalar Dependências do Frontend

```bash
npm install
```

## Modos de Execução

### Modo 1: Desenvolvimento Local (LangGraph Studio)

Ideal para desenvolvimento e testes rápidos. O LangGraph Studio fornece interface visual e API local.

#### Iniciar Backend (Studio)

```bash
cd backend
source .venv/bin/activate
langgraph dev
# Studio disponível em http://127.0.0.1:2024
```

#### Iniciar Frontend

Em outro terminal:

```bash
cd frontend
npm run dev
# Aplicação disponível em http://localhost:3000
```

#### Usando Makefile

```bash
make help                # Lista todos os alvos
make studio              # Backend LangGraph Studio (backend/)
make frontend            # Next.js dev server (frontend/)
make api                 # FastAPI com .env carregado (backend/)
make test-api            # Testes de integração do backend
make test-api-curl       # Requisição real via curl (precisa make api ativo)
make docker-build-run    # Build e sobe backend em Docker com backend/.env
```

> Windows: use Git Bash ou WSL para rodar `make`. Sem make, execute os comandos equivalentes manualmente (ex.: `cd backend && langgraph dev`).

### Modo 2: API Local (FastAPI) - OPCIONAL

Para testar o comportamento de produção localmente com database gerenciado.

#### Iniciar API FastAPI

```bash
cd backend
source .venv/bin/activate
uvicorn server.main:app --host 0.0.0.0 --port 8000 --reload

# Ou usando Makefile
make api
```

#### Ajustar Frontend para API Local

Edite `frontend/.env.local`:

```bash
LANGGRAPH_API_BASE=http://localhost:8000
```

Reinicie o frontend:

```bash
cd frontend
npm run dev
```

**Nota**: Certifique-se de que DATABASE_URL no `.env` aponta para seu banco PostgreSQL gerenciado (Supabase, Railway, etc.)

## Sistema de Autenticação

O sistema utiliza autenticação simplificada com passkey para desenvolvimento e JWT para sessões.

### Configuração de Autenticação

- **`PASSKEY`**: Senha de acesso simples (definida no .env)
- Tokens JWT automáticos para manter sessão
- Sem necessidade de banco de usuários complexo

### Fluxo de Autenticação

1. Cliente envia `POST /auth/login` com `{"passkey": "..."}`
2. Backend valida contra `PASSKEY` configurada no .env
3. Retorna `{"token": "...", "expires_at": "..."}`
4. Cliente inclui `Authorization: Bearer <token>` em todas as requisições
5. Frontend armazena token e gerencia expiração automaticamente

### Testar Autenticação Manualmente

```bash
# Login
curl -X POST http://localhost:8000/auth/login \
  -H "Content-Type: application/json" \
  -d '{"passkey":"your-configured-passkey"}'

# Usar token retornado
curl -H "Authorization: Bearer <token>" \
  http://localhost:8000/threads
```

## Deploy em Servidor Dedicado (VPS Ubuntu - sem instalar Postgres)

O sistema agora usa **apenas** `DATABASE_URL` (Supabase, Neon ou Railway).
**Nunca mais instale PostgreSQL na VPS.**

### Passos (leva 5 minutos)

```bash
# 1. Atualize o código
cd /caminho/do/seu/projeto
git pull

# 2. Configure o .env
cp backend/.env.example backend/.env
# Edite o arquivo e cole sua DATABASE_URL do Supabase
nano backend/.env

# 3. Execute sua aplicação diretamente
cd backend
python -m uvicorn server.main:app --host 0.0.0.0 --port 8000
```

**Pronto!** O sistema criará as tabelas automaticamente no Supabase.

### Variáveis obrigatórias no .env

```bash
DATABASE_URL=postgresql://postgres.xxxxx:password@aws-0-sa-east-1.pooler.supabase.com:5432/postgres
PASSKEY=suasenha123
OPENROUTER_API_KEY=sk-or-v1-xxxxxxxxx
```

### Opcional: Docker + Nginx para produção

Se quiser um setup mais robusto:

```bash
# Docker Compose simples (sem postgres)
cat > docker-compose.yml << 'EOF'
version: '3.8'
services:
  backend:
    build: ./backend
    ports:
      - "8000:8000"
    env_file:
      - ./backend/.env
    restart: unless-stopped
EOF

# Nginx reverso (para domínio)
cat > /etc/nginx/sites-available/coach-ai << 'EOF'
server {
    listen 80;
    server_name seu-dominio.com;
    location / {
        proxy_pass http://localhost:8000;
        proxy_set_header Host $host;
        proxy_buffering off;  # Para SSE
    }
}
EOF

ln -s /etc/nginx/sites-available/coach-ai /etc/nginx/sites-enabled/
systemctl reload nginx

# SSL com Let's Encrypt
snap install --classic certbot
certbot --nginx -d seu-dominio.com
```

## Estrutura do Projeto

```
fastapp/
├── backend/
│   ├── agente/
│   │   ├── __init__.py
│   │   ├── agente.py           # Definição do agente LangChain
│   │   ├── middleware.py       # Middleware para modelo/Tavily dinâmicos
│   │   └── tools.py            # Ferramentas customizadas
│   ├── server/
│   │   ├── __init__.py
│   │   ├── auth.py             # Sistema de autenticação JWT
│   │   ├── db.py               # Conexão e setup do PostgreSQL
│   │   ├── graph_app.py        # Integração LangGraph (app do agente)
│   │   ├── main.py             # FastAPI app principal
│   │   ├── models.py           # Modelos Pydantic
│   │   └── utils.py            # Utilidades do servidor
│   ├── tests/
│   │   └── test_server_integration.py
│   ├── .dockerignore
│   ├── .env.example
│   ├── Dockerfile
│   ├── langgraph.json          # Configuração LangGraph Studio
│   └── requirements.txt
├── frontend/
│   ├── public/
│   │   └── hawk_azul192.png
│   ├── src/
│   │   ├── app/
│   │   │   ├── api/
│   │   │   ├── globals.css
│   │   │   ├── history/
│   │   │   ├── icon.png
│   │   │   ├── layout.tsx
│   │   │   ├── page.tsx        # Página principal (chat)
│   │   │   ├── robots.ts
│   │   │   ├── sitemap.ts
│   │   │   └── termos/
│   │   ├── components/
│   │   │   ├── app/
│   │   │   │   ├── ChatPane.tsx
│   │   │   │   ├── HistoryList.tsx
│   │   │   │   ├── Sidebar.tsx
│   │   │   │   └── TopBar.tsx
│   │   │   ├── layout/
│   │   │   │   └── AppChrome.tsx
│   │   │   └── ui/
│   │   │       ├── alert.tsx
│   │   │       ├── badge.tsx
│   │   │       ├── button.tsx
│   │   │       ├── card.tsx
│   │   │       └── switch.tsx
│   │   ├── lib/
│   │   │   └── config.ts
│   │   ├── mock/
│   │   │   ├── conversations.ts
│   │   │   └── models.ts
│   │   └── state/
│   │       ├── useAuth.tsx     # Context de autenticação
│   │       └── useGenesisUI.tsx # Context do agente
│   ├── .env.local.example
│   ├── models.yaml             # Catálogo de modelos
│   ├── next.config.mjs
│   ├── package-lock.json
│   ├── package.json
│   ├── postcss.config.mjs
│   ├── tailwind.config.ts
│   └── tsconfig.json
├── img/
│   ├── chat.png
│   ├── login.png
│   ├── selecao_modelos.png
│   └── selecao_thread.png
├── .gitignore
├── LICENSE
├── Makefile
├── README.md
└── sistema_local.png
```

## Arquitetura do Agente

### Middleware Customizado

O middleware (`backend/agente/middleware.py`) intercepta requisições e:

1. Extrai configurações de modelo e Tavily do SystemMessage
2. Valida e sanitiza os parâmetros
3. Aplica configurações via `config.configurable`
4. Adiciona guardrails quando Tavily está desabilitado

### Checkpointer PostgreSQL

O `AsyncPostgresSaver` cria automaticamente quatro tabelas:

- **`checkpoint_migrations`**: Versão do schema do LangGraph
- **`checkpoints`**: Snapshots do estado por thread
- **`checkpoint_blobs`**: Blobs versionados por canal (mensagens, tasks)
- **`checkpoint_writes`**: Registros de writes/pending sends

Adicionalmente, criamos a tabela `threads` para listagem rápida de conversas.

### Streaming SSE

O endpoint `POST /threads/{thread_id}/runs/stream` envia eventos `text/event-stream`:

- **`chunk`**: Tokens individuais da resposta
- **`final`**: Mensagem completa ao final
- **`done`**: Sinaliza fim do stream

## Testes

### Testes Automatizados

```bash
# Testes do backend
cd backend
source .venv/bin/activate
make test-api

# Ou diretamente com pytest
pytest tests/test_server_integration.py -v
```

### Testes Manuais com cURL

```bash
# Health check
curl http://localhost:8000/health

# Login
curl -X POST http://localhost:8000/auth/login \
  -H "Content-Type: application/json" \
  -d '{"passkey":"minha-senha-local"}'

# Criar thread
curl -X POST http://localhost:8000/threads \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json"

# Enviar mensagem
curl -X POST http://localhost:8000/threads/<thread_id>/runs/wait \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "input": [{"role": "user", "content": "Olá!"}],
    "config": {
      "configurable": {
        "model_name": "google/gemini-2.5-flash",
        "use_tavily": false
      }
    }
  }'
```

## Consultas SQL Úteis

### Visualizar mensagens de uma thread

```sql
SELECT c.thread_id,
       c.checkpoint->'channel_values'->'messages' AS messages_json,
       c.metadata
  FROM checkpoints c
 WHERE c.thread_id = 'THREAD-ID-AQUI'
ORDER BY c.checkpoint_id DESC
 LIMIT 1;
```

### Quantidade de execuções por thread

```sql
SELECT thread_id, COUNT(*) AS total_runs
  FROM checkpoints
GROUP BY thread_id
ORDER BY total_runs DESC;
```

### Threads criadas recentemente

```sql
SELECT thread_id, created_at 
  FROM threads 
ORDER BY created_at DESC 
 LIMIT 20;
```

## Limitações Conhecidas

### Gemini + Tavily

Modelos como o Gemini 3 Pro Preview exigem que cada chamada de ferramenta tenha `thought_signature` (ver [documentação OpenRouter](https://openrouter.ai/docs/use-cases/reasoning-tokens)). Como ainda não preservamos esses "reasoning tokens", execuções com Tavily habilitado nesse modelo falham com `INVALID_ARGUMENT`.

**Solução temporária**: Use Tavily apenas em modelos que não exigem esse campo (Claude, Grok, etc.) ou desabilite a busca ao usar Gemini.

## Comandos Úteis

### Backend

```bash
make studio          # Inicia LangGraph Studio
make api             # Inicia FastAPI local
make test-api        # Executa testes automatizados
```

### Frontend

```bash
npm run dev          # Servidor de desenvolvimento
npm run build        # Build de produção
npm run start        # Servidor de produção
npm run lint         # Validação ESLint
```

### Desenvolvimento Combinado

```bash
# Terminal 1: Backend
make studio

# Terminal 2: Frontend
make frontend
```

### Testes

```bash
# Testes automatizados
make test-api

# Teste manual com cURL (requer make api rodando)
make test-api-curl
```

### Docker

```bash
# Build e execução local
make docker-build-run
```

## Observabilidade (Opcional)

Para rastreamento e debugging avançado do agente, configure o LangSmith:

### Configuração do LangSmith

1. Crie uma conta no [LangSmith](https://langsmith.com/)
2. Obtenha sua API Key no painel
3. Configure no `backend/.env`:

```bash
LANGSMITH_TRACING=true
LANGSMITH_API_KEY=your-langsmith-api-key
LANGSMITH_PROJECT=genesis-agent
```

### Benefícios

- **Tracing completo**: Visualize cada chamada do agente em tempo real
- **Debugging avançado**: Identifique gargalos e erros específicos
- **Métricas de performance**: Monitore latência e uso de tokens
- **Histórico de conversas**: Acompanhe interações do usuário

### Custo

O LangSmith oferece tier gratuito com limitações. Para uso em produção, considere os planos pagos.

### Notas de Release

### 2025-12-07 - Atualização de Segurança Crítica

**CVE-2025-66478** - Vulnerabilidade crítica no protocolo React Server Components

- **Impacto**: Possível Remote Code Execution (RCE) em ambientes não atualizados
- **Versão afetada**: Next.js 15.5.5 e anteriores
- **Versão corrigida**: Next.js 15.5.7
- **Ação requerida**: Atualização imediata obrigatória

[Detalhes completos da vulnerabilidade](https://nextjs.org/blog/CVE-2025-66478)

## Sugestões de Expansão

- Adicionar mais ferramentas customizadas ao agente
- Implementar sistema de usuários múltiplos
- Customizar layout
- Integrar com outros provedores de LLM
- Criar interface de administração
- Implementar rate limiting e quotas
- Adicionar testes end-to-end com Playwright

## Suporte

Para dúvidas e suporte:

- Comunidade TopHawks: [rhawk.pro/comunidade](https://www.rhawk.pro/comunidade)
- Issues no repositório (apenas para membros)
- Canal exclusivo no Discord da comunidade

---

**Desenvolvido por Ronnald Hawk para a Comunidade TopHawks**
