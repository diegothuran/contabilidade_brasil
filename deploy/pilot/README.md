# Piloto hospedado

O piloto roda em dois apps Heroku Basic, como no [ADR 016](../../docs/adr/016-frontend-separado.md).

| App | Pasta | Endereço atual |
| --- | --- | --- |
| `contabilidade-brasil-web` | `apps/web` | `https://contabilidade-brasil-web-e81b4d6d4b02.herokuapp.com/` |
| `contabilidade-brasil` | `apps/api` | `https://contabilidade-brasil-9b3a64403fb1.herokuapp.com/` |

O app da API atende `/v1`, `/healthz` e `/readyz` e roda o ciclo do outbox. O banco é Postgres Essential-0. O dado fica nos Estados Unidos. Documento de cliente real continua fora deste ambiente, como no [ADR 015](../../docs/adr/015-piloto-barato-heroku.md).

## Renovação visual v0.7.0

A renovação visual é frontend-only: substitui a cascata bege/verde legada por tokens Rastro nos controles live/portal, adiciona estados textuais, foco de teclado e motion contido com reduced-motion. Não exige migração, variável nova, alteração de API, rebuild da API, mudança de OIDC/RLS, seed, ledger ou fluxo de upload. Antes de qualquer piloto com dados fictícios, validar a interface em desktop/mobile e a impressão do balancete/razão; não usar screenshots para aprovar dados, permissões, fechamento, protocolo ou aceite.

A revisão de acessibilidade v0.13.1 também é só da interface: link "Pular para o conteúdo", títulos de seção, datas dd/mm/aaaa e nomes acessíveis em Hoje. Publicar exige um build novo da interface; a API não muda.

As capturas desta alteração devem ser feitas apenas com fixtures sintéticas locais. Não executar este roteiro para anexar credenciais, enviar documentos reais ou escrever no piloto como parte da revisão visual.

O `build.config` em [apps/web/heroku.yml](../../apps/web/heroku.yml) aponta para o grupo Cognito em Ohio, para o client público `contabil-web` e para a URL da API. A interface grava esses valores na hora do build. Trocar o grupo, o client ou a URL da API exige um build novo da interface.

## Apps e banco

```bash
heroku create NOME-API --stack container --region us --remote heroku
heroku addons:create heroku-postgresql:essential-0 --app NOME-API
heroku create NOME-WEB --stack container --region us --remote heroku-web
```

`DATABASE_URL` vem do add-on. A aplicação aceita o formato `postgres://` e usa essa mesma credencial para a API e para o outbox.

Confira o tipo de dyno nos dois apps depois do primeiro deploy. Eco dorme e para o outbox.

```bash
heroku ps:type web=basic --app NOME-API
heroku ps:type web=basic --app NOME-WEB
```

## Publicar

A API sai pelo [heroku.yml](../../heroku.yml) da raiz. O release chama `/app/bin/migrate.sh`, um único executável, porque a Heroku não repassa `python -m contabil.migrate` inteiro. A imagem inclui `curl` para essa fase registrar o log.

```bash
git push heroku main
```

A interface sai só com a pasta `apps/web`. A Heroku monta a imagem; não é preciso Docker local.

```bash
git subtree push --prefix apps/web heroku-web main
```

Quando o contrato da API mudar, publique a API primeiro.

Se o release não mostrar as migrações do Alembic no log, rode a migração à mão:

```bash
heroku run --no-tty --exit-code --app NOME-API -- python -m contabil.migrate
```

## Login

No Cognito, região do dyno (o piloto atual usa `us-east-2`):

1. Crie um user pool com o atributo customizado `tenant_id` (texto).
2. Crie um app client público, com authorization code e PKCE, sem client secret.
3. Callback e sign-out: `https://NOME-WEB.herokuapp.com/`, com a barra no final. O endereço da API não entra.
4. O client precisa ler `custom:tenant_id`, `email` e `profile`. O ID token é o que a API valida; o audience dele é o próprio client id.
5. Em **Autenticação › Fazer login › Autenticação multifator**, deixe o MFA opcional, só por aplicativo autenticador.
6. Crie o usuário administrador com `custom:tenant_id` igual ao `--tenant-id` do bootstrap e cadastre nele o aplicativo autenticador (TOTP).

