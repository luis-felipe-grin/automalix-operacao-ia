# Operação IA — Automalix (ZX Control Semana 1)

## O que é este projeto
Sistema de automação completo para o negócio próprio do Luis Felipe Grin (Automalix).
Inclui: WhatsApp via Evolution API, Email via Resend, Agente IA BANT (Claude/Anthropic),
dispatcher de mensagens com rate limiter, e monitor de saúde diário.

Baseado no repositório: https://github.com/zxmarketingdigital/zx-control-semana1
Usuário: Luis Felipe Grin — luisfelipegrin@gmail.com — WhatsApp: +55 19 982139314

---

## Estado atual: COMPLETO ✅

| Etapa | Status |
|---|---|
| 1. Pré-requisitos | ✅ Python 3.14, Node 24, Docker, Git |
| 2. Ambiente | ✅ config.json gerado em `~/.operacao-ia/config/` |
| 3. WhatsApp | ✅ Evolution API rodando, instância `operacao-ia`, state=open |
| 4. Email | ✅ Resend configurado, `onboarding@resend.dev`, api_key válida |
| 5. Agente IA | ✅ Claude (Anthropic), "Assistente Automalix", tom vendas, porta 8781 |
| 6. Banco contatos | ✅ SQLite criado em `~/.operacao-ia/data/contacts.db` |
| 7. Importar contatos | ⏳ Pendente — aguardando lista de números do Luis |
| 8. Dispatcher | ✅ Testado e enviando mensagens |
| 9. Monitor | ✅ Windows Task Scheduler 08:00 diário |
| 10. Teste final | ✅ Mensagens chegando no celular |

---

## Localização dos arquivos (Windows)

```
C:\Users\User\.operacao-ia\
├── config\
│   └── config.json          ← credenciais e configurações (ver seção abaixo)
├── scripts\
│   ├── agent_bant.py        ← agente IA BANT
│   ├── dispatcher.py        ← disparador de mensagens WhatsApp
│   ├── monitor.py           ← health check diário
│   ├── whatsapp_api_template.py
│   ├── rate_limiter_template.py
│   └── dispatch_log_template.py
├── data\
│   ├── contacts.db          ← banco SQLite de contatos
│   ├── rate_limiter.db      ← controle de rate limit
│   └── dispatch_log.db      ← histórico de disparos
└── logs\
    ├── status_YYYY-MM-DD.html   ← relatório HTML diário
    └── dispatch_*.json          ← logs de cada disparo
```

O repositório original clonado está em:
```
C:\Users\User\Documents\Agencia ZX\zx-control-semana1\
```

---

## config.json — estrutura e credenciais

Arquivo: `C:\Users\User\.operacao-ia\config\config.json`

```json
{
  "student_name": "Luis Felipe Grin",
  "business_name": "Automalix",
  "whatsapp_provider": "evolution",
  "agent_name": "Assistente Automalix",
  "agent_tone": "vendas",
  "agent_port": 8781,
  "student_phone": "5519982139314",
  "phase_completed": 10,
  "whatsapp_connected": true,
  "evolution": {
    "base_url": "http://localhost:8080",
    "api_key": "<ver config.json real>",
    "instance_name": "operacao-ia",
    "connection_state": "open"
  },
  "email": {
    "provider": "resend",
    "api_key": "<ver config.json real>",
    "from_email": "onboarding@resend.dev",
    "test_recipient": "luisfelipegrin@gmail.com"
  },
  "ai_provider": "anthropic",
  "ai_api_key": "<ver config.json real>"
}
```

As chaves reais estão no arquivo local — não sobrescrever sem verificar.

---

## Infraestrutura Docker (Evolution API)

A Evolution API foi instalada ANTES deste setup — não reinstalar.

```powershell
# Verificar se está rodando
docker ps --filter name=evolution

# Containers existentes
# evolution_api      → porta 8080
# evolution_postgres → banco de dados
# evolution_redis    → cache
# evolution_frontend → painel web
```

Verificar estado da instância WhatsApp:
```powershell
python -X utf8 -c "
import urllib.request, json
url = 'http://localhost:8080/instance/connectionState/operacao-ia'
req = urllib.request.Request(url, headers={'apikey': '<api_key do config.json>'})
with urllib.request.urlopen(req) as r:
    print(json.loads(r.read()))
"
```

Se `state` não for `open`, é necessário reconectar via QR code:
```powershell
python -X utf8 "C:\Users\User\Documents\Agencia ZX\zx-control-semana1\setup\connect_whatsapp.py"
```

