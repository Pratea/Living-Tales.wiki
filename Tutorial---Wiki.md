==================================================
LIVING TALES - TUTORIAL DE USO
==================================================

Este e um guia de referencia rapida pra configurar NPCs no mod Living Tales.
Tudo e feito em jogo, sem precisar editar arquivo nenhum (exceto pra colocar
skins/estruturas nas pastas certas).


--------------------------------------------------
1. ITENS DO MOD
--------------------------------------------------

- Vara de Edicao (livingtales:editor_wand)
  Clique direito num NPC pra abrir o editor de admin (todas as abas).

- Ovo de Invocacao de NPC (livingtales:npc_spawn_egg)
  Cria um NPC novo.

- Coracao / Coracao Vazio (livingtales:heart / empty_heart)
  Usar no NPC: +100 / -100 de amizade.

- Buque (livingtales:bouquet)
  Usar no NPC: inicia namoro (se romance estiver habilitado e a amizade for
  suficiente).

- Anel de Casamento (livingtales:wedding_ring)
  Usar no NPC: casa (se estiver namorando e o romance for suficiente).

- Moedas (copper_coin, silver_coin, gold_coin, platinum_coin)
  A moeda oficial do mod. O preco dos produtos da loja e sempre configurado
  em Cobre (a moeda base - ver secao 8) e o jogador pode pagar com qualquer
  combinacao das 4 moedas, recebendo troco automatico. Fora da loja, essas
  moedas continuam sendo itens comuns normais (podem ser guardadas, dadas,
  etc.).

- Mapa (livingtales:map)
  Usar (clique direito) em qualquer lugar: marca aquela posicao como "sua
  casa" (por jogador, por mundo). Usado quando voce convida um NPC pra ir
  ate voce - ele vai pra esse ponto salvo, nao pra onde voce estava no
  momento do convite.

- Vara de Estrutura (livingtales:structure_wand)
  Ver secao 9.


--------------------------------------------------
2. ABRINDO O EDITOR DE UM NPC
--------------------------------------------------

Segure a Vara de Edicao e clique direito no NPC. Abre a tela principal com:

- Nome + cor do nome (editaveis)
- Pratinho de preview do NPC + botao "Carregar Skin"
- Botao "Excluir" (apaga o NPC, sem confirmacao dupla - cuidado)
- Grid de botoes: Quests | Loja | Perfil | Rotina | Relacionamento |
  Dialogos | Importar | Exportar

Tudo que voce mexe dentro de uma aba e salvo automaticamente ao clicar em
"Salvar" (ou ao adicionar/remover itens de listas, que salvam na hora).


--------------------------------------------------
3. PERFIL
--------------------------------------------------

Campos livres: Profissao, Humor, Personalidade. Sao so texto, aparecem como
tags acima da cabeca do NPC pro jogador. Nao afetam mecanica nenhuma sozinhos
(mas dao contexto/roleplay).

PRESENTES QUE GOSTA / DESGOSTA
Dois botoes abrem listas de ids de item (ex: minecraft:diamond). Qualquer
item que nao estiver em nenhuma das duas listas continua com o comportamento
padrao (+2 de amizade). Ao lado de cada botao tem um campo numerico:

- "Pontos ao gostar": quanto a amizade AUMENTA quando o jogador da um item da
  lista de presentes que o NPC gosta.
- "Pontos ao desgostar": quanto a amizade DIMINUI quando o jogador da um item
  da lista de presentes que o NPC nao gosta (digite so o numero positivo, o
  jogo subtrai sozinho).

Presente que nao esta em nenhuma das duas listas (neutro) NAO da nem tira
pontos de amizade.

A fala que o NPC diz ao receber cada um dos 3 tipos de presente (gosta /
desgosta / neutro) e configuravel na aba Dialogos (secao 7) - sao 3
categorias novas la, com variacoes, peso e condicoes iguais as outras.


--------------------------------------------------
4. ROTINA
--------------------------------------------------

Lista de "entradas de rotina" (ex: Casa, Trabalho, Inverno...). Cada entrada
tem:

