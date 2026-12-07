# AGENTS.md — montanha-gemini-studio

## Projeto

Assistente de IA estilo Gemini: servidor Python monolítico (`server.py`, ~1500 linhas) + frontend estático em `public/` + função serverless `api/index.py` (Vercel) + app Android em `android_app/`.

## Rodar

```bash
python server.py          # porta 4192 (padrão); python server.py <porta> para trocar
pip install -r requirements.txt   # pypdf, reportlab, edge-tts
```

No Windows, `iniciar.bat` sobe o servidor e abre `http://localhost:4192` no Edge em modo app.

## Regras

- **Nunca commitar chaves de API.** Chaves vêm de variáveis de ambiente (`GEMINI_API_KEY`, `GROQ_API_KEY`, `OPENROUTER_API_KEY`, `DEEPSEEK_API_KEY`) ou de cabeçalhos HTTP por requisição (`X-Gemini-Key`, `X-Groq-Key`, `X-OpenRouter-Key`). Ver `.env.example`.
- **`SUPABASE_SERVICE_ROLE_KEY` só no servidor**, nunca no cliente e nunca em arquivo commitado.
- `server.py` usa só biblioteca padrão além de `pypdf`/`reportlab`/`edge-tts` — não adicione dependências com compilação C (a função Vercel `api/index.py` é Python puro por desenho).
- Dados locais ficam em `storage/` (chats e preferências em JSON) — não commite o conteúdo de `storage/`.
- Não reescreva o monolito `server.py` num único PR: mudanças devem ser fatiadas e testadas com o servidor rodando na porta 4192.

## Não verificado

- Modelo Gemini padrão, geração de imagens, deploy Vercel e build do APK não foram testados nesta revisão — ver "O que falta verificar" no README.
