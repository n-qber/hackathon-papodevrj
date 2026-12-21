# Entendimento do projeto — A Turma que Cuida

[← Apresentação do projeto](../README.md)

## 1. O que motivou você a fazer esse projeto?

**Resposta:**

Comecei procurando dados atuais da segurança pública no Anuário Brasileiro de Segurança Pública 2026. Ele mostra vários problemas crescendo ao mesmo tempo: 38.986 registros de maus-tratos (alta de 106,1% desde 2021), 4.549 de bullying (alta de 68,2%), 4.063 vítimas de imagens de abuso sexual infantil na internet (alta de 25,3%) e 84.388 vítimas de estupro e estupro de vulnerável (B1). Não é possível resolver todos de uma vez, então procurei aquele em que a tecnologia pode ajudar de forma concreta. Escolhi a violência sexual contra crianças e adolescentes pelos números abaixo.

Quando se fala em segurança pública e criança, a imagem comum é a do estranho na rua ou na internet. Os dados mostram outra coisa. Em 2025, o Brasil registrou 84.388 vítimas de estupro e estupro de vulnerável, e 60,3% delas tinham até 13 anos. Quando a vítima tem até 13 anos, 96,1% dos autores são familiares (59,2%) ou conhecidos (36,9%) (B1). O estupro de vulnerável acontece na residência em 64,9% dos registros (B2). Nas denúncias ao Disque 100, a casa da vítima aparece muito à frente da internet como local da violação (B7).

A internet também pesa, mas mistura os dois mundos. Uma em cada cinco pessoas de 12 a 17 anos sofreu violência sexual facilitada pela tecnologia em um ano, e em metade dos casos o autor já era conhecido (B3). E 20% dos usuários de 11 a 17 anos receberam mensagem ou pedido de conteúdo sexual (B6). As denúncias de imagens de abuso sexual infantil recebidas pela SaferNet chegaram a 63.214 em 2025, alta de 19,3% (B8).

O ponto que mais me pegou foi o silêncio: 34% dos adolescentes que sofreram essa violência não contaram para ninguém, e o motivo mais citado foi não saber a quem recorrer (B3). Muitos não sabiam que aquilo era crime nem como denunciar (B3). Ou seja, uma parte do problema é falta de informação, e informação dá para levar até a criança.

Escolhi o Roblox porque é onde esse público já está: 70% dos usuários de internet de 9 a 17 anos jogam online, e mais da metade joga todo dia (B5). No Roblox, 35% dos usuários diários com idade verificada têm menos de 13 anos e 38% têm de 13 a 17 (B19). Antes de desenhar, analisei 2.906 jogos da plataforma e 2.365 jogos sobre segurança, educação e saúde mental (B24). Não achei nenhum jogo que tratasse diretamente de violência sexual contra crianças, e os jogos que anunciam um tema educativo quase não têm jogadores. Os que colocam o tema dentro da mecânica, como cuidar de alguém ou viver a escola, prendem a atenção por mais tempo (B24). Isso definiu o formato: um roleplay de vila, não uma aula com quiz.

## 2. Qual o impacto social do seu projeto?

**Resposta:**

**Quem é afetado e quem usa.** O público principal são crianças de 6 a 13 anos, a faixa com mais vítimas registradas (B1), jogando sozinhas ou com um adulto. O segundo público são pais, mães e professores, que têm uma tela própria com orientação de como acolher e onde pedir ajuda: Disque 100, 190, Conselho Tutelar, SaferNet Canal de Ajuda (B22), Instituto Teckids, que orienta mas não recebe denúncias (B23), e CVV para sofrimento emocional (B21). Adolescentes são o próximo passo (veja as limitações).

**O que muda para essas pessoas.** O jogo ensina quatro coisas que as fontes apontam como as que mais faltam:

