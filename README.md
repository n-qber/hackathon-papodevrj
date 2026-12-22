# A Turma que Cuida

**Hackathon de Natal — Papo de Dev RJ · 2026**  
**Tema:** Segurança Pública  
**Participante:** Nicolas Queiroz Bertozzo  
**Área de atuação:** Estudante de Engenharia de Computação  
**Formato da entrega:** Jogo para Roblox (arquivo do Roblox Studio)  
**Pitch:** [vídeo de 1min28 no Google Drive](https://drive.google.com/file/d/1ZWJ2j-qaq3myxoLs2L6zqIk1SfgrD3Ah/view) (com o descritivo e os prints no [documento complementar](docs/perguntas-projeto.md#4-faça-o-pitch-do-seu-projeto))  
**Perfil para divulgação em caso de premiação:** https://linkedin.com/in/nqber

## Sobre o projeto

No Brasil, a maior parte da violência sexual contra crianças acontece perto delas. Em 2025, a polícia registrou 84.388 vítimas de estupro e estupro de vulnerável; 60,3% tinham até 13 anos, e nesses casos 96,1% dos autores eram familiares ou conhecidos (B1). A maioria dos casos de estupro de vulnerável aconteceu dentro de casa (B2). Ao mesmo tempo, uma em cada cinco pessoas de 12 a 17 anos sofreu violência sexual facilitada pela tecnologia em um ano, e 34% não contaram para ninguém, principalmente por não saber a quem recorrer (B3).

**A Turma que Cuida** é um jogo no Roblox, a plataforma onde essas crianças e adolescentes já passam o tempo (B5, B19), que ensina a perceber uma situação de risco, dizer não, contar para um adulto de confiança e saber onde pedir ajuda (Disque 100, 190, Conselho Tutelar, SaferNet). É um roleplay de vida numa vila, o gênero que crianças já jogam, e o jogador é sempre **o amigo que ajuda**, nunca a vítima. O jogo julga a situação (segredo, presente em troca de algo, pedido de foto), nunca a pessoa, porque o risco quase sempre vem de alguém conhecido.

O que foi entregue: um "Dia 1 na vila" jogável, com 6 missões encadeadas, festa de fim de dia e modo livre.

## Acesso à entrega

- **Arquivo do jogo (Roblox Studio):** [`jogo/a-turma-que-cuida.rbxl`](jogo/) neste repositório. O jogo não foi publicado como experiência pública no Roblox; a avaliação é feita abrindo este arquivo no Roblox Studio, como explicado em [Como executar e testar](#como-executar-e-testar).

**Código-fonte:** [este repositório](.) (os scripts em Luau ficam dentro do arquivo `.rbxl` e podem ser lidos no Explorer do Studio)

## Versão entregue

**Identificação da versão:** o commit informado no e-mail de submissão, que é o último commit da branch `main` (ver o [histórico de commits](https://github.com/n-qber/hackathon-papodevrj/commits/main)).

Esta é a versão que acompanha o primeiro e-mail de submissão. Este repositório fica sem alterações e acessíveis de 21 a 25/12/2026, inclusive.

## Funcionalidades e resultados

**Dia 1 na vila (cerca de 15 a 20 minutos):**

- **Missão 0, Primeiro dia:** a Bia recebe o jogador e o leva até a escola. Um rastreador de missão, uma trilha de luz no chão e uma seta na borda da tela mostram sempre o próximo passo.
- **Missão 1, Aula do semáforo do corpo:** o jogador pega um pincel e pinta um manequim de 17 partes com verde, amarelo e vermelho (a área vermelha segue a roupa de banho). Ao terminar, ganha os **Óculos do Sinal**, usados nas missões seguintes para ver o sinal de cada situação.
- **Missão 2, A consulta da Bia:** uma situação em que está tudo bem (médica, mãe junto, porta aberta). Mostra que a maioria dos adultos protege.
- **Missão 3, O presente do Davi:** o tio do Davi deu um presente e pediu segredo. O jogador escuta, leva o Davi até a professora, que está ocupada, e depois até a enfermeira, que acolhe: "Obrigada por me contar. A culpa não é sua." Ensina que, se um adulto não ajuda, se conta para outro.
- **Missão 4, O celular da Bia:** um perfil desconhecido oferece moedas do jogo em troca de foto. O jogador ajuda a Bia a responder "Não", bloquear, denunciar (simulado) e contar para a mãe.
- **Missão 5, Cantinho da calma:** termômetro de sentimentos (a escolha não é salva) e respiração guiada com o bichinho.
- **Festa de fim do dia e modo livre:** álbum de figurinhas, rede de confiança com os adultos que ajudaram, 20 figurinhas escondidas pela vila e a Corrida do semáforo.
- **Tela de ajuda** sempre acessível (botão "Ajuda"), com os passos de como agir e os canais Disque 100, 190 e WhatsApp do Disque 100, conferidos no site do Ministério dos Direitos Humanos (B10, B11).
- **Tela para pais e professores**, com orientação de como acolher e onde pedir ajuda (Disque 100, 190, Conselho Tutelar, SaferNet, Instituto Teckids e CVV).

**Resultado verificado:** a versão 2 foi jogada do começo ao fim no modo Play do Roblox Studio em 20/12/2026, sem erros de script.

**Cuidados de desenho:** nenhuma cena de abuso, nenhum toque e nenhum corpo além do manequim da aula; sem chat livre, sem mensagem privada e sem troca entre jogadores; sem susto, sem punição por errar; o jogo não recebe relatos e não guarda o que a criança sente.

## Tecnologias utilizadas

- Roblox Studio e Luau (linguagem de scripts do Roblox).
- Serviços do Roblox: PathfindingService (trilha até o objetivo e NPCs que seguem o jogador), TextChatService (balões de fala, com chat livre desligado), DataStoreService (progresso do álbum).
- Claude (Anthropic), usado como assistente na pesquisa, no plano do jogo, na escrita dos scripts pelo Roblox Studio MCP e na documentação. O uso de IA é declarado conforme as regras do evento; as decisões de design, os testes e a revisão foram feitos pelo participante.

## Como executar e testar

Não é preciso conta paga nem configuração.

1. Instale o [Roblox Studio](https://create.roblox.com/) (gratuito, Windows ou Mac) e entre com uma conta Roblox.
2. Baixe o arquivo [`jogo/a-turma-que-cuida.rbxl`](jogo/) deste repositório e abra no Studio (File > Open from File).
3. Clique em **Play** (F5).

No Studio, o progresso do álbum não fica salvo entre uma sessão e outra, porque o DataStore do Roblox só funciona em jogo publicado. As missões funcionam normalmente.

## Percurso para avaliação

1. Abra o jogo no Studio, aperte Play e escolha o bichinho.
2. Siga a trilha de luz até a Bia e faça as missões 0 e 1: pinte o manequim e receba os Óculos do Sinal.
3. Faça a missão 3 (o presente do Davi), que é o coração do jogo. Espere ver a professora sem tempo, a enfermeira acolhendo e o botão de ajuda piscando no fim.
4. Faça a missão 4 (o celular da Bia). No fim, a tela de ajuda com o Disque 100 abre sozinha.
5. Na tela inicial, abra "Para pais e professores".

Tempo estimado: 10 minutos para os passos 1 a 5, ou 15 a 20 minutos para o dia inteiro.

Todos os personagens, nomes e situações do jogo são **fictícios** e não representam pessoas ou ocorrências reais. As estatísticas citadas nesta documentação vêm de fontes públicas agregadas, sem dados pessoais, listadas na [bibliografia](docs/perguntas-projeto.md#bibliografia).

## Configuração e variáveis de ambiente

O projeto não usa variáveis de ambiente, chaves de API nem credenciais. Nenhuma configuração é necessária para jogar ou abrir no Studio.

## Organização do projeto

```text
README.md                     Este documento
docs/
  perguntas-projeto.md        As 4 perguntas respondidas, pitch e bibliografia
  proposta-de-design.md       Documento de design: problema, pesquisa e princípios
  ajuda-disque-100.md         Texto da tela de ajuda e fontes oficiais conferidas
  imagens/                    Prints do jogo usados no pitch
jogo/
  a-turma-que-cuida.rbxl      Arquivo do jogo para o Roblox Studio (com os scripts)
```

## Documentação complementar

Consulte o documento de [entendimento do projeto](docs/perguntas-projeto.md), com as respostas às quatro perguntas obrigatórias (motivação, impacto social, funcionamento e pitch), além da bibliografia com as fontes que fundamentam as informações apresentadas.

## Limitações e próximos passos

**Limitações atuais:**

- O conteúdo segue materiais publicados (cartilha do MP de Minas Gerais, Pipo e Fifi e TCC focada no trauma), mas ainda **não foi validado por psicólogos infantis** nem testado com crianças.
- A trilha específica para adolescentes (pressão no namoro, ameaça de expor imagem, imagem que circula no grupo da turma) foi pesquisada e desenhada (B3, B4, B14), mas não entrou nesta versão.
- Faltam as vozes narradas e a arte final das figurinhas.
- A classificação de maturidade do Roblox ainda não foi pedida.

**Próximos passos, nesta ordem:**

1. Revisar as cenas de acolher e pedir ajuda com psicólogos infantis.
2. Procurar SaferNet, Childhood Brasil e a rede de proteção local para validar linguagem e caminhos de ajuda.
3. Pedir a classificação Minimal ou Mild ao Roblox, para o jogo chegar às faixas infantis.
4. Acrescentar a trilha para adolescentes e o modo família (adulto e criança jogando juntos).
5. Testar com crianças, com consentimento dos responsáveis e um profissional junto, medindo o aprendizado sem coletar dados pessoais.

## Materiais complementares

- [Documento de design do jogo](docs/proposta-de-design.md), com a análise de 2.906 jogos do Roblox que orientou o formato.
