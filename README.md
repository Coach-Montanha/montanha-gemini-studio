# Montanha Gemini Studio

Assistente de IA com visual estilo Google Gemini: múltiplos chats com contexto isolado, geração de imagens, leitura de PDFs, voz neural em pt-BR (MP3) e despacho multi-motor (Gemini, Groq, DeepSeek, OpenRouter).

> **Estado da documentação: parcialmente verificado.** O que está abaixo foi confirmado lendo `server.py`, `iniciar.bat`, `requirements.txt`, `vercel.json` e `api/index.py` — mas o setup **não foi executado/testado** nesta revisão. Se algum passo falhar, corrija este README junto com o fix.

## Como funciona

- **Servidor local:** `server.py` (Python, só biblioteca padrão + `pypdf`/`reportlab`/`edge-tts`), `ThreadingHTTPServer`, frontend estático em `public/`, dados locais em `storage/` (chats e preferências em JSON).
- **Chaves de API:** as chaves **não** ficam no código de configuração — vêm de variáveis de ambiente no servidor **ou** de cabeçalhos HTTP por requisição (`X-Gemini-Key`, `X-Groq-Key`, `X-OpenRouter-Key`) **ou** do corpo da requisição. Nunca commite chaves.
- **Vercel:** `api/index.py` é a função serverless (mesma lógica, sem dependências C) e `vercel.json` reescreve `/api/*` para ela e o resto para `public/`. Deploy na Vercel **não verificado em execução**.
- **Android:** `android_app/` (Gradle) e APKs prontos em `releases/`. Build do APK **não verificado**.

## Como rodar (local, Windows)

```bat
iniciar.bat
```

O script sobe `server.py` (se ainda não estiver rodando) e abre `http://localhost:4192` no Edge em modo app. Porta padrão **4192**, trocável com argumento:

```bash
python server.py          # porta 4192
python server.py 8080     # outra porta
```

## Pré-requisitos

- Python 3 (versão exata **não verificada**) + dependências:

```bash
pip install -r requirements.txt
```

`requirements.txt` (confirmado): `pypdf>=3.0.0`, `reportlab>=3.6.0`, `edge-tts>=6.1.0`.

## Variáveis de ambiente

Copie `.env.example` para `.env` e preencha. Nomes confirmados em `server.py`:

| Variável | Uso |
|---|---|
| `GEMINI_API_KEY` | Chave do Google Gemini (motor padrão; modelo citado no README anterior: `gemini-flash-lite-latest` — **não verificado** no código lido) |
| `GROQ_API_KEY` | Motor Groq |
| `OPENROUTER_API_KEY` | Motor OpenRouter |
| `DEEPSEEK_API_KEY` | Motor DeepSeek (citado nas preferências do servidor — **não verificado** como variável de ambiente) |
| `SUPABASE_URL` | URL do projeto Supabase |
| `SUPABASE_ANON_KEY` / `SUPABASE_PUBLISHABLE_KEY` | Chave anônima/publicável do Supabase |
| `SUPABASE_SERVICE_ROLE_KEY` | Chave service_role — **só no servidor, nunca no cliente e nunca commitada** |

Sem nenhuma chave configurada, o servidor responde que nenhuma chave foi configurada e pede para definir uma em Configuração.

## Estrutura

```
├── server.py            # servidor local (porta 4192) + toda a lógica de chat/motores
├── api/index.py         # função serverless p/ Vercel
├── public/              # frontend estático (index.html, manifest, sw.js, ícones)
├── android_app/         # app Android (Gradle)
├── releases/            # APKs prontos (v1.0.7–v1.0.9)
├── requirements.txt     # pypdf, reportlab, edge-tts
├── iniciar.bat          # sobe o servidor e abre o Edge em modo app
└── vercel.json          # rewrites p/ Vercel
```

## O que falta verificar

- [ ] Rodar `python server.py` e confirmar que abre em `http://localhost:4192`.
- [ ] Confirmar o modelo Gemini padrão e a geração de imagens (o README anterior citava Flux/Turbo 1024x1024 — não confirmado no trecho lido).
- [ ] Testar o deploy Vercel e o build do APK Android.
- [ ] Confirmar a versão mínima do Python.

## Licença

**Não verificado / ausente:** este repositório não tem arquivo LICENSE. Não foi criada nenhuma licença neste PR — o mantenedor precisa escolher uma antes de publicar o uso por terceiros.