## Arquivos

Crie um bucket S3 privado na mesma região, com versionamento e bloqueio de acesso público. O usuário IAM só precisa de `s3:PutObject`, `s3:GetObject` e `s3:HeadObject` nesse bucket. A aplicação não cria o bucket.

## Configuração da API

```bash
heroku config:set --app NOME-API \
  OUTBOX_IN_PROCESS=1 \
  OIDC_ISSUER=https://cognito-idp.us-east-2.amazonaws.com/POOL_ID \
  OIDC_AUDIENCE=CLIENT_ID \
  OIDC_JWKS_URL=https://cognito-idp.us-east-2.amazonaws.com/POOL_ID/.well-known/jwks.json \
  OIDC_USERNAME_CLAIM=cognito:username \
  OIDC_TENANT_CLAIM=custom:tenant_id \
  OBJECT_STORAGE_ENDPOINT=https://s3.us-east-2.amazonaws.com \
  OBJECT_STORAGE_BUCKET=NOME-DO-BUCKET \
  OBJECT_STORAGE_ACCESS_KEY=CHAVE \
  OBJECT_STORAGE_SECRET_KEY=SEGREDO \
  OBJECT_STORAGE_REGION=us-east-2 \
  CORS_ORIGINS=https://NOME-WEB.herokuapp.com
```

Não defina `STATIC_DIR`, `SEED_DEMO` nem `OBJECT_STORAGE_CREATE_BUCKETS`. O app da interface não tem config: tudo o que ele usa está no build.

A imagem do piloto fixa `ENVIRONMENT=pilot` ([ADR 033](../../docs/adr/033-correcoes-da-auditoria-de-novembro.md)). Com ela, a API recusa a subida se `DATABASE_URL`, os valores `OIDC_*` ou as chaves do storage forem de desenvolvimento (`dev-only`, `localhost`), se `OIDC_USERNAME_CLAIM` ou `OIDC_TENANT_CLAIM` não estiverem definidos, ou se `SEED_DEMO` estiver ligado. O log da subida diz qual variável falta. A lista completa, com valores de exemplo, está em [env.example](env.example). Confira antes do primeiro deploy desta versão: o release roda as migrações com a mesma checagem.

## Sugestão por IA

A sugestão de contrapartida pelo modelo ([ADR 035](../../docs/adr/035-sugestao-de-conta-por-modelo.md)) usa três variáveis da API. Sem a chave, a rota responde 503, o caso informa `model_suggestions_enabled: false` e a tela esconde o botão; a sugestão pelo histórico continua.

| Variável | Padrão | Uso |
| --- | --- | --- |
| `CLAUDE_API_KEY` | vazia | Chave da API da Anthropic. Fica só no config da API; não entra no repositório, no chat, no log nem no `.env.example` com valor. |
| `SUGGESTION_MODEL` | `claude-haiku-5-5` | Modelo chamado. Trocar muda `provider_version` e não pede migração. |
| `SUGGESTION_DAILY_LIMIT` | `500` | Transações enviadas ao modelo por escritório e por dia de Brasília. Com o teto esgotado, a rota responde 429. Com saldo, o pedido entra e o worker manda o que couber, um lote por despacho, e conclui com o aviso `limite_diario`. Chave inválida consome a reserva a cada tentativa (até 3 × 40 transações por pedido). |

```bash
heroku config:set --app NOME-API CLAUDE_API_KEY=CHAVE SUGGESTION_MODEL=claude-haiku-5-5 SUGGESTION_DAILY_LIMIT=500
```

O piloto só tem dado fictício. Dado real de cliente pede as condições da ADR 035 e a resposta da pergunta 87 do [caderno do contador](../../docs/accountant-discovery-workbook.md). A chamada real de conferência (`python -m contabil.suggestions.smoke`) só roda com autorização do gasto. No compose local, a `api` e o `worker` recebem as três variáveis do ambiente ou do `.env`.

## Revisão do mês por IA

A revisão do mês em **Revisões de IA** ([ADR 036](../../docs/adr/036-revisao-do-mes-por-ia.md)) usa a mesma `CLAUDE_API_KEY` e duas variáveis próprias. Sem a chave, o pedido responde 503, a lista informa `ai_reviews_enabled: false` e a tela esconde o botão.

