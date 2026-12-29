# S3E System PRO · Arquitetura

> ERP com assistente de IA para uma empresa de engenharia elétrica. Em produção desde 2025, usado todos os dias pela equipe.

**Estudo de caso completo, com telas:** [antonio-junior.vercel.app/projetos/s3e-system-pro](https://antonio-junior.vercel.app/projetos/s3e-system-pro)
**Portfólio:** [antonio-junior.vercel.app](https://antonio-junior.vercel.app)

O código-fonte pertence à S3E Engenharia e é privado. Este repositório documenta a arquitetura, as decisões que tomei e o porquê de cada uma, para quem quiser entender como o sistema foi pensado.

---

## O problema

Orçamentos, obras, estoque e financeiro viviam em planilhas separadas. Montar um orçamento exigia copiar dados à mão entre arquivos, e ninguém tinha uma visão única da empresa.

## O que foi construído

Um ERP único com orçamentos (BDI, kits e quadros elétricos, PDF timbrado), obras e ordens de serviço, estoque, compras, financeiro com fluxo de caixa e DRE, RH e BI. Por cima dele, um assistente de IA que responde com os dados reais da empresa, e um atendente no WhatsApp.

**Resultado:** cerca de 40% menos tempo para gerar um orçamento.

---

## Visão geral

```mermaid
flowchart LR
    U["Equipe da S3E<br/>(navegador)"] --> T["Traefik<br/>HTTPS e roteamento"]
    W["Clientes no WhatsApp"] --> EV["Evolution Go<br/>+ Redis"]
    T --> FE["Front-end<br/>React + Vite"]
    T --> API["API<br/>Express + TypeScript"]
    EV --> API
    API --> DB[("PostgreSQL<br/>dados do ERP")]
    API --> VEC[("PostgreSQL + pgvector<br/>base de conhecimento")]
    API --> LLM["Ollama<br/>LLM local (Qwen3)"]
    API -. "só se o local cair" .-> GEM["Gemini"]
    API --> WH["Whisper<br/>transcrição de áudio"]
    API --> SEFAZ["SEFAZ / prefeitura<br/>NF-e e NFS-e via SOAP"]
    MCP["Servidor MCP<br/>depuração por IA"] --> API
    MCP --> DB
```

Tudo roda self-hosted num servidor TrueNAS da própria empresa, com Docker Compose.

## Como o assistente responde uma pergunta

```mermaid
sequenceDiagram
    participant U as Usuário
    participant A as API
    participant R as RAG (pgvector)
    participant L as LLM local
    participant F as Ferramentas do ERP
    U->>A: "Quanto temos a receber esta semana?"
    A->>R: busca híbrida (vetor + full-text)
    R-->>A: trechos da documentação do módulo financeiro
    A->>L: pergunta + contexto + ferramentas permitidas ao usuário
    L-->>A: chamar contas_a_receber(período = semana)
    A->>F: executa com as permissões do usuário
    F-->>A: dados reais do banco
    A->>L: resultado da ferramenta
    L-->>A: resposta em linguagem natural
    A-->>U: resposta com os números do sistema
```

---

## Decisões de arquitetura e por que tomei cada uma

### 1. LLM local, nuvem só como reserva
**Contexto:** o assistente lê financeiro, clientes e compras.
**Decisão:** o modelo roda no Ollama, no servidor da própria empresa. O Gemini só entra se o modelo local estiver fora do ar.
**Por quê:** dado financeiro e de cliente não deve sair da empresa por padrão. Rodar local também elimina custo por token no uso diário.
**Custo da escolha:** um modelo local é menor que os de nuvem, então a qualidade depende muito do contexto que eu entrego a ele, o que me levou às duas decisões seguintes.

### 2. Tool calling em vez de deixar o modelo adivinhar
**Decisão:** o assistente não responde de memória. Ele tem mais de 15 ferramentas tipadas (financeiro, estoque, OS, compras, agenda) e chama a que precisa.
**Por quê:** número de negócio tem que vir do banco, não da imaginação do modelo. As ferramentas também respeitam as permissões de quem pergunta: o assistente não mostra a alguém o que essa pessoa não veria na tela.

### 3. RAG com busca híbrida, em banco separado
**Decisão:** embeddings de 768 dimensões com índice HNSW (similaridade de cosseno), combinados com busca full-text em português. Ficam num PostgreSQL com pgvector separado do banco transacional.
**Por quê:** só a busca vetorial erra em termos exatos (código de produto, nome de módulo); só o full-text erra em perguntas parafraseadas. Juntas, cobrem os dois casos. O banco separado evita que reindexação e consultas pesadas de IA disputem recurso com o ERP.

### 4. Servidor MCP para investigar produção
**Decisão:** um servidor MCP interno com handlers por domínio (comercial, fiscal, alocação, rastreio).
**Por quê:** quando um usuário relata um problema, a IA consegue ler o estado real do sistema e me ajudar a achar a causa, em vez de eu reproduzir tudo à mão.

### 5. Guardrails no atendente do WhatsApp
**Decisão:** filtros de entrada e de saída nas mensagens, e transcrição de áudio com Whisper rodando no próprio servidor.
**Por quê:** o canal é público. O atendente não pode ser induzido a revelar dados internos, e áudio de cliente também não deve ir para um serviço externo.

### 6. Fiscal sem intermediário
**Decisão:** NF-e e NFS-e montadas em XML, assinadas digitalmente e enviadas por SOAP. A BrasilAPI preenche CEP, CNPJ e NCM.
**Por quê:** menos dependência de serviços pagos por nota e controle total sobre erros de validação.

---

## Stack

**Back-end:** Node.js, Express, TypeScript, Prisma, Socket.io, Swagger
**Front-end:** React, Vite, TanStack Query e Table, FullCalendar
**Dados:** PostgreSQL, pgvector (HNSW), Redis
**IA:** Ollama (Qwen3), Gemini (reserva), EmbeddingGemma, Whisper, MCP
**Infra:** Docker Compose, Traefik, TrueNAS
**Qualidade:** 251 arquivos de teste (Jest e Vitest)

## Meu papel

Desenvolvi o sistema do início ao fim: levantamento de requisitos com os usuários, back-end, front-end, integração fiscal, IA, deploy self-hosted e suporte em produção. Uso IA (Claude Code, Cursor) como ferramenta de engenharia: eu defino a arquitetura e reviso, testo e valido cada mudança antes de ela ir para produção.

---

**Antonio Junior dos Santos** · Desenvolvedor Back-end e AI Engineer · Itajaí, SC
[Portfólio](https://antonio-junior.vercel.app) · [GitHub](https://github.com/Antonio-JDev) · [WhatsApp](https://wa.me/5547996362471)