---

## Como rodar cada componente

### Health check manual
```powershell
python -X utf8 "$HOME\.operacao-ia\scripts\monitor.py" --now
```
Saída esperada:
```
OK evolution: state=open
OK resend: api_key valida
OK agent: processo rodando
WhatsApp resumo: enviado
```

### Dispatcher — teste sem enviar
```powershell
python -X utf8 "$HOME\.operacao-ia\scripts\dispatcher.py" --message "Oi {nome}, tudo bem?" --dry-run --phones 5519982139314
```

### Dispatcher — envio real para número específico
```powershell
python -X utf8 "$HOME\.operacao-ia\scripts\dispatcher.py" --message "Oi {nome}, tudo bem?" --phones 5519982139314
```

### Dispatcher — envio para todos os contatos
```powershell
python -X utf8 "$HOME\.operacao-ia\scripts\dispatcher.py" --message "Oi {nome}, tudo bem?" --dry-run
# Remover --dry-run para enviar de verdade
```

### Agente BANT
```powershell
python -X utf8 "$HOME\.operacao-ia\scripts\agent_bant.py"
```

### Importar contatos (pendente)
```powershell
python -X utf8 "C:\Users\User\Documents\Agencia ZX\zx-control-semana1\setup\import_contacts.py"
```

---

## IMPORTANTE: sempre usar `python -X utf8`

No Windows, scripts com emoji no output falham com UnicodeEncodeError se rodar sem `-X utf8`.
Sempre usar `python -X utf8 <script>` em vez de `python <script>`.

---

## Fixes aplicados (não refazer)

### 1. `setup/connect_whatsapp.py`
- **Problema:** Usava `/tmp/` (Unix) → `FileNotFoundError` no Windows
- **Fix:** Trocado para `tempfile.gettempdir()`
- **Problema:** `open_qr_image()` não tinha branch Windows
- **Fix:** Adicionado `os.startfile()` para Windows
- **Problema:** `ensure_instance()` retornava `None` quando instância já existia
- **Fix:** Trocado para `return True`

### 2. `~/.operacao-ia/scripts/monitor.py`
- **Problema:** `check_evolution()` chamava `/health` que retorna 404 na v2.3.7
- **Fix:** Removida chamada ao `/health`, usa só `/instance/connectionState/{instance}`
- **Problema:** `check_agent_process()` usava `ps aux` (Unix)
- **Fix:** Branch Windows adicionado usando `tasklist /FI "IMAGENAME eq python.exe" /FO CSV` com decode `cp850`
- **Problema:** `check_resend()` chamava `GET /emails` que retorna 401 no plano free
- **Fix:** Trocado para `GET /domains` que retorna 200 com chave válida

### 3. Scripts em geral
- Todos executados com `python -X utf8` para evitar UnicodeEncodeError com emojis no Windows

---

## Monitor automático (Windows Task Scheduler)

Task criada: `ZXControl-Monitor-DiarioIA`
Horário: 08:00 diário
Comando: `python -X utf8 C:\Users\User\.operacao-ia\scripts\monitor.py --now`

Para verificar/recriar:
```powershell
Get-ScheduledTask -TaskName "ZXControl-Monitor-DiarioIA"
```

Para recriar se necessário:
```powershell
$action = New-ScheduledTaskAction -Execute "python" -Argument "-X utf8 `"$HOME\.operacao-ia\scripts\monitor.py`" --now"
$trigger = New-ScheduledTaskTrigger -Daily -At "08:00"
$settings = New-ScheduledTaskSettingsSet -StartWhenAvailable
Register-ScheduledTask -TaskName "ZXControl-Monitor-DiarioIA" -Action $action -Trigger $trigger -Settings $settings -Force
```

---

## Pendências

1. **Importar contatos** — quando Luis tiver lista de números (CSV ou texto), rodar `import_contacts.py`
2. **Domínio de email** — `onboarding@resend.dev` é domínio de teste do Resend; para produção configurar domínio próprio

---

## Projetos relacionados

- **Agência de IA (Influencers):** `https://github.com/luis-felipe-grin/influenceros` — empresa separada do mesmo grupo. Este sistema Automalix será oferecido como serviço para influencers (modelo SaaS/B2B). Não misturar com este projeto.
- **ContentCreator:** `C:\Users\User\Documents\Agencia de AI\ContentCreator\` — transcrição de vídeos via FAL Whisper. Projeto separado.
