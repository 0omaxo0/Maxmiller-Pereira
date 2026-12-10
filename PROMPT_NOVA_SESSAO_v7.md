Tem minha permissão para adicionar o repositório 0omaxo0/soccer-kings-2 a esta sessão com acesso de escrita. Trabalhe no ramo home-arena. Responda em português, em palavras simples, sem termo técnico, de forma objetiva, direta e curta.

AVISO DE CONVERSA LONGA (obrigatório, sempre)
• Avise com a frase "HORA DE ABRIR UMA CONVERSA NOVA" assim que acontecer qualquer um destes: a conversa foi resumida automaticamente (apareceu um resumo do que veio antes); você já fechou 2 etapas grandes nesta conversa; você sente que está relendo coisas que já tinha lido ou perdendo detalhes.
• Antes de avisar: termine ou pause a etapa num ponto seguro, salve e envie no home-arena, e atualize o "COMEÇAR AQUI" do PROMPT_PROXIMA_SESSAO.md. Na conversa nova eu colo ESTE MESMO prompt (ele não muda: o que muda fica no "COMEÇAR AQUI").
• Repita o aviso no fim de cada resposta até eu abrir a conversa nova.

PREPARAR A NUVEM (antes de tudo)
• Clonar o home-arena; `npm ci` na raiz e `cd server && npm install`.
• Conferir que o app monta: `npx expo export --platform web --output-dir <web>` e `node tools/teste-escrita-app.js` (verde). Se não montar: parar e me explicar. (O export tenta falar com cdp.expo.dev e o proxy recusa: não atrapalha.)
• Postgres da bancada (só para as provas --pg): Postgres 16 em /usr/lib/postgresql/16/bin; `initdb -A trust` como o usuário postgres em /var/tmp/skpg/data, porta 5433, banco skfila; as provas aceitam `--pg postgres://postgres@127.0.0.1:5433/skfila`.

ONDE PARAMOS E O QUE VEM AGORA (versão 7, 10/12: OS CONSERTOS DO POCO; O 1 RESOLVIDO; AGORA O 4)
• Leia o PRIMEIRO "COMEÇAR AQUI" de maquetes/home_arena/PROMPT_PROXIMA_SESSAO.md: ele é a fonte da verdade (os 10 pontos do Max, o que já foi feito em cada um e os números dos DOIS diários medidos no Poco).
• FEITOS: o 5 (o fim de jogo da Copa não pisca outro botão), o 6 (a figurinha no placar da partida; torneio.md, seção 62; foi pro ar com o motor 20f89ebef44d7da9), o 7 (a figurinha no telão do Carregamento e das irmãs; torneio.md, seção 63) e o 1 (a tela do Perfil parada ao editar o nome: src/screens/PerfilScreen.js, useBordasDoTeclado; prova tools/prova-perfil-teclado.js; RESOLVIDO NO POCO, Max 10/12). Nada disso foi num APK de jogador ainda.
• MEDIDO NO POCO (10/12, dois APKs de medida com o DIÁRIO: o 740879d e o d6a9a23, apk-20261210-1218-d6a9a23; src/diag/diario.js; DIAG_DIARIO em App.js, DESLIGADO no projeto): os números estão no "COMEÇAR AQUI".
• PRÓXIMO: o 4a. O Max já respondeu "Ok" à proposta (10/12): a Home NÃO carrega de novo a página do estádio quando a borda de baixo muda só por um instante (a barra que pisca na volta, o teclado de outra tela). A causa MEDIDA: a borda 0 -> 47 -> 0 faz a página recarregar (HomeScreen.js ~linha 469: o encaixe usa `ib`; muda o html da ArenaHome). Nada muda no que se vê: provar na bancada contando as recargas da página com a borda 0 -> 47 -> 0 (antes 2, depois 0), estragar de propósito, a tela parada igual (compara-cores-dom e as posições) e as provas do app pelo dedo.
• DEPOIS: o 4b (a trava de 0,5 a 1,2 s em TODA volta: o lado Android do jogo fica ocupado até o estádio acordar; a causa NÃO medida). Pedido ao Max: no APK d6a9a23, DIÁRIO -> TESTE FOTO LIGADO (verde) -> 3 voltas -> o print (nos prints de 10/12 o botão ficou DESLIGADO). Pergunta aberta ao Max: entre os prints o jogo abriu do zero; foi ele que fechou o jogo?
• NA ORDEM, depois do 4: 2 (a passagem pra inscrição: travadas de até 337 ms) e 3 (o começo: travadas de até 742 ms nos primeiros 6 s; pode tirar a animação dos ícones se não tiver conserto); 8 (o FALTAM 3 MIN); 9 (a física: vai pro ar com as --pg e o vigia); por último o estudo do modo ranqueado (10).
• PENDENTE pra voltar (Max, 09/12 e 10/12: "Deixa pra depois"): a figurinha do rival na partida rápida online e na partida com código (o servidor não manda a figurinha no achar rival; mudar vai pro ar).
• UM CONSERTO POR VEZ: medir a causa antes (nada no achismo); tela que muda = imagem antes e o OK do Max; ao fechar cada um, salvar, enviar e marcar no "COMEÇAR AQUI".
• Para medir de novo no Poco: ligar o DIAG_DIARIO num APK de medida (só com o OK do Max; o pente-fino não é exigido para o APK SÓ de medida, Max 10/12: "Pode") e desligar logo depois do pedido.
• O próximo APK só depois do pente-fino de novo (seção APK, abaixo) e do OK do Max.

