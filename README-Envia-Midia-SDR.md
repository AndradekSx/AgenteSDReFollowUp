# Envia Imagem e Vídeos — SDR | n8n Sub-Workflow

Sub-workflow n8n acionado pelo **Agente SDR** quando um lead solicita ver uma demonstração em imagem ou vídeo durante a conversa no WhatsApp.

> **Nota:** Todos os valores sensíveis (URLs, API keys, IDs de planilha) foram substituídos por placeholders. Configure com suas próprias credenciais antes de importar.

---

## Visão Geral

Este workflow é chamado como **ferramenta pelo Agente SDR** via `toolWorkflow`. Recebe os parâmetros necessários, busca a mídia correta no Google Drive e a envia ao lead via Evolution API.

---

## Fluxo

```
When Executed by Another Workflow
         │
         ▼
      Variaveis
         │
         ▼
    Switch (Imagem / Video)
     │               │
     ▼               ▼
BuscaProcedimento  BuscaProcedimento
   Imagem             Video
(Google Sheets)   (Google Sheets)
     │               │
     ▼               ▼
ProcuraDiretorio  ProcuraDiretorio
     2                1
 (Google Drive)   (Google Drive)
     │               │
     ▼               ▼
  Download2        Download1
     │               │
     ▼               ▼
Convert2Base      Convert2Base
  Imagem            Video
     │               │
     ▼               ▼
 EnviaImagem      EnviaVideo
(Evolution API)  (Evolution API)
```

---

## Detalhamento dos Nós

| Nó | Descrição |
|---|---|
| `When Executed by Another Workflow` | Recebe `apiKey`, `instance`, `number` e `Imagem_video` do agente principal |
| `Variaveis` | Organiza os parâmetros recebidos |
| `Switch` | Roteia para o fluxo de **Imagem** ou **Video** conforme escolha do lead |
| `BuscaProcedimentoImagem / Video` | Consulta planilha Google Sheets para obter o ID da pasta no Drive |
| `ProcuraDiretorio1 / 2` | Localiza o arquivo no Google Drive pelo ID da pasta |
| `Download1 / 2` | Baixa o arquivo (`.jpg` ou `.mp4`) do Google Drive |
| `Convert2BaseImagem / Video` | Converte o binário para base64 |
| `EnviaImagem / EnviaVideo` | Envia a mídia via Evolution API (`/message/sendMedia`) |

---

## Parâmetros de Entrada

Enviados pelo Agente SDR ao acionar este sub-workflow:

| Parâmetro | Descrição |
|---|---|
| `apiKey` | API Key da Evolution API |
| `instance` | Nome da instância WhatsApp |
| `number` | Número do lead (destinatário) |
| `Imagem_video` | `"Imagem"` ou `"Video"` |

---

## Estrutura da Planilha Google Sheets

A planilha de controle de mídias deve ter o seguinte formato:

| Nome | Id Pasta imagem | Id Pasta video |
|---|---|---|
| Imagem | `<ID_PASTA_DRIVE>` | |
| Video | | `<ID_PASTA_DRIVE>` |

- A coluna **Nome** é usada para filtrar o registro correto
- As colunas de ID apontam para pastas no Google Drive que contêm o arquivo a ser enviado

---

## Integrações

| Serviço | Uso |
|---|---|
| **Evolution API** | Envio da mídia via WhatsApp |
| **Google Sheets** | Lookup do ID da pasta no Drive |
| **Google Drive** | Download do arquivo de mídia |

---

## Como Configurar

1. Importe o workflow no n8n
2. Configure as credenciais: Evolution API, Google Drive OAuth2, Google Sheets OAuth2
3. Substitua os placeholders:
   - `evolution.SUA_EMPRESA.com.br` → URL do seu servidor Evolution
   - `SEU_ID_PLANILHA_GOOGLE` → ID da planilha Google Sheets com os IDs das mídias
4. Popule a planilha com as linhas `Imagem` e `Video` apontando para as pastas corretas no Drive
5. **Não ative este workflow diretamente** — ele é acionado pelo Agente SDR