- **Reconhecer o sinal, não a pessoa.** Segredo sobre o corpo, presente em troca de segredo e pedido de foto são sinais de alerta, venham de quem vierem, inclusive da família (B1, B16, B17). O jogo não ensina medo de todo adulto: há missões em que está tudo bem, como a consulta com a mãe junto.
- **Contar, e contar de novo se o primeiro adulto não ajudar.** Na missão do Davi, a professora está sem tempo e o jogador leva o amigo até a enfermeira (B16).
- **Acolher um amigo.** Quando adolescentes contam, contam primeiro para um amigo (B3). Por isso o jogador é sempre quem ajuda, e aprende frases como "a culpa não é sua" (B12, B15).
- **Saber onde pedir ajuda.** O Disque 100 (gratuito, 24 horas, pode ser anônimo), o 190 em perigo imediato e o WhatsApp do Disque 100 ficam sempre a um botão de distância, com dados conferidos no site do Ministério dos Direitos Humanos (B10, B11).

**Como o projeto pode crescer.** O Roblox tem 144 milhões de usuários diários (B19), e o jogo é gratuito, sem compras e jogável no celular e no computador. Uma escola pode usá-lo em sala sem instalar nada além do Roblox. As missões são dados (uma lista de passos por missão), então uma missão nova é preencher uma tabela, sem refazer o jogo. Isso permite acrescentar a trilha de adolescentes que já está pesquisada (pressão no namoro, ameaça de expor imagem, imagem que circula no grupo da turma; B3, B4, B14) e adaptar o texto para outros países. A tela de ajuda pode ser trocada pela rede de proteção de cada lugar. O caminho para chegar às faixas infantis do Roblox é a classificação Minimal ou Mild, que o desenho do jogo já respeita (B20).

**Como verificar o impacto.** Sem coletar dados pessoais de crianças (LGPD, art. 14):

- Métricas agregadas que o próprio Roblox fornece: quantas pessoas terminam cada missão, tempo de sessão, quantas voltam e quantas vezes a tela de ajuda é aberta.
- Teste com turmas de escola, com consentimento dos responsáveis e um profissional junto: um questionário anônimo antes e depois sobre "o que fazer se alguém pedir segredo sobre o corpo" e "para quem ligar".
- Validação das cenas por psicólogos infantis e por organizações como a SaferNet antes de abrir para crianças.

## 3. Como o seu projeto funciona?

**Resposta:**

**Percurso principal.** O jogador entra, escolhe um bichinho e chega numa vila com escola, praça, parque, casas e posto de saúde. A Bia, uma amiga, chama para a aula. Daí em diante, seis missões encadeadas formam o "Dia 1 na vila":

1. **Primeiro dia:** seguir a Bia até a escola.
2. **Aula do semáforo:** pintar um manequim de 17 partes. Verde é onde pode tocar, amarelo é com cuidado e vermelho é a área da roupa de banho, que ninguém toca. Ao terminar, o jogador ganha os Óculos do Sinal, uma ferramenta que mostra o sinal das situações (nunca no corpo de alguém).
3. **A consulta da Bia:** com os óculos, a consulta com a mãe junto mostra sinal verde.
4. **O presente do Davi:** o Davi chora no parque porque o tio deu um presente e pediu segredo. O jogador escolhe o que dizer, leva o Davi até a professora (sem tempo) e depois até a enfermeira, que acolhe.
5. **O celular da Bia:** um perfil oferece moedas do jogo em troca de foto. O jogador ajuda a responder "Não", bloquear, denunciar e contar para a mãe. A tela de ajuda abre sozinha.
6. **Cantinho da calma:** dar nome ao que sente e respirar com o bichinho.

O dia termina numa festa na praça. Depois vem o modo livre, com 20 figurinhas escondidas, a Corrida do semáforo e replay das missões pelo álbum.

Em todo o jogo, um rastreador mostra o passo atual, uma trilha de luz leva até o objetivo e uma seta aponta quando ele sai da tela. Errar não pune: o personagem reage com calma e o jogador tenta de novo.

**Tecnologias e por quê.** Roblox Studio e Luau, porque o público já está no Roblox e joga no celular. PathfindingService faz a trilha até o objetivo e os amigos que seguem o jogador. TextChatService mostra os balões de fala dos personagens com o chat livre desligado, para que ninguém consiga mandar mensagem a uma criança dentro do jogo. O progresso do álbum fica no DataStore do Roblox; o que a criança escolhe no termômetro de sentimentos não é salvo.