| Variável | Padrão | Uso |
| --- | --- | --- |
| `REVIEW_MODEL` | `claude-opus-5-5` | Modelo da revisão, com esforço alto e fallback de recusa no servidor. Trocar muda `model` na revisão e não pede migração. |
| `REVIEW_DAILY_LIMIT` | `20` | Revisões pedidas por escritório e por dia de Brasília, em qualquer estado. Acima disso, o pedido responde 429. Com chave inválida, uma revisão faz até três chamadas antes de falhar. |

```bash
heroku config:set --app NOME-API REVIEW_MODEL=claude-opus-5-5 REVIEW_DAILY_LIMIT=20
```

A chamada segura o ciclo do outbox por até dois minutos por revisão; no dyno único do piloto, outros eventos esperam nesse tempo. O pacote enviado leva os números do balancete e os nomes das contas, sem nome ou CNPJ da empresa e sem descrição de transação. A chamada real de conferência (`python -m contabil.ai_reviews.smoke`), com um pacote fictício fixo, só roda com autorização do gasto. No compose local, a `api` e o `worker` recebem as duas variáveis do ambiente ou do `.env`.

## Primeiro escritório

O `--user-id` é o `cognito:username` (em geral o e-mail ou o `sub`, o que o token trouxer nesse claim). O bootstrap e o convite gravam esse nome em minúsculas, como o user pool do piloto devolve no token.

```bash
heroku run --app NOME-API python -m contabil.bootstrap \
  --tenant-id escritorio \
  --tenant-name "Escritório piloto" \
  --user-id USUARIO \
  --display-name "Administrador" \
  --roles admin,preparer,approver,viewer
```

Para provar o isolamento, repita com outro `--tenant-id` e outro usuário. Esse segundo usuário não vê o dado do primeiro.

## Convite pela sala

O primeiro admin continua no bootstrap acima. As pessoas seguintes nascem em **Administração**, com o admin logado. O cliente de uma empresa também nasce aqui, com o papel Cliente sozinho e a empresa escolhida. O Cognito envia a senha temporária para o e-mail informado. No primeiro acesso a pessoa troca essa senha. O MFA segue opcional.

Isso só envia e-mail depois de um usuário IAM restrito ao user pool, com `cognito-idp:AdminCreateUser` e `cognito-idp:AdminGetUser`. O client público da tela não recebe essa permissão. As chaves ficam só na API:

```bash
heroku config:set --app NOME-API \
  COGNITO_ADMIN_ACCESS_KEY=CHAVE \
  COGNITO_ADMIN_SECRET_KEY=SEGREDO
```

Sem essas variáveis, a tela diz que o diretório de usuários não está configurado. O remetente é o padrão do Cognito, com o limite desse remetente. O bootstrap não altera uma membership que já existe e continua útil para o primeiro admin.

## Aviso ao cliente

O aviso ao cliente usa o SES na mesma região ([ADR 028](../../docs/adr/028-aviso-por-email.md)). Sem `MAIL_FROM`, `SES_ACCESS_KEY` e `SES_SECRET_KEY`, o pedido segue, nenhum e-mail sai e o log da API registra `notice skipped`. Nada avisa na tela, então confira as variáveis antes de uma rodada com clientes. `PORTAL_BASE_URL` é o endereço da interface, o único link que o aviso carrega. O banco não guarda o e-mail: ele é lido no Cognito na hora do envio, com a mesma chave do convite. O cliente desliga o aviso no próprio portal.

Para ligar:

1. No SES em `us-east-2`, verifique o remetente, um endereço ou um domínio.
2. Enquanto a conta estiver em sandbox, verifique também o e-mail de cada cliente de teste. Endereço não verificado não recebe.
3. Crie um usuário IAM só com `ses:SendEmail` e `ses:SendRawEmail`, restrito à identidade do remetente, e gere a chave de acesso.
4. Grave as variáveis na API. Os valores não entram no repositório nem no chat.

```bash
heroku config:set --app NOME-API   MAIL_FROM=REMETENTE   SES_ACCESS_KEY=CHAVE   SES_SECRET_KEY=SEGREDO   PORTAL_BASE_URL=URL-DA-INTERFACE
```

