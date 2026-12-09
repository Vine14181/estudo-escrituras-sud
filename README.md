# 📖 Estudo das Escrituras (quiz com IA)

Quiz web de perguntas e respostas sobre o evangelho de A Igreja de Jesus Cristo
dos Santos dos Últimos Dias. A inteligência artificial gera perguntas de nível
acessível e corrige a resposta do usuário, indicando se está correta, parcial ou
incorreta. Pensado para uma dinâmica em grupo (ex.: crianças).

## Funcionalidades

- Perguntas geradas por IA, sem repetir as últimas feitas.
- Correção automática com feedback (certo / parcial / incorreto).
- Resposta por **voz** (ditado via Web Speech API) além de texto.
- Placar de perguntas e acertos, persistido no navegador.
- Botão para reiniciar o placar (nova rodada / próximo participante).
- **Backup automático de provedor**: usa o Google Gemini e, se ele falhar
  (cota, erro, indisponibilidade), cai para a Groq de forma transparente.
- Interface responsiva (funciona bem no celular).

## Tecnologias

- HTML, CSS e JavaScript puro (sem framework, sem build).
- APIs de IA: Google Gemini e Groq (chamadas direto do navegador).
- Web Speech API para o reconhecimento de voz.
- `localStorage` para placar, histórico e chaves.

## Requisitos

- Um navegador moderno. O Google Chrome e o Microsoft Edge são os
  recomendados, porque o reconhecimento de voz depende deles.
- Uma chave de API gratuita do Google Gemini (obrigatória).
- Opcionalmente, uma chave da Groq (usada como backup).

## Como rodar

1. Abra o arquivo `index.html` no navegador (ou sirva a pasta com qualquer
   servidor estático).
2. Na primeira vez, o app pede a chave de API. Gere a sua:
   - **Gemini** (obrigatória): https://aistudio.google.com/apikey
   - **Groq** (opcional, backup): https://console.groq.com/keys
3. Cole a chave e clique em **Salvar e começar**.

> A chave é armazenada apenas no seu próprio navegador (`localStorage`) e enviada
> somente para as APIs oficiais do provedor. Nenhuma chave acompanha este
> repositório.

## Licença

Projeto pessoal publicado para avaliação/portfólio. **Não licenciado para uso,
cópia ou redistribuição. Todos os direitos reservados.**