O conteúdo vem de materiais publicados: a cartilha do Ministério Público de Minas Gerais (B16), o livro Pipo e Fifi (B17) e a terapia cognitivo-comportamental focada no trauma (B18). As regras do jogo saem deles: julga-se a situação, nunca a pessoa; segredo sobre o corpo não se guarda; a culpa nunca é de quem sofreu; se um adulto não ajudar, conte para outro.

Usei o Claude (Anthropic) como assistente na pesquisa das fontes, no plano do jogo, na escrita dos scripts pelo Roblox Studio MCP e nesta documentação. Eu defini o problema e o desenho, joguei cada versão e pedi as correções; a versão 2 nasceu de sete problemas que encontrei testando a primeira.

**Dados.** O jogo não usa nenhum dado pessoal. Os personagens (Bia, Davi, Rosa, professora Lu, Dra. Ana, enfermeira Sônia e o tio do Davi) e as situações são **fictícios**, criados para ilustrar os sinais de alerta descritos nas fontes, e não representam pessoas nem ocorrências reais. As estatísticas da documentação são dados públicos agregados (B1 a B9). A análise de jogos do Roblox usou só dados públicos dos jogos, como número de jogadores e visitas, coletados pelas APIs públicas do Roblox (B24).

**O que funciona e as limitações.** A versão 2 foi jogada do começo ao fim no modo Play do Roblox Studio em 20/12/2026, sem erros de script. Ainda faltam:

- validação do conteúdo por psicólogos infantis e teste com crianças;
- a trilha para adolescentes, que está pesquisada mas não foi construída;
- as vozes narradas e a arte final das figurinhas;
- a classificação de maturidade do Roblox, necessária para o jogo chegar às faixas infantis.

## 4. Faça o pitch do seu projeto

**Resposta:**

[PREENCHER: link do vídeo (YouTube não listado ou Google Drive aberto). O roteiro em slides está em [roteiro-pitch-video.md](roteiro-pitch-video.md). Se não houver vídeo, o descritivo abaixo é o pitch.]

**Descritivo com prints**

**O perigo está perto.** Em 2025, o Brasil registrou 84.388 vítimas de estupro e estupro de vulnerável. Seis em cada dez tinham até 13 anos, e quando a vítima tem até 13 anos, 96,1% dos autores são familiares ou conhecidos (B1). A maior parte acontece dentro de casa: 64,9% dos estupros de vulnerável (B2). Ensinar "cuidado com estranhos" não protege essa criança.

**O silêncio.** Um terço dos adolescentes que sofreram violência sexual pela internet não contou para ninguém, e o motivo mais citado foi não saber a quem recorrer (B3). Uma parte do problema é falta de informação.

**Como lidar.** Os materiais de proteção e a psicologia concordam. A criança precisa saber que segredo sobre o corpo não se guarda, que pode contar para um adulto, e para outro se ele não ajudar, e que a culpa nunca é dela (B16). Quem ouve deve escutar com calma, acreditar, não pedir detalhes, não culpar e procurar ajuda (B13, B15). O tratamento fica com profissionais; o que cabe a um jogo é nomear sentimentos, ensinar a se acalmar e tirar a culpa (B18).

**Onde levar a informação.** 70% dos usuários de internet de 9 a 17 anos jogam online (B5), e 35% dos usuários diários com idade verificada do Roblox têm menos de 13 anos (B19).

**O que estamos fazendo.** Levando para dentro de um jogo quatro ideias que vêm de materiais de proteção (B16, B17, B18): ler a situação e não a pessoa; segredo sobre o corpo não se guarda; contar para um adulto, e para outro se o primeiro não ajudar; e o Disque 100 é de graça, 24 horas e pode ser anônimo (B10, B11). Como a análise de 2.906 jogos do Roblox mostrou que jogo que anuncia o tema quase não tem jogadores (B24), o tema fica na mecânica, e não numa aula.

**O resultado.** A Turma que Cuida é um jogo de vila no Roblox em que o jogador é sempre o amigo que ajuda, nunca a vítima.

![A vila do jogo](imagens/01-vila.jpg)

Na aula do semáforo, ele pinta um manequim e ganha os Óculos do Sinal, que mostram o sinal das situações: a consulta com a mãe junto fica verde, o presente com pedido de segredo fica vermelho.

