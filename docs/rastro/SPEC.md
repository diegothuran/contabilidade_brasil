# SPEC — Contrato de interface v0.13.1

> Fonte de verdade da experiência do front-end. Atualizações de comportamento, estado, linguagem visual ou estrutura precisam atualizar este arquivo antes do código.

## 1. Tese

O produto ajuda escritórios de contabilidade a **fechar e entregar com evidência**. A tela começa pelo trabalho e pelas exceções, não pelo catálogo de módulos. Toda decisão material deve permitir voltar à fonte, explicar o motivo e identificar quem aprovou.

## 2. Vocabulário canônico

- **Escritório:** organização/tenant que opera a carteira.
- **Cliente/CNPJ:** entidade empresarial atendida pelo escritório; sempre exibir razão social e identificador suficiente.
- **Competência:** período contábil/fiscal em análise, por exemplo `01/2025`.
- **Fonte:** documento, arquivo, integração, usuário ou modelo que originou um dado.
- **Lote:** conjunto importado/processado com hash, origem, estado e idempotência.
- **Evidência:** documento, evento, regra, aprovação, protocolo, recibo, timestamp ou pacote que sustenta uma decisão.
- **Sugestão:** proposta de regra/IA que ainda não tem efeito material aprovado.
- **Aprovação:** decisão humana registrada com ator, horário e justificativa quando exigida.
- **Protocolo:** retorno identificável de transmissão; tentativa de envio não é protocolo.
- **Recibo:** confirmação disponibilizada pelo órgão/parceiro; protocolo sem recibo não é aceite.
- **Pacote de fechamento:** snapshot/exportação que reúne checklist, ledger, reconciliações, obrigações, aprovações e manifesto.

## 3. Estados canônicos

### Entrada
`recebido` · `incompleto` · `duplicado` · `inválido` · `aguardando documento`

### Processamento
`em fila` · `processando` · `requer revisão` · `falhou` · `pronto para aprovar`

### Reconciliação
`não iniciado` · `parcialmente reconciliado` · `reconciliado` · `divergência aceita` · `bloqueado`

### Fechamento
`aberto` · `pré-fechamento` · `aguardando aprovação` · `fechado` · `entregue` · `reaberto com motivo`

### Entrega
`preparada` · `validada` · `transmitida` · `protocolo recebido` · `cliente notificado` · `leitura confirmada` · `contestada`

### IA
`sugerido` · `revisado` · `aprovado` · `aplicado` · `rejeitado` · `revertido`

### Integração
`saudável` · `sincronizando` · `atenção` · `degradada` · `sem conexão`

## 4. Invariantes visíveis

1. Nenhum journal publicado é editado silenciosamente; correção é reversão/ajuste com nova versão.
2. Nenhuma fonte original é apagada; versões derivadas apontam para a origem.
3. Dry-run não publica efeito.
4. Score/candidato de conciliação é sugestão, não aprovação.
5. IA nunca publica journal, paga título ou transmite obrigação sozinha.
6. “Enviado” não é “aceito”; aceite requer retorno identificável, protocolo e recibo quando aplicável.
7. Fechamento só avança com bloqueios resolvidos ou não aplicáveis com motivo.
8. Reprocessamento é idempotente e mostra escopo/resultado.
9. Verde significa verificado/concluído e sempre vem acompanhado de texto, fonte ou critério.
10. Todo contexto de ação material mostra escritório, cliente/CNPJ, competência, origem, responsável e impacto.

## 5. Contexto global obrigatório

A barra de contexto deve exibir, nesta ordem: `Escritório > Cliente/CNPJ > Competência > Regime/UF > Estado do fechamento`. No aplicativo, o escritório fica na barra lateral. O seletor só aparece para o administrador geral que já tem acesso a mais de um escritório. Quem tem o login ligado a um escritório só vê o nome desse escritório. A troca limpa a empresa e a competência escolhidas. A empresa escolhida fica marcada no topo, com razão social e CNPJ, ao lado de uma busca que permanece visível. A busca responde enquanto a pessoa digita, por nome ou CNPJ, inclusive por aproximação, e ignora maiúsculas, acentos e pontuação. A competência aparece uma vez, na barra, como mês e ano. O balancete, as pendências da competência, o lançamento novo, a importação, a conciliação e a exportação usam essa competência e não repetem o seletor. Regime e UF só entram quando o cadastro os tiver. Trocas de empresa ou competência não podem ser silenciosas quando há ação selecionada ou aprovação pendente. Abrir uma pendência da fila do escritório troca a empresa e a competência, e a barra passa a mostrar esse contexto. A caminhada sintética usa dados fictícios e não comunica efeitos reais. O cliente da empresa não usa esta barra: vê o escritório e a própria empresa, sem seletor.

