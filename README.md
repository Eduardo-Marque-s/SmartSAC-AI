# 🤖 SmartSAC AI: Agente de Atendimento WhatsApp Humanizado com Llama 3.3

E se o suporte da sua empresa fosse controlado por uma IA ultraveloz, capaz de lembrar de conversas anteriores, fazer contas, pesquisar informações em tempo real e ainda salvar os dados do cliente em uma planilha? 

Este projeto transforma o atendimento ao cliente no WhatsApp em uma experiência fluida, inteligente e 100% automatizada utilizando o **n8n** e o modelo **Llama 3.3 (70B)** via Groq.

## 🛠️ O que o projeto faz
* **🛡️ Filtro Anti-Spam & Grupos:** O fluxo ignora automaticamente mensagens vindas de grupos, newsletters, transmissões ou outras APIs, garantindo que a IA só gaste processamento com clientes reais (conversas privadas).
* **📊 Captura Automática de Leads (CRM):** Assim que um cliente envia uma mensagem, o sistema extrai o nome e o WhatsApp dele e atualiza instantaneamente uma planilha no Google Sheets, criando um banco de dados de contatos.
* **🧠 Core de IA Ultraveloz:** Utiliza o modelo de linguagem `llama-3.3-70b-versatile` através da infraestrutura da Groq, garantindo respostas em milissegundos com um tom humanizado, empático e focado na resolução de problemas.
* **🔄 Memória de Contexto por Usuário:** Graças ao nó de memória do LangChain indexado pelo número de telefone, a IA não "esquece" o que o cliente disse na mensagem anterior, permitindo uma conversa natural e contínua.
* **🧮 Ferramentas Avançadas (*Tools*):** Se o cliente pedir para calcular um valor ou quiser saber uma informação pública, a IA tem acesso direto a uma **Calculadora** e à **Wikipedia** para responder com precisão técnica.
* **📲 Integração com WhatsApp:** Utiliza a API da Z-API para receber os gatilhos de mensagens (*Webhooks*) e devolver as respostas geradas pela IA diretamente no chat do cliente.

## 🗺️ Visual do Workflow (n8n)
<img src="SmartSAC AI.png" width="100%">

## 🚀 Tecnologias Utilizadas
* **n8n** (Orquestração e lógica do fluxo)
* **Groq / Llama 3.3** via Avançado de IA do n8n (Processamento de Linguagem Natural)
* **LangChain Nodes** (Agent, Buffer Window Memory, Calculator e Wikipedia Tools)
* **Z-API** (Gateway de integração com o WhatsApp)
* **Google Sheets** (Banco de dados e registro de leads)

## 🔧 Como usar
1. Baixe o arquivo `.json` deste repositório.
2. No seu painel do n8n, crie um novo workflow, clique nos três pontinhos no canto superior direito e selecione **Import from File**.
3. Configure suas credenciais nas ferramentas utilizadas:
   * **Z-API:** Configure a URL do Webhook no painel da Z-API apontando para o nó de gatilho do n8n.
   * **Google Sheets:** Conecte sua conta Google via OAuth2.
   * **Groq API:** Insira sua chave de API gerada no console da Groq.
4. Ative o workflow (*Active*) e teste enviando uma mensagem para o número conectado!