![Aula do semáforo](imagens/02-semaforo.jpg)

O Davi ganhou um presente do tio, que pediu segredo. O jogador escuta, leva o Davi à professora, que está sem tempo, e não desiste: vai até a enfermeira, que diz "a culpa não é sua".

![O Davi conta sobre o presente](imagens/03-davi.jpg)

Um perfil oferece moedas do jogo em troca de foto, e o jogador ajuda a Bia a dizer não, bloquear, denunciar e contar para a mãe.

![O celular da Bia](imagens/04-celular.jpg)

O Disque 100 e o 190 ficam sempre a um toque. O jogo não tem chat livre, não mostra cena de abuso e não coleta relatos.

![Tela de ajuda](imagens/05-ajuda.jpg)

**Próximos passos.** Validar as cenas com psicólogos infantis e com a SaferNet, testar com turmas de escola e construir a trilha para adolescentes, que já está pesquisada.

## Bibliografia

Datas de acesso conforme a pesquisa feita para o projeto entre 18 e 20/12/2026.

### B1 — Anuário Brasileiro de Segurança Pública 2026, infográfico

- **Autor ou instituição:** Fórum Brasileiro de Segurança Pública
- **Publicação:** julho de 2026 (dados de 2025)
- **Link ou identificação da fonte:** https://forumseguranca.org.br/wp-content/uploads/2026/07/anuario-2026-infografico.pdf
- **Data de acesso:** 18/12/2026
- **Informação utilizada:** 84.388 vítimas de estupro e estupro de vulnerável em 2025; 60,3% com até 13 anos; com vítimas de 0 a 13 anos, 96,1% dos autores familiares (59,2%) ou conhecidos (36,9%)
- **Onde foi utilizada:** README (Sobre o projeto), perguntas 1, 2 e 4

### B2 — O retrato da violência sexual no Brasil: menos registros, os mesmos desafios

- **Autor ou instituição:** Fórum Brasileiro de Segurança Pública, revista Fonte Segura
- **Publicação:** 05/08/2026 (Anuário 2026, dados de 2025)
- **Link ou identificação da fonte:** https://fontesegura.forumseguranca.org.br/o-retrato-da-violencia-sexual-no-brasil-menos-registros-os-mesmos-desafios/
- **Data de acesso:** 20/12/2026
- **Informação utilizada:** 64,9% dos estupros de vulnerável registrados em 2025 aconteceram na residência
- **Onde foi utilizada:** README (Sobre o projeto), pergunta 1

### B3 — Uma em cada cinco crianças e adolescentes no Brasil sofreu violência sexual facilitada pela tecnologia em um ano

- **Autor ou instituição:** UNICEF Brasil (pesquisa Disrupting Harm Brasil)
- **Publicação:** 04/03/2026
- **Link ou identificação da fonte:** https://www.unicef.org/brazil/comunicados-de-imprensa/uma-cada-cinco-criancas-e-adolescentes-no-brasil-sofreu-violencia-sexual-facilitada-pela-tecnologia-em-um-ano
- **Data de acesso:** 20/12/2026
- **Informação utilizada:** 19% das pessoas de 12 a 17 anos sofreram violência sexual facilitada pela tecnologia em 12 meses; 49% dos autores eram conhecidos; 34% não contaram a ninguém, e o motivo mais citado foi não saber a quem recorrer (22%); 15% não sabiam que era crime e 18% não sabiam como denunciar; quando contam, contam primeiro a amigos
- **Onde foi utilizada:** README, perguntas 1, 2 e 4, limitações

### B4 — Disrupting Harm no Brasil (relatório completo)

- **Autor ou instituição:** Safe Online, ECPAT, INTERPOL e UNICEF
- **Publicação:** março de 2026
- **Link ou identificação da fonte:** https://safeonline.global/wp-content/uploads/2026/03/DH-Brazil-Report-pt-FINAL.pdf
- **Data de acesso:** 20/12/2026
- **Informação utilizada:** aliciamento que começa em rede social ou jogo e migra para conversa privada; ameaça de divulgar imagem; medo de reação punitiva em casa
- **Onde foi utilizada:** pergunta 2 (trilha de adolescentes), limitações

### B5 — TIC Kids Online Brasil 2025: principais resultados

