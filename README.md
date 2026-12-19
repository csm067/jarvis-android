# JARVIS Android v1.2 — Memória privada na nuvem

PWA com Gemini, reconhecimento de voz, login por e-mail no Supabase e memórias sincronizadas na nuvem.

## Publicação
Substitua no repositório GitHub os arquivos `index.html`, `sw.js`, `manifest.webmanifest` e `README.md`. Mantenha GitHub Pages na branch `main`, pasta `/ (root)`.

## Login e memória
- O projeto usa Supabase Auth com login por e-mail e senha.
- Não há botão de cadastro no site. O usuário deve ser criado no painel Supabase.
- Memórias são armazenadas em `public.jarvis_memories`, protegidas por RLS e associadas ao ID do usuário autenticado.
- Memórias locais antigas (`jarvis_memories_v1`) são importadas automaticamente após o primeiro login, sem apagar a cópia local.
- O histórico de conversa continua local neste aparelho.
- Diga “Lembre-se de que ...” para salvar e “Esqueça ...” para excluir memórias correspondentes.

## Configuração Supabase
A URL e a publishable key do projeto estão configuradas no `index.html`. A publishable key é destinada ao cliente; a segurança depende das políticas RLS. Nunca inclua chaves `sb_secret_` ou `service_role` no frontend.

No Supabase, mantenha desativado o cadastro público e confirme que o usuário autorizado foi criado em Authentication → Users.

## Segurança importante
A chave Gemini continua sendo inserida e armazenada no navegador, portanto esta versão deve ser tratada como protótipo privado, não como serviço público de produção. Para distribuição segura, migre chamadas Gemini para uma função server-side e guarde a chave como segredo no servidor. Não compartilhe a chave Gemini.
