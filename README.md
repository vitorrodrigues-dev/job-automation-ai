🤖 Job Automation AI
Automação inteligente que busca vagas de desenvolvimento de software, analisa o fit com meu perfil usando IA e organiza os resultados automaticamente no Google Sheets.

🎯 O que faz

Busca vagas remotas de desenvolvimento de software via RSS feed
Envia cada vaga para o Claude (Anthropic) analisar
A IA retorna: fit com a vaga, motivo, sobre adaptado, skills relevantes e gaps
Salva tudo organizado no Google Sheets automaticamente
Roda todo dia às 9h sem intervenção manual


🛠️ Stack

n8n — orquestração do fluxo
Claude API (Anthropic) — análise inteligente das vagas
Google Sheets — banco de candidaturas
Remotive RSS — fonte de vagas remotas de software


🔄 Fluxo
Schedule Trigger (9h diário)
        ↓
RSS Feed (Remotive - Software Development)
        ↓
Claude API (analisa fit + adapta currículo)
        ↓
JavaScript (formata os dados)
        ↓
Google Sheets (salva resultado)

📊 Resultado no Google Sheets
Cada vaga analisada gera uma linha com:
CampoDescriçãoTítuloNome da vagaLinkURL da vagaDataData de publicaçãoFitSIM ou NÃOAnáliseMotivo, sobre adaptado, skills e gapsStatusPreenchido manualmente após revisão

⚙️ Como usar
Pré-requisitos

Conta no n8n
Conta na Anthropic com API key
Conta Google com Google Sheets

Instalação

Importe o arquivo workflow.json no n8n
Configure as credenciais:

Anthropic API — sua chave de API
Google Sheets OAuth2 — autorize sua conta Google


Crie uma planilha no Google Sheets com as colunas: Título | Link | Data | Fit | Análise | Status
Aponte o nó do Google Sheets para sua planilha
Ative o fluxo


💡 Aprendizados
Este projeto foi meu primeiro contato prático com:

Orquestração de fluxos com n8n
Integração com Claude API
Transformação de dados com JavaScript em nós de código
Automação com cronograma
Integração com Google Sheets via OAuth2


👨‍💻 Autor
Vitor Rodrigues
Estudante de ADS na FIAP — foco em back-end, automações com IA e banco de dados.

LinkedIn
GitHub