O pedido novo e a devolução saem pelo outbox logo depois. O lembrete de três dias antes e o de depois do vencimento saem no ciclo de hora em hora do worker, na data de Brasília. Cada aviso fica uma vez em `notification_log`; se essa tabela fica vazia depois de um pedido novo para um cliente verificado, o envio falhou.

## Primeira empresa

O admin entra na sala, abre **Rotinas do razão** e depois **Nova empresa**. A barra de contexto, no topo, é o seletor da empresa. O cadastro pede nome, CNPJ e ano. O CNPJ pode ser numérico ou alfanumérico (por exemplo, 12.ABC.345/01DE-35); a API confere os dígitos verificadores. A empresa nasce com matriz, o modelo mínimo de teste e 12 períodos abertos. Use CNPJ fictício: o dado fica nos Estados Unidos. Os lançamentos ficam em **Dados e ledger**. A caminhada da Orbe fica em **Demonstração** e não grava nada.

## Empresas de teste

Este comando não é o seed de demonstração. Pode ser repetido: o que já existe é preservado.

```bash
heroku run --no-tty --exit-code --app NOME-API -- python -m contabil.pilot_samples --tenant-id escritorio
```

Ele deixa cinco empresas fictícias, cada uma com um caso diferente:

- Padaria Aurora: lançamentos publicados da padaria, um estorno, um rascunho, um pendente e um aprovado ainda não publicado. O checklist fica bloqueado.
- Studio Norte: competência do mês anterior fechada, com snapshot, um pedido de reabertura feito por outra pessoa e o pacote de exportação operacional dessa competência. Os outros meses abertos têm o movimento do estúdio.
- Comercial Vale Azul: livros da loja, conta bancária e o rascunho de encerramento do exercício enviado para aprovação, contra a conta `3.2.01`. Outro usuário aprova e publica.
- Ateliê Brisa: plano, períodos e encomendas publicadas.
- Transportes Rio Claro: fretes publicados, mais um rascunho e um lançamento pendente no mês corrente.

Toda empresa recebe movimento do ramo em cada mês aberto, de janeiro até o mês corrente, para a DRE do mês, o Balanço e o balancete terem números. O movimento copiado igual em todas as empresas é estornado quando o período ainda está aberto, e no lugar entra o lançamento do ramo. Com o bucket configurado, cada empresa ganha recibo, nota, contrato, um arquivo com o nome do ramo, um lote de diário em simulação e um extrato OFX. A Padaria Aurora e o Comercial Vale Azul também recebem um arquivo enviado pelo cliente no portal, sem pedido, para a caixa de entrada do escritório classificar ou descartar. A Padaria Aurora também fica com um pedido de recibo já confirmado em outubro de 2026. O Ateliê Brisa fica com um pedido de contrato aberto nessa competência, com prazo em 31/10, e o fechamento de outubro permanece bloqueado até confirmar ou cancelar. O Studio Norte (extrato), o Comercial Vale Azul (nota) e a Transportes Rio Claro (recibo de frete) ficam com pedidos abertos com prazo em 20/10, para a fila ter itens vencidos. Sem o bucket, o comando imprime `extrato=skipped` e não grava arquivo; os pedidos abertos ainda são criados.

O segundo escritório fictício é o Litoral. O comando cria o escritório, copia os administradores do escritório de origem e carrega outra carteira: Pousada Maré Alta, Oficina Serra Dourada, Mercado Bom Preço, Clínica Verde Vale e Gráfica Norte Sul. Cada uma repete o caso da empresa na mesma posição da primeira carteira: a Oficina tem a exportação e o Mercado tem o encerramento para aprovar.

```bash
heroku run --no-tty --exit-code --app NOME-API -- python -m contabil.pilot_samples --tenant-id litoral --catalog litoral --copy-admins-from escritorio
```

O seletor da barra lateral só aparece para o administrador geral, que tem o papel admin no escritório do login e acesso a outro escritório. Um login ligado a um escritório só vê esse escritório. O cliente da empresa não vê o seletor. A troca não muda o atributo do login; ela só vale enquanto a sessão do navegador guarda o escritório escolhido.