- Posicao (X/Y/Z, com botao "usar posicao atual")
- Dias da semana: linha de 7 botoes (Dom a Sab) pra marcar em quais dias
  essa entrada vale - pode marcar varios ao mesmo tempo (ex: Segunda +
  Quarta + Sexta pra uma rotina de trabalho que nao e todo dia). Nenhum
  marcado = vale todo dia. Isso e independente das Condicoes abaixo (nao e
  uma condicao a mais - as duas coisas juntas precisam bater). Segue o
  contador de dias do proprio mundo (Dia 1 = Domingo, Dia 2 = Segunda, e
  assim por diante, repetindo a cada 7 dias - o mesmo numero que aparece em
  "/time query day"), entao "/time set" muda o dia da semana junto, do
  mesmo jeito que muda a hora.
- Ao chegar no destino: "Fica parado" (padrao, igual sempre foi) ou "Anda
  por perto" com um raio em blocos - nesse caso o NPC passa a passear
  aleatoriamente perto da posicao da rotina em vez de ficar cravado no
  mesmo bloco, sem nunca se afastar mais que o raio configurado.
- Condicoes: Horario (inicio/fim), Estacao (precisa do mod Serene Seasons
  instalado pra funcionar de verdade), Placar (scoreboard)
- Prioridade (numero menor = checado primeiro)

Existe uma entrada fixa chamada "Casa" que nunca pode ser apagada - serve de
fallback quando nenhuma outra condicao bate. Entradas com condicao e/ou dia
da semana marcado sempre tem prioridade sobre entradas sem nenhum dos dois,
nao importa o numero de prioridade.

O NPC agora tambem abre portas de madeira sozinho no caminho ate a rotina
(a mesma IA que os Aldeões usam) - nao fica mais travado se a casa ou o
trabalho estiver atras de uma porta fechada.

O NPC tambem vira a cabeca pro jogador mais proximo automaticamente (raio
de 8 blocos), entao se voce chegar por tras dele parado ele "percebe" e
olha pra voce, sem precisar interagir.

Quando voce abre a conversa/menu com um NPC, ele para de andar (rotina ou
"anda por perto") enquanto voce estiver interagindo - volta a se mover
sozinho quando voce fecha a conversa e se afasta, ou depois de um tempo
sem novidade (nao trava pra sempre caso o jogo nao perceba que voce
fechou a tela).


--------------------------------------------------
5. RELACIONAMENTO
--------------------------------------------------

Duas sub-abas:

AMIZADE
- Liga/desliga o sistema de amizade
- Pontuacao maxima
- Limiares dos 6 niveis (Estranho -> Melhor Amigo)
- De onde vem o ganho de pontos: dialogo / presentes / quests (cada um pode
  ser ligado/desligado)
- Se pode perder pontos ou nao
- Limite diario de ganho (0 = sem limite)

ROMANCE (so aparece se "Permitir Romance" estiver ligado)
- Item de namoro e item de casamento (o id do item, ex: livingtales:bouquet)
- Pontuacao minima de amizade pra poder namorar
- Pontuacao minima de romance pra poder casar

Tudo isso e por NPC (cada NPC pode ter regras diferentes) e o progresso e
salvo por jogador (nao e compartilhado entre jogadores diferentes).


--------------------------------------------------
6. QUESTS
--------------------------------------------------

Lista de quests do NPC, cada uma com 9 abas de configuracao:

1. Geral - id, nome, descricao, categoria (Principal/Secundaria/Diaria/
   Evento), repetivel, cooldown de repeticao, prioridade
2. Objetivos - o que precisa fazer: coletar/entregar item, matar entidade,
   conversar com NPC, visitar coordenada. Pode marcar "precisa completar
   todos" ou "qualquer um basta"
3. Condicoes - o que precisa ser verdade pra quest aparecer disponivel (10
   tipos: quest concluida, reputacao minima, nivel, dimensao, item, horario,
   estacao, clima, placar, tag)
4. Etapas - reservado pra versoes futuras (multi-etapas), ainda nao
   funcional
5. Recompensas - item, XP, reputacao, comando, efeito, conquista, ou
   desbloquear outra quest
6. Falha - o que faz a quest falhar (tempo limite, NPC morrer, jogador
   morrer) e o que acontece quando falha (reiniciar, cancelar, bloquear pra
   sempre, reduzir reputacao)
7. Dialogos - o texto que o NPC fala em cada estado da quest (disponivel /
   em andamento / pronta pra entregar / concluida)
