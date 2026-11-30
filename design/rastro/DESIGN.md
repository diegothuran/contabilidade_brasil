# Rastro — DESIGN.md

> Resumo do sistema visual para quem desenha ou escreve tela, inclusive agente de IA. A [SPEC](../../docs/rastro/SPEC.md) é a fonte de verdade: se este arquivo e ela discordarem, vale a SPEC, e este arquivo é corrigido. Os valores abaixo foram lidos de [tokens.json](tokens.json) e de [rastro.css](../../apps/web/src/rastro/rastro.css) em 30/11/2026. Este arquivo não muda o aplicativo.

## 1. Tese e atmosfera

O Rastro é a sala de trabalho de quem fecha a competência e entrega com evidência. A tela começa pelo que bloqueia, em qual empresa, com qual prazo e qual o próximo passo. O tom é de conferência: denso, preciso, calmo. A cor diz estado, a tipografia e o espaço dão a hierarquia, e o movimento só mostra que algo mudou de lugar. Nada na tela comemora, e o verde nunca aprova sozinho.

## 2. Cor por papel

Use sempre a variável, nunca o hex. As variáveis vivem em `.rastro` no CSS.

| Papel | Variável | Valor |
| --- | --- | --- |
| Texto principal / títulos | `--ink-900` / `--ink-950` | `#162536` / `#101c29` |
| Texto de apoio | `--ink-700`, `--ink-600`, `--ink-500` | `#42576a`, `#607485`, `#778b9c` |
| Marca, ação primária | `--blue-rastro` (hover `--blue-deep`) | `#1f5c86` (`#18486a`) |
| Realce suave da marca | `--blue-soft` | `#e9f3fa` |
| Fundo da página | `--paper` | `#f5f8fb` |
| Superfície | `--surface` / `--surface-muted` | `#ffffff` / `#f8fafc` |
| Borda | `--line` / `--line-dark` | `#dfe7ee` / `#cbd8e2` |
| Informação | `--info` / `--info-soft` | `#2f80ed` / `#ebf4ff` |
| Atenção | `--attention` / `--attention-soft` | `#b7791f` / `#fff6df` |
| Erro, bloqueio | `--danger` / `--danger-soft` | `#b84048` / `#fff0f1` |
| Verificado, concluído | `--success` / `--success-soft` | `#2f855a` / `#eaf7ef` |
| Neutro, sem estado | `--neutral` / `--neutral-soft` | `#6c7f90` / `#f0f4f7` |
| Barra lateral | fundo `--ink-950` | `#101c29` |

Estado sempre vem com texto. Verde só aparece com o critério ou a fonte do que foi verificado (SPEC §4, invariante 9).

## 3. Tipografia

- **Interface:** Inter (400, 500, 600, 650, 700).
- **Títulos de página e de pacote:** Newsreader 600. O `h1` vai de 2rem a 3,05rem, com entrelinha 1,04.
- **Corpo:** `--ink-700`, entrelinha 1,6. `h2` 1rem; `h3` 0,94rem.
- **Números:** valor, saldo, D/C e total usam `.amount` (`tabular-nums`, alinhado à direita, sem quebra). Nada de fonte nova para número.
- **Eyebrow:** `.eyebrow` é rótulo de seção em caixa alta, 0,68rem, 700. Já é muito usado (veja §10).

O CSS ainda não tem escala tipográfica: há perto de 60 tamanhos diferentes entre 0,57rem e 0,94rem. Tela nova reaproveita um tamanho que já existe numa peça parecida; não crie outro.

## 4. Componentes

Use a classe que existe antes de escrever CSS novo. Todos ficam em `rastro.css`.

| Peça | Classe | Regra |
| --- | --- | --- |
| Botão | `.button`, `.button--secondary`, `.button--compact` | 35px de altura (compacto 30px), raio 8px. Uma ação primária por bloco. |
| Painel | `.panel`, `.panel-heading`, `.panel--flush` | Raio 10px, borda `--line`, `--shadow-sm`. Não ponha painel dentro de painel. |
| Selo de estado | `.status-badge--success/attention/danger/info/neutral` | Raio 999px, ponto e texto. Nunca só cor. |
| Barra de contexto | `.context-bar` | Escritório > Cliente/CNPJ > Competência > Regime/UF > Estado (SPEC §5). Não repetir a competência na tela. |
| Tabela | `.table-toolbar`, `.report-table`, `.table-scroll` | Valores em `.amount`. A rolagem mostra o foco. |
| Evidência | `.evidence-drawer`, `.evidence-card` | Painel lateral de até 400px, sem tirar a pessoa do contexto. |
| Aviso | `.toast` | Até 400px, canto inferior direito. |
| Vazio | `.empty-state` | Diz o que falta e o próximo passo, em texto. |

## 5. Layout

