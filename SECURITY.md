# Política de Segurança — AI Site Clone Studio

Este documento descreve a política de segurança de nível de repositório e a **conformidade legal/direitos autorais**. As diretrizes técnicas detalhadas (XSS, CSRF, CSP, sanitização, rate limit, etc.) estão em [`docs/SECURITY.md`](docs/SECURITY.md).

---

## Versões suportadas

O projeto está em fase pré-alpha (`0.0.0`). Ainda não há versões suportadas para produção. Esta seção será atualizada quando a primeira versão estável for publicada (ver [`docs/ROADMAP.md`](docs/ROADMAP.md)).

---

## Reporte de vulnerabilidades

Se você identificar uma vulnerabilidade de segurança:

1. **Não** abra uma issue pública.
2. Envie um relato privado ao time de segurança (canal a ser definido na Fase 2).
3. Inclua passos de reprodução, impacto estimado e, se possível, uma prova de conceito.
4. Comprometemo-nos a acusar o recebimento e a manter você informado sobre a correção.

Pedimos divulgação responsável: dê ao time tempo razoável para corrigir antes de qualquer divulgação pública.

---

## Conformidade legal e direitos autorais

O AI Site Clone Studio é uma **ferramenta de reconstrução técnica** de estrutura visual e semântica. Ela não julga a titularidade do conteúdo que você fornece. **A responsabilidade legal pelo uso da ferramenta é inteiramente do usuário.**

### Regras de uso aceitável

- **Use apenas conteúdo autorizado.** Importe imagens, PDFs e URLs somente quando você:
  - for o titular dos direitos; ou
  - possuir autorização explícita do titular; ou
  - estiver operando sob licença válida que permita o uso pretendido.
- **Não reproduza sites de terceiros sem autorização.** Clonar a estrutura, o design, os textos ou a identidade visual de um site de terceiro sem permissão pode violar:
  - direitos autorais (código, textos, imagens, layout);
  - direitos de marca (logos, nomes, identidade visual);
  - termos de uso e contratos de licença do site de origem;
  - direitos de banco de dados e concorrência desleal, conforme a jurisdição.
- **Respeite os controles do site de origem.** Antes de importar uma URL de terceiros, verifique os **Termos de Uso** e o arquivo `robots.txt`.

### Cenários legítimos de uso

- Recriação e migração dos **seus próprios** sites e ativos.
- Prototipagem a partir de **mockups próprios** (imagens/PDFs que você criou).
- Redesign **sob contrato** com o titular dos direitos.
- Fins **educacionais** com material devidamente licenciado ou de domínio público.

### Postura da plataforma

- A ferramenta **orienta ativamente** o usuário a usar apenas conteúdo autorizado (avisos na ingestão de URL e no onboarding — ver [`docs/ROADMAP.md`](docs/ROADMAP.md)).
- Registros de ingestão são auditáveis para fins de rastreabilidade.
- A plataforma pode aplicar bloqueios a domínios notoriamente protegidos e a solicitações que violem `robots.txt`, conforme configuração da Organização.

> **Aviso:** Este documento não constitui aconselhamento jurídico. Em caso de dúvida sobre a legalidade de um uso específico, consulte um advogado.

---

## Referências

- Diretrizes técnicas de segurança: [`docs/SECURITY.md`](docs/SECURITY.md)
- Arquitetura e isolamento multiempresa: [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md), [`docs/DATABASE.md`](docs/DATABASE.md)