8. Comandos - comandos executados quando o jogador aceita a quest
9. Avancado - prioridade e cooldown

No jogo, o jogador ve as quests clicando em "Quests" no menu do NPC: abre um
submenu com Principal / Secundaria / Diaria / Evento / Concluidas, cada
categoria com lista paginada (7 por pagina).


--------------------------------------------------
7. DIALOGOS
--------------------------------------------------

8 categorias de fala normal (clicaveis pelo jogador no menu de conversa):
Cumprimentar, Conversar, Contar Piada, Contar Historia, Abracar, Flertar,
Beijar, Convidar para minha casa.

Mais 3 categorias automaticas (nao aparecem no menu de conversa, disparadas
sozinhas quando o jogador da um presente ao NPC - ver secao 3): Presente que
Gosta, Presente que Desgosta, Presente Neutro.

Dentro de cada categoria voce pode adicionar quantas falas quiser. Cada fala
tem:

- Texto
- Peso (chance de ser escolhida entre falas empatadas em prioridade)
- Prioridade (falas de prioridade maior sempre ganham das menores)
- Condicoes (mesmo sistema usado na loja - 23 tipos: amizade minima/maxima,
  melhor amigo, namorando, alma gemea, casado, quest ativa/concluida/
  falhada, periodo do dia, clima, estacao, dia da semana, rotina ativa
  (o NPC precisa estar numa rotina especifica, ou qualquer uma se deixar em
  branco - use o mesmo nome da rotina na aba Rotina), bioma, dimensao, perto
  de coordenada, dentro/fora de casa, item, conquista, placar, tag, nivel).
  Quests tem um conjunto parecido de condicoes de desbloqueio, mas separado
  (inclui Horario/Estacao/Dia da semana/Clima/Placar/Tag/Reputacao/Nivel/
  Dimensao/Item/Quest concluida).

O servidor escolhe: entre as falas com condicoes satisfeitas, pega as de
maior prioridade, e sorteia por peso se tiver mais de uma empatada.

Todo NPC ja nasce com uma fala padrao (sem condicao) em cada categoria, pra
nao ficar mudo - voce pode adicionar variacoes por cima.


--------------------------------------------------
8. LOJA
--------------------------------------------------

A aba "Loja" em si pode ser desabilitada, ou so aparecer sob condicao:
editor do NPC -> Perfil -> "Aba Loja: Sim/Nao" (liga/desliga a opcao
"Loja" no menu do jogador) + "Condicoes da Loja" (mesmo sistema de 23
tipos - por exemplo, usar "Rotina ativa: Trabalho" pra loja so aparecer
enquanto o NPC estiver na rotina de trabalho, e sumir quando ele estiver
na rotina de casa). Por padrao vem habilitada sem condicoes, igual sempre
foi.

Botao "Loja" no editor abre: Produtos (o que o NPC vende) | Ofertas de
Recompra (o que o NPC compra do jogador). Cada um tem categorias fixas:
Ferramentas, Armaduras, Comida, Decoracao, Ingredientes, Magia, Animais,
Diversos, Terreno (essa ultima e pra organizar venda de terrenos e upgrades
de estrutura, ver abaixo).

A tela de edicao de um produto (ou oferta de recompra) pode ficar mais alta
que a tela do jogo quando varias opcoes estao ativadas ao mesmo tempo (ex:
"Nasce estrutura" com deslocamento manual) - nesse caso ela vira uma lista
com scroll (roda do mouse ou botoes ^/v no topo), mostrando "X-Y de N" pra
indicar quantos campos tem no total.

