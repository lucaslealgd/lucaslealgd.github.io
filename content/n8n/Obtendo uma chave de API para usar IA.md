Para conseguir utilizar IA no n8n você precisa **ter acesso a um modelo**. Na maioria dos casos isso é feito com uma chave de API (com exceção do Ollama que roda local e não usa chave) então vou te explicar como conseguir criar uma conta e obter a sua **API Key**.

| Opção            | Custo                    | Cartão      | Para quem                             |
| ---------------- | ------------------------ | ----------- | ------------------------------------- |
| NVIDIA           | Gratuito, até 40 req/min | Não, só SMS | Caminho recomendado da série          |
| Ollama           | Gratuito, roda local     | Não         | Quem não quer mandar dados para fora  |
| OpenAI ou Claude | A partir de US$ 5        | Sim         | Quem quer o que as empresas mais usam |
| DeepSeek         | Pré-pago, muito barato   | Sim         | Quem vai processar volume             |

🚧🔨 Essa é uma nota em construção... em breve teremos todos os modelos.
Se tiver alguma atualização ou mudar o preço, eu atualizarei essa nota. Então sempre use ela como base.
# NVIDIA
## Gerando a chave de API
Das opções que eu testei na data de publicação dessa nota, a **NVIDIA** foi a única empresa mais conhecida que liberou **testes grátis** com o modelo **nemotron** (sem precisar de instalação local). Para acessar vá em https://build.nvidia.com/ e crie a sua conta (é meio chatinho o processo).

Feito isso, acesse esse link:
https://build.nvidia.com/nvidia/nemotron-3.5-super-vl-120b-a12b

E então clique no **seu usuário** no canto superior direito, vá em "**API Keys**" e então em "**Generate API Key**". 
![NVIDIA1.png](../imagens/n8n/NVIDIA1.png)

Selecione o nome, prazo de expiração e clique em "**Generate Key**". Em seguida copie o valor gerado e salve em um local seguro. Não será possível obter esse valor novamente.
![NVIDIA2.png](../imagens/n8n/NVIDIA2.png)
## Cadastrando no n8n
Preencha com as seguintes informações:
1. **Language Models**: OpenAI Chat Model
2. **Credential**: clique em "**Connect to OpenAI**"
	1. **API Key**: valor copiado acima
	2. **Base URL**: https://integrate.api.nvidia.com/v1
	3. Clique em "**Save**"
3. **Model**:
	1. Troque "**From list**" para "**By ID**"
	2. Coloque o valor: **nvidia/nemotron-3.5-super-vl-120b-a12b** (é o modelo do link que coloquei acima)
4. Desmarque "**Use Responses API**"