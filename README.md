# JARVIS Android v1.0 — protótipo

## O que esta versão faz
- Interface mobile com visual futurista.
- Botão para falar em português (Chrome Android com suporte a SpeechRecognition).
- Resposta falada usando a síntese de voz instalada no Android.
- Conversa com Gemini API e histórico curto durante a sessão.
- Instalação como PWA pelo Chrome quando hospedado em HTTPS.

## Importante sobre custo e chave
A interface e a voz do aparelho não têm mensalidade. A API Gemini possui cotas gratuitas em alguns projetos/contas, mas a elegibilidade e os limites podem variar. Confira no Google AI Studio antes de usar.
A chave é guardada no armazenamento local deste navegador. Isto é aceitável apenas para um protótipo privado no seu próprio aparelho. Não publique o site com sua chave e não compartilhe o arquivo/navegador com outras pessoas. Para uma versão pública, a chave precisa ficar em um servidor seguro.

## Como ativar a IA
1. Acesse https://aistudio.google.com/apikey e crie uma chave de API, se sua conta tiver acesso ao nível gratuito.
2. Abra o JARVIS pelo Chrome em um endereço HTTPS.
3. Abra Configurações do sistema, cole a chave e toque em Salvar chave.
4. Toque no microfone, fale e aguarde a resposta.

Modelo configurado: `gemini-3.5-flash-lite`. Se esse identificador não estiver disponível no seu projeto, confira os modelos habilitados no AI Studio e ajuste a constante `MODEL` em `index.html`.

## Como instalar no Android
É necessário hospedar os arquivos em HTTPS (por exemplo, GitHub Pages):
1. Crie um repositório no GitHub e envie os arquivos desta pasta.
2. Em Settings > Pages, habilite a publicação da branch principal e da pasta raiz.
3. Abra o endereço publicado no Chrome do Android.
4. Menu ⋮ > Adicionar à tela inicial / Instalar app.

## Voz
A voz depende das vozes disponíveis no Android. Para instalar/alterar:
Configurações do Android > Sistema (ou Gerenciamento geral) > Idiomas e entrada > Saída de texto para fala. Os nomes dos menus variam conforme o aparelho.

## Limitações da versão 1.0
- O microfone é acionado pelo botão; não há escuta permanente.
- O reconhecimento de fala pode usar serviço online do navegador/Android.
- A IA precisa de internet.
- Ainda não executa ações reais em outros aplicativos; isso será uma etapa posterior.
- Não coloque informações sensíveis na conversa.
