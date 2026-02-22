# Chatbot de Clima no Telegram com N8N

Chatbot no Telegram que informa a temperatura atual de cidades do Brasil. O usuário envia uma mensagem no formato **Cidade,UF** (ex.: São Paulo,SP); o workflow consulta a API do OpenWeather, formata a resposta e envia uma mensagem curta e amigável no Telegram. Inclui tratamento de erros (formato inválido, cidade não encontrada) e opção de usar o Google Gemini para reescrever a mensagem.

## Requisitos

- N8N (local ou Docker)
- Conta no [OpenWeather](https://home.openweathermap.org/) (API Key gratuita)
- Bot do Telegram (token via [@BotFather](https://t.me/BotFather))

## Rodar com Docker (opcional)

O repositório inclui um `docker-compose.yml` para subir o N8N com Postgres e Redis.

1. Copie o arquivo de exemplo e preencha as variáveis:
   ```bash
   cp .env.example .env
   ```
   Edite o `.env` e defina pelo menos `OPENWEATHER_API_KEY` e `TELEGRAM_BOT_TOKEN`. As credenciais do Telegram também precisam ser configuradas no N8N após o primeiro acesso.

2. Suba os containers:
   ```bash
   docker compose up -d
   ```

3. Acesse o N8N em **http://localhost:5678**. Importe o workflow `workflow-chatbot-telegram.json` e configure as credenciais na interface.

Se for expor o N8N na internet (webhooks/Telegram), preencha no `.env`: `NGROK_AUTHTOKEN`, `NGROK_DOMAIN` e `WEBHOOK_URL`. Consulte o [ngrok](https://ngrok.com/) para obter o domínio e o token.

## Variáveis de ambiente

Configure no N8N (ou no `.env` do Docker) as variáveis abaixo. **Não coloque tokens ou chaves no repositório.**

| Variável | Obrigatória | Descrição |
|----------|-------------|-----------|
| `OPENWEATHER_API_KEY` | Sim | API Key da OpenWeather (obtida em https://home.openweathermap.org/api_keys) |
| `TELEGRAM_BOT_TOKEN` | Sim* | Token do bot do Telegram (obtido com @BotFather). No N8N costuma ser configurado nas **Credenciais** do nó Telegram. |
| `USE_GEMINI` | Não | Se definida como `"true"`, o workflow usa o Google Gemini para reescrever a mensagem de temperatura. Caso contrário, envia a mensagem determinística (fallback). |
| `NGROK_AUTHTOKEN` | Não** | Token do ngrok (apenas se usar o serviço ngrok no Docker para expor o N8N). |
| `NGROK_DOMAIN` | Não** | Domínio ngrok (ex.: `seu-app.ngrok-free.dev`). |
| `WEBHOOK_URL` | Não** | URL pública do N8N (ex.: `https://seu-dominio.ngrok-free.dev`) para webhooks. |

\* O token do Telegram é configurado nas credenciais do nó "Telegram" no N8N; a variável `TELEGRAM_BOT_TOKEN` pode ser usada ao criar a credencial, dependendo da sua instalação.

\** Necessárias apenas se for usar o docker-compose com o serviço ngrok para expor o N8N na internet.

## Passos para importar o workflow no N8N

1. Abra o N8N (interface web).
2. No menu, use **Workflows** → **Import from File** (ou **Import** / **Import from File**, conforme sua versão).
3. Selecione o arquivo **workflow-chatbot-telegram.json** deste repositório.
4. Confirme que o workflow foi importado e que os nós aparecem no canvas.

## Como configurar as credenciais

### OpenWeather (API Key)

- O workflow usa a variável de ambiente **OPENWEATHER_API_KEY** no nó **HTTP Request**.
- No N8N: **Settings** → **Variables** (ou **Environment**) e adicione `OPENWEATHER_API_KEY` com a sua chave.
- Se usar Docker, defina no `docker-compose` ou no `.env`:  
  `OPENWEATHER_API_KEY=sua_chave_aqui`

### Telegram (Bot Token)

- No N8N, abra qualquer nó que use Telegram (ex.: **Telegram Trigger** ou **Telegram - Send Message**).
- Em **Credential to connect with**, crie ou edite uma credencial do tipo **Telegram API**.
- Cole o **token** fornecido pelo BotFather (não suba esse token no repositório).

### Google Gemini (opcional)

- Para usar a reescrita com Gemini, defina a variável **USE_GEMINI** como `"true"`.
- No N8N, crie uma credencial **Google Gemini(PaLM) API** e associe ao nó **Google Gemini Chat Model** (dentro do fluxo do **Basic LLM Chain**).
- Não inclua a chave da API do Gemini no repositório; documente apenas no README que é necessária para ativar o Gemini.

## Onde está o Gemini no workflow

- O nó **IF - Usar Gemini?** verifica se `USE_GEMINI === "true"`.
- Se **sim**, o fluxo segue para o **Basic LLM Chain**, que usa o **Google Gemini Chat Model** e o **Structured Output Parser** (saída no formato `{"ok": true, "message": "..."}`).
- Se **não**, o fluxo envia a mensagem determinística (fallback) gerada no nó **Set - Mensagem sucesso**, garantindo que o chatbot funcione sem credenciais do Gemini.

## Como executar o chatbot

1. Ative o workflow no N8N (toggle **Active**).
2. No Telegram, envie uma mensagem ao seu bot no formato **Cidade,UF**, por exemplo:
   - `São Paulo, SP`
   - `Belo Horizonte, MG`
   - `Itapema, SC`
3. **Resposta esperada (sucesso):** uma mensagem no formato:  
   **🌤 A temperatura em [Cidade] é de [X]°C.**
4. **Teste de erro:** envie uma cidade inexistente ou em formato inválido (ex.: `xyz, XX` ou só `São Paulo`).  
   **Resposta esperada:**  
   **❌ Cidade não encontrada. Use o formato Cidade,UF (ex.: São Paulo,SP).**  
   ou **❌ Formato inválido. Use Cidade,UF (ex.: São Paulo,SP).**