Em **Relatórios** (menu Operação ou atalho em Hoje), o contador vê saldo anterior, movimento e saldo atual da competência da barra. **Imprimir** gera o PDF pelo navegador ("Salvar como PDF"), e **Baixar CSV (Excel)** baixa a planilha. Clicar numa conta abre o razão, com os próprios botões. Os dois arquivos dizem que são relatório gerencial, não livro oficial.

No topo da página, os links **DRE** e **Balanço** abrem as demonstrações gerenciais da mesma competência, com os mesmos botões. Na competência de dezembro, o balancete mostra o painel **Encerramento do exercício**: o preparador escolhe a conta de lucros ou prejuízos acumulados e gera o rascunho; outro usuário aprova e publica em Dados e ledger. Rodar de novo as amostras do piloto cria a conta `3.2.01` nas empresas fictícias que ainda não a têm; em outra empresa sem a conta, crie-a em Plano de contas (tipo patrimônio líquido, recebe lançamento). No compose local, o seed de demonstração dá à Empresa Alfa movimento fictício de janeiro a novembro de 2026, para a DRE, o Balanço e o encerramento de dezembro terem o que mostrar.

A DRE e o Balanço terminam com as linhas de assinatura do contador responsável e do representante legal, na impressão e no CSV ([ADR 030](../../docs/adr/030-signatarios-das-demonstracoes.md)). Cada pessoa do escritório cadastra o próprio CRC em **Perfil**, ao lado de Sair. O admin escolhe, em **Administração**, na lista de empresas, o contador e o representante de cada uma. Sem cadastro, a demonstração sai com "Responsável técnico não cadastrado" e a tela avisa. As amostras do piloto dão ao aprovador do piloto um CRC-PE fictício de contador e ao preparador um de técnico, e definem os signatários de cada empresa com CPF fictício (dígitos verificadores calculados, sem dado real). O Ateliê Brisa e a Clínica Verde Vale ficam sem signatários, para mostrar o aviso. Os administradores reais cadastram o próprio CRC no Perfil; a amostra não mexe em cadastro que já existe. No compose local, o seed dá CRC-PE fictício a `approver`, `admin` (contadores) e `preparer` (técnico), e a Empresa Alfa sai assinada; a Empresa Beta fica sem signatários.

Em **Relatórios**, o link **Prévia da ECD** do balancete abre a tela da ECD ([ADR 031](../../docs/adr/031-registry-minimo-e-previa-ecd.md)). O admin preenche os dados da escrituração (UF, município IBGE, Junta com NIRE ou cartório sem NIRE, a data e o número do livro). Na Junta a data é a do arquivamento dos atos constitutivos; no cartório, sem NIRE, a tela pede a data de abertura do CNPJ, que é a que a ECD usa no I030. Na Junta, o campo opcional Data da conversão serve à empresa que era sociedade simples e virou empresária. Quem prepara escolhe o ano e gera a prévia; o worker monta o arquivo do leiaute 9 e a tela lista o que falta, com link para onde corrigir. O .txt se chama `ECD-PREVIA-<cnpj>-<ano>.txt`, diz "PREVIA NAO TRANSMITIR" na natureza do livro e serve só para importar e conferir no PVA da Receita: o sistema não transmite, não assina e não usa certificado. As amostras do piloto cadastram o Comercial Vale Azul (carteira) em Recife-PE, com NIRE fictício iniciado em 26, e o Mercado Bom Preço (Litoral) em Recife-PE como sociedade simples em cartório, sem NIRE; com storage configurado, a amostra também pede uma prévia do ano dessas empresas. Como o encerramento das duas fica só enviado para aprovação, a prévia aponta "sem encerramento publicado" até alguém aprovar e publicar. Os dados são fictícios.

Em **Relatórios**, o link **Prévia da EFD-Reinf** do balancete abre a prévia da série R-4000 da competência da barra (Relatórios › Prévia da EFD-Reinf). Quem prepara inclui pagamentos com retenção fictícios: tipo PJ ou PF, CNPJ ou CPF de teste, nome, natureza da tabela da prévia, data dentro da competência, bruto, base e valor do IR e, só para PJ, base e valor da CSRF. O sistema não calcula imposto; guarda o que foi digitado e confere a coerência, e a recusa aparece ao lado do campo. A lista mostra o documento só em parte. "Gerar prévia" pede ao worker o zip `REINF-R4000-PREVIA-<cnpj>-<AAAAMM>.zip`, com um XML por evento e um LEIA-ME; a tela mostra a contagem por evento, se valida no XSD e o que falta. Nada é assinado ou transmitido: o XML sai sem assinatura e o envio exige certificado do próprio CNPJ, fora do piloto. Use só dados fictícios.

