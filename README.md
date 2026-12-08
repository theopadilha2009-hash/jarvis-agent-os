<p align="center">
  <img src="assets/jarvis-purple-presence.png" alt="JARVIS" width="360">
</p>

<h1 align="center">JARVIS Agent OS</h1>

<p align="center">
  Um agente pessoal que roda no seu Mac: passa o seu dia, cuida da agenda e recebe comandos por voz.<br>
  Funciona com a IA que você quiser, inclusive modelos gratuitos.
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/licença-MIT-7c3aed" alt="Licença: MIT"></a>
  <img src="https://img.shields.io/badge/runtime-Python-6d28d9" alt="Runtime: Python">
  <img src="https://img.shields.io/badge/plataforma-macOS-4c1d95" alt="Plataforma: macOS">
  <img src="https://img.shields.io/badge/local--first-sim-2e1065" alt="Local-first">
</p>

<p align="center">
  <img src="assets/jarvis-demo.gif" alt="Jarvis abrindo o modo web e lendo a agenda da semana" width="340">
</p>

## O que ele faz

- **Cuida da agenda por voz.** Você diz "Jarvis, marca na agenda…" e ele cria o compromisso. Depois lê em voz alta o que vem pela frente e avisa o que está atrasado. A agenda fica no seu Supabase.
- **Passa o seu dia.** No terminal, `./jarvis daily` mostra o trabalho ativo, a tarefa principal, as decisões recentes e o próximo passo seguro.
- **Recebe comandos por voz.** Você fala, ele responde em voz alta e abre o modo web, a agenda ou um projeto.
- **Mexe em outras telas.** No vídeo, ele abre o próprio repositório no GitHub num monitor externo. Isso passa por um worker que só executa ações de uma lista permitida.
- **Guarda contexto.** Ele mantém memória de projetos, decisões e tarefas em arquivos que você consegue ler e versionar.

## Use a IA que você quiser

O Jarvis não fica preso a um modelo.

| Opção | Como funciona |
| --- | --- |
| **Gratuito (padrão)** | Usa um conjunto de modelos gratuitos do [OpenRouter](https://openrouter.ai/models). Só precisa de uma `OPENROUTER_API_KEY`, e a conta é grátis. |
| **Claude, GPT, Gemini e outros** | Defina `OPENROUTER_MODEL` (ou `OPENROUTER_MODEL_POOL`, separado por vírgula) com o modelo que preferir. Os gratuitos continuam de reserva se o seu modelo falhar. |
| **Claude Code** | Se o `claude` estiver instalado, tarefas de código vão para ele. |
| **Local, sem internet** | Com o [Ollama](https://ollama.com) rodando, ele usa o modelo local. |
| **Chave direta** | Também detecta `ANTHROPIC_API_KEY`, `OPENAI_API_KEY` e `GROQ_API_KEY`. |

Sem nenhuma IA configurada, ele avisa e segue em modo texto/local, sem fingir que fez algo.

## Segurança

- **Roda na sua máquina.** As chaves ficam em `~/Library/Application Support/JARVIS/secrets.env`, fora do repositório, e só as chaves de uma lista permitida são lidas.
- **Nada de comando livre.** O worker do Mac nunca aceita um comando de terminal arbitrário. Ele só executa ações de uma lista permitida.
- **Ação de risco pede confirmação.** Mudança em produção, credencial e operação destrutiva param e esperam você aprovar.
- **Nada de "feito" falso.** Tarefa na fila nunca aparece como concluída. Cada execução guarda a evidência do que aconteceu.
- **Integrações são opcionais.** OpenRouter, ElevenLabs, Supabase, n8n e Gmail só entram se você configurar. Sem elas, ele cai para o modo local.

## Início rápido

```bash
git clone https://github.com/theopadilha2009-hash/jarvis-agent-os.git
cd jarvis-agent-os
git switch -c meu-jarvis      # o Jarvis não opera direto na main
chmod +x ./jarvis
./jarvis first-run-check      # confere o ambiente, só lê
./jarvis daily                # o resumo do seu dia
```

Para ligar a IA, crie `~/Library/Application Support/JARVIS/secrets.env`:

```bash
OPENROUTER_API_KEY=sua-chave
# opcional: troque pelo modelo que quiser (lista em openrouter.ai/models)
# OPENROUTER_MODEL=provedor/modelo
```

Modo web local:

```bash
python3 api/index.py --port 8790 --open
```

## Comandos principais

| Comando | Para que serve |
| --- | --- |
| `./jarvis daily` | Resumo do dia |
| `./jarvis go "pedido"` | Entende o pedido e prepara a próxima ação segura |
| `./jarvis do "pedido"` | Executa pelo worker local, dentro dos limites |
| `./jarvis next` | Mostra o próximo comando seguro |
| `./jarvis health` | Diagnóstico do ambiente |
| `./jarvis capabilities` | O que está disponível e o que está bloqueado |
| `./jarvis gates` | Checagens de segurança e smoke tests |

O contrato completo de operação está em [AGENTS.md](AGENTS.md).

## Como funciona

```text
Pedido -> contexto -> checagem de segurança -> plano ou ação -> evidência -> memória
```

Peças:

- Cockpit de linha de comando (`./jarvis`)
- Workspace web com conversa, tarefas, execuções, arquivos, memória e voz (`web/`)
- Gateway HTTP (`api/`)
- Worker do Mac com ações permitidas
- Persistência opcional no Supabase (`supabase/`)

## Estrutura

- `bin/`: atalhos (`./bin/jarvis-doctor`, `./bin/jarvis-theo`…); o comando principal continua `./jarvis`
- `01_SISTEMA/`: regras, comandos, registros e lógica de decisão
- `03_MEMORIA/`: memória operacional confirmada
- `04_PROJETOS/`: status e próximos passos de cada projeto
- `05_EXECUCAO/`: missões, execuções, sessões e gates
- `11_SCRIPTS/`: runtime em Python
- `api/`: gateway HTTP
- `web/`: cockpit web
- `supabase/`: migrations de persistência

## Apoie

- [GitHub Sponsors](https://github.com/sponsors/theopadilha2009-hash)
- [Patreon](https://www.patreon.com/c/TheoPadilha)

## Autor e licença

Criado por [Theo Lorentz Padilha](https://github.com/theopadilha2009-hash).

Licença [MIT](LICENSE): use, modifique e distribua à vontade, mantendo o aviso de copyright. Referências de terceiros em [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