## 6. Regras de interação

- A home responde: o que bloqueia o fechamento, em qual empresa, qual o prazo e qual é o próximo passo. O próximo passo abre a pendência e a barra acompanha a empresa e a competência. Os lançamentos recentes continuam na mesma tela.
- Ação primária resolve/encaminha; “abrir detalhes” é secundária.
- Aprovação em massa exige prévia de escopo, contagens, impacto agregado e confirmação contextual.
- Rejeição pede motivo quando muda o estado operacional.
- Toda tela crítica possui estado vazio, carregando, erro e sem permissão planejável.
- Painel de evidência abre em camada lateral sem retirar o usuário do contexto.
- Filtros nunca alteram o contexto global.

## 7. IA e automação

A IA só aparece como `sugerido`, `revisado`, `aprovado`, `aplicado`, `rejeitado` ou `revertido`. Uma sugestão sempre informa: objeto/escopo, ação proposta, evidências, confiança, impacto, versão/regra, responsável e como desfazer. Não usar “a IA conciliou” quando houve somente sugestão.

Na conciliação, a contrapartida sugerida aparece como `Sugerido pelo histórico: {código} {nome} (confiança {alta, média ou baixa})` ou `Sugerido pela IA: {código} {nome} (confiança {alta, média ou baixa}) — confira`, com a justificativa no `title`. A tela pré-seleciona a primeira sugestão no campo de contrapartida; nada é enviado sem a pessoa apertar o botão que já existe. O resumo do mês para o cliente não usa IA ([ADR 034](../adr/034-resumo-do-mes-para-o-cliente.md), [ADR 035](../adr/035-sugestao-de-conta-por-modelo.md)).

Em Revisões de IA, cada ponto da revisão do mês é `sugerido` até alguém decidir e `revisado` depois ("Revisado: Procede" ou "Revisado: Não procede"). O ponto informa escopo (empresa e competência), evidências, relevância, modelo e versão do prompt, e quem pediu e quem decidiu. Não tem efeito contábil, então não há o que desfazer; a decisão muda por outra decisão ([ADR 036](../adr/036-revisao-do-mes-por-ia.md)).

## 8. Design tokens v0.1.0

- Assinatura: `--ink-900: #162536` e `--blue-rastro: #1f5c86`.
- Superfícies: `--paper: #f5f8fb`, `--surface: #ffffff`, `--line: #dfe7ee`.
- Semântica: `--info: #2f80ed`, `--attention: #b7791f`, `--danger: #b84048`, `--success: #2f855a`.
- Tipografia de interface: `Inter, ui-sans-serif, system-ui, sans-serif`; títulos de pacote: `Newsreader, Georgia, serif`.
- Raios: 10px em cards, 8px em controles, 999px em badges.
- Elevação: sombra discreta; evitar gradientes decorativos e glassmorphism.
- Motion: 140–180ms; respeitar `prefers-reduced-motion`.

## 9. Definition of done de tela

A tela está pronta quando contém: contexto visível; estado textual além de cor; fonte/frescor quando houver dado; ação com próximo passo; detalhe/evidência navegável; estados vazio/carregando/erro; foco e teclado; layout de desktop e colapso coerente em telas menores; nenhum claim de cobertura fiscal, aceite, assinatura ou segurança sem contrato/evidência.

### 9.1 Adoção visual v0.7.0

A casca produtiva e o portal usam os tokens Rastro desta seção também nos controles genéricos de páginas live. A base bege/verde legada não participa mais da cascata de botões, campos, tabelas, estados de erro ou superfícies do portal. A tipografia segue Inter para interface e Newsreader para títulos; cards usam 10px, controles 8px e badges 999px, com foco visível em links, botões e campos.