Em **Conciliação**, o resumo da conta diz quantos pontos de atenção a competência tem, e o caso com pagamento repetido ou com transferência entre contas da mesma empresa mostra a etiqueta **Atenção** com a explicação. Tarifas iguais no mesmo dia dão uma etiqueta só, que diz quantas são. Os limiares estão em `configs/conferencias.yaml` (pergunta 82). No caso sem par e sem candidato, a contrapartida já vem escolhida com "Sugerido pelo histórico: …" quando a empresa tem casos parecidos resolvidos (nunca a própria conta do banco); com a chave configurada, **Pedir sugestão à IA** pede ao modelo os casos que o histórico não resolve, e a conta aparece com "Sugerido pela IA: … — confira". Nada vira lançamento antes de a pessoa apertar **Criar lançamento**.

No balancete, o bloco **Pontos de atenção** aponta saldo invertido pela natureza da conta e saldo parado há três meses ou mais, fora patrimônio líquido (pergunta 88). O checklist `2026.11-1` de **Fechamentos** mostra os dois grupos de pontos (extrato e balancete) como pendentes, sem bloquear o fechamento.

Com a competência fechada, **Fechamentos** mostra o painel **Resumo para o cliente**: quem prepara gera o resumo em frases fixas, outra pessoa com papel de aprovador publica, e o cliente da empresa lê o cartão **Resumo do mês** no portal. Reabrir a competência retira o resumo.

Hoje mostra a fila de pedidos que bloqueiam o fechamento. Abrir um item troca a empresa e a competência da barra. Em Evidências, quem prepara gera a exportação da competência e baixa o JSON quando o estado fica pronto. A lista de operações fica na API, em `GET /v1/operations`.

Cada empresa de teste ganha um usuário `cliente-` seguido do nome interno da história (`andamento`, `fechada`, `banco`, `vazia` e `rascunhos`; no Litoral, `pousada`, `oficina`, `mercado`, `clinica` e `grafica`). Esse usuário existe no banco, ligado só àquela empresa, mas ainda não tem login. Para criar o login, o administrador convida o mesmo nome de usuário em Administração, com o papel Cliente, a mesma empresa e um e-mail de teste. A API reconhece o cliente que já existe, não duplica o acesso e manda o e-mail com a senha temporária. Convidar esse nome com outro papel ou outra empresa continua sendo recusado. O cliente envia o arquivo. Quem confirma continua sendo o escritório. Os cinco casos do escritório piloto são o recibo confirmado da Padaria, o extrato aberto do Studio, a nota aberta do Vale, o contrato aberto do Ateliê e o recibo de frete aberto da Transportes.

Sem cliente real, a rodada usa clientes fictícios. O comando abaixo cria no Cognito o login de cada usuário `cliente-` do escritório, com e-mail fictício no domínio reservado `example.com` e uma senha temporária que ele imprime uma vez. Nenhum e-mail sai. Ele também abre, na competência do dia, os pedidos da rodada de cada empresa, com título começando por "Rodada:" e prazo de sete dias: o extrato bancário do mês e mais um documento do ramo. Pode ser repetido: login e pedido que já existem ficam como estão, e a senha de um login que já existe não muda. Ele usa as mesmas chaves do convite (`COGNITO_ADMIN_*`, só `AdminCreateUser` e `AdminGetUser`). No primeiro acesso, quem entra como cliente troca a senha temporária. Guarde as senhas fora do repositório. Com o e-mail fictício, o aviso ao cliente não chega, mesmo com o SES ligado: avise quem faz o papel de cliente por fora.

```bash
heroku run --no-tty --exit-code --app NOME-API -- python -m contabil.pilot_round --tenant-id escritorio
```

