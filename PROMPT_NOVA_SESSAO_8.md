Tem minha permissão para adicionar o repositório 0omaxo0/soccer-kings-2 a esta sessão com acesso de escrita. Trabalhe no ramo home-arena. Responda em português, em palavras simples, sem termo técnico, de forma objetiva, direta e curta.

AVISO DE CONVERSA LONGA (obrigatório, sempre)
• Avise com a frase "HORA DE ABRIR UMA CONVERSA NOVA" assim que acontecer qualquer um destes: a conversa foi resumida automaticamente (apareceu um resumo do que veio antes); você já fechou 2 etapas grandes nesta conversa; você sente que está relendo coisas que já tinha lido ou perdendo detalhes.
• Antes de avisar: termine ou pause a etapa num ponto seguro, salve e envie no home-arena, e atualize o "COMEÇAR AQUI" do PROMPT_PROXIMA_SESSAO.md. Na conversa nova eu colo ESTE MESMO prompt (ele não muda: o que muda fica no "COMEÇAR AQUI").
• Repita o aviso no fim de cada resposta até eu abrir a conversa nova.

PREPARAR A NUVEM (antes de tudo)
• Clonar o home-arena; `npm ci` na raiz e `cd server && npm install`.
• Conferir que o app monta: `npx expo export --platform web --output-dir <web>` e `node tools/teste-escrita-app.js` (verde). Se não montar: parar e me explicar. (O export tenta falar com cdp.expo.dev e o proxy recusa: não atrapalha.)
• Postgres da bancada (só para as provas --pg): Postgres 16 em /usr/lib/postgresql/16/bin; `initdb -A trust` como o usuário postgres em /var/tmp/skpg/data, porta 5433, banco skfila; as provas aceitam `--pg postgres://postgres@127.0.0.1:5433/skfila`.

ONDE PARAMOS E O QUE VEM AGORA
• Leia o PRIMEIRO "COMEÇAR AQUI" de maquetes/home_arena/PROMPT_PROXIMA_SESSAO.md: ele diz o que foi feito por último, o que não foi conferido e o próximo passo. Ele é a fonte da verdade; este prompt não muda.
• A lista (em 08/12): 1 a 6 e as dicas FEITOS (a 5: o RESGATAR, as MEDALHAS no Perfil e a MOLDURA DO CAMPEÃO, no ar; a 6: a análise de todas as telas com nota de 0 a 5, inclusive a Partida). 6b, OS CONSERTOS que a análise achou: 1 a 5 FEITOS. AGORA: a folha final. Depois: a bateria geral e o 7, o APK da Copa (só com o meu OK). O Max decidiu: terminar TUDO antes do primeiro APK da Copa.
• 6b. OS CONSERTOS (cada um: imagem antes quando muda a tela, o meu OK, e a nota medida de novo depois):
  1. TEXTO DIFÍCIL DE LER: FEITO e no ar (08/12; a receita em docs/principios/cor.md; a conta em tools/conta-cor-legivel.py).
  2. AS CORES AVULSAS: FEITO (08/12; theme.js e cores.js com nome; a prova: tools/compara-cores-dom.js).
  3. A HOME: FEITO (08/12; os blocos marcados; o vão de cima pelo pé da marca, peDaMarca(k); o estádio a 12 da borda, MARGEM_X no encaixe; a Home 3 → 5).
  4. AS PALAVRAS: FEITO (08/12; registradas no copy.md, "Termos que já estavam nas telas"; nenhuma trocada; os nomes na régua; 33 telas e 2 momentos da Partida 4 → 5).
  5. A LOJA: FEITO (08/12; a régua foi pra página da Loja, tools/loja-pagina.js; PLAQ 9; as palavras no copy.md; a régua passou a contar a transparência do texto; a Loja 1 → 5 nos 8 estados).
  AGORA, A FOLHA FINAL: a nota de antes e a de depois de cada tela, medindo TODAS de novo com a régua de agora (os dados em docs/auditoria-visual/analise_2026-12-08/dados1 e dados2 são de antes dos consertos; a régua nova conta a transparência, então a nota de alguma tela pode mudar: o que cair, parar e me mostrar antes de consertar). Depois a bateria geral (checa-tudo), sozinha.
