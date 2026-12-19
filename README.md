# JARVIS Android v1.1

PWA de assistente pessoal com Gemini API, reconhecimento de voz e memória local.

## Publicação
Substitua os arquivos do repositório GitHub pelos arquivos deste pacote e mantenha o GitHub Pages configurado para `main` e `/ (root)`.

## Memória
- Memórias manuais e histórico de conversa são armazenados no `localStorage` do navegador.
- Diga ou digite `Lembre-se de que ...` para salvar uma memória.
- Diga ou digite `Esqueça ...` para remover uma memória que contenha o termo informado.
- O painel Configurações permite adicionar/excluir memórias e limpar o histórico.
- Os dados permanecem apenas nesse navegador/aparelho; limpar os dados do site ou trocar de navegador pode apagá-los.

## Segurança
A chave Gemini é armazenada localmente no navegador. Não publique a chave no código, não a compartilhe e não use esta arquitetura para distribuição pública/produção. Uma versão multiusuário segura exige backend para proteger a chave.
