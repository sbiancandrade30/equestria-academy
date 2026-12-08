# Equestria Academy

Aplicativo web educacional de matemática para GitHub Pages. O projeto é estático: não precisa de servidor próprio, banco de dados ou chave de API.

## Publicar no GitHub Pages

1. Crie um repositório público e envie `index.html` e a pasta `assets`.
2. Em **Settings → Pages**, selecione a branch principal e a pasta `/ (root)`.
3. Abra a URL gerada pelo GitHub Pages.

## Arquivos

- `index.html`: aplicação, conteúdo matemático, diagnóstico, plano, exercícios, simulados, flashcards, impressão e armazenamento local.
- `assets/theme.css`: identidade visual responsiva.
- `assets/ponyville.png`, `assets/twilight-castle.png`, `assets/academy-reference.png`: referências visuais locais fornecidas para este projeto.

## Privacidade e funcionamento

O perfil, avatar, foto escolhida e progresso são guardados apenas no `localStorage` do navegador. Não há envio automático de dados.

O aplicativo inclui leitura opcional com `speechSynthesis` do navegador e busca/incorporação opcional de vídeos do YouTube. Essas duas partes dependem do navegador e da disponibilidade do conteúdo externo.

## Validação realizada

Foi testado em navegador Chromium local: carregamento, cadastro, personalização do pônei, transição para o diagnóstico e ausência de erros/avisos no console.

## Limitações conhecidas

- As ilustrações de personagens usadas nos cartões ainda são SVGs estilizados da base original; as imagens locais são usadas como cenários/referências visuais.
- O PWA/offline completo (manifesto e service worker) não foi ativado nesta versão.
- A narração usa a voz disponível no sistema, não uma voz de personagem.
- A confirmação de data exata da prova e o recálculo avançado por atraso ainda podem ser ampliados em uma próxima versão; o plano atual usa dias e minutos informados no cadastro e o resultado do diagnóstico.