As transições de navegação e controles permanecem contidas em 150ms; sidebar móvel usa 160ms; entrada do painel de evidências e toast usa 160ms. `prefers-reduced-motion` remove movimento não essencial e o scroll do razão usa `auto` nessa preferência. Nenhuma transição altera valores, D/C, saldos, totais, hashes, protocolos ou estados materiais; a API, os papéis, o tenant e a casca única permanecem inalterados.

## 10. Dados sintéticos

Usar somente organizações e empresas fictícias, sem CPF real, certificados, documentos reais, segredos, URLs privadas ou dados bancários reais. O front inicial é demonstrativo; ações de aprovar/rejeitar atualizam apenas estado local.

## 11. Decisões abertas

Nome definitivo e identidade; estados/municípios do piloto; obrigações iniciais; política de retenção; materialidade; conectores; métricas de sucesso; SLA/RPO/RTO; requisitos jurídicos de protocolo/assinatura; quem devolve o arquivo, se dez arquivos bastam, se a conversa entra no pacote, se o envio sem pedido vira pendência sozinho e qual a antecedência do lembrete.

## 12. Montagem no aplicativo

A sala fica em `/app/rastro` e é a primeira tela depois do login. Ela é a única casca do serviço de interface `apps/web` ([ADR 016](../adr/016-frontend-separado.md), [ADR 018](../adr/018-uma-casca-visual.md)). Não há segundo menu nem segundo fundo.