• Antes de cada etapa: dizer em palavras simples o que vai fazer, como vai medir e quanto tempo leva. Se algo não der igual: parar e me explicar. Quando eu disser que não entendi, mostrar em imagem.

LEIA (só os pedaços necessários; não releia o que já leu)
• As regras: CLAUDE.md, docs/REGRA_*.md (PESQUISA, COPY, COR, PROPAGACAO, DIRECAO_ARTE, MEDIDA, LED) e ECONOMIA_TOKENS.md.
• PROMPT_PROXIMA_SESSAO.md: o primeiro "COMEÇAR AQUI" e, no fim, a "Receita do APK" e as "Pendências".
• docs/principios/torneio.md: o índice das seções (`grep -n "^## " docs/principios/torneio.md`) e só as que a etapa pede. As mais recentes: 45 a 48 (a tela da Copa, a chave, o campeão, o inscrito), 49 (as dicas), 50 e 54 (a partida da Copa no app), 51 (o nome da máquina), 52 e 53 (os telões), 55 (o W.O. injusto), 56 (o "<NOME> COMEÇA"), 57 (a partida entre duas pessoas e o aviso SAIR AGORA?), 58 (o resgate da medalha), 59 (as medalhas no Perfil), 60 (a moldura do campeão).
• O glossário docs/principios/copy.md (as linhas da Copa), docs/principios/roupagem.md, nomes.md e perfil_icones.md (seções 13 a 16).
• O código da Copa no app: src/copa/ (canhoto.js, tela.js, aviso.js, ligas.js, partida.js, resgate.js), src/screens/ (LigasScreen, CopaScreen, CopaCampeao, AvisoDevolvido, GameScreen, ResultScreen, LoadingScreen), App.js (jogarCopa, fimDaCopa, fimDaCopaRede, resgataMedalha, perguntaMedalhas), src/screens/PerfilScreen.js (LinhaMedalhas), src/regras/nomesMaquina.js; as peças src/ui/ (estadio.js, figurinha.js com a moldura de campeão, kit.js, theme.js, tipografia.js); as figurinhas prontas: tools/gera-figurinhas.js (USOS) e maquetes/perfil_icones/maquete.js; as Copas de exemplo tools/gera-copa-estados.js.
• O servidor: server/server.js (/copa/minha: copa com campeoes, inscricao, devolvidos; /copa/medalhas), server/copa-banco.js (medalhasDe, jaGanhou), server/confere.js (o juiz), server/motores/.

