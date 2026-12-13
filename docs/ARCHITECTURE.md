# Arquitetura Técnica — vite_react_shadcn_ts

> **Versão:** `0.0.0` | **Stack Principal:** `Node.js (TypeScript)`

## 1. Visão Topológica

```mermaid
flowchart TB
    USER["Usuário / Cliente / API"]
    subgraph CORE["vite_react_shadcn_ts (Node.js (TypeScript))"]
        src["src (74 arq.)"]
        supabase["supabase (2 arq.)"]
    end
    USER --> src
    src --> supabase
```

## 2. Responsabilidade dos Módulos

### `src/`
- **Arquivos mapeados:** 74
- **Container próprio (Dockerfile):** Não
- **Propósito identificado:** Módulo `src`

### `supabase/`
- **Arquivos mapeados:** 2
- **Container próprio (Dockerfile):** Não
- **Propósito identificado:** Módulo `supabase`

## 3. Superfícies de Integração

- **Rotas HTTP mapeadas:** 0
- **Subcomandos CLI mapeados:** 0
- **Variáveis de ambiente detectadas:** 0

*Mantido pelo Agente CLIO (`Pantheon IO · penta-spec-cli`).*
