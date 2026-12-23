<div align="center">

# 💸 Bot de Gastos

**Mande a foto do comprovante no Telegram. O resto é com o bot.**

![Python](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white)
![Telegram](https://img.shields.io/badge/Telegram-Bot-26A5E4?logo=telegram&logoColor=white)
![Gemini](https://img.shields.io/badge/Google-Gemini-8E75B2?logo=googlegemini&logoColor=white)
![Sheets](https://img.shields.io/badge/Google-Sheets-34A853?logo=googlesheets&logoColor=white)
![Render](https://img.shields.io/badge/Deploy-Render-000000?logo=render&logoColor=white)

[Funcionalidades](#-funcionalidades) • [Como funciona](#-como-funciona) • [Configuração](#%EF%B8%8F-configuração) • [Deploy](#-publicar-no-render) • [Segurança](#-segurança-e-privacidade)

</div>

---

Bot do Telegram que lê comprovantes de pagamento (foto, imagem ou PDF) com o Gemini e registra os gastos em uma planilha do Google Sheets.

## ✨ Funcionalidades

| | |
|---|---|
| 📸 **Leitura automática** | Extrai data, estabelecimento, categoria e valor |
| 📊 **Google Sheets** | Cada gasto vira uma linha na planilha |
| 🔁 **Sem repetição** | O mesmo arquivo do Telegram não entra duas vezes |
| 🔒 **Acesso restrito** | Atende apenas o grupo autorizado |

### 💬 Comandos

| Comando | O que faz |
|---|---|
| `/resumo` | Total do mês atual por categoria |
| `/excel` | Envia o histórico em `.xlsx` |
| `/id` | Mostra o ID do chat |

**Categorias:** 🍽️ Alimentação · 🚗 Transporte · 🏠 Moradia · 🧾 Contas · 🎉 Lazer · 📦 Outros

## 🔄 Como funciona

```mermaid
flowchart LR
    A[📱 Comprovante<br>no grupo] --> B[🤖 Bot]
    B --> C[🧠 Gemini<br>lê os dados]
    C --> D[✅ Validação]
    D --> E[(📊 Google Sheets)]
    E --> F[💬 Confirmação]
```

## 🧰 Tecnologias

Python 3.13, python-telegram-bot, Google Gemini API, gspread e openpyxl.

## ⚙️ Configuração

### 1. Telegram

Crie o bot no [@BotFather](https://t.me/BotFather) com `/newbot`. Depois use `/setprivacy` e escolha **Disable**, para o bot receber as fotos do grupo. Só então adicione-o ao grupo.

### 2. Gemini

Crie uma chave em [Google AI Studio](https://aistudio.google.com/apikey).

### 3. Google Sheets

1. No [Google Cloud Console](https://console.cloud.google.com), ative a **Google Sheets API**.
2. Crie uma conta de serviço e baixe a chave JSON.
3. Crie uma planilha e compartilhe como **Editor** com o e-mail `client_email` do JSON.
4. Copie o ID da planilha (trecho da URL entre `/d/` e `/edit`).

O bot usa a primeira aba e cria o cabeçalho automaticamente.

## 🔑 Variáveis de ambiente

| Variável | Obrigatória | Descrição |
|---|---|---|
| `TELEGRAM_TOKEN` | Sim | Token do BotFather |
| `GEMINI_API_KEY` | Sim | Chave da API do Gemini |
| `SPREADSHEET_ID` | Sim | ID da planilha |
| `GRUPO_PERMITIDO_ID` | Para usar o bot | ID do grupo, obtido com `/id` |
| `GOOGLE_CREDENTIALS_JSON` | Não | Conteúdo do JSON. Sem ela, o bot lê `credenciais.json` |
| `GEMINI_MODEL` | Não | Padrão: `gemini-3.5-flash-lite` |

## 💻 Executar localmente

Coloque o `credenciais.json` na pasta do projeto, defina as variáveis de ambiente e rode:

```bash
pip install -r requirements.txt
python bot_gastos.py
```

Não execute duas cópias com o mesmo token ao mesmo tempo.

## 🚀 Publicar no Render

1. Crie um **Web Service** ligado a este repositório.
2. **Build Command:** `pip install -r requirements.txt`
3. **Start Command:** `python bot_gastos.py`
4. Cadastre as variáveis de ambiente e `PYTHON_VERSION=3.13.5`.
5. Em **Secret Files**, adicione `credenciais.json` com o conteúdo da chave.
6. Envie `/id` no grupo, cadastre `GRUPO_PERMITIDO_ID` e faça um novo deploy.

No plano gratuito, o serviço é suspenso após 15 minutos sem tráfego de entrada. Para evitar, monitore a URL a cada 5 minutos com o [UptimeRobot](https://uptimerobot.com).

## 🔐 Segurança e privacidade

- Nunca envie `credenciais.json`, tokens ou chaves para o repositório.
- Comprovantes podem conter dados pessoais. No plano gratuito do Gemini, o Google pode usar o conteúdo enviado para melhorar seus produtos.
- Todos os membros do grupo podem consultar os gastos.

## ⚠️ Limitações

- A leitura é feita por IA e pode errar; confira a resposta do bot.
- Um novo print do mesmo pagamento é tratado como outro arquivo.