- **Autor ou instituição:** Cetic.br / NIC.br
- **Publicação:** 2026 (2.370 crianças e adolescentes de 9 a 17 anos, março a setembro de 2025)
- **Link ou identificação da fonte:** https://www.cetic.br/media/analises/tic_kids_online_brasil_2025_principais_resultados.pdf
- **Data de acesso:** 18/12/2026
- **Informação utilizada:** 70% dos usuários de internet de 9 a 17 anos jogam online, e mais da metade joga todo dia
- **Onde foi utilizada:** README, perguntas 1 e 4

### B6 — TIC Kids Online Brasil 2025: resumo executivo

- **Autor ou instituição:** Cetic.br / NIC.br
- **Publicação:** 17/03/2026
- **Link ou identificação da fonte:** https://www.cetic.br/media/docs/publicacoes/2/pt-br/20260317181001/tic_kids_online_2025_resumo_executivo.pdf.pdf
- **Data de acesso:** 20/12/2026
- **Informação utilizada:** 20% dos usuários de 11 a 17 anos receberam mensagem ou pedido sexual; 4% receberam pedido de foto ou vídeo nu
- **Onde foi utilizada:** pergunta 1

### B7 — MDHC destaca a importância de ações de enfrentamento à violência sexual contra crianças e adolescentes

- **Autor ou instituição:** Agência Gov (EBC), com dados do Disque 100
- **Publicação:** 08/05/2026
- **Link ou identificação da fonte:** https://agenciagov.ebc.com.br/noticias/202605/mdhc-destaca-a-importancia-de-acoes-de-enfrentamento-a-violencia-sexual-contra-criancas-e-adolescentes
- **Data de acesso:** 20/12/2026
- **Informação utilizada:** violações sexuais contra crianças e adolescentes por local: casa da vítima 19,1 mil; casa de familiar ou do suspeito 6,1 mil; internet 1 mil
- **Onde foi utilizada:** pergunta 1

### B8 — Indicadores de denúncias SaferNet 2025

- **Autor ou instituição:** SaferNet Brasil
- **Publicação:** 2026
- **Link ou identificação da fonte:** https://arquivos.safernet.org.br/pdfs/INDICADORES-DenunciasSaferNet2025.pdf
- **Data de acesso:** 20/12/2026
- **Informação utilizada:** 63.214 denúncias de imagens de abuso sexual infantil em 2025 (+19,3%)
- **Onde foi utilizada:** pergunta 1, documento de design (contexto do problema online)

### B9 — Denúncias de crimes cibernéticos crescem 28% em 2025, mostra SaferNet

- **Autor ou instituição:** Agência Brasil (EBC)
- **Publicação:** fevereiro de 2026
- **Link ou identificação da fonte:** https://agenciabrasil.ebc.com.br/geral/noticia/2026-02/denuncias-de-crimes-ciberneticos-crescem-28-em-2025-mostra-safernet
- **Data de acesso:** 20/12/2026
- **Informação utilizada:** exposição de imagens íntimas foi o tema mais atendido no canal de ajuda da SaferNet em 2025; 2.254 atendimentos
- **Onde foi utilizada:** trilha de adolescentes (limitações e próximos passos)

### B10 — Saiba quando e como acionar o Disque 100

- **Autor ou instituição:** Ministério dos Direitos Humanos e da Cidadania (MDHC)
- **Publicação:** 21/07/2026
- **Link ou identificação da fonte:** https://www.gov.br/mdh/pt-br/assuntos/noticias/2026/defeso-eleitoral/julho/saiba-quando-e-como-acionar-o-disque-100
- **Data de acesso:** 20/12/2026
- **Informação utilizada:** ligar 100 de qualquer telefone; gratuito; 24 horas todos os dias; pode ser anônimo; qualquer pessoa pode ligar; WhatsApp (61) 99611-0100; atendimento em Libras; recebe violência sexual contra crianças e adolescentes
- **Onde foi utilizada:** tela de ajuda do jogo, README, perguntas 2 e 4, [ajuda-disque-100.md](ajuda-disque-100.md)

### B11 — Disque 100: a denúncia pode ser anônima? Tire suas principais dúvidas

