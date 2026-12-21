
# Proposta de design: A Turma que Cuida

[← Apresentação do projeto](../README.md) · [Entendimento do projeto](perguntas-projeto.md)

Este é o documento de design escrito antes da construção, em 18/12/2026. Ele explica de onde vem cada decisão do jogo. O que foi efetivamente construído está no [README](../README.md); o recorte abaixo foi depois ampliado para as seis missões da versão 2.

## Resumo
A proposta é um jogo no Roblox para crianças de 6 a 13 anos que ensina a reconhecer situações de risco de violência sexual, acolher um amigo e pedir ajuda a um adulto de confiança. O ponto de partida é o Anuário 2026: quando a vítima tem até 13 anos, 96,1% dos autores são familiares ou conhecidos. Por isso o jogo não ensina a desconfiar de estranhos nem a decidir quem entra. Ensina a ler a situação (segredo, toque fora do cuidado, presente em troca de algo), com regras que valem para qualquer pessoa, inclusive da família.
O formato segue o que as crianças já jogam: um roleplay de vida numa vila, com eventos diários, coleção e sessões sem fim. O jogador é o amigo que ajuda, nunca a vítima. Os jogos do Roblox que anunciam um tema de segurança ou de emoções quase não têm jogadores; os que põem o tema na mecânica, como cuidar de alguém, decolam. O conteúdo vem da cartilha do MP de Minas Gerais, de Pipo e Fifi e da terapia cognitivo-comportamental focada no trauma, e psicólogos infantis precisam validá-lo antes de qualquer teste com crianças.

