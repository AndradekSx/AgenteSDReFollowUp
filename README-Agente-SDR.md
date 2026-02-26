# Agente SDR — n8n Workflow

Workflow n8n que implementa um **Agente de SDR (Sales Development Representative) automatizado via WhatsApp**, com IA conversacional, qualificação de leads, agendamento de reuniões e follow-up automático.

> **Nota:** Todos os valores sensíveis (URLs, API keys, números de telefone) foram substituídos por placeholders. Configure com suas próprias credenciais antes de importar.

---

## Visão Geral

Ao receber uma mensagem no WhatsApp, o agente:

1. Identifica o lead (novo ou já cadastrado no Supabase)
2. Processa o tipo de mídia recebida (texto, áudio ou imagem)
3. Enfileira a mensagem no PostgreSQL (anti-concorrência)
4. Envia para o Agente de IA que conduz a conversa de vendas
5. Responde via WhatsApp em texto (segmentado) ou áudio (TTS)
6. Executa follow-up automático com leads inativos a cada 30 minutos

---

## Seções do Workflow

### 1. Recepção via WhatsApp

```
Webhook → Whitelist (If1) → Variaveis
```

- **Webhook**: recebe eventos da Evolution API
- **If1**: filtra apenas números autorizados (whitelist de testes)
- **Variaveis**: organiza `NumeroWhatsLead`, `nomeLead`, `ApiKeyEVO`, `nomeIntancia`

### 2. Identificação do Lead

```
Get many rows (Supabase) → Switch
  ├── Primeiro Contato → Create a row
  └── Já cadastrado   → Salva ID
```

- Busca o lead na tabela `Leads` pelo número de WhatsApp
- Se novo: cria o registro. Se já existe: recupera o ID

### 3. Processamento de Mídia

```
SwitchAudio/Texto/Imagem →
  Áudio:  Base64 → Convert Base → Whisper (transcrição) → Variaveis Audio
  Texto:  Variaveis Texto
  Imagem: HTTP (getBase64) → Convert to File → GPT-4o (descrição) → Variaveis Imagem
```

- **Áudio**: transcreve com OpenAI Whisper
- **Texto**: extrai diretamente
- **Imagem**: descreve com GPT-4o para contexto da IA

### 4. Fila Anti-Concorrência

```
TextoGeral → Enfileirar mensagem (PG) → Esperar 6s → Buscar mensagens
           → Mensagem encavalada? → Limpar fila
```

- Salva cada mensagem na tabela `n8n_fila_mensagens`
- Aguarda 6s e verifica se chegaram mensagens mais novas
- Se a mensagem atual **não for a última da fila**, descarta — evita responder enquanto o usuário ainda está digitando

### 5. Agente de IA (DIANA — SDR)

```
todasMensagens → Agente SDR (LangChain)
  ├── LLM: GPT-4.1 Mini
  ├── Memória: PostgreSQL Chat Memory (50 msgs de contexto)
  └── Ferramentas:
       ├── MCP Google Calendar   → agenda reuniões
       ├── ConfirmaReuniao       → marca reunião no Supabase
       ├── Qualificado?          → salva qualificação (SIM/NÃO) no Supabase
       ├── EnviaMidia            → aciona sub-workflow de imagem/vídeo
       └── Refletir (Think Tool) → raciocínio interno
```

**Lógica do agente:**
- Valida o nome do lead (rejeita nomes com números/símbolos)
- Coleta: tipo de negócio, objetivo, faturamento anual e nº de colaboradores
- **Qualificado**: faturamento ≥ R$ 1.000.000 **E** ≥ 5 colaboradores
- **Não qualificado**: abaixo dos critérios
- Após qualificação positiva: oferece 2 slots de horário e agenda no Google Calendar via MCP

### 6. Envio da Resposta

```
Switch2
  ├── Texto: Parser Chain (LLM segmenta) → Loop → [15s entre msgs] → EnviaMsg (HTTP)
  └── Áudio: Formatar SSML → ElevenLabs TTS → Convert Base64 → Enviar Audio (Evolution)
```

- **Texto**: o LLM divide a resposta em partes naturais, enviadas com intervalo de 15s
- **Áudio**: formata com SSML, gera voz via ElevenLabs e envia como mensagem de voz

Após envio: atualiza `LeadsHoraMensagem.UltimaMensagem` no Supabase.

### 7. Follow-Up Automático

```
Schedule Trigger (30 min) → RetornaLeads → Loop por lead
  → Verifica: última msg > 1h + sem reunião + sem follow-up anterior
  → AI Agent (gera msg personalizada) → EnviaMsg
```

- Roda a cada 30 minutos
- Só dispara se **todas** as condições forem verdadeiras: inativo há mais de 1h, sem reunião agendada, nunca recebeu follow-up

---

## Integrações

| Serviço | Uso |
|---|---|
| **Evolution API** | Envio/recebimento WhatsApp |
| **OpenAI GPT-4.1 Mini** | Agente SDR + segmentação de mensagens |
| **OpenAI GPT-4o** | Análise de imagens |
| **OpenAI Whisper** | Transcrição de áudio |
| **ElevenLabs** | Text-to-Speech |
| **PostgreSQL** | Memória de conversa + fila de mensagens |
| **Supabase** | CRM (leads, qualificação, horários) |
| **Google Calendar (MCP)** | Agendamento de reuniões |

---

## Tabelas Necessárias

**Supabase — `Leads`**
| Campo | Tipo |
|---|---|
| `id` | int (PK) |
| `created_at` | timestamp |
| `Nome` | text |
| `Telefone` | text |
| `Qualificado?` | text (`SIM` / `NAO`) |

**Supabase — `LeadsHoraMensagem`**
| Campo | Tipo |
|---|---|
| `Telefone` | text |
| `UltimaMensagem` | timestamp |
| `ReuniaoAgendada?` | text (`SIM`) |
| `Teve_follow_up` | text (`SIM`) |
| `Horario_followUp` | timestamp |

**PostgreSQL — `n8n_fila_mensagens`**
| Campo | Tipo |
|---|---|
| `id` | serial (PK) |
| `telefone` | text |
| `mensagem` | text |
| `timestamp` | timestamptz |
| `id_mensagem` | text |

---

## Como Configurar

1. Importe o workflow no n8n
2. Configure as credenciais: Evolution API, OpenAI, ElevenLabs, PostgreSQL, Supabase, Google Calendar (MCP)
3. Substitua os placeholders no workflow:
   - `SUA_INSTANCIA` → nome da instância na Evolution API
   - `SUA_API_KEY_EVOLUTION` → API Key da Evolution
   - `evolution.SUA_EMPRESA.com.br` → URL do servidor Evolution
   - `n8n.SUA_EMPRESA.com.br` → URL do seu n8n
   - `SEU_VOICE_ID_ELEVENLABS` → ID da voz no ElevenLabs
   - `seu-servidor.com/mcp/agente-sdr/sse` → endpoint MCP do Google Calendar
4. Crie as tabelas no Supabase e PostgreSQL
5. **Ative em modo produção** (a lógica de fila não funciona em modo teste)
6. Configure o webhook da Evolution API apontando para a URL do Webhook do n8n
