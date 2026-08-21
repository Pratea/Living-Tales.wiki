==================================================
LIVING TALES - TUTORIAL DE USO
==================================================

Este e um guia de referencia rapida pra configurar NPCs no mod Living Tales.
Tudo e feito em jogo, sem precisar editar arquivo nenhum (exceto pra colocar
skins/estruturas nas pastas certas).


--------------------------------------------------
**1. ITENS DO MOD**
--------------------------------------------------

- Vara de Edicao (livingtales:npc_editor)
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
  em Cobre (a moeda base - ver secao 14) e o jogador pode pagar com qualquer
  combinacao das 4 moedas, recebendo troco automatico. Fora da loja, essas
  moedas continuam sendo itens comuns normais (podem ser guardadas, dadas,
  etc.).

- Mapa (livingtales:map)
  Usar (clique direito) em qualquer lugar: marca aquela posicao como "sua
  casa" (por jogador, por mundo). Usado quando voce convida um NPC pra ir
  ate voce - ele vai pra esse ponto salvo, nao pra onde voce estava no
  momento do convite.

- Vara de Estrutura (livingtales:structure_wand)
  Ver secao 15.

- Editor de Rotas (livingtales:path_editor)
  Item admin-only, sem receita (pegue com /give). Ver secao 16.

- Poster (livingtales:poster)
  Craft: 1 Papel + 1 Corante Preto. Usar numa parede de tabuas solta 3x2
  transforma ela num Mural de Quests. Ver secao 9.


--------------------------------------------------
**2. ABRINDO O EDITOR DE UM NPC**
--------------------------------------------------

Segure a Vara de Edicao e clique direito no NPC. Abre a tela principal com:

- Nome + cor do nome (editaveis)
- Pratinho de preview do NPC + botao "Carregar Skin"
- Botao "Excluir" (apaga o NPC, sem confirmacao dupla - cuidado)
- Grid de botoes: Quests | Loja | Perfil | Rotina | Relacionamento |
  Dialogos | Importar | Exportar | Inventario | Combate

Tudo que voce mexe dentro de uma aba e salvo automaticamente ao clicar em
"Salvar" (ou ao adicionar/remover itens de listas, que salvam na hora).


--------------------------------------------------
**3. PERFIL**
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
desgosta / neutro) e configuravel na aba Dialogos (secao 10) - sao 3
categorias novas la, com variacoes, peso e condicoes iguais as outras.

Um botao "Servicos do NPC" abre uma tela separada com as abas de acesso do
jogador (Loja, Propriedades, Banco, Quest Manager, Inventario, Seguir) - ver
secao 4.


--------------------------------------------------
**4. SERVICOS DO NPC**
--------------------------------------------------

Reune num so lugar os toggles de acesso do jogador que antes ficavam soltos
no Perfil (fica menos poluido). Cada aba tem seu proprio toggle Sim/Nao +
botao de Condicoes (mesmo sistema de 23 tipos usado na Loja/Dialogos) que
decide quando aquela opcao aparece pro jogador no menu do NPC. As abas sao:

- Loja (secao 14)
- Propriedades / cobrador de impostos (secao 18 - precisa do Lumeria
  Territories)
- Banco / banqueiro (secao 19), incluindo o campo "Taxa de saque %"
- Quest Manager (secao 8)
- Inventario (secao 11) - acesso do jogador ao inventario do NPC
- Seguir (secao 13), incluindo o preco em Cobre e a opcao "Luta com
  monstros ao seguir"

Botoes "Voltar" e "Salvar" no topo, igual as outras telas.


--------------------------------------------------
**5. ROTINA**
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
trabalho estiver atras de uma porta fechada. Pra distancias longas, o NPC
tambem pode usar uma rede de pontos de rota desenhada por voce (ver secao
16) em vez de so tentar achar caminho sozinho.

O NPC tambem vira a cabeca pro jogador mais proximo automaticamente (raio
de 8 blocos), entao se voce chegar por tras dele parado ele "percebe" e
olha pra voce, sem precisar interagir.