| Menu | O que abre |
| --- | --- |
| Hoje | Pendências que bloqueiam o fechamento no escritório, com empresa, prazo e o próximo passo, e os lançamentos recentes da empresa selecionada. Mostra a contagem de documentos enviados pelo cliente sem pedido. |
| Fechamentos | Checklist da competência, fechamento, hash do snapshot e download do pacote. Sem execução aberta, mostra "Abrir checklist" para quem prepara ou aprova; a leitura não cria execução. Reabertura continua na lista. O checklist `2026.11-1` traz "Pontos de atenção do extrato" e "Conferências do balancete", que ficam pendentes enquanto a contagem é maior que zero e não bloqueiam o fechamento. Com a competência fechada, aparece o painel "Resumo para o cliente" (eyebrow "Cliente da empresa"): as frases fixas, o estado em texto ("Rascunho, o cliente ainda não vê", "Publicado para o cliente" ou "Retirado", com "Motivo da retirada: …"), "Gerar resumo" ou "Recalcular resumo" para preparador, aprovador e admin, "Publicar" para aprovador e admin que não geraram o rascunho (quem gerou lê "Você gerou este rascunho. Outra pessoa precisa publicar.") e "Retirar", que pede "Motivo da retirada (mínimo 10 caracteres)" e "Confirmar retirada". A reabertura retira o resumo. |
| Pendências | Pedidos da competência da barra, a fila do escritório ou os documentos enviados pelo cliente sem pedido. O arquivo entra nas evidências e a confirmação tira o bloqueio do fechamento. Abrir um item da fila troca a empresa e a competência na barra. O pedido recebido pode ser devolvido ao cliente, com motivo. A conversa fica no pedido. Classificar um envio cria um pedido já recebido na competência da barra. |
| Pontos de atenção do balancete | Acima da tabela do balancete, o bloco "Pontos de atenção", com "Conferências informativas: não bloqueiam o fechamento.": saldo invertido pela natureza da conta (inclusive conta redutora, até existir o campo de natureza) e saldo parado há 3 meses ou mais. Cada linha mostra conta, valor e explicação, e o nome da conta abre o razão. O bloco some quando não há ponto. |
| Balancete e razão | Saldo anterior, débito, crédito e saldo atual da competência da barra, com D (devedor) e C (credor), totais e a diferença entre débitos e créditos. A busca filtra por código ou nome; por padrão só aparecem contas com saldo ou movimento. Clicar na conta abre o razão abaixo, do saldo anterior ao saldo atual. Imprimir e Baixar CSV (Excel) ficam no cabeçalho; o razão tem os próprios. A impressão esconde menu, barra e botões, leva empresa, CNPJ, competência, data de emissão e o aviso de relatório gerencial, e imprime só o relatório do botão usado. O cartão em Rotinas do razão e a rota antiga continuam. |
| DRE | Em Relatórios, ao lado do balancete, pelos links Balancete · DRE · Balanço. Receitas, despesas e resultado do mês e do acumulado no ano, agrupados pela conta raiz do plano, só com contas que têm valor. Os cartões mostram receitas, despesas e lucro ou prejuízo do ano. O encerramento do exercício não entra. Imprimir e Baixar CSV (Excel) no cabeçalho, com o aviso de demonstração gerencial sem layout oficial. |
| Balanço | Ativo, passivo e patrimônio líquido no fim da competência. Antes do encerramento, o PL mostra a linha "Resultado do exercício não encerrado". O cartão Diferença fica verde quando o ativo é igual ao passivo mais o PL. Imprimir e Baixar CSV (Excel) no cabeçalho. |
| Assinaturas da DRE e do Balanço | Depois da tabela, as duas demonstrações mostram e imprimem duas linhas de assinatura: "Nome — Contador, CRC-PE 012345/O" e "Nome — Sócio-administrador". O CPF não aparece. Sem cadastro, a linha diz "Responsável técnico não cadastrado" (ou "Representante legal não cadastrado") e a impressão não é bloqueada. Na tela, um aviso com a palavra "Aviso" e a cor de atenção diz o que falta; para o admin ele traz o link "Definir as assinaturas da empresa", para os outros pede que falem com o admin. O aviso não sai no papel. O CSV traz "Responsável técnico" no cabeçalho e o bloco "Assinaturas" no fim ([ADR 030](../adr/030-signatarios-das-demonstracoes.md)). |
| Prévia da ECD | `/app/rastro/ecd`, em Relatórios, pelo link "Prévia da ECD" no balancete. No topo, o aviso fixo "Prévia para conferência no PVA. Não transmitir." Dados da escrituração (UF, município IBGE, Junta com NIRE ou cartório sem NIRE, data, situação especial e número do livro). O rótulo da data muda com o registro: "Data do arquivamento" na Junta e "Data de abertura" no cartório, com a dica "Sem NIRE, a ECD usa a data de abertura do CNPJ no I030.". Na Junta aparece também "Data da conversão (opcional)", para quem era sociedade simples e virou empresária: todos leem, só o admin salva, e a recusa da API aparece em texto. Ano-calendário (pré-seleciona o da competência da barra) e o botão "Gerar prévia" para preparador, aprovador e admin. Enquanto o worker trabalha, "Gerando a prévia…". Pronto, mostra o nome `ECD-PREVIA-<cnpj>-<ano>.txt`, o SHA-256, o botão "Baixar arquivo (.txt)", a lista de pendências por severidade (Falta, Atenção, Suposição, Fora da prévia), com link para onde corrigir, e as conferências internas em texto ("Fecha" ou "Não fecha"). Nada é transmitido ou assinado ([ADR 031](../adr/031-registry-minimo-e-previa-ecd.md)). |
| Prévia da EFD-Reinf | `/app/rastro/reinf`, em Relatórios, pelo link "Prévia da EFD-Reinf" ao lado de "Prévia da ECD" no balancete. Usa a empresa e a competência da barra. No topo, o aviso fixo "Prévia para conferência. Não assinar nem transmitir." A lista mostra os pagamentos com retenção da competência: data, beneficiário com o documento mascarado em parte (CNPJ `12.***.***/0001-**`, CPF `***.456.789-**`), natureza, bruto, IR (base e valor, "dispensado" quando há base sem valor) e CSRF (base e valor; "não se aplica" para pessoa física). Todos do escritório leem; preparador, aprovador e admin incluem e excluem ("Excluir" pede "Confirmar exclusão"). O formulário "Novo pagamento" pede tipo (PJ ou PF), CNPJ ou CPF, nome, natureza (lista da Tabela 01 da prévia, pelo tipo), data, bruto, base e valor do IR e, só para PJ, base e valor da CSRF, mais descrição opcional. O sistema não calcula imposto. A recusa da API aparece em texto ao lado do campo ("Recusado: …"). Competência fechada não aceita inclusão nem exclusão. "Gerar prévia" (preparador, aprovador e admin) mostra "Gerando a prévia…" e, pronto, o nome `REINF-R4000-PREVIA-<cnpj>-<AAAAMM>.zip`, o SHA-256, "não transmissível", o botão "Baixar arquivo (.zip)", a contagem por evento (R-4010, R-4020, R-4099), as conferências em texto ("Valida no XSD" ou "Não valida no XSD"; o IR contra o razão aparece como não conferido nesta prévia) e as pendências agrupadas por severidade (Falta, Atenção, Suposição, Fora da prévia), com link para o formulário de pagamentos ou para as assinaturas da empresa. Pendência dos dados cadastrais da empresa fica sem link, porque não há tela de edição. Vazio, carregando, erro e sem permissão aparecem em texto. O cliente da empresa não acessa. Nada é assinado ou transmitido. |
| Encerramento do exercício | Painel no balancete de dezembro, só para preparador e admin. Escolhe a conta do PL (pré-seleciona 3.2.01) e gera o rascunho em 31/12. Abre o lançamento criado, que segue enviar, aprovar e publicar por outro usuário. Recusa com a mensagem da API quando há lançamento pendente no ano, quando o encerramento já existe ou quando não há o que encerrar. |
| Conciliação | Casos de conciliação. O resumo da conta mostra "{n} ponto(s) de atenção" da competência. O caso com alerta mostra a etiqueta "Atenção" com a explicação (pagamento repetido com histórico parecido ou transferência entre contas da mesma empresa), sem botão de ação nova. O caso sem par mostra a contrapartida sugerida, pré-selecionada, com o rótulo da §7. Com a chave do modelo no ambiente, preparador, aprovador e admin veem "Pedir sugestão à IA"; enquanto a operação roda, "Pedindo sugestões…". Concluída com aviso, a tela diz "Limite diário de sugestões por IA atingido: parte dos casos ficou sem sugestão da IA." ou "A IA não respondeu todos os casos. Confira os que ficaram sem sugestão."; falha, "A sugestão por IA falhou. Siga com a escolha manual." Sem chave, o botão não aparece. |
| Migrações | Lotes de importação. |
| Dados e ledger | Lançamentos. |
| Revisões de IA | `/app/rastro/revisoes-ia`, com a empresa e a competência da barra. Aviso fixo: "Sugestão da IA para conferência. Não altera o razão, não decide o checklist e não vai ao cliente. Só dados fictícios do piloto (ADR 036)." Com a chave do modelo no ambiente, preparador, aprovador e admin veem "Pedir revisão à IA"; enquanto a operação roda, "Revisando…". Sem chave, "Revisão por IA indisponível neste ambiente." e nenhum botão. A revisão mais recente mostra quem pediu, o modelo e a versão do prompt, e os estados em texto: "Revisão em andamento.", "A revisão falhou. Peça de novo mais tarde.", "A IA não devolveu uma resposta completa. Peça de novo.", "A IA não apontou nada nesta competência." e, quando os números mudaram depois da revisão, "Os números da competência mudaram depois desta revisão. Peça outra para conferir.". Cada ponto mostra título, relevância (alta, média ou baixa), categoria, explicação, o estado da §7 ("Sugerido pela IA — confira" ou "Revisado: Procede"/"Revisado: Não procede") e as evidências como links: conta e conferência abrem o balancete, indicador abre a DRE, pendência abre Fechamentos. Preparador, aprovador e admin decidem **Procede** ou **Não procede**, com nota opcional; a decisão mais recente vale e mostra quem decidiu. Consulta só lê. O cliente da empresa não acessa. A recusa da API aparece em texto, inclusive "Limite diário de revisões por IA atingido" ([ADR 036](../adr/036-revisao-do-mes-por-ia.md)). |
| Obrigações e entregas | Estado vazio: não há obrigação versionada nesta versão. |
| Evidências | Documentos da empresa e a exportação da competência da barra. Os estados aparecem em texto: em fila, gerando, pronto, falhou. Não há lista de operações nesta tela. |
| Integrações | Estado vazio: nenhum conector externo. As contas bancárias ficam nas rotinas. |
| Rotinas do razão | Novo lançamento, balancete, plano, bancos, auditoria e, para o admin, nova empresa. |
| Administração | O admin convida uma pessoa do escritório ou um cliente ligado a uma empresa. Convidar um cliente que já existe para a mesma empresa, mas ainda sem login, só cria o login. A senha temporária vai por e-mail e não aparece na tela. Quem não é admin vê que só o admin convida. Abaixo, a lista de empresas leva, em cada linha, à tela de assinaturas. |
| Assinaturas da empresa | `/app/rastro/empresas/:id/assinaturas`, só admin. Escolhe o contador entre quem do escritório cadastrou o CRC; o técnico aparece com "(técnico, não assina)" e não pode ser escolhido. Mostra a validade da certidão de quem foi escolhido. Recebe nome, CPF e cargo do representante legal (sócio-administrador, administrador, diretor ou titular). Quem não é admin vê que só o admin define. A recusa da API aparece em texto. |
| Perfil | `/app/rastro/perfil`, pelo link Perfil ao lado de Sair. A pessoa cadastra o próprio CPF, a UF, o número e a categoria do CRC, e, se quiser, a certidão de regularidade e a validade. Mostra o registro atual e diz "(vencida)" quando a validade passou. Vale só para o escritório ativo. |
| Demonstração | Caminhada sintética da Orbe, só com `VITE_RASTRO_DEMO` diferente de `false`. |

