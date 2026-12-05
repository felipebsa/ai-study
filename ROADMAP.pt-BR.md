# Roadmap

[English](ROADMAP.md)

Os temas que eu quero estudar, por área e nível. Ordem sugerida: fundamentos primeiro, depois agentes, depois web com IA, deixando 3D e animação pro final. Eu marco o tema quando estudo e escrevo a anotação.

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
  - Como o custo cresce com o tamanho do contexto?
  - Como comparo dois modelos numa tarefa minha?

## Agentes

### Nível 1: básico

- [ ] O que é um agente
  - Como é o loop de um agente, passo a passo?
  - Qual a diferença entre um chat e um agente?
  - Onde os agentes mais falham?
- [ ] Ferramentas e function calling
  - Como uma ferramenta é descrita pro modelo?
  - Quem executa a ferramenta, o modelo ou o meu código?
  - Como lido com uma ferramenta que falha?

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

## Web com IA

### Nível 1: básico

- [ ] Fazendo o briefing de design pra IA
  - Que detalhes deixam um briefing específico: paleta, tipografia, referências, tom?
  - Como descrevo o negócio e os clientes dele?
  - Como registro as decisões pra próxima sessão seguir?

### Nível 2: intermediário

- [ ] Evitando o visual genérico de IA
  - Que layouts e frases fazem um site parecer gerado?
  - Como fotos reais, texto real e uma paleta rígida mudam o resultado?
  - Como dou referências pra IA seguir?
- [ ] Revisando o que a IA produz
  - Qual é o meu checklist de revisão de código frontend?
  - Como confiro o resultado no celular e numa conexão lenta?
  - Como verifico que o site continua funcionando depois de uma edição da IA?
- [ ] Capturando regras de negócio
  - Que perguntas revelam as regras de um negócio?
  - Como escrevo uma regra pra ela virar um teste?
  - Quais regras ficam no back-end e quais ficam na tela?

### Nível 3: avançado

- [ ] 3D na web
  - O que são cena, câmera, mesh e luz?
  - O que o React Three Fiber adiciona em cima do Three.js?
  - Como carrego um modelo 3D e mantenho ele leve?
- [ ] Animação com GSAP e CSS
  - Quando o CSS já basta?
  - Como funciona a animação guiada por scroll?
  - Como evito animação travando?
- [ ] Orçamento de performance pra 3D
  - Como carrego o 3D só quando precisa?
  - Quais tamanhos de arquivo são aceitáveis numa página de cliente?
  - Qual é o plano B quando o aparelho não consegue renderizar a cena?