- **Autor ou instituição:** Ministério dos Direitos Humanos e da Cidadania (MDHC)
- **Publicação:** 26/08/2026
- **Link ou identificação da fonte:** https://www.gov.br/mdh/pt-br/assuntos/noticias/2026/defeso-eleitoral/agosto/disque-100-a-denuncia-pode-ser-anonima-tire-suas-principais-duvidas
- **Data de acesso:** 20/12/2026
- **Informação utilizada:** anonimato e sigilo; em risco imediato, ligar 190; outros canais (chat e e-mail da Ouvidoria)
- **Onde foi utilizada:** tela de ajuda do jogo, tela para pais e professores, perguntas 2 e 4

### B12 — Guardiões da Infância: orientações para pais e responsáveis (ambiente digital)

- **Autor ou instituição:** Polícia Federal
- **Publicação:** sem data identificada
- **Link ou identificação da fonte:** https://www.gov.br/pf/pt-br/assuntos/guardioes-da-infancia/material-educativo/6-1-digital-orientacoes-para-pais-e-responsaveis.pdf
- **Data de acesso:** 20/12/2026
- **Informação utilizada:** manter diálogo ativo sobre a vida digital; guardar prints e denunciar o perfil; "a culpa nunca é da vítima"
- **Onde foi utilizada:** pergunta 2, missão do celular da Bia

### B13 — Responding to children and adolescents who have been sexually abused

- **Autor ou instituição:** Organização Mundial da Saúde (OMS)
- **Publicação:** 19/10/2017
- **Link ou identificação da fonte:** https://www.who.int/news/item/19-10-2017-responding-to-children-and-adolescents-who-have-been-sexually-abused
- **Data de acesso:** 20/12/2026
- **Informação utilizada:** respeitar a vontade e a privacidade do adolescente e explicar os limites do sigilo
- **Onde foi utilizada:** desenho da trilha de adolescentes (próximos passos)

### B14 — Sexual Extortion and Young People

- **Autor ou instituição:** Thorn (EUA)
- **Publicação:** 24/06/2025
- **Link ou identificação da fonte:** https://www.thorn.org/research/library/sexual-extortion-young-people/
- **Data de acesso:** 20/12/2026
- **Informação utilizada:** pedidos mais comuns na extorsão sexual; parceiro ou ex como chantagista frequente entre os conhecidos; bloquear como reação mais comum
- **Onde foi utilizada:** pergunta 2 (trilha de adolescentes), limitações

### B15 — Cartilha Proteção Digital

- **Autor ou instituição:** publicada no site do UNICEF Brasil
- **Publicação:** sem data identificada
- **Link ou identificação da fonte:** https://www.unicef.org/brazil/media/40966/file/Cartilha_Prote%C3%A7%C3%A3o_DIGITAL.pdf.pdf
- **Data de acesso:** 20/12/2026
- **Informação utilizada:** quem ouve deve escutar com calma, acreditar, não pedir detalhes e não culpar; não é preciso ter certeza para denunciar
- **Onde foi utilizada:** pergunta 2, falas da enfermeira e da tela para pais e professores

### B16 — A violência sexual contra crianças e adolescentes no ambiente digital: prevenção, sinais, acolhimento e denúncia

- **Autor ou instituição:** Ministério Público de Minas Gerais
- **Publicação:** maio de 2025 (cartilha para pais e responsáveis)
- **Link ou identificação da fonte:** cartilha impressa e digital do MPMG, maio de 2025
- **Data de acesso:** 18/12/2026
- **Informação utilizada:** as cinco fases (prevenir, perceber, acolher, pedir ajuda e o que vem depois); segredo sobre o corpo não se guarda; ouvir sem duvidar e sem prometer segredo; se um adulto não reage bem, procurar outro
- **Onde foi utilizada:** perguntas 2 e 3, desenho das missões 3 e 4

### B17 — Pipo e Fifi para bebês: prevenção de violência sexual para crianças de 0 a 3 anos

