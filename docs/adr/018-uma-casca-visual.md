# ADR 018 — Uma casca visual

**Status:** proposed · **Data:** 25 de outubro de 2026

## Contexto

A sala de fechamento e as rotinas do razão conviviam em dois desenhos. A sala usava a barra azul, o papel e a barra de contexto. As rotinas abriam um segundo menu, com outro fundo e outro seletor de empresa. No piloto, com a demonstração ligada, a barra de contexto listava a empresa fictícia Orbe e não as empresas do escritório.

O [ADR 016](016-frontend-separado.md) já tinha colocado as duas superfícies no mesmo serviço de interface. Faltava decidir que elas são a mesma tela.

## Decisão

Depois do login há uma casca só: a sala descrita em [docs/rastro/SPEC.md](../rastro/SPEC.md).

- A barra lateral é o menu do produto: Hoje, Fechamentos, Pendências, Balancete, Conciliação, Migrações, Dados e ledger, Revisões de IA, Obrigações e entregas, Evidências, Integrações, Rotinas do razão e Administração.
- A barra de contexto lista as empresas do escritório e as competências dessa empresa. Trocar a empresa troca o `legal_entity_id` usado pelas rotinas. O seletor da Orbe fica só na rota de demonstração.
- Fechamentos, conciliação, migrações, lançamentos, evidências, balancete, plano, bancos e auditoria abrem dentro dessa casca. A exportação da competência tem contrato e fica em Evidências ([ADR 023](023-exportacao-operacional.md)). Onde ainda não há contrato — revisões de IA, obrigações e conectores — a mesma casca diz isso, sem inventar estado.
- A caminhada sintética da Orbe continua em `/app/rastro/demonstracao` enquanto `VITE_RASTRO_DEMO` não for `false`. Ela não é o contexto de trabalho e não grava lançamento.
- As rotas antigas (`/app/journals` e vizinhas) continuam, renderizadas na mesma casca, para não quebrar link já publicado.

## Consequências

Não existe segunda navegação. Um item do menu não devolve o usuário ao desenho anterior.

A demonstração deixa de ocupar Hoje. Quem entra vê a empresa selecionada e os lançamentos dela. Regime e UF só aparecem na demonstração, porque o cadastro da empresa ainda não guarda esses campos.

Publicar esta decisão é uma mudança de interface. A API não muda.

## Aditivo visual v0.7.0 — 06 de novembro de 2026

A renovação visual aplica a decisão de casca única também às páginas live e ao portal: tokens Rastro, Inter/Newsreader, tabelas legíveis, estados textuais e foco consistente substituem a cascata bege/verde legada nos controles genéricos. O portal continua sendo uma superfície própria, sem menu do escritório, seletor de empresa/competência, razão ou aprovação.

O motion produtivo limita-se a 150ms em navegação/controles, 160ms na sidebar móvel, painel e toast, sempre com `prefers-reduced-motion`; o scroll do razão usa `auto` nessa preferência. Não há count-up, interpolação de dinheiro/D/C/hash ou confirmação por animação. Não houve alteração de rota, estado material, papel, API, autorização, RLS, ledger ou impressão.

## Aditivo de acessibilidade v0.13.1 — 30 de novembro de 2026

A casca ganha o link "Pular para o conteúdo", que leva o foco ao conteúdo da página sem passar pelo menu. Hoje usa títulos de seção, datas dd/mm/aaaa e nomes acessíveis que dizem qual pendência ou rotina cada botão abre. A revisão seguiu as Web Interface Guidelines da Vercel, com a SPEC prevalecendo onde elas discordam ([DESIGN.md](../../design/rastro/DESIGN.md)). Não houve alteração de rota, estado material, papel, API, autorização, RLS, ledger ou impressão.
