Bot de Gastos

Bot do Telegram que lê comprovantes de pagamento (foto, imagem ou PDF) com o Gemini e registra os gastos em uma planilha do Google Sheets.

Funcionalidades
Extrai data, estabelecimento, categoria e valor do comprovante
Grava cada gasto no Google Sheets
Evita registrar o mesmo arquivo do Telegram duas vezes
/resumo: total do mês atual, separado por categoria
/excel: envia o histórico em .xlsx
/id: mostra o ID do chat
Atende apenas o grupo autorizado

Categorias: Alimentação, Transporte, Moradia, Contas, Lazer e Outros.

Tecnologias

Python 3.13, python-telegram-bot, Google Gemini API, gspread e openpyxl.

Configuração
1. Telegram

Crie o bot no @BotFather com /newbot. Depois use /setprivacy e escolha Disable, para o bot receber as fotos do grupo. Só então adicione-o ao grupo.

2. Gemini

Crie uma chave em Google AI Studio.

3. Google Sheets
No Google Cloud Console, ative a Google Sheets API.
Crie uma conta de serviço e baixe a chave JSON.
Crie uma planilha e compartilhe como Editor com o e-mail client_email do JSON.
Copie o ID da planilha (trecho da URL entre /d/ e /edit).

O bot usa a primeira aba e cria o cabeçalho automaticamente.

Variáveis de ambiente
Variável	Obrigatória	Descrição
TELEGRAM_TOKEN	Sim	Token do BotFather
GEMINI_API_KEY	Sim	Chave da API do Gemini
SPREADSHEET_ID	Sim	ID da planilha
GRUPO_PERMITIDO_ID	Para usar o bot	ID do grupo, obtido com /id
GOOGLE_CREDENTIALS_JSON	Não	Conteúdo do JSON. Sem ela, o bot lê credenciais.json
GEMINI_MODEL	Não	Padrão: gemini-3.5-flash-lite
Executar localmente

Coloque o credenciais.json na pasta do projeto, defina as variáveis de ambiente e rode:

bash
pip install -r requirements.txt
python bot_gastos.py

Não execute duas cópias com o mesmo token ao mesmo tempo.

Publicar no Render
Crie um Web Service ligado a este repositório.
Build Command: pip install -r requirements.txt
Start Command: python bot_gastos.py
Cadastre as variáveis de ambiente e PYTHON_VERSION=3.13.5.
Em Secret Files, adicione credenciais.json com o conteúdo da chave.
Envie /id no grupo, cadastre GRUPO_PERMITIDO_ID e faça um novo deploy.

No plano gratuito, o serviço é suspenso após 15 minutos sem tráfego de entrada. Para evitar, monitore a URL a cada 5 minutos com o UptimeRobot.

Segurança e privacidade
Nunca envie credenciais.json, tokens ou chaves para o repositório.
Comprovantes podem conter dados pessoais. No plano gratuito do Gemini, o Google pode usar o conteúdo enviado para melhorar seus produtos.
Todos os membros do grupo podem consultar os gastos.
Limitações
A leitura é feita por IA e pode errar; confira a resposta do bot.
Um novo print do mesmo pagamento é tratado como outro arquivo.
