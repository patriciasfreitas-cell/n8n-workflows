# Automações com n8n

Portfólio de fluxos de automação que criei no **n8n**, rodando em um container **Docker** na **Oracle Cloud**, com integração de **IA**.

## Fluxos

| Fluxo | Descrição | Tecnologias |
|---|---|---|
| [Telegram AI Bot com Gemini](workflows/telegram-ai-bot-gemini.json) | Chatbot no Telegram: recebe a mensagem, um agente de IA consulta a Wikipedia quando precisa de fatos, gera a resposta com o Google Gemini e devolve no mesmo chat. | n8n, Telegram Bot API, AI Agent (LangChain), Google Gemini, Wikipedia, Docker, Oracle Cloud |

## Telegram AI Bot com Gemini

![Fluxo Telegram AI Bot com Gemini no n8n](workflows/telegram-ai-bot-gemini.png)

```
Telegram Trigger  →  AI Agent  →  Enviar mensagem (Telegram)
                      ↑      ↑
   Google Gemini Chat Model  Wikipedia (ferramenta)
   (gemini-flash-latest)
```

- **Telegram Trigger** — dispara a cada nova mensagem enviada ao bot.
- **AI Agent** — usa o texto recebido como prompt e segue uma *System Message* com regras: responder em português, ser preciso, consultar a Wikipedia para fatos e dizer que não sabe em vez de inventar.
- **Google Gemini Chat Model** — modelo de linguagem (Gemini Flash, versão mais recente) com temperatura 0.3 para respostas mais precisas.
- **Wikipedia** — ferramenta que o agente usa para conferir informações sobre pessoas, lugares, história e ciência.
- **Send a text message** — responde no mesmo chat (`chat.id` da mensagem original).

## Evolução do projeto

A primeira versão usava um modelo local pequeno (**Llama 3.2 3B via Ollama**) rodando na própria instância gratuita da Oracle Cloud, só com CPU. Ele alucinava com frequência e errava perguntas simples de conhecimento geral.

Para resolver, fiz três mudanças:

1. Troquei o modelo pelo **Google Gemini** (via API), muito mais capaz e ainda dentro da camada gratuita.
2. Adicionei a ferramenta **Wikipedia** para o agente checar fatos antes de responder.
3. Escrevi uma **System Message** com regras contra alucinação e baixei a **temperatura** para 0.3.

Resultado: respostas corretas e em português, com a instância da Oracle mais leve (o n8n continua rodando nela 24h; só a geração de texto passou para a API).

## Como importar

1. No n8n, crie um novo workflow e use **⋯ → Import from File** com o arquivo `.json` desta pasta.
2. Crie suas credenciais (**Telegram API** com o token do @BotFather e **Google Gemini (PaLM) API** com uma chave gerada no [Google AI Studio](https://aistudio.google.com)) e selecione-as nos nós — os IDs no arquivo são apenas marcadores.
3. Publique/ative o workflow.

> Os arquivos não contêm tokens nem senhas: credenciais ficam somente na instância do n8n.

---
Patrícia Freitas · em transição para tecnologia · [LinkedIn](https://www.linkedin.com/in/patricia-freitas1)