LEIA (só os pedaços necessários; não releia o que já leu)
• As regras: CLAUDE.md, docs/REGRA_*.md (PESQUISA, COPY, COR, PROPAGACAO, DIRECAO_ARTE, MEDIDA, LED) e ECONOMIA_TOKENS.md.
• PROMPT_PROXIMA_SESSAO.md: o primeiro "COMEÇAR AQUI" e, no fim, a "Receita do APK" e as "Pendências".
• docs/principios/torneio.md: o índice das seções (`grep -n "^## " docs/principios/torneio.md`) e só as que a etapa pede. As mais recentes: 45 a 48 (a tela da Copa, a chave, o campeão, o inscrito), 49 (as dicas), 50 e 54 (a partida da Copa no app), 51 (o nome da máquina), 52 e 53 (os telões), 55 (o W.O. injusto), 56 (o "<NOME> COMEÇA"), 57 (a partida entre duas pessoas e o aviso SAIR AGORA?), 58 (o resgate da medalha), 59 (as medalhas no Perfil), 60 (a moldura do campeão), 61 (a tela de inscrição), 62 (a figurinha no placar da partida).
• O glossário docs/principios/copy.md (as linhas da Copa), docs/principios/roupagem.md, nomes.md e perfil_icones.md (seções 13 a 16).
• O código da Copa no app: src/copa/ (canhoto.js, tela.js, aviso.js, ligas.js, partida.js, resgate.js), src/screens/ (LigasScreen, CopaScreen, CopaCampeao, AvisoDevolvido, GameScreen, ResultScreen, LoadingScreen), App.js (jogarCopa, fimDaCopa, fimDaCopaRede, resgataMedalha, perguntaMedalhas), src/screens/PerfilScreen.js (LinhaMedalhas), src/regras/nomesMaquina.js; a figurinha na partida: src/game/roupa_partida.js (SK_FIG, figDe, medalha), src/screens/GameScreen.js (figDaPartida), src/game/figurinhas_partida.js (gerado por tools/gera-figurinhas.js, USOS com partida); as peças src/ui/ (estadio.js, figurinha.js com a moldura de campeão, kit.js, theme.js, tipografia.js); as figurinhas prontas: tools/gera-figurinhas.js (USOS) e maquetes/perfil_icones/maquete.js; as Copas de exemplo tools/gera-copa-estados.js.
• O servidor: server/server.js (/copa/minha: copa com campeoes, inscricao, devolvidos; /copa/medalhas), server/copa-banco.js (medalhasDe, jaGanhou), server/confere.js (o juiz), server/motores/.