Para ver a rodada acontecer sem ninguém fazer o papel de cliente, o comando abaixo simula os cinco clientes sobre esses pedidos. Cada um segue um roteiro fixo: a Padaria envia tudo e o escritório confirma; o Studio manda o extrato do mês errado, recebe a devolução, explica na conversa e reenvia; o Vale Azul pergunta antes, recebe a resposta e envia o extrato, que fica esperando confirmação, e não manda os comprovantes; o Ateliê não responde; a Transportes manda os recibos pelo envio avulso, o escritório classifica o envio e cancela o pedido repetido. O escritório age com o preparador e o aprovador fictícios das amostras. Mensagens, motivos e arquivos começam com "[simulação]". Os horários são os da execução, sem data inventada. Precisa do bucket, porque envia arquivo. Rodar de novo não repete o roteiro de quem já foi simulado. Depois, o `pilot_report` mostra o ciclo. A simulação exercita o fluxo; ela não diz se o fluxo dispensa a planilha, o que continua sendo decisão do contador.

```bash
heroku run --no-tty --exit-code --app NOME-API -- python -m contabil.pilot_simulation --tenant-id escritorio
```

Depois da rodada com os clientes, o relatório abaixo mostra o ciclo de cada pedido: quem enviou o arquivo, os dias até receber e até confirmar, se chegou no prazo, e um resumo. Ele só lê o banco e imprime no terminal, sem gravar arquivo. `--since AAAA-MM-DD` limita aos pedidos abertos a partir dessa data. O roteiro da rodada está no [caderno do contador](../../docs/accountant-discovery-workbook.md#rodada-da-fase-d).

```bash
heroku run --no-tty --exit-code --app NOME-API -- python -m contabil.pilot_report --tenant-id escritorio
```


## Conferência

- `GET /readyz` da API responde `ready`.
- A URL da interface abre a tela de entrada. Depois do Cognito, cai em `/app/rastro`.
- O navegador não mostra erro de CORS em `/v1/me`.
- O administrador cadastra uma empresa fictícia e ela aparece no seletor, com plano e períodos.
- Hoje lista a pendência que bloqueia o fechamento. Abrir o item troca a empresa e a competência.
- Em Evidências, a exportação da competência passa por em fila, gerando e pronto, e o JSON confere o SHA-256.
- Um cliente convidado para uma empresa vê o resumo, os pedidos em aberto, o histórico e a conversa. Envia arquivo, manda um documento sem pedido e não abre o razão. O escritório devolve, classifica ou confirma. A Transportes Rio Claro e a Gráfica Norte Sul ficam com uma nota devolvida e uma mensagem.
- O administrador entra, envia um OFX em Conciliação e vê um caso Sugerido. Sem bucket, esse passo fica para depois do storage.
- O usuário do outro escritório recebe 404 ao abrir um caso do primeiro.
- Alertas do extrato: um OFX fictício com dois pagamentos iguais e descrição parecida, a até três dias, mostra **Atenção** nos dois casos e "1 ponto(s) de atenção" no resumo da conta.
- Conferências do balancete: uma conta de despesa com saldo credor aparece em **Pontos de atenção**, e o checklist da competência mostra "Conferências do balancete" pendente sem bloquear o fechamento.
- Resumo do mês: numa competência fechada, quem prepara gera o resumo, o aprovador publica, e o cliente da mesma empresa o vê no portal; o cliente de outra empresa não vê. Reabrir a competência tira o resumo do portal.
- Sugestão de contrapartida: depois de resolver um caso de uma tarifa, o caso seguinte com descrição parecida vem com "Sugerido pelo histórico". Com `CLAUDE_API_KEY` e autorização do gasto, **Pedir sugestão à IA** passa por "Pedindo sugestões…" e termina com a conta "Sugerido pela IA"; sem a chave, o botão não aparece.
- Revisão do mês por IA: com `CLAUDE_API_KEY` no config, quem prepara pede a revisão numa competência com movimento, a tela passa por "Revisando…" e mostra os pontos com as evidências em link; marcar **Procede** num ponto troca o rótulo para "Revisado: Procede". Publicar um lançamento novo na competência faz a revisão aparecer como desatualizada. Sem a chave, o botão não aparece. O cliente da empresa não abre a tela.
- O seed de demonstração não aparece.
