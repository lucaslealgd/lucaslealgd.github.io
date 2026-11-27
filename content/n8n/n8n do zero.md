O n8n é uma ferramenta de **automação visual**, onde você **cria e conecta blocos** chamados de nós (ou nodes), **cada um com uma tarefa específica**, para que a própria ferramenta faça o trabalho repetitivo no seu lugar.
Imagina que todo dia você tem que abrir o e-mail, baixar uma planilha, extrair as informações e salvar esses dados para gerar um relatório. No n8n você configura esse processo e agora você pode apenas olhar o relatório e **gastar seu tempo analisando os insights ao invés de fazer trabalho manual**.
O n8n é uma ferramenta low-code, onde é possível fazer muita coisa com pouco conhecimento em programação. E, quando o processo for mais complexo, existem nós onde **você escreve seu próprio código em JavaScript ou Python**.

Segundo a própria definição da ferramenta:
> O n8n é uma ferramenta de automação de fluxo de trabalho com licença Fair Code que combina recursos de IA com automação de processos de negócios. - [Documentação Oficial](https://docs.n8n.io/)

O Fair Code é um modelo de licença um pouco mais restritiva que o Open Source, mas para uso pessoal e até mesmo na sua empresa isso não será um problema. Se quiser saber mais, fique à vontade para ler em [faircode.io](https://faircode.io/) e no [artigo sobre licença comunitária do n8n](https://docs.n8n.io/n8n-community-license) (mas não se preocupe com isso agora, é só uma informação para caso você fique curioso sobre esse ponto).

Pra começar a utilizar o n8n, você pode fazer de 2 formas:
- **n8n Cloud**: você vai rodar o seu n8n em uma máquina do próprio n8n e pagar por isso. Existe um **free trial de 14 dias** (sem precisar cadastrar cartão de crédito) com todas as features do plano Pro incluídas
	- Para acessar, basta ir no link https://app.n8n.cloud/register e cadastrar o seu e-mail
	- O **começo é bem mais rápido** e não precisa se preocupar com instalações, porém **após 14 dias existe um custo** que pode ser visto na [página de pricing](https://n8n.io/pricing/)
	- Se o seu objetivo é fazer um projeto rápido para alguma entrevista próxima, pode ser a melhor opção
	- Depois dos 14 dias o seu ambiente de trabalho no n8n é apagado, mas você ainda tem 90 dias para exportar os fluxos que criou (e, caso queira, fazer o upload no auto-hospedado)
- **n8n auto-hospedado (self-hosted)**: o n8n vai ser executado na nossa própria máquina (ou nossa própria infraestrutura)
	- **Não existe o custo do n8n** (apenas custos caso seja feito uma hospedagem) e é mais personalizável, porém existe um **tempo de configuração um pouco maior** (mas não é nada muito complicado) e você fica **limitado à capacidade** de processamento **da sua máquina**.

Se você quiser optar pela opção auto-hospedado, eu disponibilizei o passo a passo em [[Instalando o n8n auto-hospedado]]
Pessoalmente eu sugiro que você instale o auto-hospedado pois é muito raro você conseguir criar um projeto que seja realmente relevante para ser mostrado em uma entrevista de emprego em apenas 14 dias sem uma dedicação integral, mas se você quiser começar no Cloud pra já colocar a mão na massa no n8n e depois fazer a instalação quando precisar também fique à vontade (inclusive é possível exportar seus workflows do n8n Cloud para utilizá-los no self-hosted)

Para explicar melhor a ferramenta, **vamos criar juntos um projeto do zero**: 
1. Verificar as notas e boletos recebidos por um formulário
2. Ler alguns dados (como valor, vencimento e empresa) utilizando Inteligência Artificial
3. Salvar as informações em um banco de dados do n8n

Essa é uma **primeira versão do projeto e depois vamos melhorar** com tarefas como: pegar automaticamente os e-mails recebidos, salvar os arquivos em um drive, adicionar os dados em uma planilha do google, etc.
# Primeiros passos no n8n
Ao abrir o n8n pela primeira vez será exibida uma tela como a mostrada abaixo:
![n8n_TelaInicial.png](../imagens/n8n/n8n_TelaInicial.png)

E você pode criar o seu primeiro fluxo de trabalho (chamado aqui de workflow) clicando no "**+**" e em seguida em "**New workflow**":
![n8n_NovoWorkflow.png](../imagens/n8n/n8n_NovoWorkflow.png)

Qualquer processo que você for criar dentro do n8n será um "**workflow**" (fluxo de trabalho / fluxo) e cada elemento dentro do n8n é chamado de **nó** e **cada nó realiza uma atividade específica**. Então **o seu fluxo nada mais é que um conjunto de nós interligados**.

Por exemplo, nesse fluxo abaixo o primeiro nó vai aguardar até que um formulário seja enviado, em seguida ele pega esse documento e transforma para texto, usa a IA para extrair informações e salva tudo em um banco de dados. Esse é o projeto que faremos nessa nota!
![n8n_FluxoProjeto.png](../imagens/n8n/n8n_FluxoProjeto.png)

Ao criar o workflow, teremos alguns elementos importantes:
![n8n_WorkflowCanvas.png](../imagens/n8n/n8n_WorkflowCanvas.png)

Pra começar, no centro temos o canvas, que é onde iremos montar o fluxo. Fazemos isso clicando no "**+**" no canto direito e no menu que será aberto escolhendo entre as opções de nós disponíveis.
Assim que criar um workflow também será possível adicionar o primeiro nó clicando em "**Add first step...**" bem no centro da tela (cada nó será um passo / step do nosso fluxo).

No canto superior esquerdo podemos renomear nosso fluxo de trabalho e antes do nome do fluxo temos o caminho onde ele está guardado (vai aparecer sempre o seu espaço pessoal e caso existam pastas elas serão mostradas na sequência)
Também na parte superior temos já selecionado o "**Editor**", que é onde gastaremos mais tempo e logo ao lado temos o "**Executions**" que **mostra todas as execuções realizadas *desse workflow*** assim como o status e erros.

Se você sair do n8n ou sair da tela do workflow e quiser voltar pra ele basta clicar em "**Overview**", "**Workflows**" e clicar no workflow que você criou (no seu caso só terá 1 único fluxo):
![n8n_abrirWorkflow.png](../imagens/n8n/n8n_abrirWorkflow.png)

Agora que entendemos o básico, vamos começar a criar e para isso precisamos entender:
# Os nós do n8n
O n8n tem centenas de nós prontos, **cada um para uma tarefa**: um para ler e-mails, outro para baixar anexos, outro para criar condições, etc.

Nesse artigo eu vou explicar os nós que iremos usar para criar o nosso processo. Não se preocupe em entender todos os nós pois é fácil encontrar essa informação na internet ou em alguma IA pesquisando por algo como "qual nó do n8n faz..." e até mesmo navegando pela lista de nós.

Também é importante considerar que dependendo da versão do n8n que você estiver usando algumas coisas podem mudar ligeiramente de lugar mas o conceito explicado aqui sempre continuará válido.

Para dar o primeiro passo do nosso processo vamos precisar do:
## Trigger
São nós que **iniciam o workflow** e são **obrigatórios em qualquer fluxo**. Enquanto você não tiver adicionado um nó de trigger o n8n só irá permitir ver a lista desse tipo de nó. Alguns exemplos são:
- Trigger manually: executa ao clicarmos no botão de "**Execute**"
	- É útil para testarmos algumas coisas de forma mais rápida
- On a schedule: executa em determinados horários
- When executed by another workflow: permite que um workflow seja chamado por outro
	- É extremamente útil para criar fluxos específicos e reutilizáveis
- On message received: inicia **quando um e-mail é recebido**
	- Não aparece na tela inicial de triggers, vai estar dentro de "Gmail" ou "Outlook" (basta colocar na barra de pesquisa) 
	- Será o que vamos usar na evolução do projeto
![n8n_Trigger.png](../imagens/n8n/n8n_Trigger.png)

Para esse projeto, vamos começar de uma forma mais simples apenas tendo **um formulário para preenchimento com a nota** (a leitura de e-mail envolve a criação de credenciais que não é o escopo desse artigo, mas caso queiram posso trazer uma nota sobre isso)
- **On form submission**: o n8n gera um **formulário** como se fosse uma **página web** onde podemos inserir informações e até **arquivos** (que será o nosso caso)

Para usar esse nó basta clicar nele e nesse momento já aparece para configurarmos o nó como mostrado abaixo:
### On form submission
A primeira coisa que precisamos entender é que ao criar o formulário vamos ter um link pelo qual iremos acessá-lo e usar para enviar as informações.
![n8n_OnFormSubmission.png](../imagens/n8n/n8n_OnFormSubmission.png)

Essa URL está disponível em **"Form URLs"** e podemos clicar nela para copiá-la. Nesse momento vamos focar apenas na "**Test URL**" que é o que funciona durante nosso desenvolvimento. O "Production URL", como o nome sugere, é o link que usaremos em produção mas para essa nota não ficar muito grande não falaremos sobre isso agora.
Se você abrir o link agora vai ver essa mensagem "Form Trigger isn't listening yet", porque o formulário de teste só fica disponível depois de clicar para executar esse step (já veremos isso).

Além disso, vamos precisar preencher algumas informações para começar a usar esse forms como:
1. Form Title: o título
	- É obrigatório
	- Inclua nesse campo qualquer título que você queira para o seu formulário, no meu caso eu coloquei "Verifica notas"
2. Form Description: descrição
	- É opcional e eu coloquei "Envio de arquivos para extração das informações" apenas para ficar mais estético
3. Form Element: é cada campo que iremos incluir
	- Todo form precisa ter os campos e no nosso caso queremos ter como enviar um arquivo. Para isso vamos clicar em "**+ Add Form Element**"
	- Pra cada campo vamos ter:
		1. Label: rótulo. No meu caso: "Arquivo"
		2. Element Type: tipo (texto, número, arquivo)
			- Para esse exemplo temos que selecionar "**File**"
		3. Attributes: atributos (como placeholder, valor padrão, campo obrigatório)
			- Vamos selecionar "Required Field" e deixar marcado pois precisamos obrigatoriamente que o arquivo seja enviado
![n8n_FormConfig1.png](../imagens/n8n/n8n_FormConfig1.png)

Assim que preenchermos todos os campos obrigatórios vai aparecer um botão de "**Execute step**" que podemos clicar para que seja aberto o formulário. Na parte superior esquerda também podemos mudar o nome desse nó (o nome que irá aparecer no canvas)
![n8n_FormConfig2.png](../imagens/n8n/n8n_FormConfig2.png)

As informações que vão aparecer agora serão exatamente os valores das configurações que criamos (observe que os campos obrigatórios aparecem com um `*` na frente)
![n8n_FormConfig3.png](../imagens/n8n/n8n_FormConfig3.png)

Se você quiser adicionar novos campos pode clicar novamente em "**+ Add Form Element**" mas por enquanto apenas o arquivo é suficiente.

Para melhorar o visual podemos clicar em "**+ Add option**" e selecionar algumas opções como:
1. Append n8n Attribution: vamos desativar para não mostrar aquele texto "Form automated with n8n" no final da página
2. Button Label: podemos mudar para "Enviar" por exemplo
3. Form Path: vai mudar a URL do formulário para algo muito mais amigável, eu coloquei "EnviaArquivos" apenas
![n8n_FormConfig4.png](../imagens/n8n/n8n_FormConfig4.png)

Com isso, já temos o nosso form criado (ainda podemos melhorar mas essa versão é suficiente para esse projeto) e podemos passar pra próxima etapa.

Agora que adicionamos o trigger ele irá aparecer no nosso canvas e podemos clicar em qualquer um desses 2 sinais de + para adicionar o próximo nó (observe que o menu mudou pois já adicionamos o trigger).
## Extract From File
Quando enviamos um arquivo ele vem com um formato "**Binary**", que é como o n8n guarda arquivos (PDF, imagem, planilha). O Binary é o arquivo inteiro, e não o texto que está dentro dele. (não precisa se preocupar agora, falaremos melhor disso em outras notas) 

O que importa nesse caso é que a gente **não consegue "ler" esse formato** e para utilizar os dados que estão no PDF recebido vamos precisar **transformar para texto**.

Nesse momento vamos considerar que **apenas PDFs serão enviados** mas teremos uma evolução onde iremos validar o tipo de arquivo enviado (quando fizermos a leitura do e-mail).

Pra resolver isso vamos clicar em "**Search nodes...**" digitar "**Extract from file**", clicar nessa opção e em "Actions" buscar por "**Extract from PDF**" e clicar nele
![n8n_adicionarNo.png](../imagens/n8n/n8n_adicionarNo.png)

Vai abrir a tela do nó e podemos mudar o nome como fizemos anteriormente e aqui só temos 2 propriedades:
1. A operação que clicamos anteriormente
2. Input Binary Field: é o **nome do campo onde o arquivo fica guardado dentro do nosso processo**. Esse nome é exatamente **o Label que selecionamos para o campo do tipo "File" do nosso formulário** (no meu caso foi "Arquivo")
	- Então aqui nesse campo vamos **trocar "data" por "Arquivo"**
![n8n_ExtractFromFile.png](../imagens/n8n/n8n_ExtractFromFile.png)

Com isso esse step já está finalizado e agora vamos finalmente **usar IA no nosso projeto**! Para isso vamos clicar no "**+**" para adicionar o nó e buscar por:
## Information Extractor
Esse é um nó que já serve para **extrair diretamente as informações de um texto (que no nosso caso veio no arquivo PDF)**. Será nossa primeira opção de leitura dos dados e caso necessário podemos adicionar outros nós.
Esse nó vai exigir um **modelo** e antes de seguir para esse passo vou pedir para que você vá até a nota [[Obtendo uma chave de API para usar IA]] e crie essa chave antes de qualquer coisa.

Feito isso, vamos procurar pelo nó "**Information Extractor**" e clicar nele. Ao abrir esse nó vamos precisar configurar alguns parâmetros como:
1. Text: o texto do seu arquivo onde estão as informações. A IA vai ler esse texto e extrair dele os dados desejados
2. Attributes: é cada uma das informações que você deseja extrair do texto como valor, vencimento, etc. Vamos criar uma lista com cada atributo, contendo:
	- Name: o nome dele no seu processo
	- Type: o tipo do dado (como texto, número, data)
	- Description: a descrição daquele atributo, que vai servir pra IA entender o que e como buscar
	- Required: se é obrigatório
		- **Obriga o modelo a devolver alguma coisa**, mesmo quando o dado não é diretamente encontrado no texto. Isso pode fazer o modelo **alucinar**: **CUIDADO!**
3. Options: podemos usar para personalizar nossa busca, sendo o principal:
	- System Prompt Template: é o prompt que você vai usar para explicar pra IA sua tarefa, já possui um valor padrão mas é possível de ser ajustado conforme a sua necessidade
![n8n_InformationExtractor.png](../imagens/n8n/n8n_InformationExtractor.png)

Vamos começar preenchendo esse "**Text**" e queremos que essa informação seja exatamente o texto que foi extraído no passo anterior.
Para isso vamos precisar entender como o processamento do n8n funciona!
### O processamento do n8n
> [!info] Como funciona o processamento do n8n?
> O processamento do n8n sempre **começa pelo trigger e segue as conexões entre os nós**, representadas pelas setas (a seta sempre aponta para o nó seguinte). Em geral organizamos o fluxo da esquerda para a direita.
> Para executá-lo, basta clicar no botão "**Execute**" na parte inferior do seu canvas.
> ![n8n_Processamento1.png](../imagens/n8n/n8n_Processamento1.png)

Qualquer informação que tiver em um nó anterior poderá ser usada nos nós seguintes. Por exemplo, o texto que extraímos do PDF vai ser usado no nó "**Information Extractor**"
Observe que **do lado esquerdo** de qualquer nó sempre será possível **ver todos os nós anteriores pelo nome** (por isso é bom nomear bem cada passo do seu processo) assim como os **outputs desses nós com seus respectivos valores**.

Para utilizar o valor de qualquer um desses campos no nó atual, basta arrastar o campo até onde ele será usado. Por exemplo, eu posso pegar o "**text**" do nó "**Extract from File**" e arrastar até o campo "**Text**":

Ao fazer isso, o valor em "**Text**" passa a ser `{{ $json.text }}` onde `$json` referencia o **nó imediatamente anterior** e `.text` diz **qual o campo desse nó** será usado. 
Obs: o `{{  }}` é usado para trabalharmos com expressões no n8n
![n8n_Processamento2.png](../imagens/n8n/n8n_Processamento2.png)

Feito isso a informação de "**Text**" já está pronta e agora vamos preencher os atributos.
### Atributos e prompt
No Information Extractor os atributos são cada informação que queremos obter. No nosso caso desejamos valor, empresa e vencimento então será necessário criar um atributo para cada um deles.
O "**Name**" serve para você conseguir usar essa informação no seu processo, já o "**Type**" indica qual formato o dado será retornado. O mais importante entre eles é o "**Description**", onde você deve conseguir explicar pra IA tudo que ela precisa saber para conseguir identificar essa informação na conta.
Em relação ao "**Required**", é uma informação que devemos tomar muito cuidado pois ele vai obrigar que a IA retorne algo, nem que pra isso ela precise inventar a informação. Em contas que podem não ter data de vencimento colocar esse atributo como obrigatório pode fazer ela inventar algo que nem existe (inclusive eu sugiro que você teste ativando e desativando essa propriedade para verificar o que vai aparecer no resultado)

Em "Attributes", podemos adicionar quantos campos quisermos apenas clicando em "**+ Add Attribute**" que mostramos acima e no nosso caso vamos criar:

| Name         | Type   | Description                                                                                                                                                                          | Required |
| ------------ | ------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------- |
| `empresa`    | String | Nome da empresa que emitiu a conta ou boleto                                                                                                                                         | Sim      |
| `valor`      | Number | Valor total a pagar. No documento o valor está no formato brasileiro (ex.: 1.234,56). Devolva só o número, com ponto como separador decimal e sem separador de milhar (ex.: 1234.56) | Sim      |
| `vencimento` | String | Data de vencimento no formato AAAA-MM-DD. No documento as datas estão no formato brasileiro, DD/MM/AAAA                                                                              | Não      |

Nesse caso, teremos:
![n8n_InformationExtractor2.png](../imagens/n8n/n8n_InformationExtractor2.png)

Além disso, você pode clicar em "**+ Add Option**" e em "**System Prompt Template**" ajustar os comandos que serão passados para a IA. Eu recomendo que você deixe o valor padrão por enquanto e, caso necessário, melhore isso caso a IA esteja errando alguma extração.

Feito isso falta o último passo que é:
### Conectar o modelo
O modelo é exatamente a IA que irá fazer a leitura desse texto e extrair todos os dados solicitados e para adicioná-lo vamos clicar no ícone de "**+**" logo abaixo de "**Model\***" no final da página (essa é uma informação **obrigatória**!)

Em Language Models vamos buscar pelo modelo de linguagem que você escolheu usar. No meu caso é **OpenAI Chat Model** mas se você não tem certeza consulte o documento [[Obtendo uma chave de API para usar IA]]

Busque pelo seu modelo e clique nele: 
![n8n_Modelo.png](../imagens/n8n/n8n_Modelo.png)

Ao fazer isso ele vai abrir uma tela como a mostrada abaixo e a primeira coisa que precisamos fazer é criar uma **credencial**.
### Credencial
> [!info] O que é uma credencial?
> Sempre que precisarmos conectar com serviços terceiros no n8n faremos isso através da criação de uma **credencial**. Isso é feito uma única vez e ela poderá ser usada sempre que necessário em qualquer nó.

Sempre que um nó precisar de uma credencial ele vai te mostrar como uma informação obrigatória. Caso não exista nenhuma credencial no seu projeto (o que provavelmente é o seu caso agora) é só clicar em "**Connect to OpenAI**", se você já tiver credenciais configuradas é só clicar no menu dropdown e selecionar "**+ Create new credential**"
![n8n_Credencial1.png](../imagens/n8n/n8n_Credencial1.png)

Cada credencial tem a sua particularidade e nessa nota eu vou focar apenas na credencial da OpenAI, que iremos usar para conectar à API da NVIDIA, que segue o mesmo padrão da OpenAI. Se quiserem posso trazer mais conteúdo sobre isso. 
Nesse exemplo, estamos usando a credencial da NVIDIA que obtivemos em [[Obtendo uma chave de API para usar IA]] e as únicas informações que vamos precisar preencher são:
1. **API Key**: a chave de API disponibilizada ao clicar em "**Generate API Key**"
2. **Base URL**: https://integrate.api.nvidia.com/v1
	- Essa informação também está disponível na documentação da API

Podemos também **mudar o nome da credencial** (clicando em "OpenAI account") e depois clicar em "**Save**".

![n8n_Credencial2.png](../imagens/n8n/n8n_Credencial2.png)

Feito isso a credencial já está criada! Podemos visualizar e gerenciar todas as credenciais que temos indo em "**Overview**" e depois em "**Credentials**". Ao clicar nos 3 pontinhos na frente da credencial podemos abri-la ou até deletá-la.
![n8n_Credencial3.png](../imagens/n8n/n8n_Credencial3.png)

### Escolhendo o modelo
Sempre que você criar uma conexão com alguma Inteligência Artificial sempre terão diferentes modelos que você poderá usar e se você quiser saber mais sobre isso recomendo o artigo [[Seleção e otimização de modelos]] (nota mais técnica, focada nos modelos do Claude), mas não precisa se preocupar com isso agora. Aqui eu vou simplificar pois o modelo que temos nesse plano grátis da NVIDIA é o "**nvidia/nemotron-3.5-super-vl-120b-a12b**".
Como esse modelo não aparece na lista vamos trocar de "**From list**" para "**By ID**" e no campo seguinte vamos escrever "**nvidia/nemotron-3.5-super-vl-120b-a12b**".
Por fim vamos desmarcar o "**Use Responses API**", pois esse é um formato **exclusivo da OpenAI** e a **NVIDIA não trabalha com ele**.
![n8n_Modelo2.png](../imagens/n8n/n8n_Modelo2.png)
  
Feito isso nosso nó está pronto e já podemos executar o workflow para verificar o resultado! Então vá para o seu canvas e clique em **Execute**, vai abrir um forms onde você deve inserir seu documento e depois que finalizar a execução todos os nós vão ficar verdes com um check indicando o sucesso da execução.
Ao clicar no "Information Extractor" (que renomeamos de "**Extraindo os dados**") vamos ver os inputs (todas as entradas e informações geradas nos nós anteriores) do lado esquerdo, as configurações desse nó no centro e agora temos os outputs (os resultados dessa execução) do lado direito.
![n8n_ExecucaoExtraindoDados.png](../imagens/n8n/n8n_ExecucaoExtraindoDados.png)

Observe que os valores em output são exatamente os mesmos valores que estão na minha conta (o "valor" está como número e por isso aparece sem o 0 à direita):
![n8n_ExecucaoExtraindoDados2.png](../imagens/n8n/n8n_ExecucaoExtraindoDados2.png)
## Guardando os dados em uma tabela
Para salvarmos essas informações em um banco de dados antes mesmo de usarmos o nó do n8n vamos precisar criar essa estrutura e pra isso temos os: 
### Data tables
São tabelas (como planilhas excel) que vão ser armazenadas em estruturas chamadas de banco de dados (BD). Esses BDs serão armazenados dentro do próprio n8n.

Para fazer isso vamos em "**Overview**", clicar em "**Data tables**" e em "**Create data table**":
![n8n_DataTable.png](../imagens/n8n/n8n_DataTable.png)

Escolha um nome que fizer sentido, depois deixe marcado "**From scratch**" e clique em "**Create**":
![n8n_DataTable2.png](../imagens/n8n/n8n_DataTable2.png)

Por padrão ele já vem com as colunas `id`, `createdAt` e `updatedAt` e vamos precisar clicar em "**Add Column**" para adicionar as colunas referentes ao nosso processo.
Ao clicar nesse botão ele vai abrir um pop up onde vamos **escrever o nome e o tipo de cada coluna** e clicar no "**Add Column**" desse pop up.

Após adicionar as colunas mostradas nessa tabela, ficaremos exatamente com o seguinte Data Table:

| Coluna       | Tipo   |
| ------------ | ------ |
| `empresa`    | string |
| `valor`      | number |
| `vencimento` | string |

Escolhemos deixar a coluna vencimento como string pois não podemos garantir que o modelo vai devolver a data exatamente no formato que um campo datetime espera, e nem mesmo que haverá um valor (ele não é obrigatório). Por isso vamos salvar como string, e em notas futuras explicaremos como criar um processo de validação e ajuste desse dado.

![n8n_DataTable3.png](../imagens/n8n/n8n_DataTable3.png)

Com essa tabela criada, podemos voltar pro nosso fluxo e agora vamos adicionar o nó:
### Insert row
O próximo passo é clicar no **"+"** no canto superior direito (antes de clicar no + garanta que nenhum nó está selecionado, você pode fazer isso clicando no canvas):
![n8n_ClicarMais.png](../imagens/n8n/n8n_ClicarMais.png)

E para inserir um registro na nossa tabela, vamos procurar por "**Data Table**", clicar nele e depois em "**ROW ACTIONS**" selecionar "**Insert row**".
![n8n_InsertRow1.png](../imagens/n8n/n8n_InsertRow1.png)

Nas configurações do nó, em "**Data Table**", clique na setinha no canto direito e **busque pela tabela que você acabou de criar** na etapa anterior. 
Ao fazer isso irá aparecer um campo de "**Values to insert**" já com todos os campos que criamos nessa tabela.
![n8n_InsertRow2.png](../imagens/n8n/n8n_InsertRow2.png)

Se o "Insert row" estiver ligado a outro nó, primeiro apague essa ligação passando o mouse em cima da setinha entre eles e clicando na lixeira.
Deixe tudo como está e execute novamente o fluxo, só depois do fluxo executado ligue o nó "**Extraindo os dados**" ao nó "**Insert row**" que você acabou de criar. Para isso clique no "**+**" na frente do primeiro nó e arrasta ele até essa bolinha no lado esquerdo do segundo:
![n8n_LigandoNos.png](../imagens/n8n/n8n_LigandoNos.png)

Fazemos isso pois se tivéssemos ligado antes de executar o processo completo o Insert row (que eu renomeei de "Inserir registro") iria salvar um registro vazio na tabela e não é o que queremos.

Ao fazer isso, será possível ver os campos gerados pela etapa anterior que é exatamente a informação que queremos inserir na tabela então vamos **arrastar cada valor do output do nó "Extraindo os dados" para os campos em "Values to insert" desse nó**. Ao fazer isso ele automaticamente já vai preencher com o caminho desses valores. Como já executamos as primeiras etapas desse fluxo, agora podemos clicar apenas nesse "**Execute step**" para que esse nó também seja executado e os dados sejam salvos na tabela.
![n8n_InsertRow3.png](../imagens/n8n/n8n_InsertRow3.png)

Feito isso, seu fluxo ficará como completamente executado e você conseguirá ver na tabela que você criou os dados já extraídos:
![n8n_InsertRow4.png](../imagens/n8n/n8n_InsertRow4.png)

Com isso finalizamos o nosso primeiro projeto com um fluxo completo onde você recebe um documento, extrai as informações e armazena os registros.
Uma informação importante é que esses dados da tabela continuam guardados mesmo após a execução finalizar (ele fica gravado no banco de dados interno do n8n).

Caso vocês gostem desse conteúdo, posso criar novas notas falando como conectar ao Gmail ou Outlook, ensinando a disponibilizar esses dados, armazenar as notas ou outras coisas que vocês sugerirem!