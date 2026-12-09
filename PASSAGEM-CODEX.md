# Equestria Academy: passagem para o Codex

Cole este arquivo no Codex junto com `index.html` e a pasta `assets/`, e peça: "Continue o projeto a partir deste documento. Implemente os itens de 'Falta fazer' na ordem, testando no navegador (celular e computador) e me dizendo o que não foi validado."

## Regras do projeto (não quebrar)
- App de matemática estilo Duolingo, tema My Little Pony, para um estudante do 2º ano do ensino médio estudar sozinho para uma prova de 60 pontos (mínimo 20).
- Sem punição por erro: nada de vidas, perda de pontos ou perda de conquistas.
- Sem emojis na interface. Sem cronômetro obrigatório. Sem som automático.
- Não mostrar diagnósticos de saúde na interface nem em arquivos públicos. Nenhum dado pessoal em arquivos do repositório.
- Dados só no `localStorage` do navegador. Sem servidor, sem chaves, sem serviços pagos. Funciona no GitHub Pages.
- Não publicar nem alterar o repositório `sbiancandrade30/equestria-academy` sem consultar a dona antes.
- Imagens oficiais da série: só se a dona colocar os PNGs em `assets/personagens/` (ver `LEIA-ME.txt` na pasta). Sem imagem, o app usa os pôneis originais em SVG.

## Como o código está organizado
- Tudo em `index.html` (CSS, HTML e JS). Funções globais, sem módulos.
- Estado `S` salvo na chave `equestria2`: `xp, streak, last, done{nó:estrelas}, p{n,d,m,g} (perfil), diag[6] (acertos 0 a 3 por tema), err[] (caderno de erros), seen{} (teoria vista)`.
- `TP`: os 6 temas (nome, cores do pônei, gerador `g0..g5`). Cada gerador devolve 5 perguntas novas por lição (`mk(pergunta, certa, erradas, explicação)`).
- `NODES`: 2 lições por tema. `plan()`/`planCard()`: plano diário a partir do diagnóstico e da data da prova.
- Motor de lição único (`start/ask/chk/nxt/fim`), reaproveitado por diagnóstico (`Ls.diag`), revisão de erros (`Ls.rev`), flashcards (`Ls.fc`) e teoria (`Ls.th`). O overlay é `#les`.
- `FC`: flashcards por tema. `TH`: teoria e exemplos resolvidos por tema.

## Já feito
Trilha em zigzag, lições com feedback e resolução, cadastro (nome, data da prova, tempo por dia, meta), diagnóstico com resolução, plano automático, flashcards, caderno de erros, pasta de imagens dos personagens, teoria e exemplos resolvidos.

## Falta fazer (nesta ordem)
1. **Simulado de 60 pontos:** perguntas variadas dos 6 temas, sem tempo obrigatório, resultado com nota, percentual, desempenho por tema, resolução de cada questão, recomendação de revisão e comparação com tentativas anteriores (guardar histórico em `S`). Erros vão para o caderno.
2. **Impressão (A4, econômica em tinta):** resumos, formulários, listas de exercícios, flashcards recortáveis, simulado, gabarito comentado separado, certificado. Registrar atividade feita no papel e dar XP.
3. **Perfil completo:** ano escolar, foto opcional, personagem favorito, editar perfil depois.
4. **Editor de pônei:** prévia em tempo real (corpo, crina, cauda, olhos, tipo terrestre/unicórnio/pégaso, cutie mark, acessórios), acessórios desbloqueados por conquistas.
5. **Acessibilidade:** modo foco, tamanho da fonte, animações reduzidas, continuar de onde parou.
6. **Gamificação:** níveis, conquistas, coleção de personagens, desafios diários, certificado final.
7. **Dados:** exportar e importar o progresso em arquivo.
8. **Videoaulas e narração opcional:** pesquisar vídeos gratuitos em português e verificar se podem ser incorporados; narração só quando o usuário pedir (sem áudio automático).
9. **PWA offline:** manifest e service worker.
10. **Conteúdo:** mais exemplos resolvidos e questões de diferentes dificuldades; revisão matemática de tudo.
11. **Teste:** abrir no navegador em tela de celular e de computador, ver o console, verificar imagens quebradas.

## Como testar rápido
`python3 -m http.server` na pasta e abrir `http://localhost:8000`. Para zerar o progresso, use o botão no rodapé ou limpe o `localStorage`.