Quando voce abre a conversa/menu com um NPC, ele para de andar (rotina ou
"anda por perto") enquanto voce estiver interagindo - volta a se mover
sozinho quando voce fecha a conversa e se afasta, ou depois de um tempo
sem novidade (nao trava pra sempre caso o jogo nao perceba que voce
fechou a tela). O mesmo bypass acontece se o NPC entrar em combate (secao
12) ou estiver te seguindo (secao 13) - a rotina sempre cede nesses casos.


--------------------------------------------------
**6. RELACIONAMENTO**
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
**7. QUESTS**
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
5. Recompensas - item, XP, reputacao, comando, efeito, conquista,
   desbloquear outra quest, ou dinheiro (Cobre - conta pra estatistica
   money_earned igual dinheiro ganho vendendo na loja; na tela do jogador
   aparece como icones das moedas, ex: 101 Cobre vira 1 Prata + 1 Cobre)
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

ORIGEM E DESTINO
Alem das 9 abas acima, cada quest tem uma tela extra "Origem/Destino" com 2
campos que ciclam ao clicar:

- Origem: "NPC" (a quest so aparece nesse NPC especifico, do jeito de
  sempre) ou "Mural de Quests" (a quest TAMBEM passa a aparecer pro mundo
  todo: no Mural de Quests fisico - secao 9 - e na aba Quest Manager de
  qualquer NPC - secao 8).
- Destino: "Mesmo NPC" (tem que entregar pro mesmo NPC que deu, padrao),
  "Quest Manager" (pode entregar em QUALQUER NPC que tenha a aba Quest
  Manager ativada, nao importa quem deu a quest) ou "NPC Especifico" (tem
  que entregar num outro NPC escolhido por voce - aparece um botao extra
  "NPC de Entrega" que abre uma lista de todos os NPCs carregados pra
  escolher).

Isso permite montar quests do tipo "aceite com o NPC A, entregue no NPC B".


--------------------------------------------------
**8. QUEST MANAGER**
--------------------------------------------------

Uma aba extra, opcional, que transforma o NPC num "balcao" de quests do
mundo todo - nao so as quests dele mesmo. Liga em Perfil -> Servicos do
NPC -> "Aba Quest Manager: Sim/Nao" + Condicoes (secao 4).

Pro jogador, aparece uma opcao "Quest Manager" no menu do NPC, com 3
sub-abas:

- Disponiveis: toda quest de ORIGEM "Mural de Quests" (secao 7) disponivel
  pro jogador, de QUALQUER NPC carregado no mundo (nao so o que esta na sua
  frente). Clicar numa quest mostra descricao/objetivos/recompensas + botao
  "Aceitar".
- Em Andamento: toda quest que o jogador ja aceitou (de qualquer NPC), em
  andamento ou pronta pra entregar - so consulta, nao tem botao de acao.
- Entregar: toda quest pronta pra entregar cujo DESTINO (secao 7) seja
  "Quest Manager" - aparece um botao "Entregar".

Cada lista pagina de 7 em 7, com linhas de proxima/pagina anterior. Nao tem
checagem de distancia nenhuma - o NPC dono da quest pode estar em qualquer
lugar do mundo carregado.


--------------------------------------------------
**9. QUEST BOARD (MURAL DE QUESTS)**
--------------------------------------------------

Um bloco fisico multi-tile que qualquer jogador pode formar, sem precisar de
comando nem NBT - so com o item Poster (secao 1).

COMO CRIAR
1. Construa uma parede solta de tabuas (qualquer tipo de madeira) de 3
   blocos de largura por 2 de altura por 1 de espessura, em qualquer lugar
   do mundo.
2. Clique direito em qualquer um desses 6 blocos com um Poster na mao.
3. Se a parede formar um retangulo 3x2 valido no plano clicado, ela vira um
   Mural de Quests (consome 1 Poster, exceto em modo criativo) - o bloco de
   baixo no meio vira o "controlador" que renderiza o mural completo, os
   outros 5 viram blocos invisiveis que so repassam o clique pro
   controlador.

