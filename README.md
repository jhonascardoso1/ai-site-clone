# AI Site Clone Studio

> Reconstrua a estrutura visual e semântica de qualquer página em componentes editáveis e exporte para múltiplos frameworks e para um tema WordPress completo.

**AI Site Clone Studio** é uma plataforma SaaS multiempresa que recebe uma **Fonte de Importação** (imagem, PDF ou URL) e a reconstrói em uma **Representação Intermediária Canônica (CIR — Canonical Intermediate Representation)**: uma árvore de componentes semânticos, acompanhada de um sistema de *design tokens*. A partir dessa representação, a plataforma exporta código para diversos frameworks de frontend, um tema WordPress pronto para produção e um arquivo Figma editável.

---

## Status do Projeto

| Item | Status |
|------|--------|
| Fase atual | **Fase 1 — Fundação (documentação)** |
| Código de aplicação | Ainda não iniciado (previsto para a Fase 3+) |
| Documentação de fundação | Em construção nesta fase |
| Versão | `0.0.0` (pré-alpha) |

> **Nota:** Nesta fase o repositório contém **apenas documentação**. Nenhum código de aplicação foi escrito ainda. Consulte o [Roadmap](docs/ROADMAP.md) para o plano de fases.

---

## Propósito

Times de produto, agências e desenvolvedores frequentemente precisam recriar layouts existentes — a partir de um mockup, de um PDF de referência ou de uma página publicada — em uma base de código limpa e editável. Fazer isso manualmente é lento e propenso a erros.

O AI Site Clone Studio automatiza esse fluxo:

1. **Ingestão** — o usuário fornece uma imagem, PDF ou URL.
2. **Análise por IA** — os motores de IA detectam layout, componentes, texto e *design tokens*.
3. **Modelagem canônica** — o resultado é convertido na CIR, independente de framework.
4. **Edição** — o usuário refina componentes, estilos e conteúdo em um editor visual.
5. **Exportação** — a CIR é traduzida para o(s) alvo(s) escolhido(s): React, Vue, Angular, Svelte, HTML/CSS, tema WordPress ou Figma.

---

## Como a documentação está organizada

Toda a documentação vive na pasta [`docs/`](docs/), com dois documentos de nível de repositório na raiz.

### Raiz

| Documento | Conteúdo |
|-----------|----------|
| [`README.md`](README.md) | Este arquivo: visão geral, propósito, organização e status. |
| [`SECURITY.md`](SECURITY.md) | Política de segurança e **conformidade legal/direitos autorais**. |

### Visão e Produto

| Documento | Conteúdo |
|-----------|----------|
| [`docs/PRD.md`](docs/PRD.md) | Esqueleto do Product Requirements Document (conteúdo completo na Fase 2). |
| [`docs/ROADMAP.md`](docs/ROADMAP.md) | Roadmap em fases/sprints (Fases 1–10). |

### Arquitetura e Engenharia

| Documento | Conteúdo |
|-----------|----------|
| [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) | Visão de arquitetura em alto nível (microsserviços, filas, dados). |
| [`docs/FRONTEND.md`](docs/FRONTEND.md) | Stack e diretrizes de frontend (Next.js). |
| [`docs/BACKEND.md`](docs/BACKEND.md) | Stack e diretrizes de backend (NestJS + Python). |
| [`docs/DATABASE.md`](docs/DATABASE.md) | Esqueleto do modelo de dados multiempresa. |
| [`docs/API.md`](docs/API.md) | Esqueleto da especificação de APIs REST e GraphQL. |

### Motores de IA e Exportadores

| Documento | Conteúdo |
|-----------|----------|
| [`docs/AI_ENGINE.md`](docs/AI_ENGINE.md) | Motores de IA: Vision, OCR, Component, Design e Export. |
| [`docs/WORDPRESS_ENGINE.md`](docs/WORDPRESS_ENGINE.md) | Gerador de tema WordPress (Elementor/Gutenberg/WooCommerce). |
| [`docs/FIGMA_ENGINE.md`](docs/FIGMA_ENGINE.md) | Exportador Figma. |

### Qualidade e Operação

| Documento | Conteúdo |
|-----------|----------|
| [`docs/SECURITY.md`](docs/SECURITY.md) | Diretrizes técnicas de segurança (XSS, CSRF, CSP, rate limit…). |
| [`docs/TESTING.md`](docs/TESTING.md) | Estratégia de testes (unit, integração, e2e, TDD). |
| [`docs/DEPLOY.md`](docs/DEPLOY.md) | Estratégia de deploy, Docker e CI/CD. |

---

## Glossário rápido

Estes termos têm significado consistente em toda a documentação (a referência canônica está em [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md#glossário-canônico)):

- **Fonte de Importação (Import Source):** imagem, PDF ou URL fornecida pelo usuário.
- **Ingestão (Ingestion):** aceitação e normalização da Fonte de Importação.
- **CIR (Canonical Intermediate Representation):** modelo semântico, independente de framework, do site reconstruído.
- **Árvore de Componentes (Component Tree):** a hierarquia de componentes editáveis dentro da CIR.
- **Design Tokens:** variáveis de design (cores, tipografia, espaçamento, sombras, raios).
- **Alvo de Exportação (Export Target):** destino da geração de código (React, Vue, WordPress, Figma…).
- **Organização (Tenant):** empresa cliente, unidade de isolamento multiempresa.
- **Projeto (Project):** um trabalho de clonagem dentro de uma Organização.

---

## Conformidade legal e direitos autorais ⚖️

O AI Site Clone Studio é uma ferramenta de reconstrução técnica. **Você é o único responsável pelo conteúdo que importa e reconstrói.**

- Utilize **apenas** conteúdos, imagens, PDFs e URLs sobre os quais você detenha direitos ou possua autorização explícita do titular.
- **Não** reproduza, clone ou redistribua sites, marcas, textos ou elementos visuais de terceiros sem autorização — isso pode violar direitos autorais, marcas registradas, contratos de licença e termos de uso.
- A plataforma destina-se a cenários legítimos: recriação dos seus próprios ativos, migração de sites que você controla, prototipagem a partir de mockups próprios, redesign sob contrato com o titular dos direitos, e fins educacionais com material devidamente licenciado.
- Antes de importar uma URL de terceiros, verifique os **Termos de Uso** e o `robots.txt` do site de origem.

Detalhes completos, incluindo a política de reporte de vulnerabilidades, estão em [`SECURITY.md`](SECURITY.md#conformidade-legal-e-direitos-autorais).

---

## Licença

A definir na Fase 2 (ver [`docs/PRD.md`](docs/PRD.md)).