COMO MONTAR E MEDIR
• App: `npx expo export --platform web --output-dir <web>` (~25 s). Print: `VERIFICA=1 DPR=2.75 node tools/print-vitrine.js <web> <saída> <telas> <medida>` nas 4 medidas (375x834, 360x640, 393x851, 412x915); "TORTO:" reprova. A tela precisa de um `bloco:` marcado. Etiquetas no testID (conc:, sim:, ritmo:, bloco:, e vao:<grupo> = vãos iguais numa coluna; o par bloco:perfil/bloco:moeda fica espelhado nas bordas). A Home com as barras do aparelho: `#home~barras` (ou `#home~ligas-<estado>.barras`); a `#home` sozinha fica sem barras.
• Rotas da bancada: tools/vitrine/Vitrine.js (cada tela nova ganha a sua rota, com os nomes no pior caso: 12 W, 12 M, MAXIMILIANO7, JOAO PEDRO S).
• Jogo de verdade no navegador: `SK_BANCADA_JOGO=1 npx expo export --platform web --output-dir <web> --clear`. App inteiro contra o servidor local: `node tools/prova-ligas-app.js <web>` e `node tools/prova-copa-partida-app.js <webjogo>` (~20 min; R1 a R4; `RODADAS=1,2` escolhe). O resgate, as medalhas e a moldura: `node tools/prova-copa-resgate-app.js <web>` (33/33) e `node tools/prova-perfil-medalhas.js <web>`.
• Análise das telas (etapa 6): `ANTES='window.__SK_NOMES=["WWWWWWWWWWWW","MMMMMMMMMMMM"]' node tools/analise-telas.js <web> <saída> <rotas>` (~1,5 min por tela nas 4 medidas; em segundo plano; a letra coberta ou atrás do véu de um aviso não conta), depois `python3 tools/analise-relatorio.py` e `python3 tools/analise-folha.py`. A Partida: `node tools/analise-partida.js <saída> [momentos]` (~25 min os 11 nas 4 medidas; `MOTOR=<cópia.js>` mede uma cópia do motor). A cor nova de um texto reprovado: `python3 tools/analise-relatorio.py` mostra quem; `python3 tools/conta-cor-legivel.py <pasta-json>` faz a conta. A Loja (página na WebView): rotas loja, loja~campo, loja~anel, loja~cor, loja~metal, loja~toque, loja~tudo, loja~tudo.campo. A régua e o relatório: docs/auditoria-visual/ANALISE_TELAS_2026-12-08.md. As fotos da análise (~200 MB) não vão pro repositório.
• Mudança que não deve mudar o que se vê: `ANTES=<nomes> node tools/compara-cores-dom.js <web-antes> <web-depois> <saída> <rotas> <medidas>` compara a cor de cada peça da tela (tem de dar todas iguais). O print ponto a ponto não serve: o movimento da tela (o jogo de fundo da Home, os brilhos) muda de um print para o outro.
• Mudança de tela antes do meu OK: fazer numa CÓPIA fora do projeto (tar sem node_modules e .git, com o node_modules ligado por atalho), exportar dela e medir; o projeto só muda depois do OK.
• Maquetes: `DPR=2.75 MEDE=1 RESPIRO=6,6 node maquetes/torneio/copa.js <pasta> <telas>`. Folha lado a lado: `python3 maquetes/torneio/folha.py <saída> <título> "<png>|<rótulo>|<sub>" ...`.
• Limite da bancada: o navegador a 2,75 deixa as imagens mais macias; não "consertar" o app por isso; dizer no relato.
• Medir os dois lados do mesmo jeito; toda régua nova: estragar de propósito e ver reprovar.
• Lichess pt-BR: curl https://raw.githubusercontent.com/lichess-org/lila/master/translation/dest/<site|swiss|arena>/pt-BR.xml.

