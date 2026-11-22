# O que é GODOT?
> Godot é um motor (engine) de jogos 2D e 3D de uso geral projetado para dar suporte a qualquer tipo de projeto. Você pode usá-lo para criar jogos ou aplicativos que podem ser lançados em computadores, celulares e também na internet. - [O que é o Godot? - Documentação Oficial](https://docs.godotengine.org/pt-br/4.x/getting_started/introduction/introduction_to_godot.html#:~:text=Godot%20%C3%A9%20um%20motor%20(engine)%20de%20jogos%202D%20e%203D%20de%20uso%20geral%20projetado%20para%20dar%20suporte%20a%20qualquer%20tipo%20de%20projeto.%20Voc%C3%AA%20pode%20us%C3%A1%2Dlo%20para%20criar%20jogos%20ou%20aplicativos%20que%20podem%20ser%20lan%C3%A7ados%20em%20computadores%2C%20celulares%20e%20tamb%C3%A9m%20na%20internet.)
# Instalação
- Acessar: **[godotengine.org](https://godotengine.org/download/)**
- Escolher a versão mais recente (latest)
- Tem 2 versões: 
	- **Padrão**: para **uso de GDScript** (linguagem própria)
		- **Vamos instalar essa** (clica só em Godot Engine)
	- **.NET**: para quem tem experiência com C#
- A GODOT não tem instalação, **é portátil** 
	- É só extrair o zip e executar (duplo clique) o arquivo **`.exe`**
	- Tem 2 versões, a **normal (que geralmente usamos)** e a **`_console`** (abre um terminal junto)
		- Executa a que não tem `_console` no nome
- Ao abrir a primeira vez vai perguntar se quer explorar a biblioteca, clica em "**Cancel**"
# Principais conceitos
Antes de falar de qualquer conceito de programação, vamos primeiro entender melhor sobre a GODOT em si.

> Em Godot, um jogo é uma **árvore** de **nós** que você agrupa em **cenas**. Você pode conectar esses nós para que eles possam se comunicar usando **sinais**. - [Visão geral dos principais conceitos do Godot - Documentação Oficial](https://docs.godotengine.org/pt-br/4.x/getting_started/introduction/key_concepts_overview.html#:~:text=Em%20Godot%2C%20um%20jogo%20%C3%A9%20uma%20%C3%A1rvore%20de%20n%C3%B3s%20que%20voc%C3%AA%20agrupa%20em%20cenas.%20Voc%C3%AA%20pode%20conectar%20esses%20n%C3%B3s%20para%20que%20eles%20possam%20se%20comunicar%20usando%20sinais.)

De forma simplificada, **criar um jogo na GODOT vai ser combinar e estender nós!**
- **Combinar**: montar árvores de nós e colocar cenas dentro de cenas
- **Estender**: o script de um nó herda tudo o que ele já faz e a gente escreve o comportamento novo

Para criarmos um Player, teríamos basicamente:
![nó, árvore e cena](../imagens/GODOT/noArvoreCena.png)
## Nós
São os **menores blocos de construção do jogo**, cada um com sua função específica (é como se fosse cada tijolinho que a gente vai usar pra montar nosso game)
Só que os nós podem ter outros nós dentro deles, como por exemplo na imagem acima: 
- `CharacterBody2D`: representa um personagem que pode se movimentar e colidir (é o **nó raiz** e todos esses outros nós vão estar "dentro" dele e serão usados para adicionar capacidades ou comportamentos a esse nó (como área de colisão, imagem e câmera))
	- `Camera2D`: funciona como a câmera do jogo (acompanha o personagem)
	- `Sprite2D`: exibe uma imagem, podendo ser a aparência do personagem por exemplo
	- `CollisionShape2D`: define a área de colisão, permitindo que colida com paredes e objetos
Ao fazermos isso estamos *organizando os nós em estruturas de pai e filhos* chamados de **árvore**
Ao *salvar uma árvore de nós como uma **cena***, ela é exibida como **um único nó** com a estrutura interna oculta no editor (é como se essa árvore virasse um outro tijolinho "mais potente" agora com um objetivo específico)
A maioria das coisas em GODOT será feita com os nós (já existem nós prontos para quase tudo que vamos precisar!)
Observe que todos os nós citados acima terminam com `2D` e como vocês devem imaginar isso acontece pois estamos falando de cenas 2D, quando forem cenas 3D os nós terminam como `3D`
- Nem todo nó vai ser 2D ou 3D, isso só acontece quando estamos falando de posições no espaço
- Alguns nós vão ser como `Timer`, `AudioStreamPlayer`, `Button`, etc
Para organizar melhor, podemos clicar com o botão direito e renomear esse nó
- Para **criar um nó**, vamos no sinal de "**+**" (ou fazer "**Ctrl+A**") mostrado acima, buscar pelo tipo de nó que queremos e então "**Criar**"
## Cenas
Na GODOT você irá construir **cenas reutilizáveis** agrupando nós, que podem ser um personagem, uma arma, um menu de interface, uma casa ou até um nível inteiro
- Permite que a gente foque em 1 parte do jogo de cada vez
**A árvore de nós irá formar uma cena**, que ao ser salva ela será registrada como um **arquivo `.tscn`** e poderá ser reutilizada em qualquer parte do seu jogo
É comum termos **cenas dentro de outras cenas** (como um personagem dentro de um nível do jogo)
- Chamamos de "**aninhar cenas**" ("nesting")
- Para fazer isso basta **abrir a cena onde deseja-se inserir a outra cena** (ex: o nível do jogo), **procurar a cena desejada no "Painel de Arquivos (FileSystem)"** (ex: o jogador) e então arrastar o arquivo da cena do "FileSystem" para o canvas da cena aberta
![aninhandoCenas.png](../imagens/GODOT/aninhandoCenas.png)
Uma cena **pode ser usada em várias outras cenas** e se quisermos editar basta mudar na cena e isso vai ser replicado em todos os usos que estamos fazendo dela. Por exemplo podemos usar a cena "coin" nos levels 1 e 2 e se quisermos mudar a cor da moeda é só ir na "coin", ajustar e isso é replicado em todos os usos.
![Brackeys_Jogo1_img2.png](../imagens/GODOT/Brackeys_Jogo1_img2.png)
- Para **salvar uma cena** vamos fazer "**Ctrl+S**", nomear e escolher onde salvar (podemos organizar por pastas)
## Árvore da cena
**Quando o jogo roda existe 1 única árvore de nós** com tudo que foi criado dentro dela. Cada cena que usamos vira um galho dessa árvore (ou seja, **o jogo nada mais é que várias cenas ligadas**)
Seria algo como:
- Game <- é chamado de nó raiz (root)
	- Player <- cena instanciada
		- Graphics
		- Collider
	- Enemy <- outra cena instanciada
## Sinais
**Nós emitem sinais quando certos eventos ocorrem**, que podem ser usados para fazer com que **nós se comuniquem** de forma simples
Por exemplo, um botão emite um sinal ao ser pressionado. Você pode criar um código para ser executado ao receber esse evento de botão pressionado (como começar o jogo ou abrir um menu)
Sinais também podem indicar colisão de objetos, a entrada do objeto em uma área ou algo personalizado de acordo com a sua necessidade
# Primeiro projeto
Assim que abrir a GODOT a primeira tela que irá aparecer é o **Gerenciador de Projetos** e por padrão ele vai estar na aba **"Projetos"**
- Se tiver em outro idioma, você pode acessar **"Settings"** do lado superior direito e trocar para português
## Criando um novo projeto
Um projeto Godot é só uma pasta com um arquivo `project.godot` dentro. Todo o resto (cenas, scripts, assets) são arquivos normais dessa pasta
- Clicar em **`+ Criar`**
- Colocar o **nome do projeto** (ele já atualiza o `Caminho do Projeto` automaticamente)
	- Podemos também mudar a pasta se quisermos indo em `Navegar`
	- Por padrão já vem selecionado pra ele mesmo criar a pasta
- Definir o **`Renderizador`**. Nesse momento não precisa preocupar pro seu primeiro projeto, mas para projetos maiores, essa vai ser uma decisão bem importante na criação do projeto (pois é **difícil trocar depois**). Abaixo deixei uma explicação rápida para entender a diferença) ->
	- **Avançado+**: permite muito **mais complexidade no desenvolvimento** (até 3D complexo) mas apenas para plataformas de **desktop** (melhor escolha pra 3D com iluminação mas não exporta para web)
	- **Mobile**: Desktop + **mobile** mas é **menos escalável para cenas complexas / 3D**
	- **Compatibilidade**: também roda **web** porém com menos recursos, tem renderização bem mais rápida de cenas simples. Usa renderizador **OpenGL 3**
	 ![Renderizador.png](../imagens/GODOT/Renderizador.png)

A própria Godot faz todo o trabalho pra exportar pra qualquer plataforma que seja (Windows, Linux, Mac, iOS, etc)

- Então basicamente para criar um novo projeto é só seguir os passos abaixo:  ![CriandoNovoProjeto.png](../imagens/GODOT/CriandoNovoProjeto.png)
## O editor da GODOT
- Ao criar, basicamente teremos algumas **áreas importantes**:
	Ver também: https://docs.godotengine.org/pt-br/4.x/getting_started/introduction/first_look_at_the_editor.html#first-look-at-godot-s-editor
![EditorGodot.png](../imagens/GODOT/EditorGodot.png)
### Botões de troca da área de trabalho
Podemos ver **as 5 telas principais da GODOT**:
- **2D**: será usada para **todos os tipos de jogos** (é onde montamos a interface (UI))
- **3D**: é possível trabalhar com malhas (meshes), luzes e criação de leveis para jogos 3D
- **Script**: é um editor de código completo com depurador, preenchimento automático avançado e referência de código integrada.
- **Jogo**: é onde o projeto (seu jogo) vai aparecer quando ele for executado. 
	- Lembre-se que todas **as alterações aqui não ficam salvas** quando o jogo parar de rodar!
- **Biblioteca de recursos**: é a biblioteca de recursos open source como assets, scripts, etc
### Cenas abertas
Todas as cenas abertas (em azul escuro) são exibidas como abas. Para adicionar uma nova cena basta clicar no botão de **+** ao lado!

![novaCena.png](../imagens/GODOT/novaCena.png)
Na extrema direita dessa aba é possível mudar para o modo sem distrações (oculta as abas da interface)
### Toolbar
No topo da viewport temos a barra de ferramentas / toolbar (ambos em laranja) com as ferramentas para mover, redimensionar, travar a cena, etc (essa barra muda de acordo com o contexto e nó)

### Painel de arquivos
- Para criar uma nova pasta para os arquivos basta clicar com o botão direito do mouse e "Nova Pasta"
### Inspetor
É onde vamos **ajustar as propriedades do nó** como posição, imagem, textura, material, etc
- Precisamos **clicar no nó** para que o inspetor desse nó apareça
### Botão de teste de execução
Podemos usar para testar como está ficando nosso jogo
- ![Brackeys_Jogo1_img3.png](../imagens/GODOT/Brackeys_Jogo1_img3.png) (Executar Projeto (F5)): vai rodar o nosso jogo
	- Na primeira vez pode falar que a cena principal não foi definida, nesse caso escolha "**Selecionar Atual**"
		- Precisamos falar pra GODOT qual cena executar
		- Depois podemos alterar nas configurações do projeto
	- Pra **parar** podemos **fechar a janela** que abriu ou apertar no botão de **Stop**
- F6 (Executar cena atual): testa a cena aberta
### Painel inferior
Por padrão ele fica minimizado
- É onde vai estar o depurador, o painel de animação, etc
### Documentação
É possível acessar a documentação da Godot clicando em "Ajuda" no menu principal, pressionando F1 (ou Fn+F1), clicando com o Ctrl segurado no nome de uma classe, função, ou em variáveis embutidas no editor de código, etc
## Criando scripts
A maioria das ações em GODOT serão determinadas através de **scripts** e pra isso, após termos qualquer nó na cena, vamos criar um script das seguintes formas:
- **Selecionando o nó (vermelho)** e **clicando no ícone de criar script na parte superior do painel de cena (em rosa)** 
- Clicando com o **botão direito no nó (vermelho)** e selecionar "**Adicionar Script...**"
![scripts.png](../imagens/GODOT/scripts.png)

Dependendo do nó o script pode ter alguns **modelos** que já **possuem algumas dinâmicas básicas**. Para ativá-lo é só **selecionar o checkbox** e abaixo vai descrever o que virá nesse modelo (em rosa)
![scriptModelos.png](../imagens/GODOT/scriptModelos.png)

Após criar o script ele ficará na frente do nó e podemos clicar para abri-lo na tela de script:
![editarScript.png](../imagens/GODOT/editarScript.png)