COMO USAR
Clicar no mural (em qualquer um dos 6 blocos) abre a tela "Quest Board",
listando toda quest de ORIGEM "Mural de Quests" disponivel pro jogador, de
QUALQUER NPC carregado no mundo - exatamente a mesma lista da aba
"Disponiveis" do Quest Manager (secao 8). Clicar numa quest mostra os
detalhes + botao "Aceitar". O mural so aceita quests, nao tem aba de
entrega (pra entregar, use o proprio NPC ou uma aba Quest Manager - secao
8). Se nao tiver nenhuma quest disponivel, mostra "Nenhuma quest publicada
no momento."


--------------------------------------------------
**10. DIALOGOS**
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
**11. INVENTARIO DO NPC**
--------------------------------------------------

O NPC tem um inventario proprio, igual jogador: 6 slots de equipamento
(capacete/peitoral/pernas/botas/mao principal/mao secundaria) + 27 slots de
itens gerais.

ARMADURA E ARMA
Equipar o NPC afeta o combate de verdade: a arma define o dano de ataque, a
armadura reduz o dano recebido - nao e so visual (tambem aparece no modelo
do NPC).

ACESSO
Editor do NPC -> Inventario (botao no grid principal) sempre abre o
inventario completo (admin). Pra liberar acesso ao JOGADOR: Perfil ->
Servicos do NPC -> "Aba Inventario: Sim/Nao" + Condicoes (secao 4) - com
isso, aparece uma opcao "Inventario" no menu do NPC pro jogador (respeitando
as condicoes, ex: amizade minima).

A tela mostra os 6 slots de equipamento + os 27 slots gerais, com seu
proprio inventario embaixo pra arrastar itens entre os dois.


--------------------------------------------------
**12. COMBATE**
--------------------------------------------------

Editor do NPC -> Combate (botao no grid principal).

MODO DE COMBATE (ciclos ao clicar)
- Desativado: NPC nunca entra em combate sozinho.
- Revidar: so briga se for atacado (nao ataca por conta propria).
- Guarda: ataca monstros hostis por conta propria, ao avista-los.
- Fugir: foge de monstros hostis proximos em vez de lutar.

IMORTAL (Sim/Nao)
NPC nao recebe dano nenhum, de nada, quando ligado.

REVIDE PERMANENTE CONTRA JOGADOR (funciona independente do Modo de Combate
acima)
- "% de vida para revidar permanente" (0 = desativado): se um jogador bater
  no NPC e a vida dele cair abaixo desse percentual, o NPC passa a
  perseguir e atacar ESSE jogador especificamente ate ele morrer ou passar
  o tempo configurado abaixo - nao importa o Modo de Combate geral.
- "Esquecer apos (minutos)" (0 = so esquece quando o jogador morrer, tipo
  Iron Golem): depois desse tempo, o NPC para de perseguir aquele jogador.

Fora essas opcoes configuraveis, o NPC agora tambem:
- Regenera vida sozinho quando fica um tempo sem levar dano e sem alvo de
  combate (fora de combate).
- Usa arco automaticamente se tiver um equipado na mao, com flechas
  infinitas (nao gasta do inventario).
- Mostra a armadura e a arma equipadas visualmente no proprio modelo.


--------------------------------------------------
**13. SEGUIR**
--------------------------------------------------

Faz o NPC te acompanhar, dando bypass total na rotina dele (incluindo
dormir e vaguear) enquanto estiver seguindo.

ACESSO
Perfil -> Servicos do NPC -> "Aba Seguir: Sim/Nao" + preco em Cobre (0 =
gratis, cobrado uma unica vez ao comecar a seguir) + Condicoes (secao 4).
Com isso, aparece um botao (na aba "Conversar", nao no menu principal) que
comeca mostrando "Me siga" e vira "Pare de me seguir" assim que voce clica -
e o mesmo botao o tempo todo, so o texto muda.

COMPORTAMENTO
- Anda na sua velocidade normal, ou mais rapido se voce estiver correndo.
- Se ficar mais de 15 blocos de distancia (atravessou um portal, entrou num
  barco, etc.), o NPC teleporta direto pra perto de voce em vez de andar.