COMO MONTAR E MEDIR
• App: `npx expo export --platform web --output-dir <web>` (~25 s). Print: `VERIFICA=1 DPR=2.75 node tools/print-vitrine.js <web> <saída> <telas> <medida>` nas 4 medidas (375x834, 360x640, 393x851, 412x915); "TORTO:" reprova. A tela precisa de um `bloco:` marcado. Etiquetas no testID (conc:, sim:, ritmo:, bloco:, e vao:<grupo> = vãos iguais numa coluna; o par bloco:perfil/bloco:moeda fica espelhado nas bordas). A Home com as barras do aparelho: `#home~barras` (ou `#home~ligas-<estado>.barras`); a `#home` sozinha fica sem barras.
• Rotas da bancada: tools/vitrine/Vitrine.js (cada tela nova ganha a sua rota, com os nomes no pior caso: 12 W, 12 M, MAXIMILIANO7, JOAO PEDRO S).
• Jogo de verdade no navegador: `SK_BANCADA_JOGO=1 npx expo export --platform web --output-dir <web> --clear`. App inteiro contra o servidor local: `node tools/prova-ligas-app.js <web>` (a parte A2 = a inscrição pelo dedo; a falha "a tabela na frente" é antiga) e `node tools/prova-copa-partida-app.js <webjogo>` (~20 min; R1 a R4; `RODADAS=1,2` escolhe). O resgate, as medalhas e a moldura: `node tools/prova-copa-resgate-app.js <web>` (31/31) e `node tools/prova-perfil-medalhas.js <web>`.
• TODO BOTÃO LEVA A ALGUM LUGAR: `PROF=3 node tools/varre-botoes.js <web> <saida.json>` (toca em cada botão de cada tela, do zero a cada toque; lista o SEM EFEITO; `CAMINHO='a|b'` começa numa tela; `FOTOS=<pasta>` guarda o antes e o depois). Não enxerga os botões de ouro (GoldButton) nem as páginas dentro de WebView (a Loja, a partida): esses, à mão.
• Prova de app SEMPRE pelo caminho do dedo (tocar na tela), nunca pondo o estado direto no servidor no lugar de um toque que o jogador faria.
• Análise das telas (etapa 6): `ANTES='window.__SK_NOMES=["WWWWWWWWWWWW","MMMMMMMMMMMM"]' node tools/analise-telas.js <web> <saída> <rotas>` (~1,5 min por tela nas 4 medidas; em segundo plano; a letra coberta ou atrás do véu de um aviso não conta), depois `python3 tools/analise-relatorio.py` e `python3 tools/analise-folha.py`. A Partida: `node tools/analise-partida.js <saída> [momentos]` (~25 min os 11 nas 4 medidas; `MOTOR=<cópia.js>` mede uma cópia do motor). A cor nova de um texto reprovado: `python3 tools/analise-relatorio.py` mostra quem; `python3 tools/conta-cor-legivel.py <pasta-json>` faz a conta. A Loja (página na WebView): rotas loja, loja~campo, loja~anel, loja~cor, loja~metal, loja~toque, loja~tudo, loja~tudo.campo. A régua e o relatório: docs/auditoria-visual/ANALISE_TELAS_2026-12-08.md. A folha de antes e agora: `ANTES=<pastas> python3 tools/analise-folha.py ...` e `python3 tools/analise-antes-depois.py <saida.md> <pastas-agora> <pastas-antes>`; as notas de hoje em docs/auditoria-visual/analise_2026-12-08/dados_final. As fotos da análise (~200 MB) não vão pro repositório.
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
• Mudou src/game/gameHTML.js (ou o que ele junta): `node tools/versao-motor.js` e `node tools/guarda-motor.js`, e enviar src/game/motor_versao.js e server/motores/<versão>.js juntos (vai pro ar: as --pg e o vigia). O de agora: 20f89ebef44d7da9 (10/12; o juiz do /health: 20aefd064765cf97). Os velhos ficam guardados.
• Toda regra do juiz tem de ser também uma trava do jogo, e o juiz começa a partida igual ao celular (seção 55). Online do motor ou conversa do GameScreen: tools/estudo-online/ e teste-online-redes, teste-gol-de-ouro-dois, teste-nao-e-a-vez, teste-escrita-app.