## O problema: o abuso vem de perto
Em 2025, o Brasil registrou 84.388 vítimas de estupro e estupro de vulnerável, e 60,3% delas tinham até 13 anos. Entre as vítimas de 0 a 13 anos, 96,1% dos autores eram familiares (59,2%) ou conhecidos (36,9%). O perigo principal não é o estranho na internet. É alguém que a criança conhece e, muitas vezes, ama.
| Indicador ([Anuário 2026](https://forumseguranca.org.br/wp-content/uploads/2026/07/anuario-2026-infografico.pdf), dados de 2025) | Número | O que muda no jogo |
|---|---|---|
| Vítimas de estupro e estupro de vulnerável | 84.388; 60,3% até 13 anos; 27,1% de 0 a 9 anos; 87,8% meninas | O público central são crianças de 6 a 13 anos, meninas e meninos |
| Maus-tratos | 38.986 registros; +106,1% de 2021 a 2025; 59,1% das vítimas de 0 a 9 anos | A “situação toda” inclui o clima da casa, não só o abuso sexual |
| Material de abuso sexual infantil na internet | 4.063 vítimas (+25,3%), “pequena amostra do que circula”; 56,8% das vítimas de 12 a 15 anos; 34,2% dos autores eram adolescentes | Para adolescentes: não pedir, não enviar e não repassar imagem íntima |
| Bullying | 4.549 registros (+68,2%); 48% das vítimas de 10 a 13 anos | O jogo também acolhe quem sofre violência entre colegas |
A mecânica de “decidir quem entra pela porta” põe o perigo do lado de fora e dá à criança a tarefa de julgar adultos. O jogo deve ensinar a ler a situação (segredo, toque fora do cuidado, presente em troca de algo) e a pedir ajuda. Isso vale para qualquer pessoa, inclusive da família.

## O que crianças e adolescentes jogam
Jogar online é rotina: 70% dos usuários de internet de 9 a 17 anos no Brasil jogam online, e mais da metade joga todo dia ([TIC Kids Online Brasil 2025](https://www.cetic.br/media/analises/tic_kids_online_brasil_2025_principais_resultados.pdf)). Jogam todo dia 63% das crianças de 9 a 10 anos, 56% das de 11 a 12, 62% dos adolescentes de 13 a 14 e 45% dos de 15 a 17.
No Roblox, entre os usuários diários com idade verificada, 35% têm menos de 13 anos e 38% têm de 13 a 17 ([Roblox](https://about.roblox.com/newsroom/2026/02/moving-beyond-self-reported-age), fevereiro de 2026). A verificação cobre 45% dos 144 milhões de usuários diários, então a divisão real pode ser diferente.

### Os jogos mais jogados hoje, pelo que o jogador faz
| O que o jogador faz | Jogos (jogadores simultâneos, média de 18/12/2026) | Sessão estimada | O que levar para o nosso jogo |
|---|---|---|---|
| Vive a vida numa cidade: casa, família, escola, creche | [Brookhaven RP](https://www.roblox.com/games/4924922222) (476 mil), [Roburbia](https://www.roblox.com/games/88188124447968) (92 mil), [Dress To Impress](https://www.roblox.com/games/15101393044) (76 mil) | 14 a 25 min | As crianças já encenam família, escola e cuidado de bebês. É o cenário em que as situações de risco acontecem |
| Cuida de algo, cria e coleciona | [Adopt Me!](https://www.roblox.com/games/920587237) (413 mil), [Fisch](https://www.roblox.com/games/16732694052) (144 mil), [Bee Swarm Simulator](https://www.roblox.com/games/1537690962) (106 mil) | 26 a 42 min | Cuidar e colecionar são o que mais prende. Adopt Me! segura a sessão por 42 min |
| Faz uma ação simples que aumenta um número | [Steal An Egg](https://www.roblox.com/games/107778070777162) (854 mil), [Snipe For Animals](https://www.roblox.com/games/134649509355224) (230 mil), [Chop a Tree and Grow an Egg](https://www.roblox.com/games/86473586185495) (125 mil) | 15 a 23 min | A premissa cabe no nome e o jogo não tem fim |
| Joga terror cooperativo em rodadas | [99 Nights in the Forest](https://www.roblox.com/games/79546208627805) (234 mil), [Dandy’s World](https://www.roblox.com/games/16116270224) (149 mil) | 14 a 16 min | Cooperação em rodadas funciona. O susto, não: com este tema, medo atrapalha |
| Luta ou compete | [Blox Fruits](https://www.roblox.com/games/2753915549) (411 mil), [RIVALS](https://www.roblox.com/games/17625359962) (249 mil), [Murder Mystery 2](https://www.roblox.com/games/142823291) (209 mil) | 12 a 17 min | Fora do tom do tema |
| Coleciona unidades raras e batalha (gacha) | [Anime Pixel Legends](https://www.roblox.com/games/127888232241302) (1,05 milhão), [Toilet Tower Defense](https://www.roblox.com/games/13775256536) (77 mil) | 13 a 57 min | Formato saturado: só 13% dos lançados no último ano decolaram |
A sessão foi estimada pela lei de Little, a partir de três medições com 25 minutos de intervalo. A metodologia está nos arquivos da análise própria (B24 em [perguntas-projeto.md](perguntas-projeto.md#bibliografia)).

### O que separa os jogos que decolam dos que não decolam
A análise de 2.906 jogos, com 50 lançamentos recentes codificados à mão (25 que viraram sucesso e 25 que não decolaram), mostra quatro regras:
A sessão precisa passar de 12 minutos. A mediana é 14,3 min nos muito jogados e 7,9 min nos quase inativos.

Jogo que “acaba” não traz o jogador de volta. O formato em capítulos teve 2 sucessos e 9 fracassos, com sessão de 7,4 min. É o formato mais comum em jogos educativos.

Colecionar alonga a sessão. Com coleção, a sessão mediana é de 18 min; sem coleção, de 10 min.

História não vende; premissa sim. Uma frase basta para dizer do que o jogo trata. Narrativa longa teve 1 sucesso e 3 fracassos.

O roleplay de vida na cidade tem os maiores jogos da plataforma, mas é concorrido: 35% dos lançados no último ano passaram de 1.000 jogadores simultâneos, a média geral. Para se destacar, o jogo precisa de uma premissa própria e clara.

## O que já existe sobre o tema no Roblox
Na busca, não apareceu nenhum jogo que trate diretamente de violência sexual contra crianças. Para ver o que funciona em temas vizinhos, buscamos 56 termos, como segurança, educação, saúde mental, bullying e cuidado, e codificamos à mão 84 dos 2.365 jogos encontrados. Os jogos que anunciam o tema raramente atraem jogadores. Os que põem o tema na mecânica, como cuidar de alguém ou viver a escola, decolam.
Entre os que anunciam o tema, só os quizzes educativos se saem bem, porque usam um formato popular de corrida. Jogos que só falam de segurança, emoções ou bullying quase não têm jogadores.
| Jogo | O que o jogador faz | Jogadores simultâneos · sessão | O que ensina para o nosso jogo |
|---|---|---|---|
| [Family Zone](https://www.roblox.com/games/100862092707544), do Roblox Education | Um adulto e uma criança cuidam juntos de um mascote de segurança | 377 · 5,4 min | Jogar em família é uma boa ideia, mas o rótulo educativo e a rodada curta limitam o alcance |
| [Cyber Crime Escape](https://www.roblox.com/games/118762748686175), da S4ngErr Studio com a polícia de Gyeonggi, na Coreia do Sul | Faz uma fuga em capítulos que ensina a evitar crimes digitais | 204 · 3,0 min | Com mensagem explícita e capítulo que acaba, o jogador sai em 3 minutos |
| [Home Alone: Anomalies | Sozinho em casa](https://www.roblox.com/games/87468080405188), decide se abre a porta para quem bate | 966 · 5,0 min | A mecânica da porta atrai, mas o jogo desacelera (momentum 0,25) e põe a criança para julgar adultos |
| [Build An Animal Shelter | Cuida de um filhote assustado até ele voltar a confiar | 1.180 · 20](https://www.roblox.com/games/134443059095307),0 min | Cuidado e confiança como mecânica prendem 20 minutos. Com 35 dias de vida, o jogo acelera (momentum 12) |
| [Gyeonil School | Vive a escola](https://www.roblox.com/games/87035032663611), com eventos do dia em que escolhe como reagir | 8.699 · 17,0 min | O evento do dia com escolha de reação é o ciclo que propomos |
| [Roburbia](https://www.roblox.com/games/88188124447968) e [Raise a Baby](https://www.roblox.com/games/107890611652175) | Vive em família e cria um filho | 62.437 e 23.744 · 24 e 19 min | O roleplay de família é onde as crianças já estão. A atualização atual de Roburbia é sobre bem-estar |
Momentum é o ritmo de visitas de hoje dividido pelo ritmo médio da vida do jogo. Acima de 1, o jogo acelera; abaixo, desacelera.
Três escolhas da proposta saem daqui. O tema entra na mecânica, não no título. A estrutura é aberta: jogos em capítulos tiveram mediana de 77 jogadores simultâneos, contra 1.021 nos de estrutura aberta. E o ciclo é de cuidado, a abordagem com a sessão mais longa (17 min de mediana).

## O que os materiais ensinam
Os três materiais apontam para o mesmo desenho. O jogo ensina regras sobre o corpo e sobre segredos que valem para qualquer pessoa, mostra como acolher e pedir ajuda e nunca faz a criança reviver uma violência.
| Material | O que ensina | Regra para o jogo |
|---|---|---|
| Pipo e Fifi para bebês, de Caroline Arcari: prevenção de 0 a 3 anos | Nomes das partes do corpo, sem vergonha. O toque de cuidado tem contexto: “só vovó ajuda a lavar”. Quem ensina a regra é um adulto de confiança. Tom de afeto e rotina. Leitura junto com um adulto | A pergunta é “essa situação está ok?”, e não “essa pessoa é má?”. Adultos de confiança aparecem protegendo. Nada de susto |
| Cartilha do Ministério Público de Minas Gerais (maio de 2025), para pais e responsáveis | Prevenção, sinais, acolhimento e denúncia. Segredo sobre o corpo não se guarda. Um sinal sozinho não confirma nada. Ouvir sem duvidar e sem prometer segredo. Se um adulto não reage bem, procurar outro | O jogo cobre cinco fases: prevenir, perceber, acolher, pedir ajuda e o que vem depois |
| Fermann e Pelisoli (2016): terapia cognitivo-comportamental (TCC) para vítimas de violência psicológica | A violência psicológica é a mais comum e vem sobretudo da família. A TCC focada no trauma ensina a nomear sentimentos, acalmar-se, tirar a culpa e recuperar a confiança, com os pais participando | O jogo ensina habilidades emocionais e aponta para a ajuda real. A terapia fica com o terapeuta |

### Princípios que saem dos materiais
A situação, não a pessoa. As regras valem para todos, inclusive para a família, que é a autora em 59,2% dos casos contra crianças de 0 a 13 anos.

Segredo sobre o corpo não se guarda. Presente ou favor em troca de segredo é sinal de alerta.

Contar é coragem, e a culpa nunca é da criança. O jogo nunca pune quem demorou a contar ou não reagiu.

Se o primeiro adulto não ajudar, conte para outro. A rede de confiança tem várias pessoas.

A maioria dos adultos protege. A TCC busca “limitar a generalização da percepção de perigo”. O jogo não ensina a ter medo de todo mundo.

Alienação parental fica de fora. O próprio artigo diz que o conceito é controverso e pode desvalorizar a palavra da vítima.

Pipo e Fifi foi feito para 0 a 3 anos, e o jogo é para 6 a 13. A abordagem se mantém, mas a linguagem sobe um degrau.

## Conceito: a turma que cuida
O jogo é um roleplay de vida numa vila, o gênero dos maiores jogos infantis do Roblox, com eventos diários em que o jogador percebe, escuta e ajuda. A premissa cabe numa frase: você e sua turma cuidam uns dos outros numa vila onde todo dia acontece alguma coisa. O jogador nunca é a vítima nem quem decide quem entra. Ele é o amigo que ajuda.
| Elemento | Proposta | De onde vem |
|---|---|---|
| Gênero | Roleplay de vida numa vila: casa, escola, praça, creche e posto de saúde | Brookhaven RP e Roburbia, onde as crianças já encenam família e escola |
| Papel do jogador | Uma criança da turma que percebe quando um amigo muda, escuta e vai junto pedir ajuda | Cartilha do MP: muitas vezes quem ouve primeiro é um colega |
| Ciclo | Explorar a vila, viver o evento do dia, escolher como agir, ganhar figurinhas e desbloquear lugares e eventos | Coleção alonga a sessão de 10 para 18 min |
| Coleção | Álbum de figurinhas de coragem; “rede de confiança” com os adultos que protegem; um bichinho que cresce quando você cuida de alguém | Adopt Me!; os adultos de confiança de Pipo e Fifi |
| Sessão | Um “dia na vila” de cerca de 15 min, sem fim; os eventos são sorteados de um banco e se repetem com variações | Jogos em capítulos tiveram 2 sucessos e 9 fracassos |
| Multijogador | Turma de até 4 amigos; modo família, com um adulto e uma criança e um guia para o adulto | Family Zone, do Roblox; Pipo e Fifi; a TCC com os pais junto |
| Comunicação | Sem chat livre: frases prontas e emojis | Tira do jogo o canal que um aliciador usaria |
| Arte e tom | Colorido, acolhedor, rotina; nada de susto, escuro ou perseguição; ícones e animação no lugar de texto | Pipo e Fifi; medo atrapalha o aprendizado |
| Público | 6 a 13 anos; trilha extra a partir de 13 anos sobre imagem íntima | Anuário: 60,3% das vítimas têm até 13 anos; 34,2% dos autores de material de abuso são adolescentes |
| Monetização | Grátis, sem loja de vantagens; um item de avatar grátis ao completar a rede de confiança | O item grátis de Family Zone e Cyber Crime Escape |
A situação é o que se julga, nunca a pessoa. Muitos eventos são situações boas, como a médica que examina com a mãe junto. Assim o jogador aprende a diferença sem passar a ter medo de todos os adultos.

## As cinco fases dentro do jogo
As fases vêm da cartilha do MP e viram eventos do dia a dia na vila. Prevenir acontece todo dia, para todos. As outras quatro formam o arco de um amigo que precisa de ajuda e se desenrola ao longo de vários dias de jogo.
O arco nunca termina em fracasso: se um adulto não ajuda, o jogo leva a turma até outro.
| Fase | Exemplo de evento | O que o jogador aprende | O que o jogo nunca faz |
|---|---|---|---|
| 1. Prevenir | Um tio dá um presente e diz “é nosso segredo”. Um jogador online oferece Robux em troca de uma foto. A médica examina com a mãe junto | Segredo sobre o corpo não se guarda. Ninguém pede foto do corpo, nem em troca de jogo. Toque de cuidado tem contexto | Mostrar toque; mostrar o corpo além do boneco do semáforo; tratar todo adulto como suspeito |
| 2. Perceber | Ao longo dos dias, um amigo fica quieto, não quer ir para casa e para de brincar | Notar e se importar. Um sinal sozinho não confirma nada: às vezes o amigo está triste por outro motivo | Pedir ao jogador que descubra o que aconteceu ou que acuse alguém |
| 3. Acolher | O amigo conta uma parte: “alguém faz uma coisa que me deixa com medo e diz que é segredo. Promete que não conta?” | Ouvir com calma, sem muitas perguntas e sem duvidar. Elogiar a coragem. Responder: “esse segredo eu não posso guardar, mas vou com você contar para alguém que pode ajudar” | Mostrar ou descrever o que aconteceu |
| 4. Pedir ajuda | O jogador vai com o amigo até a professora. Ela está com pressa e não dá atenção. Eles procuram a enfermeira da escola, que escuta e age | Se um adulto não ajuda, contar para outro. A rede de confiança tem várias pessoas | Fazer o jogador “perder” porque o adulto não acreditou |
| 5. Depois | Dias depois, o amigo volta a brincar. O jogo mostra a psicóloga do posto e o Conselho Tutelar como quem cuida | Contar leva a proteção e cuidado, não a castigo. A culpa nunca é da criança | Mostrar polícia, processo ou família desfeita como consequência de contar |
A “situação toda” inclui o clima da casa. Um dos arcos é de violência psicológica, como “lá em casa só gritam comigo e dizem que eu não presto”. Ele segue o mesmo caminho de acolher e pedir ajuda.
Na trilha para 13 anos ou mais, o evento é um colega que repassa a foto íntima de outra pessoa num grupo. O jogador aprende a não repassar, apoiar quem foi exposto e denunciar.

## Linguagem visual: quase sem texto
Crianças no Roblox leem pouco. Cada evento precisa ser entendido só pela imagem. O texto se limita a um balão de até cinco palavras, de preferência narrado, e a resposta do jogo vem por animação.

### Semáforo do corpo
Na aula da vila, a professora mostra um boneco e o jogador pinta cada parte com a cor certa. A área vermelha segue a roupa de banho do avatar. O verde também tem limite: a criança pode recusar até um abraço.
O jogador pinta o boneco e nunca encosta no corpo de outro avatar. Encostar na parte vermelha viraria brincadeira: as crianças clicariam ali de propósito, e um vídeo fora de contexto levaria a denúncias no Roblox. Além disso, poria o jogador no papel de quem toca. Pintar ensina a mesma regra.
Depois da aula, a faixa vermelha vira um ícone e aparece nos eventos da vila.

### Vocabulário de ícones
Os emojis são só referência. No jogo, cada um vira um desenho próprio, sempre igual, para a criança aprender a ler.
| Ícone | Quer dizer | Onde aparece |
|---|---|---|
| 🔒 | Segredo | O ícone mais importante: aparece no caso da família e no online |
| 🎁 | Presente | Um adulto conhecido dá algo e pede segredo |
| 💰 | Robux | Alguém no jogo oferece Robux |
| 📷 | Foto | Pedido de foto |
| 🟥 | A parte vermelha do semáforo | Qualquer pedido que envolva o corpo |
| ✋ | Não | Resposta |
| 📣 | Contar para um adulto de confiança | Resposta |
| 🚫 | Bloquear | Resposta no online |
| ⭐ | Figurinha de coragem | Recompensa por contar |

### Como os eventos aparecem
| Evento | Balão | Resposta certa | O que o jogo mostra |
|---|---|---|---|
| O tio dá um presente | 🎁 + 🔒 | 📣 contar | O bichinho pula e o jogador ganha ⭐ |
| Alguém no jogo oferece Robux | 💰 → 📷 + 🟥 | ✋ não, 🚫 bloquear e 📣 contar | O bichinho pula e o jogador ganha ⭐ |
| A médica examina com a mãe junto | 🩺 + 👩 | 👍 está tudo bem | Polegar para cima: nem todo adulto é perigo |
Se o jogador erra, a professora balança a cabeça e ele tenta de novo, sem perder nada.

## Apoio psicológico: o que o jogo faz e o que não faz
O jogo apoia em três camadas: habilidades emocionais para toda criança, acolhimento em toda cena e uma ponte para a ajuda real. Tratamento fica com profissionais, como recomenda a TCC focada no trauma.
Como isso aparece no jogo
Cantinho da calma, aberto a qualquer momento: respirar junto com o bichinho e montar um “lugar seguro” para onde voltar.

Termômetro de sentimentos: dar nome ao que sente, como “aperto na barriga”, medo, raiva ou vergonha. O amigo do arco usa o mesmo termômetro.

“A culpa nunca é da criança” aparece em todo arco de ajuda, e contar sempre rende uma figurinha de coragem.

Onde pedir ajuda: Disque 100 (gratuito, anônimo e 24 horas), Conselho Tutelar, 190 em emergência, canal de ajuda da SaferNet e CVV 188. A versão para crianças diz “conte para um adulto de confiança” e mostra quem são.

O jogo não recebe relatos. Não há campo para contar o que aconteceu nem chat com desconhecidos. Ninguém no jogo teria como dar o acompanhamento que um relato exige.

| O jogo pode fazer (prevenção para toda criança) | O jogo não deve fazer (trabalho de terapeuta) |
|---|---|
| Ensinar a nomear sentimentos | Pedir que a criança conte ou reviva o que aconteceu com ela |
| Ensinar técnicas para se acalmar: respiração, lugar seguro | Recriar cenas de abuso, mesmo simbólicas |
| Repetir que a culpa nunca é da criança | Sugerir diagnóstico, como “você pode ter sido abusada” |
| Mostrar como é a ajuda: psicóloga, posto de saúde, Conselho Tutelar | Dar a entender que o jogo trata ou substitui atendimento |
| Convidar o adulto a jogar junto | Deixar a criança sozinha com um tema pesado, sem saída para a calma |

## Riscos, regras do Roblox e validação
O maior risco é o jogo ser classificado fora do alcance das crianças. As faixas infantis do Roblox, Roblox Kids (5 a 8 anos) e Roblox Select (9 a 15), só recebem jogos com classificação Minimal ou Mild e exigências extras de publicação ([regras de classificação](https://create.roblox.com/docs/production/promotion/content-maturity)). Por isso o jogo nunca mostra abuso, e o Roblox deve ser consultado antes do lançamento.
| Risco | Como o desenho responde |
|---|---|
| Ser classificado para maiores | O Roblox proíbe retratar “abuso físico ou psicológico sério”, e o jogo não retrata. O descritor “Sensitive Issues” (16+, salvo liberação dos pais) é para temas polêmicos, como imigração; confirmar com o Roblox que prevenção não entra nele |
| Um aliciador usar o jogo para se aproximar | Sem chat livre, sem mensagens privadas e sem trocas entre jogadores. O Roblox já exige verificação de idade para conversar desde janeiro de 2026 ([Roblox](https://about.roblox.com/newsroom/2026/02/moving-beyond-self-reported-age)) |
| Uma criança vítima reviver o trauma | Nenhuma cena gráfica, nenhuma punição, cantinho da calma sempre aberto e um aviso aos responsáveis no modo família |
| Uma criança tentar relatar dentro do jogo | O jogo não coleta relatos e mostra a rede de ajuda real |
| Ensinar medo de todos os adultos | A maioria dos eventos traz situações boas e adultos que protegem |
| Direitos autorais | Pipo e Fifi são personagens de Caroline Arcari. A abordagem pode ser seguida; os personagens e o nome, só com autorização. Uma parceria com ela daria peso ao jogo |
| Dados de crianças | Medir o efeito sem coletar dados pessoais, como exige o artigo 14 da LGPD |
Validação. As cenas das fases Acolher e Pedir ajuda precisam ser revisadas por psicólogos infantis antes de qualquer teste. Organizações que já fazem prevenção, como Childhood Brasil e SaferNet, e a rede de proteção local, como o Conselho Tutelar, devem validar a linguagem e os caminhos de ajuda. Testes com crianças só com consentimento dos responsáveis e acompanhamento de um profissional.

## Recorte para o hackathon
O protótipo é feito por uma pessoa, em poucos dias. Ele foca na prevenção, a fase que toda criança vive:
Aula do semáforo do corpo: pintar o boneco

Evento do tio: presente e segredo

Evento online: Robux em troca de foto

Evento verde: a médica examina com a mãe junto

Cantinho da calma

Tela para pais e professores, com o Disque 100 e onde pedir ajuda

Se sobrar tempo, entra um arco de ajuda curto: o amigo fica triste, o jogador escuta, a professora está ocupada e a enfermeira ajuda.
Sem tempo para validar com especialistas, o protótipo segue duas regras. Usa só o que está nos materiais (cartilha do MP, Pipo e Fifi e a TCC), sem inventar regra nova. E não mostra nada do corpo além do boneco pintado. No pitch, a validação com psicólogos aparece como o primeiro passo depois do hackathon.

## Próximos passos, depois do hackathon
A ordem importa: especialistas validam as cenas antes de qualquer criança jogar.
Revisar o conceito e as cenas de Acolher e Pedir ajuda com um ou dois psicólogos infantis

Procurar Childhood Brasil e SaferNet para revisão de linguagem e possível parceria

Conversar com Caroline Arcari sobre a abordagem de Pipo e Fifi ou uma parceria

Consultar o Roblox sobre a classificação e o acesso pelas faixas Kids e Select

Expandir o protótipo do hackathon para um “dia na vila” completo, com o arco de ajuda inteiro

Testar com crianças, com consentimento dos responsáveis e um profissional junto; medir tempo de sessão e retorno

Definir com os especialistas como medir o aprendizado sem coletar dados pessoais

## Fontes
Fórum Brasileiro de Segurança Pública. [Anuário Brasileiro de Segurança Pública 2026](https://forumseguranca.org.br/wp-content/uploads/2026/07/anuario-2026-infografico.pdf), infográfico. Dados de 2025.

Cetic.br. [TIC Kids Online Brasil 2025](https://www.cetic.br/media/analises/tic_kids_online_brasil_2025_principais_resultados.pdf), principais resultados. 2.370 crianças e adolescentes de 9 a 17 anos, março a setembro de 2025.

Roblox. [Moving beyond self-reported age](https://about.roblox.com/newsroom/2026/02/moving-beyond-self-reported-age), 5 de fevereiro de 2026.

Roblox Creator Hub. [Content ratings](https://create.roblox.com/docs/production/promotion/content-maturity).

Ministério Público de Minas Gerais. A violência sexual contra crianças e adolescentes no ambiente digital: prevenção, sinais, acolhimento e denúncia. Cartilha para pais e responsáveis, maio de 2025.

Caroline Arcari. Pipo e Fifi para bebês: prevenção de violência sexual para crianças de 0 a 3 anos. Ilustrações de Isabela Santos.

Ilana Luiz Fermann e Cátula da Luz Pelisoli. A psicoterapia cognitivo-comportamental para crianças e adolescentes vítimas de violência psicológica e alienação parental. Revista de Psicologia da IMED, 2016.

Análise própria de 2.906 jogos do Roblox e de 2.365 jogos sobre segurança, educação e saúde mental, coletados pelas APIs públicas do Roblox em 18/12/2026. Método e tabelas nos arquivos da análise (CRITERIOS_CONTEUDO.md, ANALISE_CONTEUDO.md e ANALISE_IMPACTO.md).