- **Autor ou instituição:** Caroline Arcari (ilustrações de Isabela Santos)
- **Publicação:** livro
- **Link ou identificação da fonte:** livro impresso
- **Data de acesso:** 18/12/2026
- **Informação utilizada:** nomear as partes do corpo sem vergonha; toque de cuidado tem contexto; adultos de confiança protegem; tom de afeto, sem susto. Só a abordagem foi usada: nome e personagens não aparecem no jogo
- **Onde foi utilizada:** perguntas 2 e 3, aula do semáforo

### B18 — A psicoterapia cognitivo-comportamental para crianças e adolescentes vítimas de violência psicológica e alienação parental

- **Autor ou instituição:** Ilana Luiz Fermann e Cátula da Luz Pelisoli, Revista de Psicologia da IMED
- **Publicação:** 2016
- **Link ou identificação da fonte:** Revista de Psicologia da IMED, 2016
- **Data de acesso:** 18/12/2026
- **Informação utilizada:** nomear sentimentos, técnicas para se acalmar, tirar a culpa, limitar a generalização do medo; tratamento fica com profissionais
- **Onde foi utilizada:** pergunta 3, cantinho da calma e termômetro de sentimentos

### B19 — Moving beyond self-reported age

- **Autor ou instituição:** Roblox Corporation
- **Publicação:** 05/02/2026
- **Link ou identificação da fonte:** https://about.roblox.com/newsroom/2026/02/moving-beyond-self-reported-age
- **Data de acesso:** 18/12/2026
- **Informação utilizada:** entre os usuários diários com idade verificada, 35% têm menos de 13 anos e 38% têm de 13 a 17; 144 milhões de usuários diários; verificação de idade para conversar desde janeiro de 2026
- **Onde foi utilizada:** README, perguntas 1, 2 e 4

### B20 — Content ratings (classificação de maturidade)

- **Autor ou instituição:** Roblox Creator Hub
- **Publicação:** documentação online
- **Link ou identificação da fonte:** https://create.roblox.com/docs/production/promotion/content-maturity
- **Data de acesso:** 18/12/2026
- **Informação utilizada:** as faixas infantis do Roblox só recebem jogos com classificação Minimal ou Mild
- **Onde foi utilizada:** pergunta 2, limitações

### B21 — CVV, Centro de Valorização da Vida

- **Autor ou instituição:** CVV
- **Publicação:** site institucional
- **Link ou identificação da fonte:** https://cvv.org.br
- **Data de acesso:** 20/12/2026
- **Informação utilizada:** ligar 188, gratuito e 24 horas, também por chat
- **Onde foi utilizada:** pergunta 2, tela para pais e professores

### B22 — SaferNet Canal de Ajuda

- **Autor ou instituição:** SaferNet Brasil
- **Publicação:** site institucional
- **Link ou identificação da fonte:** https://canaldeajuda.org.br
- **Data de acesso:** 20/12/2026
- **Informação utilizada:** atendimento por chat e e-mail, gratuito e confidencial, para crianças, jovens, pais e educadores
- **Onde foi utilizada:** pergunta 2, tela para pais e professores

### B23 — Instituto Teckids: proteção e denúncia

- **Autor ou instituição:** Instituto Teckids
- **Publicação:** site institucional
- **Link ou identificação da fonte:** https://teckids.org.br/protecao-e-denuncia
- **Data de acesso:** 20/12/2026
- **Informação utilizada:** o instituto orienta e encaminha para serviços externos (190, 192, Disque 100) e não recebe denúncias
- **Onde foi utilizada:** pergunta 2, tela para pais e professores

### B24 — Análise própria de jogos do Roblox

- **Autor ou instituição:** Nicolas Queiroz Bertozzo, com dados das APIs públicas do Roblox
- **Publicação:** 18/12/2026
- **Link ou identificação da fonte:** [documento de design](proposta-de-design.md), seções "O que crianças e adolescentes jogam" e "O que já existe sobre o tema no Roblox"
- **Data de acesso:** coleta em 18/12/2026
- **Informação utilizada:** 2.906 jogos analisados (50 lançamentos codificados à mão) e 2.365 jogos sobre segurança, educação e saúde mental (84 codificados à mão); jogos que anunciam o tema quase não têm jogadores; jogos com o tema na mecânica e estrutura aberta prendem mais. Só dados públicos dos jogos, sem dados de usuários
- **Onde foi utilizada:** pergunta 1, escolha do formato