TESTES
• Bateria geral: `node tools/checa-tudo.js` (~45 min, sozinho, em segundo plano com tempo longo). Só reprova o "motor carrega e compila" (quebra de linha do Windows). Outra reprovação: parar e me dizer. Se a máquina da nuvem reiniciar, o Postgres da bancada para: ligar de novo antes das --pg.
• As 14 provas --pg (banco limpo antes: dropdb/createdb skfila): teste-medir, -fila, -copa-banco, -copa-enderecos, -copa-figurinha, -copa-voltou, -copa-falha, -copa-revisao, -copa-jogar, -copa-gente, -copa-limpeza, -copa-app, -copa-completa, -banco-dorme. As longas do juiz: teste-confere, prova-maquina, prova-gravacao.
• As provas que medem tempo rodam SOZINHAS. Harness: tools/harness.js tem 7 vermelhos antigos e server/harness.js de 2 a 5 que mudam.
• Mexeu no save: versão nova + migração (o save está na v14). Mexeu em src/regras/: `node tools/copia-regras-servidor.js` (vai pro servidor!).

APK (só com o meu OK)
• Antes de QUALQUER APK, o pente-fino: (1) cada texto aprovado do glossário copy.md está no app; (2) cada coisa marcada como decidida/feita no torneio.md e nas folhas está no app (procurar "depois", "não faz nada", "até a tela", "falta"); (3) a varredura de botões e as provas do app pelo dedo; (4) a bateria geral. Só depois: dizer o que vai e pedir o meu OK.
• Na hora: `npx expo export --platform android` tem de montar; mudar .github/apk-pedido.txt e enviar ao home-arena; acompanhar com gh api (runs; ~35 min); o link em gh api repos/0omaxo0/soccer-kings-2/releases?per_page=1; me mandar sem eu pedir. O apk.yml apaga programas da máquina do GitHub antes de montar (o disco enchia; 09/12). A Expo direta é bloqueada na nuvem: não contornar.
• Baixar o APK aqui pra conferir: gh api -H "Accept: application/octet-stream" repos/0omaxo0/soccer-kings-2/releases/assets/<id> (o `gh release download` é bloqueado).
• No Poco, medir: as telas da Copa, o nome da máquina (carregamento, placar, "<NOME> COMEÇA", fim de jogo), as figurinhas, o álbum, o Perfil, o tempo da vez da máquina, a rede ruim, o online entre duas redes, o gol de ouro, o menu e o atalho LIGAS.

PONTOS EM ABERTO
• Nenhum. As 5 perguntas do pente-fino estão fechadas no "COMEÇAR AQUI" (não perguntar de novo). Não colocar no repositório a maquetes/torneio/copa_app/fim_copa_opcoes.png.

FECHADO (não perguntar de novo)
• Tudo o que está marcado como aprovado/decidido no torneio.md e no glossário copy.md (inclusive: a tela de inscrição com o INSCREVER de ouro no pé; o VER segue o cartão do LIGAS; o campeão que já resgatou cai na inscrição da próxima Copa; a máquina na Copa tem nome sorteado da lista aprovada; fora da Copa é MÁQUINA; o fim de jogo da Copa tem um botão só, VOLTAR À COPA; sair no meio = W.O. na hora; a moldura do campeão: Perfil + Copa + partida, para sempre, sempre ligada, coroa encaixada no Perfil e o aro no resto).
• Do pente-fino (09/12): a barra do celular ESCONDIDA; a figurinha com cadeado não responde ao toque; a prova da tabela consertada (a tela fica); a medalha conta sem o RESGATAR; o W.O. injusto não tem partida pra revisar; a fileira de atalhos fica SEM os raios e a faixa de brilho da quadra antiga.

REGRAS DE SEMPRE
• nenhum APK sem o meu OK, e nenhum APK sem o pente-fino completo;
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