A barra de contexto marca a empresa escolhida e mantém a busca ao lado. A competência dessa empresa vale para o balancete, o lançamento novo, a importação, a conciliação, as pendências da competência e a exportação. A caminhada sintética tem o próprio seletor e não altera a empresa do sistema. As rotas `/app/journals`, `/app/accounts` e vizinhas permanecem e renderizam na mesma casca.

## 13. Portal do cliente

O cliente não entra na sala do escritório. A casca mostra o nome do escritório e a razão social e o CNPJ formatado da empresa do login. O botão Sair encerra a sessão no provedor de login. Não há seletor de escritório, de empresa nem de competência, e não há menu de razão, fechamento, conciliação ou administração.

O vocabulário da tela é pedido, prazo, estado e arquivo. O topo mostra abertos, recebidos, vencidos e o próximo prazo. Há duas listas: em aberto (pedido aberto e arquivo recebido) e histórico (pedido confirmado e pedido cancelado). O cancelado mostra o motivo. Cada pedido mostra o mês de referência. O cliente abre o pedido e vê os arquivos. O devolvido aparece riscado, com o motivo, e não some. No pedido aberto ou com arquivo recebido, o cliente envia outro arquivo, até dez ativos, e escreve uma mensagem. A conversa mostra Cliente ou Escritório. Confirmar, cancelar e devolver não aparecem. O download usa o nome original do arquivo. O cliente também envia um documento sem pedido, com uma nota. Esse envio não bloqueia o fechamento. O cliente liga ou desliga os avisos por e-mail. O aviso traz o título, o prazo e o link. Não mostra CNPJ, nome de arquivo nem a conversa.

