# Roadmap

[English](ROADMAP.md)

Os temas que eu quero estudar, por área e nível. Ordem sugerida: fundamentos, construção, RAG, evals e produção. Dev com IA eu estudo quando precisar, e carreira vai em paralelo com tudo, principalmente o inglês falado. Eu marco o tema quando estudo e escrevo a anotação.

## Fundamentos

### Nível 1: básico

- [ ] Como os modelos de linguagem funcionam
  - O que são tokens e o que é a janela de contexto?
  - O que o treinamento muda e o que o prompt muda?
  - Por que o modelo pode parecer ter certeza e mesmo assim estar errado?
- [ ] Prompt e contexto
  - O que entra num bom pedido: objetivo, restrições, exemplos, formato?
  - Como a quantidade de contexto muda a resposta?
  - Como peço um plano antes de pedir o código?
- [ ] Limites e alucinações
  - Que tipos de resposta têm mais chance de estar errados?
  - Como confiro uma afirmação sobre uma biblioteca ou uma API?
  - Que partes dos meus projetos nunca podem ser aceitas sem revisão?

### Nível 2: intermediário

- [ ] Escolhendo um modelo
  - Quando um modelo menor e mais rápido já basta?
  - Quais limites de um modelo pesam na minha tarefa?
  - Como comparo dois modelos numa tarefa minha?
- [ ] Embeddings e similaridade
  - O que é um embedding?
  - Como se mede a similaridade entre dois textos?
  - Quando parecido não quer dizer relevante?
- [ ] Custo e latência
  - Como o preço de uma chamada é calculado?
  - Como o custo cresce com o tamanho do contexto?
  - O que deixa a resposta lenta e o que dá pra mudar?

## Construção

### Nível 1: básico

- [ ] Chamando uma API de LLM
  - O que vai no system prompt e o que vai nas mensagens?
  - O que muda no meu código quando a resposta vem em streaming?
  - Quais erros eu tento de novo e quais não?
- [ ] Saída estruturada e validação
  - Como peço a saída num formato fixo?
  - Como valido o que volta?
  - O que meu código faz quando a validação falha?

### Nível 2: intermediário

- [ ] Tool calling e o loop do agente
  - Como uma ferramenta é descrita pro modelo, e quem executa, o modelo ou o meu código?
  - Como é o loop de um agente, passo a passo, e quando ele para?
  - Como lido com uma ferramenta que falha?

### Nível 3: avançado

- [ ] Frameworks de orquestração versus código simples
  - O que o LangChain e o LangGraph fazem por mim?
  - O que eles escondem que eu preciso ver quando algo quebra?
  - Quando código simples já basta?

## RAG

### Nível 1: básico

- [ ] Chunking e embeddings
  - Como divido um documento sem perder o sentido?
  - Como o tamanho do chunk muda o que é recuperado?
  - Como escolho um modelo de embedding?

### Nível 2: intermediário

- [ ] Banco vetorial e busca híbrida
  - O que um banco vetorial guarda e busca?
  - O que a busca por palavra acha que a busca vetorial perde?
  - Como os dois resultados são combinados?
- [ ] Depurando uma resposta errada: recuperação ou geração
  - O trecho certo foi recuperado?
  - Se foi, por que o modelo não usou?
  - O que eu registro em log pra responder essas duas perguntas?

### Nível 3: avançado

- [ ] Reranking e reescrita de consulta
  - O que um reranker muda nos resultados?
  - Quando reescrever a pergunta ajuda?
  - Quanto esses passos somam em custo e latência?

## Evals

### Nível 1: básico

- [ ] Montando um conjunto de avaliação
  - De onde saem as perguntas de teste?
  - O que conta como resposta certa?
  - Quantos casos já bastam pra começar?

### Nível 2: intermediário

- [ ] Avaliando recuperação e geração separadamente
  - Quais medidas me dizem se a recuperação funcionou?
  - Como julgo uma resposta quando tem mais de um jeito certo de escrever?
  - Quando um modelo pode ser o juiz, e como confiro o juiz?