- Barra lateral de 260px (230px até 960px, gaveta de até 290px a partir de 760px).
- Topo de 58px, fixo. Barra de contexto com no mínimo 52px.
- Conteúdo em `.page-container`, até 1440px, com 34px de margem lateral (24px até 960px). Portal até 1180px.
- Cortes do CSS: 1180, 960, 760, 640 e 420px.

## 6. Profundidade

Raio: 10px para cartão e painel, 8px para controle, 999px para selo. Sombra: `--shadow-sm` na superfície e `--shadow-md` só em camada flutuante (painel lateral, aviso). Sem glassmorphism e sem gradiente decorativo (SPEC §8).

## 7. Movimento

De 140 a 180ms, `ease`. Navegação e botão em 150ms, gaveta móvel, painel e aviso em 160ms. Com `prefers-reduced-motion`, o movimento cai para 1ms e a rolagem fica `auto`. Nunca anime dinheiro, D/C, saldo, total, hash, protocolo ou confirmação. Nenhum fluxo depende do fim de uma animação. O mapa completo está no [handoff visual](../../docs/design-motion/README.md).

## 8. Faça e não faça

**Faça:** título de seção em `h2`, mesmo com visual de eyebrow; data com `formatDate` (dd/mm/aaaa); botão repetido em lista com nome acessível que diga o objeto; estado em texto; contexto visível antes da ação material; valor com `.amount`; foco visível (contorno de 3px, `rgba(31, 92, 134, .28)`, afastado 2px); vazio, carregando, erro e sem permissão em todas as telas críticas; impressão só com o relatório do botão usado.

**Não faça:** hex fora das variáveis; gradiente decorativo; painel dentro de painel; animação de entrada em lista; ícone sozinho carregando significado; tela da IA que pareça decisão (a IA só aparece como `sugerido`, `revisado`, `aprovado`, `aplicado`, `rejeitado` ou `revertido`); identidade, paleta ou casca de terceiros, inclusive da Paralaxe.

## 9. Celular e impressão

Até 760px a barra lateral vira gaveta e a empresa escolhida continua visível no topo. A impressão esconde menu, barra e botões e leva empresa, CNPJ, competência, data de emissão e o aviso de relatório gerencial.

## 10. Desvios conhecidos

Lidos no CSS em 30/11/2026. São pauta, não correção autorizada; cada um passa pelo `/rastro-visual-handoff` antes de virar código.

1. **Gradientes.** `.evidence-callout` (`rastro.css:157`) e `.close-hero` (`rastro.css:163`) usam `linear-gradient`, o que contraria a SPEC §8.
2. **Cores sem variável.** A barra lateral usa uma paleta própria em hex (`#d9e6f0`, `#8eabc0`, `#6f8da3`, `#25465f`, `#a4ddff`, `#1c3346`, `#315a77`). O texto do selo de atenção usa `#906011` e a faixa da demonstração `#6d5314`, que parecem escolhidos por contraste.
3. **Escala tipográfica.** São perto de 60 tamanhos de fonte distintos, quase todos abaixo de 1rem.
4. **Eyebrow.** O rótulo em caixa alta aparece 69 vezes nos componentes. A própria SPEC cita um ("Cliente da empresa"). Desde a v0.13.1, quando o eyebrow é o título da seção (como em Hoje), ele é um `<h2 className="eyebrow">`: o visual fica, e o leitor de tela acha a seção.
5. **Fonte externa.** `rastro.css:1` importa Inter e Newsreader do Google Fonts, o que abre uma requisição a terceiro em cada tela.

## 11. Perguntas de decisão

1. A barra lateral ganha variáveis próprias (`--sidebar-*`) ou passa a derivar de `--ink-*`?
2. O texto de atenção vira variável (`--attention-text: #906011`) depois de medir o contraste?
3. Adotamos uma escala de 6 a 8 tamanhos e migramos aos poucos, tela por tela?
4. O eyebrow continua como marca do Rastro ou fica só onde separa seções de verdade?
5. As fontes passam a ser servidas pelo próprio `apps/web`?
6. Os dois gradientes saem ou entram na SPEC como exceção?

## 12. Para o agente que vai mexer em tela

1. Leia a SPEC, este arquivo e a skill `/rastro-visual-handoff`. Ela é a porta de entrada de qualquer mudança visual.
2. Use as classes da §4 e as variáveis da §2. CSS novo fica em `rastro.css`, escopado em `.rastro`.
3. Uma opinião de design por etapa: a SPEC decide a direção, o handoff decide o movimento, a revisão só aponta.
4. Ao revisar com uma lista genérica de boas práticas, a SPEC vence onde elas discordarem. Os textos ficam em português, com maiúscula só no início ("Gerar prévia", não "Gerar Prévia"). Estado da tela não precisa ir para a URL quando a SPEC diz que a competência mora na barra.
5. Mudança que a tela precisa entender atualiza, no mesmo commit, a SPEC, as ADRs, o README, o caderno, o OpenAPI e o README do piloto ([AGENTS.md](../../AGENTS.md)).