Quando o escritório publica o resumo do mês, o portal mostra o cartão "Resumo do mês" com a competência (MM/AAAA) e as frases fixas do mais recente; os anteriores ficam em "Meses anteriores". Rascunho, resumo retirado e resumo de outra empresa não aparecem. O cartão não mostra quem gerou nem quem publicou.

Nada nesta tela fala em journal, balancete, papéis do escritório, exportação ou outro cliente.

## 14. Changelog

- `0.13.1` — Acessibilidade de Hoje: o link "Pular para o conteúdo" aparece no primeiro Tab e leva o foco ao conteúdo da página. Os títulos "Pendências que bloqueiam" e "Lançamentos recentes" passam a ser títulos de seção para o leitor de tela, com o mesmo visual. O lançamento recente mostra a data como dd/mm/aaaa, como o prazo da fila. Cada "Abrir pendência" diz ao leitor de tela qual pedido e qual empresa abre, a contagem da lista avisa quando muda e a coluna da ação tem nome. Em Rotinas do razão, "Abrir" diz qual rotina abre e a seta não é lida. Nada muda em API, papel, rota, estado, contexto ou impressão ([ADR 018](../adr/018-uma-casca-visual.md)).
- `0.13.0` — Revisões de IA deixa de ser estado vazio: "Pedir revisão à IA" (preparador, aprovador e admin, só com a chave do modelo), "Revisando…", a revisão mais recente com os pontos sugeridos, as evidências em link, o estado `sugerido`/`revisado` e os botões Procede e Não procede com nota. Avisos em texto para revisão em andamento, falha, resposta incompleta, nada apontado, números mudados depois da revisão e limite diário. O aviso fixo diz que a revisão não altera o razão, não decide o checklist e não vai ao cliente ([ADR 036](../adr/036-revisao-do-mes-por-ia.md)).
- `0.12.0` — Conferências e sugestões: a conciliação mostra a etiqueta "Atenção" nos casos com pagamento repetido ou transferência entre contas próprias e "{n} ponto(s) de atenção" no resumo da conta; o balancete ganha o bloco "Pontos de atenção" (saldo invertido e saldo parado), que não bloqueia; o checklist `2026.11-1` traz "Pontos de atenção do extrato" e "Conferências do balancete" sem bloquear; Fechamentos ganha o painel "Resumo para o cliente" (gerar, publicar por outra pessoa, retirar com motivo) e o portal o cartão "Resumo do mês"; o caso sem par pré-seleciona a contrapartida "Sugerido pelo histórico: … (confiança …)" ou "Sugerido pela IA: … (confiança …) — confira", e "Pedir sugestão à IA" só aparece com a chave do modelo no ambiente. A pré-seleção só acontece no caso sem candidato e com conta que está entre as opções de contrapartida; a própria conta do banco nunca é sugerida e a API recusa com 422 "A contrapartida não pode ser a própria conta do banco.". Pagamentos iguais repetidos (tarifas do mesmo dia, por exemplo) dão uma etiqueta "Atenção" só, que diz quantos são, e o caso mostra no máximo 20 alertas. O saldo parado não aponta patrimônio líquido. Se os pontos de atenção do balancete ou o resumo do mês no portal não carregam, a tela diz "Não foi possível carregar os pontos de atenção." ou "Não foi possível carregar o resumo do mês.". A sugestão por IA fica "Pedindo sugestões…" até o último lote. Nenhuma sugestão vira lançamento sem a pessoa confirmar ([ADR 013](../adr/013-conciliacao-por-casos.md), [ADR 020](../adr/020-fechamento-com-evidencia.md), [ADR 034](../adr/034-resumo-do-mes-para-o-cliente.md), [ADR 035](../adr/035-sugestao-de-conta-por-modelo.md)).
- `0.11.1` — Fechamentos só lê: sem execução aberta, a tela diz isso e mostra "Abrir checklist" para preparer, approver e admin; a consulta não cria execução. Trocar de empresa remonta a página, e nenhum id da empresa anterior fica no formulário. O convite de um nome que já existe em outro escritório responde "Nome indisponível". O mesmo arquivo pode ser enviado em duas empresas ([ADR 033](../adr/033-correcoes-da-auditoria-de-novembro.md)).
- `0.11.0` — Prévia da EFD-Reinf: tela nova em Relatórios com os pagamentos com retenção da competência (documento mascarado em parte), o formulário "Novo pagamento" com a recusa por campo, a geração do zip dos eventos R-4000 pelo worker, as conferências em texto e as pendências por severidade com link. Não calcula imposto, não assina e não transmite.
- `0.10.2` — Prévia da ECD: a dica do cartório diz "data de abertura do CNPJ", e na Junta entra o campo opcional "Data da conversão", que vai para o I030.DT_ARQ_CONV.
- `0.10.1` — Prévia da ECD: o rótulo da data dos dados da escrituração segue o registro ("Data do arquivamento" na Junta, "Data de abertura" no cartório, com dica), e as pendências passam a apontar NIRE fora da UF ou fora do tipo de registro. A Nova empresa aceita o CNPJ alfanumérico; a tela ainda o mostra sem máscara.
- `0.10.0` — Prévia da ECD: tela nova em Relatórios com os dados da escrituração (só admin salva), a geração do arquivo do leiaute 9 pelo worker, as pendências com link e o download do .txt marcado como prévia. Não transmite nem assina.
- `0.9.0` — Assinaturas: a DRE e o Balanço terminam com o responsável técnico e o representante legal, na tela, na impressão e no CSV. Sem cadastro, a linha diz isso e a tela avisa com link. Entram o Perfil (CRC da pessoa) e a tela de assinaturas da empresa, só admin, ligada a partir da Administração.
- `0.8.1` — O detalhe do lançamento mostra a origem por extenso. O encerramento traz uma nota sobre o tipo E e o registro I355 da ECD. O painel de encerramento avisa que resultado lançado depois do encerramento gera um encerramento complementar.
- `0.8.0` — Relatórios: o menu Balancete e razão vira Relatórios, com DRE e Balanço gerenciais (imprimir e CSV) e o painel de encerramento do exercício no balancete de dezembro.
- `0.7.0` — Renovação visual produtiva: controles live/portal saem da cascata bege/verde, estados loading/empty/error ficam textuais, foco da navegação móvel é contido/restaurado, painel/toast recebem motion contido e o scroll do razão respeita reduced-motion. API, domínio, dados, papéis e impressão permanecem inalterados.
- `0.6.6` — Depois do cadastro, a empresa nova fica escolhida na barra, em vez de voltar para a primeira da lista.
- `0.6.5` — Balancete e razão: saldo anterior e atual, D/C, totais, busca, impressão por relatório e CSV para o Excel. Hoje ganha o atalho.
- `0.6.4` — O portal mostra o CNPJ formatado e tem o botão Sair, que encerra a sessão no provedor de login.
- `0.6.3` — O cliente liga ou desliga o aviso por e-mail. O texto leva título, prazo e link.
- `0.6.2` — O cliente envia um documento sem pedido. O escritório classifica ou descarta. Hoje mostra a contagem.
- `0.6.1` — O escritório devolve o arquivo com motivo. O pedido aceita até dez arquivos ativos e uma conversa.
- `0.6.0` — O portal do cliente mostra o resumo, o mês de referência e o histórico, com o motivo do cancelamento. O download usa o nome original do arquivo.
- `0.5.0` — O cliente da empresa vê só os próprios pedidos, envia o arquivo e não abre a sala do escritório. O convite completa o login de um cliente que já existe para a mesma empresa.
- `0.4.9` — A lista de operações fica na API. Evidências não ganha essa lista.
- `0.4.8` — Evidências gera a exportação da competência e mostra em fila, gerando, pronto ou falhou.
- `0.4.7` — Hoje mostra a fila de pendências do escritório. Abrir um item troca a empresa e a competência na barra.
- `0.4.6` — O seletor de escritório fica só para o administrador geral. Um login ligado a um escritório permanece nesse escritório.
- `0.4.5` — Quem pertence a mais de um escritório troca o escritório na barra lateral. A empresa e a competência da sessão são limpas.
- `0.4.4` — Pendências e Balancete entram no menu de Operação. O pedido em aberto bloqueia o fechamento.
- `0.4.3` — O balancete abre os lançamentos da conta pelo nome dela, em vez de “Drill-down”.
- `0.4.2` — A competência fica só na barra, em mês e ano. As telas não repetem o identificador do período.
- `0.4.1` — A empresa escolhida fica marcada no topo e a busca por nome ou CNPJ permanece visível.
- `0.4.0` — Fechamentos percorre o checklist, grava o snapshot e baixa o pacote.
- `0.3.1` — Administração convida para o escritório; a senha temporária sai por e-mail.
- `0.3.0` — uma casca só; o contexto passa a ser a empresa do escritório; a Orbe fica na demonstração.
- `0.2.1` — a tela de login usa a marca e os tokens da sala.
- `0.2.0` — sala vira a entrada do produto, no serviço de interface separado da API.
- `0.1.1` — sala montada em `/app/rastro`, com demonstração explícita e rollback pelas rotas antigas.
- `0.1.0` — contrato inicial aprovado junto ao plano “Sala de fechamento”.

## 15. Ferramenta de handoff visual

O [complemento de conceito e motion](../design-motion/README.md) registra a linhagem e o inventário histórico. A adoção v0.7.0 está no CSS produtivo da casca e nos componentes live/portal; as primitives opcionais em `design/rastro/motion.css` continuam fora do bundle. Esta mudança não altera API, papéis, estados de domínio, contexto, tenant, ledger, upload, OIDC, RLS ou piloto material. Aprovação visual não substitui aprovação humana/material ou teste de precisão/isolamento.