PRODUTO NORMAL
- Nome (so aparece pra voce, no editor - use pra organizar, ex: "Kit
  Porao")
- Item de exibicao (icone): o id de um item so pra aparecer como icone na
  loja pro jogador. Deixe vazio pra usar o proprio item vendido como icone
  (comportamento padrao) - util quando o "item vendido" e algo que nao faz
  sentido mostrar (ex: um item de comando/estrutura), ai voce escolhe outro
  item so pra representar visualmente.
- Item vendido + quantidade
- Preco: um numero em Cobre (a moeda base). O campo mostra embaixo o preco
  convertido pra Platina/Ouro/Prata/Cobre automaticamente, so pra
  conferencia (ex: digitar 12550 mostra "= 1 Ouro, 25 Prata, 50 Cobre").
  Conversao: 100 Cobre = 1 Prata, 100 Prata = 1 Ouro, 100 Ouro = 1 Platina.
  O jogador pode pagar com QUALQUER combinacao das 4 moedas (nao precisa
  ter o troco exato) - o mod entende que 1 moeda de Ouro vale 100 de Prata
  e da o troco automatico na moeda mais alta possivel.
- Estoque: Infinito / Limitado / Diario (renova todo dia) / Semanal (renova
  toda semana) / Manual (so voce reabastece editando)
- Prioridade / Ordem de exibicao
- Ocultar quando bloqueado (cadeado visivel vs esconder o produto)
- Descricao (aparece pro jogador)
- Condicoes (mesmo sistema de 23 tipos dos dialogos - inclui Dia da semana e
  Rotina ativa)

VENDE TERRENO (precisa do mod Lumeria Territories instalado)
Ative "Vende terreno" e digite o NOME do terreno (igual ao que voce usou em
/territory create). O preco mostrado e cobrado e sempre o que esta
configurado no proprio terreno (via /territory sell no Lumeria) - nao da
pra configurar um preco diferente aqui, de proposito, pra nunca
desincronizar. No Lumeria, esse preco pode ser em itens especificos OU num
valor fixo em moeda (Cobre) - dos dois jeitos aparece certo aqui, sem
precisar configurar nada extra.

NASCE ESTRUTURA AO COMPRAR (funciona em qualquer produto, com ou sem venda
de terreno)
Ative e escolha o nome do arquivo .nbt (ver secao 9). Duas opcoes de
posicao:
  - "Original da captura": nasce exatamente onde voce tirou a estrutura com
    a vara, automatico, sem digitar nada.
  - "Deslocamento manual": voce digita X/Y/Z relativos a onde o JOGADOR
    esta no momento da compra (util pra coisas como um "upgrade" que deve
    nascer perto de quem comprou, tipo um porao embaixo da casa dele).

Pro jogador, a loja abre com um layout tipo RPG: categorias a esquerda,
grade de icones no meio, painel de detalhe (icone grande, descricao, preco,
botao Comprar/Vender) a direita. Tem uma barra de busca acima da grade pra
filtrar por nome, e a lista de categorias so mostra as que tem pelo menos um
produto (ou oferta de recompra, no modo Vender) configurado - categorias
vazias somem sozinhas.


--------------------------------------------------
9. ESTRUTURAS (.nbt)
--------------------------------------------------

CAPTURAR UMA ESTRUTURA
1. Pegue a Vara de Estrutura (livingtales:structure_wand)
2. Clique direito num bloco = canto 1
3. Clique direito em outro bloco = canto 2
4. Clique direito de novo = abre janela: digite um nome e clique "Salvar
   .nbt" (ou "Excluir selecao" pra descartar)

O arquivo vai pra: config/livingtales/structures/<nome>.nbt
Limite de tamanho: 64x64x64 blocos.

A estrutura ja salva sozinha a coordenada exata de onde foi capturada -
por isso, no produto da loja, a opcao "posicao original" funciona sem
precisar configurar nada.

Pra abrir a pasta de estruturas direto do jogo, tem um botao "Abrir pasta"
na tela de edicao do produto (quando "Nasce estrutura" esta ativado).


--------------------------------------------------
10. IMPORTAR / EXPORTAR NPC
--------------------------------------------------

EXPORTAR: no editor, clique "Exportar", de um nome ao arquivo. Salva TODA a
configuracao do NPC (perfil, rotina, quests, loja, relacionamento,
dialogos) em config/livingtales/npc_exports/<nome>.nbt. NAO salva dados de
progresso por jogador (relacoes, quests em andamento, estoque) - e um
molde, nao um "save" completo.

IMPORTAR: no editor de OUTRO NPC, clique "Importar", escolha um arquivo da
lista. Aplica toda a configuracao exportada nesse NPC (sobrescreve o que
ele tinha).

As duas telas tem um botao "Abrir pasta" pra achar os arquivos rapido.


--------------------------------------------------
11. INTEGRACAO COM LUMERIA TERRITORIES (opcional)
--------------------------------------------------

So funciona se o mod Lumeria Territories estiver instalado junto. Sem ele,
o toggle "Vende terreno" nos produtos simplesmente nao faz nada (o mod
continua funcionando normal pro resto).

Fluxo tipico:
1. No Lumeria: /territory wand -> selecionar area -> /territory create
   <nome> <tipo>
2. /territory sell <nome> <item> <quantidade> (define o preco)
3. Na Villa NPC: editor do NPC -> Loja -> Produtos -> categoria -> novo
   produto -> ative "Vende terreno" -> digite o mesmo <nome>
4. Jogador compra pela loja do NPC -> posse do terreno transfere

ABA "PROPRIEDADES" (cobrador de impostos)
Tambem precisa do Lumeria Territories instalado, e alem disso o territorio
precisa ter imposto configurado no Lumeria (/territory tax ...). Assim como
o preco de venda, o valor do imposto pode ser em itens ou em moeda (Cobre)
- os dois aparecem certo na aba, sem configuracao extra.

No editor do NPC -> Perfil, ative "Aba Propriedades (cobrador de impostos)".
Isso faz aparecer uma opcao extra "Propriedades" no menu do jogador quando
ele fala com esse NPC (util pra um NPC tipo "prefeito" ou "cobrador"). Logo
abaixo do toggle tem "Condicoes das Propriedades" (mesmo sistema de 23
tipos usado na Loja) - a aba so aparece se o toggle estiver ligado E todas
as condicoes baterem (sem condicoes = so depende do toggle, como sempre
foi).

Nessa aba o jogador ve TODOS os territorios que ele possui (nao so os
vendidos por esse NPC), com status colorido:
- Em dia (verde)
- Vence em breve / Vence hoje (amarelo)
- Atrasado (vermelho)

A lista fica ordenada com os atrasados primeiro. Clicando em uma
propriedade abre os detalhes (tipo, status, proximo vencimento ou valor
devido, politica de atraso, pagamentos perdidos) e um botao "Pagar Taxa"
que paga em nome do jogador (mesma logica do comando /territory tax pay).


--------------------------------------------------
12. SISTEMA DE BANCO
--------------------------------------------------

No editor do NPC -> Perfil, ative "Aba Banco (banqueiro)". Isso faz
aparecer uma opcao extra "Banco" no menu do jogador quando ele fala com
esse NPC (util pra um NPC tipo "banqueiro" ou "tesoureiro"). Logo abaixo
tem "Condicoes do Banco" (mesmo sistema de 23 tipos usado na Loja e nas
Propriedades) - a aba so aparece se o toggle estiver ligado E todas as
condicoes baterem.

A conta bancaria e UNICA por jogador, compartilhada entre TODOS os NPCs
com essa aba ativada (nao e um cofre por NPC) - depositar num banqueiro e
sacar em outro funciona normalmente.

Na tela principal do Banco: saldo atual (quebrado em Platina/Ouro/Prata/
Cobre) + botoes "Depositar" e "Sacar".

DEPOSITAR: mostra quantas moedas de cada tipo voce tem no inventario, com
um campo pra digitar a quantidade a depositar em cada uma (botao
"Depositar" por moeda) e um botao "Depositar Tudo" que deposita tudo de
uma vez. Deposito nunca tem taxa.

SACAR: mostra a quebra do saldo do banco por moeda, com um campo pra
digitar a quantidade a sacar em cada uma (botao "Sacar" por moeda). Se o
NPC tiver uma "Taxa de saque" configurada (editor -> Perfil, ao lado do
toggle da aba Banco), ela aparece no topo da tela e e descontada em cada
saque.

Ao contrario do Depositar, nao tem "Sacar Tudo" - saque e sempre por
moeda/quantidade especifica.


--------------------------------------------------
13. DICAS RAPIDAS
--------------------------------------------------

- Toda tela de lista com scroll aceita rolar o mouse.
- "Voltar" descarta o que voce nao salvou explicitamente em campos de
  texto; adicionar/remover itens de lista ja salva na hora.
- Se o jogo travar ao compilar/rodar com erro de "stale outputs", e o
  OneDrive prendendo o build - normal, so questao de tentar de novo.
- Nomes de terreno e de estrutura sao livres, mas evite acentos e
  caracteres especiais (o mod limpa automaticamente pra virar nome de
  arquivo, mas fica mais previsivel se voce ja usar so letras/numeros/
  underscore).