- [ ] Testes de regressão de prompts
  - O que eu rodo depois de mudar um prompt?
  - Como lido com respostas que mudam entre uma execução e outra?
  - Como transformo um bug em caso de teste?

### Nível 3: avançado

- [ ] Decidindo se uma mudança é segura pra entrar em produção
  - Quais números não podem piorar?
  - O que faço quando um melhora e outro cai?
  - Como confiro a mudança depois que ela tá no ar?

## Produção

CI/CD geral e segredos ficam na área Entrega do [web-business-study](https://github.com/felipebsa/web-business-study/blob/main/ROADMAP.pt-BR.md#entrega).

### Nível 1: básico

- [ ] Servindo com FastAPI
  - O que o async muda quando a aplicação fica esperando o modelo?
  - Como mando a resposta em streaming pro cliente?
  - Como trato timeout e erro do provedor?
- [ ] Docker
  - Qual a diferença entre imagem e container?
  - O que vai no Dockerfile do meu serviço?
  - Como deixo as chaves fora da imagem?

### Nível 2: intermediário

- [ ] Deploy de um serviço de IA
  - Onde dá pra hospedar um serviço que responde em streaming?
  - Como limito o uso pra conta não disparar?
  - Como volto atrás numa mudança ruim de modelo ou de prompt?
- [ ] Observabilidade: logs, traces, custo e latência
  - O que eu registro em cada requisição?
  - Como acompanho uma requisição por todos os passos dela?
  - Como percebo que o custo ou a latência subiu?

### Nível 3: avançado

- [ ] Segurança específica de IA
  - O que é prompt injection e de onde ela pode vir?
  - Qual é o mínimo de acesso que um agente precisa?
  - Quais ações precisam da aprovação de uma pessoa?

## Dev com IA

Essa área é sobre agentes como ferramenta de desenvolvimento. CI, segredos e deploy ficam na área Entrega do [web-business-study](https://github.com/felipebsa/web-business-study/blob/main/ROADMAP.pt-BR.md#entrega).

### Nível 2: intermediário

- [ ] MCP
  - Que problema o MCP resolve?
  - Como conecto um servidor MCP na ferramenta que eu uso?
  - Como julgo se um servidor MCP é seguro de usar?
- [ ] Skills e instruções do projeto
  - O que vai no arquivo de instruções do projeto?
  - O que é uma skill e quando ela é carregada?
  - Como testo se o agente segue as minhas regras?
- [ ] Subagentes e hooks
  - Quando um subagente é melhor que uma sessão longa?
  - O que é um hook e quais eventos podem disparar ele?
  - Como rodo os testes depois de cada mudança?

### Nível 3: avançado

- [ ] Agentes de revisão de testes e segurança
  - Quais checagens devem rodar em toda mudança?
  - O que um agente de revisão pode deixar passar?
  - Como ele funciona junto com o CI?
- [ ] Segurança e permissões de agentes
  - Quais comandos precisam da minha aprovação?
  - Como mantenho segredos longe do agente?
  - Como reviso uma mudança grande antes de fazer merge?

## Carreira

### Nível 1: básico

- [ ] Portfólio e README de projeto
  - O que a pessoa precisa entender em um minuto?
  - Como mostro o que eu construí e o que eu decidi?
  - Como escrevo sobre o que quebrou?
- [ ] Explicando um projeto de ponta a ponta
  - Que problema ele resolve e pra quem?
  - Que decisões eu tomei e por quê?
  - O que eu faria diferente?

### Nível 2: intermediário

- [ ] Inglês falado, com prática toda semana
  - Consigo apresentar um projeto em voz alta sem ler?
  - Quais palavras eu sempre travo?
  - Consigo pedir pra repetirem ou explicarem uma pergunta?
- [ ] Achando vagas remotas e me candidatando
  - Como filtro vagas LATAM e worldwide?
  - Como sei se a empresa contrata do Brasil?
  - Como acompanho as candidaturas e as respostas?

### Nível 3: avançado

- [ ] Entrevista de design de sistema de IA
  - Que perguntas eu faço antes de propor um desenho?
  - Como explico as trocas entre qualidade, custo e latência?
  - Como digo como eu avaliaria e monitoraria o sistema?
