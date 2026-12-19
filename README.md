# IA Mentor de Carreira

Documentação do projeto **"IA Mentor de Carreira: Descubra Seu Futuro em Tech"**, lab do bootcamp **CI&T - Do Prompt ao Agente**, da DIO.

Neste projeto, usei inteligência artificial como mentora de carreira: respondi a uma entrevista conduzida por um agente de IA, recebi um ranking das carreiras em tecnologia mais compatíveis com o meu perfil e, a partir da carreira escolhida, um segundo agente montou um plano de estudos de 90 dias, com mapa de habilidades, projeto de portfólio e roteiro de preparação para entrevistas.

Este repositório registra o processo inteiro, etapa por etapa, com as perguntas, as minhas respostas, os resultados gerados e as minhas observações sobre o que já faz parte da minha realidade hoje.

## Contexto

Estou em transição de carreira para a área de tecnologia e programação. Trabalho como supervisor de operações no Burger King e já trabalhei em um polo EAD de faculdade, com atendimento ao público, matrículas e planilhas. Estudo programação com apoio de ferramentas de IA, buscando entender o código por baixo do que é gerado, e minha meta é conquistar a primeira oportunidade na área em 2027.

Este é um projeto de aprendizado, feito durante a transição, com apoio de IA. Não é experiência profissional na área de tecnologia.

## Como o projeto foi feito

O lab propõe usar dois agentes de IA, com prompts prontos disponibilizados pela DIO, executados no **Microsoft Copilot**:

1. **Agente 1 — Entrevistador de carreira:** faz 7 perguntas sobre interesses, motivações, experiência anterior, disponibilidade de estudo e objetivos. Ao final, apresenta um ranking com as 3 carreiras em tecnologia mais compatíveis com o perfil, com pontuação de compatibilidade, vantagens, desafios e panorama de mercado de cada uma.
2. **Agente 2 — Planejador de carreira:** recebe o perfil e a carreira escolhida e gera um plano completo: visão do dia a dia da profissão, mapa de habilidades, roadmap de estudos de 90 dias, projeto de portfólio, roteiro de entrevistas e trilha de cursos recomendada na DIO.

Eu mesmo respondi às perguntas dos dois agentes no Copilot. Depois, organizei todo o material neste repositório, separando cada etapa em um documento próprio.

## Resultado

O Agente 1 identificou estas 3 carreiras como as mais compatíveis com o meu perfil:

| Posição | Carreira | Compatibilidade |
| --- | --- | --- |
| 1º | Desenvolvedor Full Stack | 19/20 |
| 2º | Desenvolvedor de Jogos | 18/20 |
| 3º | Desenvolvedor Front-End | 17/20 |

A recomendação do agente foi começar pelo desenvolvimento web, sem abandonar o interesse por jogos. A minha escolha foi estratégica: o que mais me chama a atenção é o **desenvolvimento de jogos**, mas, por causa da dificuldade de entrada, decidi começar pelo **desenvolvimento Front-End**, construir uma base sólida de programação e, depois, evoluir para jogos.

Com essa escolha, o Agente 2 montou um plano de 90 dias focado em HTML, CSS e JavaScript, com projetos práticos ao longo do caminho — incluindo um minijogo no navegador e um portal de jogos como projeto de portfólio — e preparação para entrevistas no final.

## Projetos já concluídos e publicados

Antes mesmo deste plano, eu já tinha projetos de aprendizado publicados e acessíveis pelo link, sem precisar baixar nada:

- **Space Battle** — jogo de nave para navegador, jogável no celular e no computador, com fases, chefões, sons e recorde salvo: https://0lucas1.github.io/space-battle/ (código em https://github.com/0Lucas1/space-battle)
- **Cardápio digital de yakisoba** — site de cardápio com filtro por categorias: https://0lucas1.github.io/cardapio-yakisoba/ (código em https://github.com/0Lucas1/cardapio-yakisoba)
- **Segundo cérebro com IA sobre Python** — projeto anterior deste mesmo bootcamp, com caderno no NotebookLM documentado no GitHub: https://github.com/0Lucas1/segundo-cerebro-python

## Estrutura do repositório

| Arquivo | Conteúdo |
| --- | --- |
| [docs/01-entrevista.md](docs/01-entrevista.md) | A entrevista com o Agente 1: perfil gerado, perguntas registradas e minhas respostas |
| [docs/02-ranking-carreiras.md](docs/02-ranking-carreiras.md) | O ranking das 3 carreiras, com pontuações, vantagens, desafios e mercado |
| [docs/03-carreira-escolhida.md](docs/03-carreira-escolhida.md) | A carreira escolhida, o motivo da escolha e o perfil enviado ao Agente 2 |
| [docs/04-mapa-de-habilidades.md](docs/04-mapa-de-habilidades.md) | Visão do dia a dia Front-End e o mapa de habilidades gerado pelo Agente 2 |
| [docs/05-roteiro-de-estudos.md](docs/05-roteiro-de-estudos.md) | O roadmap completo de 90 dias, o projeto de portfólio Game Hub, o roteiro de entrevistas e a trilha DIO recomendada |
| [docs/06-ajustes-e-refinos.md](docs/06-ajustes-e-refinos.md) | Observações honestas: onde o plano gerado difere da minha realidade atual e o que já cumpro na prática |
| `imagens/` | Pasta reservada para prints do processo no Copilot |

## Ferramentas utilizadas

- **Microsoft Copilot** — execução dos dois agentes de IA
- **Prompts da DIO** — agentes prontos disponibilizados no lab
- **GitHub** — documentação e publicação do projeto como portfólio
- **Markdown** — organização de toda a documentação

## O que aprendi com o projeto

- Como usar IA de forma estruturada para planejamento de carreira, com agentes especializados em etapas diferentes (entrevista e planejamento), em vez de um único prompt genérico.
- Que a minha experiência anterior com atendimento ao público é um diferencial real para desenvolver interfaces pensando em quem vai usar.
- Que faz sentido começar por uma área de entrada mais acessível (Front-End) sem abandonar o objetivo de longo prazo (desenvolvimento de jogos), porque a base de programação serve para as duas.
- Que um plano gerado por IA precisa ser conferido contra a realidade: o agente trabalhou com as respostas que eu dei na entrevista, e parte do plano ficou abaixo do que eu já estudo e já publiquei. Esse cruzamento está registrado em [docs/06-ajustes-e-refinos.md](docs/06-ajustes-e-refinos.md).