O SERVIDOR NO AR
• Toda mudança em server/ enviada ao home-arena VAI PARA O AR sozinha: só enviar o que passou nas provas (inclusive as --pg). Fora de server/ não publica.
• Antes do envio: o vigia (curl no /health a cada 1 s, em segundo plano, ANTES do push). O servidor costuma estar dormindo: acordar com um curl e esperar o 200 antes do push. Depois, conferir que o "juiz" do /health virou o novo (a conta: sha256 do server/confere.js + "|<nome>" de cada server/motores/*.js em ordem, 16 primeiros algarismos) e que nenhuma resposta se perdeu.
• A REVISAO_CHAVE ainda não está no Render: quando for usar, passo a passo comigo, nunca no chat. Nunca pedir senha no chat.
• Fetch do Node pro Render: NODE_USE_ENV_PROXY=1 NODE_EXTRA_CA_CERTS=/root/.ccr/ca-bundle.crt (o curl funciona direto). Proxy deu 403: me avisar, não contornar.
• Não criar jogador de teste no banco de verdade.

REGRA DO MOTOR
• Mudou src/game/gameHTML.js (ou o que ele junta): `node tools/versao-motor.js` e `node tools/guarda-motor.js`, e enviar src/game/motor_versao.js e server/motores/<versão>.js juntos (vai pro ar: as --pg e o vigia). O de agora: 3e6266228b8ca5d8 (08/12). Os velhos ficam guardados.
• Toda regra do juiz tem de ser também uma trava do jogo, e o juiz começa a partida igual ao celular (seção 55). Online do motor ou conversa do GameScreen: tools/estudo-online/ e teste-online-redes, teste-gol-de-ouro-dois, teste-nao-e-a-vez, teste-escrita-app.

TESTES
• Bateria geral: `node tools/checa-tudo.js` (~45 min, sozinho, em segundo plano com tempo longo). Só reprova o "motor carrega e compila" (quebra de linha do Windows). Outra reprovação: parar e me dizer. Se a máquina da nuvem reiniciar, o Postgres da bancada para: ligar de novo antes das --pg.
• As 14 provas --pg (banco limpo antes: dropdb/createdb skfila): teste-medir, -fila, -copa-banco, -copa-enderecos, -copa-figurinha, -copa-voltou, -copa-falha, -copa-revisao, -copa-jogar, -copa-gente, -copa-limpeza, -copa-app, -copa-completa, -banco-dorme. As longas do juiz: teste-confere, prova-maquina, prova-gravacao.
• As provas que medem tempo rodam SOZINHAS. Harness: tools/harness.js tem 7 vermelhos antigos e server/harness.js de 2 a 5 que mudam.
• Mexeu no save: versão nova + migração (o save está na v14). Mexeu em src/regras/: `node tools/copia-regras-servidor.js` (vai pro servidor!).

APK (só com o meu OK)
• Não gerar agora. Na hora: `npx expo export --platform android` tem de montar; mudar .github/apk-pedido.txt e enviar ao home-arena; acompanhar com gh api (runs); o link em gh api repos/0omaxo0/soccer-kings-2/releases?per_page=1; me mandar sem eu pedir. A Expo direta é bloqueada na nuvem: não contornar.
• No Poco, medir: as telas da Copa, o nome da máquina (carregamento, placar, "<NOME> COMEÇA", fim de jogo), as figurinhas, o álbum, o Perfil, o tempo da vez da máquina, a rede ruim, o online entre duas redes, o gol de ouro, o menu e o atalho LIGAS.

PONTOS EM ABERTO (só pergunte quando chegar neles)
• Estão nas "Pendências" do PROMPT_PROXIMA_SESSAO.md. Também: se as partidas que já tinham levado o W.O. injusto antes de 07/12 vão ser revisadas; não colocar no repositório a maquetes/torneio/copa_app/fim_copa_opcoes.png; a prova-ligas-app.js reprova em "a tabela na frente" (cada nome aparece 2 vezes nos rótulos; já era assim antes de 07/12): consertar a prova ou a tela, perguntando; o servidor conta a medalha (e dá a moldura) de toda Copa ganha, mesmo sem o RESGATAR (o resgate é só do celular): o Max pode querer outro jeito.

FECHADO (não perguntar de novo)
• Tudo o que está marcado como aprovado/decidido no torneio.md e no glossário copy.md (inclusive: a máquina na Copa tem nome sorteado da lista aprovada; fora da Copa é MÁQUINA; o fim de jogo da Copa tem um botão só, VOLTAR À COPA; sair no meio = W.O. na hora; a moldura do campeão: Perfil + Copa + partida, para sempre, sempre ligada, coroa encaixada no Perfil e o aro no resto).

REGRAS DE SEMPRE
• nenhum APK sem o meu OK;
• uma mudança por vez, mostrada em imagem antes (quando for tela);
• NADA NO ACHISMO: pesquisar antes de propor; todo número medido ou de uma conta escrita; o que não der pra provar é hipótese;
• TODO TEXTO NOVO: pesquisar como os jogos dizem (com fontes), conferir a leitura e mostrar em imagem no lugar de verdade;
• o que foi aprovado numa peça vale para as irmãs (REGRA_PROPAGACAO);
• tudo alinhado, limpo e funcional; nada encostando; as imagens não passam do seu espaço;
• imagens na nitidez do celular (2,75), com folga no recorte; nas folhas pra mim, nada desenhado por cima da tela;
• palavras simples, sem termo técnico; respostas OBJETIVAS, DIRETAS e curtas;
• passo a passo detalhado quando eu tiver de mexer em algum painel, pedindo print nos pontos de parada;
• antes de dar uma etapa por feita: conferir que está forte (inclusive estragar o código de propósito) e me dizer o que foi e o que não foi conferido;
• economizar token (ECONOMIA_TOKENS.md): abrir imagens encolhidas, ler só o pedaço necessário;
• o AVISO DE CONVERSA LONGA (acima), sempre;
• salvar e enviar o trabalho no ramo home-arena ao fim de cada etapa e atualizar o "COMEÇAR AQUI" do PROMPT_PROXIMA_SESSAO.md.