- "Pare de me seguir" teleporta o NPC direto de volta pra posicao da
  rotina (nao anda ate la).

COMBATE AO SEGUIR
Servicos do NPC -> "Luta com monstros ao seguir: Sim/Nao" (ao lado do
toggle de Seguir):
- Sim: enquanto te segue, se ele avistar um monstro hostil (respeitando o
  Modo de Combate geral - secao 12), ele para de seguir e vai atacar.
- Nao (padrao): ele ignora completamente qualquer monstro/ataque enquanto
  te segue, so continua te acompanhando.


--------------------------------------------------
**14. LOJA**
--------------------------------------------------

A aba "Loja" em si pode ser desabilitada, ou so aparecer sob condicao:
editor do NPC -> Perfil -> Servicos do NPC (secao 4) -> "Aba Loja: Sim/Nao"
(liga/desliga a opcao "Loja" no menu do jogador) + "Condicoes da Loja"
(mesmo sistema de 23 tipos - por exemplo, usar "Rotina ativa: Trabalho" pra
loja so aparecer enquanto o NPC estiver na rotina de trabalho, e sumir
quando ele estiver na rotina de casa). Por padrao vem habilitada sem
condicoes, igual sempre foi.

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
- Item vendido + quantidade (se tiver JEI instalado, da pra arrastar o
  item direto da lista do JEI e soltar em cima do campo pra preencher o id
  automatico, sem digitar)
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
Ative e escolha o nome do arquivo .nbt (ver secao 15). Duas opcoes de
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

ADICIONAR EM MASSA (precisa de JEI): na lista de produtos de uma
categoria, botao "+ Adicionar em massa (JEI)" abre uma tela com uma zona
de soltar itens, um preco e uma quantidade (aplicados iguais a todos).
Arraste da lista do JEI um item de cada vez pra zona - cada um vai
entrando numa lista de itens preparados (com botao "X" pra tirar algum
antes de confirmar). Quando terminar, "Criar todos" cria um produto novo
pra cada item da lista, todos com o mesmo preco/quantidade configurados,
prontos pra ajustar individualmente depois se precisar. Pensado pra vender
uma aba inteira de um mod (ex: um mod de moveis com ~100 itens) sem
digitar item por item, mas ainda escolhendo manualmente quais entram.


--------------------------------------------------
**15. ESTRUTURAS (.nbt)**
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
**16. EDITOR DE ROTAS / CAMINHOS**
--------------------------------------------------

Item admin-only, sem receita (pegue com /give livingtales:path_editor),
usado pra desenhar uma rede de pontos de rota que ajuda o NPC a andar
longas distancias na rotina (ele passa a pular de ponto em ponto conectado
em vez de so tentar achar caminho bloco a bloco sozinho).

Segurando o item, todos os pontos e conexoes ja existentes aparecem
desenhados no mundo (cubos e linhas), sozinho, sem precisar abrir tela
nenhuma.

- Clique direito no chao: cria um ponto novo ali (ou seleciona um ja
  existente, se tiver um a menos de 1.5 blocos de distancia). Se voce ja
  tinha um ponto selecionado de um clique anterior, o novo ponto ja nasce
  conectado a ele - clicando varias vezes seguidas voce desenha uma
  corrente de pontos conectados em sequencia.
- Shift + clique direito perto de um ponto: remove esse ponto (e todas as
  conexoes dele).
- Shift + clique direito longe de qualquer ponto: so cancela o
  encadeamento atual, sem apagar nada - o proximo clique normal comeca uma
  corrente nova, desconectada da anterior.

Nao precisa fazer nada especifico pro NPC usar a rota - ele mesmo escolhe o
caminho mais curto pela rede quando a rotina exigir uma distancia longa.


--------------------------------------------------
**17. IMPORTAR / EXPORTAR NPC**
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
**18. INTEGRACAO COM LUMERIA TERRITORIES (opcional)**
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

