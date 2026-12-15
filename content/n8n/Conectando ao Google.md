Na nota [[n8n do zero]] começamos um projeto onde vamos ler documentos fiscais e salvar os dados em um banco do próprio n8n. Agora vamos dar um novo passo e, ao invés do usuário precisar enviar essas notas, vamos **ler os dados diretamente da sua caixa de e-mail**.

A documentação do n8n é geralmente muito completa e essa parte é explicada de forma detalhada [nesse link](https://docs.n8n.io/integrations/builtin/credentials/google/oauth-single-service), porém nessa nota eu quero fazer isso junto com você para te explicar alguns detalhes que podem acabar confundindo um pouco na hora de você fazer no seu projeto **auto-hospedado**.

Se você está usando o **n8n Cloud** você verá diretamente esse botão mostrado abaixo e **não precisa se preocupar com isso, é só clicar nele e se conectar**. Esse passo a passo é apenas para quem usa a versão self-hosted.
![[n8n_Cloud_credencial.png]]
(Conexão com o Google no n8n Cloud)

Agora para a versão auto-hospedada, você vai precisar de:
- Uma conta Google
- O n8n rodando e aberto no navegador: se não tiver, vale acompanhar essa nota: [[Instalando o n8n auto-hospedado]]

Primeiramente vamos escolher qual tipo de credencial vamos usar. O n8n oferece duas opções: OAuth2 (que é a recomendada pelo próprio n8n) e Service Account. Você verá essa tela quando falarmos de credencial, daqui a pouco, mas o que importa é entender que temos:
![[n8n_GmailOAuth2Recommended.png]]
- **OAuth2**: você faz login com a sua conta Google e autoriza o n8n a agir em nome dela. É a opção que funciona com Gmail pessoal e a que vamos usar nessa nota
- **Service Account**: é uma conta-robô com e-mail próprio, que não precisa de login. Só que ela **não consegue ler um Gmail pessoal** (@gmail.com). Ela só funciona com e-mail de empresa (Google Workspace), e depende de uma configuração feita pelo administrador. Como essa nota é focada no Gmail pessoal, não vamos usar essa opção. Ela é útil no Google Sheets e no Google Drive, e isso fica para outra nota.

Antes de seguir, você precisa decidir qual tipo de credencial vai criar no Google: uma **pessoal** ou uma **externa**
- **Pessoal:** funciona apenas para a conta Google que criou a credencial. É rápida de configurar e não expira
- **Externa:** permite conectar e-mails de terceiros, como os dos seus clientes. Dá mais trabalho e, no escopo dessa nota (app em modo de teste), **o login expira a cada 7 dias**

Um detalhe importante da externa: **o login da outra pessoa precisa ser feito no navegador onde o seu n8n está aberto**. Isso funciona bem se o n8n estiver em um servidor interno da empresa, que todos tenham acesso, ou em uma máquina virtual. Caso contrário, o cliente precisa entrar em uma chamada com você e fazer o login, toda semana.

Atualmente eu uso 2 situações, dependendo do cliente: **na maioria dos casos eu ajudo o cliente a criar um encaminhamento para um e-mail de automação apenas dos e-mails que ele precisa que sejam lidos pelo processo do n8n** (isso também evita que eu tenha acesso a todos os e-mails dele) e para poucos clientes eu estou usando a credencial externa de teste pois o n8n está hospedado em um servidor interno onde toda a empresa tem acesso então eles podem entrar lá e logar quando necessário. 
Para projetos maiores eu prefiro publicar o aplicativo mas isso não vai entrar no escopo desse artigo pois entendo que é algo mais avançado e que não traria tanto ganho aqui, mas se quiserem comentem aqui que posso falar sobre isso em uma nova nota.

> **"Lucas, qual você acha que eu devo começar por agora?"**
> Minha honesta opinião, usa o pessoal e conecta seu e-mail. Isso já vai te ajudar muito! De qualquer forma, vou colocar as 2 opções aqui pra que você escolha a que mais faz sentido pra voce
# Criando a credencial do n8n
Vamos começar pela parte do n8n pois algumas das informações que veremos aqui serão necessárias para os passos seguintes.
Então o primeiro passo é abrir o n8n, clicar em "**Overview**", ir em "**Credentials**" e no canto superior direito clicar em "**Create Credential**"
![[n8n_Credentials.png]]
(criando uma nova credencial no n8n)

Em seguida, vai abrir um pop-up de "**Add new credential**", no campo de busca digite "**Gmail**" e clique em "**Gmail OAuth2 API**" quando aparecer. Depois é só clicar em "**Continue**"
![[n8n_AddNewCredential.png]]
(criando a credencial para o Gmail OAuth2)

Com isso, já será aberta a tela de conexão com o Gmail via OAuth2 e a única coisa que precisamos agora é passar o mouse em cima do campo "**OAuth Redirect URL**" (mostrado abaixo em rosa) e, ao fazer isso, será exibido um texto de "**Click to Copy**" e agora já temos a informação que vamos precisar nos próximos passos.
![[n8n_Credencial_GmailOAuth2.png]]
(copiando o OAuth Redirect URL do n8n)

Observe que nessa tela está solicitando algumas informações obrigatórias como "**Client ID**" e "**Client Secret**" e para isso vamos precisar criar uma credencial no Google. Deixa essa tela aberta e siga os passos abaixo, em breve já voltaremos pra cá.
# Criando a credencial no Google
Como vamos precisar acessar seu Gmail, é necessário ter uma credencial do Google.
Para essa etapa, existe uma diferença bem grande se você vai **criar um fluxo que usará o seu e-mail ou se no seu workflow os dados serão lidos de um e-mail terceiro** (como de um cliente, por exemplo)

Vamos explicar as duas formas, lembrando que **a primeira é mais simples porém mais limitada**.
## Credenciais de uso pessoal (personal)
Como vamos usar o nosso próprio Google, não será necessário configurar uma tela de consentimento e a criação do projeto e do cliente OAuth é feita de uma só vez.

Vamos seguir os seguintes passos:
1. Para começar, acesse o link
   `https://console.cloud.google.com/auth/overview/personal`

2. Na tela que abrir, deixa o "**Selecionar projeto\***" como está e em "**Tipo de aplicativo**" selecione "**Aplicativo da Web**"
	- Nessa opção o Google vai devolver a autorização para um endereço no navegador, que é exatamente o nosso caso
![[n8n_pessoal_criandoProjeto.png]]
 (criando um aplicativo Web no Google Cloud para integração com n8n)
 
 3. Ao selecionar "**Aplicativo da Web**", vai abrir uma série de opções e vamos preencher:
	 - "**Nome\***": com o nome que quisermos dar para o nosso aplicativo (esse nome só vale dentro do Console do Google Cloud) 
	 - Clique em "**+ Adicionar URI**" que está logo abaixo de "**URIs de redirecionamento autorizados**". Ao fazer isso, nas opções que serão abertas, para preencher o valor de "**URIs 1\***" vamos voltar no n8n e copiar exatamente o valor da última etapa da geração da credencial do n8n que fizemos acima e colar nesse campo. 
	 - Para finalizar, vamos marcar a opção de concordar com a política do Google e depois ir em "**Continuar**"
![[n8n_criandoCredencial.png]]
(criando uma integração do modo pessoal no Google Cloud para conexão com n8n)

4. Feito isso, será aberta uma tela contendo o **ID** e a **chave secreta** do cliente, agora volte no n8n e cole esses valores nos campos "**Client ID**" e "**Client Secret**" respectivamente.
	- ATENÇÃO: depois que você fechar a janela, não será mais possível obter essa chave secreta novamente (será necessário gerar uma nova chave secreta nessa credencial). Então já coloque logo essa informação no n8n
![[n8n_GoogleOAuth_IdSecret.png]]

5. Por fim, precisamos ativar as APIs que serão usadas no nosso projeto. Como estamos usando o Gmail API vamos, na aba de pesquisa do Google Cloud, buscar por "**Gmail API**", clicar no resultado "**Gmail API**" e selecionar o botão de "**Ativar**"
	- Garanta que você está no mesmo projeto que criou suas credenciais!
![[n8n_Ativar_GmailAPI.png]]

## Credenciais para e-mail de terceiros (external)
Se a intenção do seu projeto é ler o e-mail de outra conta, como a de um cliente ou até uma segunda conta sua, a credencial de uso pessoal não serve, porque ela só funciona para a conta que a criou

Nesse caso precisamos criar um acesso externo: **o app continua sendo seu, mas outras contas Google passam a poder autorizá-lo**. Como agora outra pessoa vai ver uma tela pedindo permissão em nome do seu app, o Google pede algumas configurações a mais. Vamos separar isso em 5 etapas:
### 1. Criando o projeto
O primeiro passo é criar um novo projeto clicando no seletor de projetos (botão que fica ao lado do "**Google Cloud**") e selecionando "**Novo projeto**". Na tela que abrir escreva o "**Nome do projeto \***" e clique em "**Criar**" (não precisa se preocupar com Organização e Recurso pai)
![[n8n_CriandoNovoProjeto.png]]

Feito isso, o projeto está criado! Então clique novamente no seletor de projeto e escolha o que você acabou de criar, que no meu caso é o "n8n-terceiros" (isso pode demorar um pouco, então se ainda não apareceu aguarda um tempinho e depois atualize a página)
![[n8n_CriandoNovoProjeto2.png]]

É importante considerar que **um projeto nunca pode ser pessoal e externo**, então deve-se escolher apenas uma dessas duas opções. O **pessoal funciona apenas para sua conta** enquanto **o externo funciona para sua conta + contas de terceiros** (o externo funciona para todos os casos porém a dificuldade de configurar é um pouco maior)
### 2. Configurando o app
**Com o projeto selecionado**, busque por "**Google Auth**" e clique em **Google Auth Platform**
![[n8n_GoogleAuth1.png]]

Em seguida, clique em "**Vamos começar**"
![[n8n_GoogleAuth2.png]]

O próximo passo é ir preenchendo todas as informações do seu app e **clicando em avançar**. É importante que no Público você defina como "**Externo**"!
![[n8n_GoogleAuth3.png]]

Como o próprio aviso informa, enquanto o seu app estiver em teste ele fica disponível apenas para as contas cadastradas como usuárias de teste, **e cada login vale por 7 dias**. Se um dia você quiser abrir o app para o público em geral, o Google pode exigir uma verificação, que é uma análise para garantir que o app é seguro para quem vai usá-lo. Para o nosso caso, com poucas contas (hoje o limite sem verificação para produção é de 100 usuários), ela não seria necessária.

Finalize concordando com a política e clicando em "**Criar**"
### 3. Liberando o acesso aos usuários
Como o próprio aviso em amarelo já mostra, **vamos precisar cadastrar todos os usuários na lista de teste**. Então, nessa mesma tela (com o mesmo projeto selecionado) vá em "**Público-alvo**", desça até a seção "**Usuários de teste**" e em "**+ Add users**" cadastre o e-mail da conta que o n8n vai acessar
![[n8n_PublicoAlvo1.png]]
(criando o Público-alvo do Google Auth para permitir usar e-mail de terceiros)

Feito isso, vai abrir um pop-up onde você pode cadastrar todos os e-mails necessários para o seu projeto. Lembre-se que existe um limite de 100 e-mails que podem ser adicionados durante todo o seu projeto (mesmo que você apague, ainda conta nesse limite).
![[n8n_PublicoAlvo2.png]]
(cadastrando e-mails de terceiros para acesso ao aplicativo no n8n)

Caso você queira publicar o seu app será necessário a criação de uma página de branding e mais algumas outras questões que não é o escopo dessa nota mas caso queiram posso trazer esse conteúdo. Para a página de Branding seria necessário ter um site com domínio, política de privacidade e termos de serviço e muitas vezes isso será desnecessário para uma automação do n8n, então não tocaremos nesse assunto por aqui.
### 4. Adicionando o Cliente do n8n
Agora precisamos adicionar qual cliente vai utilizar esse acesso que criamos e para isso, nessa mesma tela, vamos em "**Clientes**" e depois em "**+ Criar cliente**". Importante entender que **o Google chama a credencial de cliente, não tem a ver com o seu cliente**
![[n8n_Clientes1.png]]

Na tela que abrir, clique em "**Tipo de aplicativo \***" e nas opções escolha "**Aplicativo da Web**"
![[n8n_Clientes2.png]]

Ao fazer isso, serão abertas novas opções onde podemos escolher o nome da nossa credencial (coloque o que fizer sentido pra você, isso não vai aparecer pro usuário) e a URI de redirecionamento.
Essa URI é a parte mais importante e precisamos colocar exatamente o mesmo valor que estava em "**OAuth Redirect URL**" do n8n (na credencial que estamos criando). Depois é só clicar em "**Criar**"
![[n8n_Clientes3.png]]

Feito isso, será aberta uma tela contendo o **ID** e a **chave secreta** do cliente, agora volte no n8n e cole esses valores nos campos "**Client ID**" e "**Client Secret**" respectivamente.
- ATENÇÃO: depois que você fechar a janela, não será mais possível obter essa chave secreta novamente (será necessário gerar uma nova chave secreta nessa credencial). Então já coloque logo essa informação no n8n
![[n8n_Clientes4.png]]

### 5. Ativando o GMail API
Por fim, precisamos ativar as APIs que serão usadas no nosso projeto. Como estamos usando o Gmail API vamos, na aba de pesquisa do Google Cloud, buscar por "**Gmail API**", clicar no resultado "**Gmail API**" e selecionar o botão de "**Ativar**"
- Garanta que você está no mesmo projeto que criou suas credenciais!
![[n8n_TerceirosGmailAPI.png]]
# Conectando o n8n ao Google
### Fazendo o Sign in com o Google
Após inserir o **Client ID** e **Client Secret** no n8n, ele irá mostrar um pop-up pedindo para que você conecte a sua conta para usar essa credencial. Clique em "**Sign in with Google**"
![[n8n_GoogleSignIn.png]]

### Selecionar a conta e autorizar o app
Ele irá abrir a tela de fazer login no Google. A conta que você deve usar depende do tipo de credencial:
- **Pessoal:** a mesma conta Google que criou a credencial.
- **Externa:** a conta que você cadastrou como usuária de teste.

Clique na conta e, caso você estiver utilizando a credencial externa, será necessário clicar em continuar nessa tela mostrada a direita. Caso contrário ele já vai seguir para a próxima etapa.
![[n8n_VerificaGoogle.png]]

Isso acontece pois nosso app ainda está em testes. Também é importante considerar que o usuário vai precisar fazer o login com o e-mail e senha dele, então ele precisará ou ter acesso ao ambiente onde o n8n está instalado ou fazer isso em uma chamada remota.

Na credencial **pessoal**, caso use uma conta diferente, ao tentar conectar o n8n no Google o próprio Google vai dar um erro de `client_user_mismatch`. Se isso acontecer, apenas ajuste a conta utilizando a mesma que você usou para criar a credencial.

Na credencial **externa**, se a conta não estiver na lista de usuários de teste, o Google mostra uma tela de "Acesso bloqueado". Nesse caso, cadastre o e-mail em "**Público-alvo**" e tente de novo.
### Finalizando a conexão
Depois selecione todas as opções clicando em "**Selecionar tudo**" e depois clique em "**Continuar**" (se não selecionar todas o nó pode falhar por falta de permissão)
![[n8n_acessarGmail.png]]

Feito isso a conexão já foi realizada com sucesso e você vai ver um aviso em verde de "**Account connected**"!
![[n8n_AccountConnectedPersonal.png]]

### Testando o nó do Gmail
Para testar, podemos agora criar um novo workflow e adicionar um trigger do **Gmail** de "**On message received**"
![[n8n_GmailTrigger.png]]

Vamos apenas ajustar a credencial para a que acabamos de criar e deixar o resto totalmente igual. Depois basta clicar em "**Fetch Test Event**" que já iremos ver o resultado dessa execução e o nosso e-mail carregado no n8n!
![[n8n_GmailTrigger2.png]]

Podemos fazer o mesmo para a credencial externa e o resultado será o mesmo porém mostrando a caixa de entrada do e-mail terceiro que cadastramos.
# Utilizando outros recursos do Google
Caso queira **utilizar outros recursos como Google Sheets ou Google Drive**, é só ir no projeto criado e **repetir o mesmo passo de ativar a API** (obs: se quisermos usar o Google Sheets devemos ativar tanto a Google Sheets API quanto a Google Drive API pois o Sheets fica guardado no Drive)
![[n8n - GoogleSheetsDriveAPI.png]]

E depois, no n8n, ir em **Credentials**, adicionar uma credencial "**Google Sheets OAuth2 API**", preencher o mesmo ID e Secret que geramos acima e clicar em "**Sign in with Google**" de novo.

Agora que entendemos tudo isso, podemos voltar no nosso fluxo para ao invés de receber os dados por um formulário buscar diretamente no e-mail. A parte de conectar ao Google Sheets vamos falar em uma próxima nota mas você já pode seguir os passos explicados aqui para deixar a credencial pronta!
# Melhorando nosso projeto
Na nota [[n8n do zero]] tínhamos parado exatamente no fluxo mostrado abaixo, onde tínhamos um formulário que recebia os dados e os registros eram salvos no banco do N8N
![[n8n_InsertRow4.png]]

Então o primeiro passo vai ser apagar o "**Formulário**" e precisamos decidir qual tipo de trigger iremos usar, para relembrar esse assunto consulte:  [[n8n do zero#Trigger]]
Nesse caso queremos ler os e-mails da nossa caixa de entrada e isso pode ser feito de 2 maneiras:
1. **On message received**: o processo será **executado sempre que chegar um novo e-mail**
	- É muito útil quando o objetivo é responder o e-mail o mais rápido possível (como atendimento do cliente ou solicitações urgentes)
	- O fluxo roda por completo e independentemente pra cada e-mail, mesmo que eles sejam recebidos com segundos de diferença
2. **On a schedule**: agendamos alguns horários de execução e, nesse momento, vamos ler todos os e-mails que chegaram desde a última execução
	- O monitoramento é mais fácil pois o processo não roda 24/7
	- Precisamos criar um sistema para reconhecer quando um e-mail já foi recebido (que pode ser mudando de caixa, marcando o e-mail ou através do horário de recebimento)
	- É o mais usado quando a resposta do e-mail não é urgente por simplificar a rotina de sustentação

Como nosso caso não é algo urgente, vou optar iniciar o processo através de um agendamento, mas caso queira fazer a primeira opção, no artigo indicado foi explicado como utilizar esse trigger pro GMail.

Para apagar o formulário vamos **passar o mouse sobre esse nó e clicar na lixeira acima dele**, em seguida, vamos **procurar por "Schedule Trigger"** e nos **parâmetros** desse nó a única coisa que vamos **alterar é o horário** pois quero que ele seja executado sempre **8h da manhã** (é importante que, nesse horário, seu n8n esteja funcionando na máquina e que seu fluxo esteja ativado)
![[n8n_ScheduleTrigger.png]]

Em seguida, vamos clicar no "**+**" logo após o agendamento, procurar por "**Gmail**" e nas opções do Gmail selecionar o nó "**Get many messages**" clicando nele.
![[n8n_GetManyMessages.png]]

Feito isso, nos parâmetros vamos ativar o "**Return All**" pois queremos ler todos os e-mails, desativar o "**Simplify**" para trazer os anexos e depois clicar em "**+ Add Filter**" e na lista de filtros escolher "**Received After**"
![[n8n_GetManyMessages2.png]]

Vamos adicionar esse filtro de "**Received After**" para sempre garantir que não estamos reprocessando os mesmos e-mails já lidos no dia anterior. Aqui é possível escolher a data de 2 formas: como o processo vai sempre rodar 8h da manhã **pegar tudo entre 8h de hoje e 8h de ontem** (é o que faremos nessa nota para simplificar o processo) ou **guardar o horário do último e-mail recebido no nosso Google Sheets e usar esse valor para definir o horário** (é mais estável pois garante que o processo funciona mesmo se não rodou em algum dia, porém será o assunto de uma próxima nota)

> **"Ah Lucas, mas eu não posso só pegar tudo que não foi lido?"**
> O problema de fazer isso é que como você vai estar usando uma caixa de e-mail compartilhada com um usuário (que pode ser você ou outra pessoa) ele pode abrir esse e-mail e ele vai ficar como lido (e nesse caso não será retornado no processo). Existem outras formas de resolver como mover para outras caixas ou criar um label mas eu escolhi usar o horário de execução por causa da didática dessa nota

Por enquanto, vamos passar o mouse por cima do campo "**Received After**", trocar para "**Expression**" e dentro desse campo preencher com `{{ $today.minus({ days: 1 }).plus({ hours: 8 }) }}`. Dessa forma vamos estar sempre pegando os e-mails recebidos após as 8h do dia anterior (horário da última execução)
![[n8n_GetManyMessages3.png]]

**IMPORTANTE**: garanta que você sempre vai estar buscando um período pequeno de dias senão o processo retornará muitos e-mails e a grande quantidade de dados pode gerar lentidão no processamento dos próximos passos!

Ao desativar o "**Simplify**" também vai aparecer lá no final um "**+ Add option**". Clique nele e selecione "**Download Attachments**", em seguida vai aparecer um botão de liga/desliga para baixar os anexos, ative-o.
![[n8n_GetManyMessagesDownload.png]]

Agora é só clicar em "**Execute step**" que você já conseguirá ver todos os e-mails recebidos após essa data, assim como os anexos (na aba Binary)
![[n8n_GetManyMessages4.png]]

Se ligarmos esse nó que acabamos de criar ao nó "**Extract from File**" que já tínhamos no fluxo ele vai executar esse processo para todos os arquivos, independente se forem notas ou outros e-mails. Se esse e-mail que você criou será usado exclusivamente para receber essas notas, perfeito!
Só que **muitas vezes vamos receber outros e-mails** e também precisamos excluir spam, propagandas e até avisos de segurança. Por isso eu **recomendo fortemente que agora você adicione uma condição para filtrar apenas os e-mails que forem encaminhados por esse usuário ou recebidos diretamente das empresas de cobrança**
## If (condicional)
Para isso, vamos utilizar um nó condicional **If** que basicamente vai **criar uma condição** onde os e-mails recebidos pela Claro, Vivo e outros fornecedores vão ser lidos pela próxima etapa e todos os outros e-mails serão ignorados

Aqui vale uma observação que é totalmente possível você filtrar os e-mails diretamente no nó do Gmail utilizando o Filter "**Sender**" ou "**Search**" mas pra didática desse arquivo eu escolhi usar o **If**, além disso ele me permite adicionar mais filtros e tomar decisões do que fazer com os e-mails que não satisfazem as minhas condições (os que cairem no Else)

Para isso vamos clicar no "**+**" logo após o nó do Gmail, buscar por **If** e clicar na primeira opção, como mostrado abaixo:
![[n8n_If.png]]

Em seguida, **verifique se é possível visualizar alguma informação do lado esquerdo, em Inputs**, caso não seja possível basta clicar em "**Execute previous nodes**". Além disso, caso apareça um aviso como o mostrado abaixo pode clicar em "**Show data**":
![[n8n_If2.png]]

Agora queremos garantir que o e-mail contendo a fatura vai estar em uma lista de fornecedores habilitados a enviar faturas, que no meu caso é a Claro, Vivo e a Anthropic (pra esse exemplo). Caso você esteja fazendo o projeto para outro cliente, vale incluir o e-mail dele para que ele também possa te encaminhar e-mails ou faturas quando for necessário (nesse caso vou incluir também meu e-mail codigoslucasleal@gmail.com). 

Então o que vamos fazer é passar o mouse sobre **value1**, trocar para "**Expression**" e nesse campo colocar a lista de e-mails entre `[]`, separados por vírgula e cada e-mail escrito entre aspas simples ou duplas (são strings), lembrando que sempre que estivermos usando uma expression vamos precisar colocar tudo entre `{{ }}`, sendo assim, minha lista seria:
`{{ ["contadigitalvivo@vivo.com.br", "faturadigital@minhaclaro.com.br", "invoice+statements@mail.anthropic.com", "codigoslucasleal@gmail.com"] }}`

No campo de comparação, como queremos que o remetente esteja nessa lista, vamos clicar nele, selecionar "**Array**" e então escolher "**contains**"
![[n8n_If3.png]]

Para preencher o **value2**, troque a visualização do **Input** para "**Schema**" e procure por "**from**", "**value**" e "**address**". Segure e arraste exatamente esse "**address**" para o campo "**value2**". Ao fazer isso já vai aparecer `{{ $json.from.value[0].address }}` nesse campo, clique nele e adicione `.toLowerCase()` logo após o address para tratar casos onde o e-mail vem com letras maiúsculas
![[n8n_If4.png]]

Feito isso, podemos clicar em "**Execute step**" e agora vamos ver em **OUTPUT** o "**True Branch**", que são todos os e-mails que satisfazem essa condição (ou seja, que os e-mails estão nessa lista que passamos) e o "**False Branch**" que são todos os outros e-mails
![[n8n_If5.png]]

Para finalizar vamos fazer mais 2 coisas: a primeira delas é ligar a saída "**true**" desse nó ao "**Extract from File**"
![[n8n_FluxoFinal1.png]]

E a segunda é entrar no nó "**Extract from File**" e alterar o nome no "**Input Binary Field**" de "**Arquivo**" para "**attachment_0**" pois esse é o padrão de nomenclatura que será usado para nomear os arquivos anexos ao seu e-mail.
Uma observação é que caso venham vários anexos, teríamos que fazer uma etapa de ler os dados de cada um deles mas isso falaremos em outra nota.
![[n8n_FluxoFinal2.png]]

Agora, ao executar o processo completo, o novo registro acabou de ser adicionado ao nosso processo vindo diretamente de um e-mail que recebemos no Gmail
![[n8n_GoogleFinal.png]]

Antes de fechar vamos fazer mais 1 último ajuste só pra garantir que vamos estar na timezone correta. Para isso, na parte superior logo após o nome do processo clique nos 3 pontinhos e selecione "**Settings**"
![[n8n_timezone1.png]]

Em seguida, busque por Timezone e comece a escrever "sao paulo" (sem acento mesmo) e clique na opção "**America/Sao Paulo**" quando ela aparecer. Depois é só ir em "**Save**" e a timezone desse processo já está ajustada!
![[n8n_timezone2.png]]

E por último, se abrirmos o trigger, vamos ver uma mensagem em amarelo dizendo que esse schedule só vai funcionar quando ele for publicado:
![[n8n_Publicar1.png]]

Pra fazer isso basta a gente clicar em "**Publish**" no canto superior direito, escolha um nome pra versão e descreva rapidamente as mudanças e termine clicando em "**Publish**" novamente
![[n8n_Publicar2.png]]

Com isso nosso processo está publicado e nosso trigger funcionando! Isso fecha mais essa nota e nas próximas vamos falar de:
- salvar os dados em um Google Sheets para facilitar o consumo pelas áreas
- o que fazer quando o e-mail tem mais de 1 anexo ou nenhum