No editor do NPC -> Perfil -> Servicos do NPC (secao 4), ative "Aba
Propriedades (cobrador de impostos)". Isso faz aparecer uma opcao extra
"Propriedades" no menu do jogador quando ele fala com esse NPC (util pra
um NPC tipo "prefeito" ou "cobrador"). Logo abaixo do toggle tem "Condicoes
das Propriedades" (mesmo sistema de 23 tipos usado na Loja) - a aba so
aparece se o toggle estiver ligado E todas as condicoes baterem (sem
condicoes = so depende do toggle, como sempre foi).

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
**19. SISTEMA DE BANCO**
--------------------------------------------------

No editor do NPC -> Perfil -> Servicos do NPC (secao 4), ative "Aba Banco
(banqueiro)". Isso faz aparecer uma opcao extra "Banco" no menu do jogador
quando ele fala com esse NPC (util pra um NPC tipo "banqueiro" ou
"tesoureiro"). Logo abaixo tem "Condicoes do Banco" (mesmo sistema de 23
tipos usado na Loja e nas Propriedades) - a aba so aparece se o toggle
estiver ligado E todas as condicoes baterem.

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
NPC tiver uma "Taxa de saque" configurada (editor -> Perfil -> Servicos do
NPC, ao lado do toggle da aba Banco), ela aparece no topo da tela e e
descontada em cada saque.

Ao contrario do Depositar, nao tem "Sacar Tudo" - saque e sempre por
moeda/quantidade especifica.


--------------------------------------------------
**20. HALL OF LEGENDS, ESTATISTICAS E RANKINGS**
--------------------------------------------------

Tres sistemas separados, todos administrados por comando (OP, nivel 2):

ESTATISTICAS DE JOGADOR: cada jogador acumula automaticamente numeros como
dinheiro ganho/gasto, itens comprados/vendidos, quests completadas, chefes
derrotados, mortes, blocos quebrados/colocados, dimensoes visitadas, peixes
pescados, colheitas colhidas, arvores cortadas e distancia percorrida - sem
nada pra configurar, e tudo automatico (compras/vendas em loja, entrega de
quest, e uma serie de eventos do proprio Minecraft).

Comandos de debug:
  /livingtales stats set <jogador> <chave> <valor>
  /livingtales stats get <jogador> <chave>
  /livingtales stats top <chave> <quantidade>

RANKINGS: le as estatisticas acima e monta um Top N. Rode
"/livingtales rankings" pra abrir uma tela onde voce liga/desliga quais
estatisticas ficam "visiveis" (pensado pra uma futura vitrine de rankings
dentro do jogo - por enquanto o unico jeito de consultar e pelo comando
"stats top" acima).

HALL OF LEGENDS: registros PERMANENTES de "primeiro jogador a completar X"
(ex: primeira campanha Vanilla, primeiro chefe do Aether, etc). Uma vez que
uma categoria tem um dono, ela nunca e sobrescrita automaticamente - nem
rodando o comando de novo pra mesma categoria.

Rode "/livingtales hall" (sem argumentos) pra abrir a tela de administracao:
mostra as categorias ja premiadas + o nome de quem ganhou, e tem um campo
de texto pra digitar uma categoria nova (pode ser qualquer nome) seguido
de "Escolher Jogador", que abre a lista de jogadores online pra premiar.
A skin real do jogador escolhido (a skin oficial da conta, nao uma skin
customizada do mod) e buscada uma unica vez na Mojang no momento do
registro e fica salva permanentemente com o recorde.

Tambem existem os comandos de debug equivalentes:
  /livingtales hall set <categoria> <jogador>
  /livingtales hall get <categoria>

CATEGORIAS AUTOMATICAS (objetivos): alem de premiar manualmente, uma categoria
pode ter "objetivos" configurados - quando o PRIMEIRO jogador satisfizer
todos eles (ou qualquer um deles, dependendo do modo escolhido), o mod
premia esse jogador sozinho, sem precisar de admin. Na tela "/livingtales
hall", digite o nome da categoria e clique em "Configurar Objetivos da
Categoria Digitada" (ou, pra categoria que ja aparece na lista, use o botao
"Objetivos" ao lado dela). Abre a mesma tela de objetivos das quests, com
tres tipos disponiveis:
  - Ter Item: jogador precisa ter X de um item no inventario (ex:
    minecraft:nether_star).
  - Matar Entidade: jogador precisa matar X de uma entidade (ex:
    minecraft:ender_dragon, ou o id de um chefe modado como
    aether:sun_spirit).
  - Placar (Scoreboard): jogador precisa ter pontuacao >= X num objetivo de
    scoreboard vanilla (/scoreboard objectives add ...).
O botao "Complete when: All/Any" alterna entre "precisa completar todos os
objetivos" e "qualquer um deles ja vale". Categorias com objetivos ainda
podem ser premiadas manualmente a qualquer momento - vale o que acontecer
primeiro.

Ja vem com uma tag de chefes pre-populada (blocos/entidades modadas do seu
pacote de mods - Aether, Twilight Forest, Mowzie's Mobs, L_Ender's
Cataclysm) em data/livingtales/tags/entity_types/boss_mobs.json, usada
tanto pela estatistica "bosses_defeated" quanto disponivel pra usar em
objetivos do tipo "Matar Entidade".

CATEGORIA PRA "QUEM ESTA EM 1 LUGAR" (ex: money_earned): os objetivos
(Ter Item/Matar Entidade/Placar) NAO enxergam as Estatisticas de Jogador
(money_earned, quests_completed, etc) - aquilo e o sistema de Rankings,
que e completamente separado. Pra premiar quem esta no topo de uma
estatistica AGORA, use o campo "Chave da estatistica" (na mesma tela
"/livingtales hall", do lado do campo de categoria) + botao "Premiar
Lider do Ranking". Isso e um retrato do momento - se outro jogador
ultrapassar depois, a categoria ja estara travada com quem venceu antes
(Hall of Legends nunca muda de dono sozinho). Equivalente por comando:
  /livingtales hall snapshot <categoria> <chave_da_estatistica>

PLAYER MANNEQUIN (item/bloco): um manequim que exibe a skin real de quem
ganhou uma categoria do Hall of Legends. Pegue o item "Manequim de
Jogador" (/give) e coloque no chao. Como OP, agache e clique com o botao
direito no manequim ja colocado pra abrir a tela de vincular categoria -
digite o nome exato da categoria (a mesma usada no Hall of Legends) e
salve. Qualquer jogador clicando normalmente (sem agachar) no manequim ve
uma tela somente-leitura com nome, data da conquista e idade do mundo na
epoca. Se a categoria ainda nao foi premiada, o manequim fica sem skin
visivel ate alguem ganhar aquela categoria - nao precisa recolocar o
bloco depois, ele sempre mostra o titular atual.

Categoria com problema? Cada categoria (na lista da tela ou digitada no
campo) tem um botao "X" do lado pra remover ela por completo (titular
premiado e objetivos configurados, os dois juntos) - util pra corrigir
teste/engano, ja que normalmente o Hall of Legends nunca deixa trocar de
dono sozinho. Equivalente por comando:
  /livingtales hall remove <categoria>

QUADRO DE RANKING (item/bloco "livingtales:ranking_board"): mostra o Top N
de qualquer estatistica, ao vivo (os numeros sao sempre lidos na hora que
alguem abre o quadro, nunca ficam desatualizados). Pegue o item, coloque
no chao, agache e clique com o botao direito (OP) pra configurar: digite a
chave da estatistica (ex: money_earned, quests_completed, bosses_defeated)
e quantos colocados exibir (padrao 10). Qualquer jogador clicando normal
(sem agachar) ve a lista atual, centralizada, com o nome amigavel da
estatistica no cabecalho (ex: "Money Earned" em vez de "money_earned").


--------------------------------------------------
**21. DICAS RAPIDAS**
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
- Editor de Rotas e Vara de Estrutura sao ferramentas admin-only: nao tem
  receita nem aparecem na criativa, pegue com /give.
