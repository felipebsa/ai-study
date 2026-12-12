# Roadmap

[Português](ROADMAP.pt-BR.md)

Topics I want to study, by area and level. Suggested order: fundamentals, building, RAG, evals and production. I study AI-assisted dev when I need it, and career runs alongside everything else, especially spoken English. I tick a topic when I have studied it and written the note.

## Fundamentals

### Level 1: basics

- [ ] How language models work
  - What are tokens and what is a context window?
  - What does training change and what does a prompt change?
  - Why can a model sound sure and still be wrong?
- [ ] Prompting and context
  - What belongs in a good request: goal, constraints, examples, format?
  - How does the amount of context change the answer?
  - How do I ask for a plan before asking for code?
- [ ] Limits and hallucinations
  - Which kinds of answers are most likely to be wrong?
  - How do I check a claim about a library or an API?
  - Which parts of my projects must never be accepted without review?

### Level 2: intermediate

- [ ] Choosing a model
  - When is a smaller, faster model enough?
  - Which limits of a model matter for my task?
  - How do I compare two models on my own task?
- [ ] Embeddings and similarity
  - What is an embedding?
  - How is similarity between two texts measured?
  - When does similar not mean relevant?
- [ ] Cost and latency
  - How is the price of a call calculated?
  - How does cost grow with context size?
  - What makes a response slow and what can I change?

## Building

### Level 1: basics

- [ ] Calling an LLM API
  - What goes in the system prompt and what goes in the messages?
  - What changes in my code when the response is streamed?
  - Which errors should I retry and which should I not?
- [ ] Structured output and validation
  - How do I ask for output in a fixed shape?
  - How do I validate what comes back?
  - What does my code do when validation fails?

### Level 2: intermediate

- [ ] Tool calling and the agent loop
  - How is a tool described to the model, and who runs it, the model or my code?
  - What is the loop of an agent step by step, and when does it stop?
  - How do I handle a tool that fails?

### Level 3: advanced

- [ ] Orchestration frameworks versus plain code
  - What do LangChain and LangGraph do for me?
  - What do they hide that I need to see when something breaks?
  - When is plain code enough?

## RAG

### Level 1: basics

- [ ] Chunking and embeddings
  - How do I split a document without losing meaning?
  - How does chunk size change what gets retrieved?
  - How do I choose an embedding model?

### Level 2: intermediate

- [ ] Vector database and hybrid search
  - What does a vector database store and search?
  - What does keyword search find that vector search misses?
  - How are the two results combined?
- [ ] Debugging a wrong answer: retrieval or generation
  - Was the right passage retrieved?
  - If it was, why did the model not use it?
  - What do I log to answer these two questions?

### Level 3: advanced

- [ ] Reranking and query rewriting
  - What does a reranker change in the results?
  - When does rewriting the question help?
  - What do these steps add in cost and latency?

## Evals

### Level 1: basics

- [ ] Building an evaluation set
  - Where do the test questions come from?
  - What counts as a correct answer?
  - How many cases are enough to start?

### Level 2: intermediate

- [ ] Evaluating retrieval and generation separately
  - Which measures tell me if retrieval worked?
  - How do I judge an answer when there is more than one right wording?
  - When can a model be the judge, and how do I check the judge?
- [ ] Prompt regression tests
  - What do I run after changing a prompt?
  - How do I deal with answers that change between runs?
  - How do I turn a bug into a test case?

### Level 3: advanced

- [ ] Deciding if a change is safe to ship
  - Which numbers must not get worse?
  - What do I do when one improves and another drops?
  - How do I check the change after it is live?

## Production

General CI/CD and secrets are in the Delivery area of [web-business-study](https://github.com/felipebsa/web-business-study/blob/main/ROADMAP.md#delivery).

### Level 1: basics

- [ ] Serving with FastAPI
  - What does async change when the app waits for a model?
  - How do I stream a response to the client?
  - How do I handle timeouts and errors from the provider?
- [ ] Docker
  - What is the difference between an image and a container?
  - What goes in the Dockerfile of my service?
  - How do I keep keys out of the image?

### Level 2: intermediate

- [ ] Deploying an AI service
  - Where can I host a service that streams responses?
  - How do I limit usage so the bill does not run away?
  - How do I roll back a bad model or prompt change?
- [ ] Observability: logs, traces, cost and latency
  - What do I record on each request?
  - How do I follow one request through all its steps?
  - How do I notice that cost or latency went up?

### Level 3: advanced

- [ ] AI security
  - What is prompt injection and where can it come from?
  - What is the least access an agent needs?
  - Which actions need a person to approve them?

## AI-assisted dev

This area is about agents as development tools. CI, secrets and deploys are in the Delivery area of [web-business-study](https://github.com/felipebsa/web-business-study/blob/main/ROADMAP.md#delivery).

### Level 2: intermediate

- [ ] MCP
  - What problem does MCP solve?
  - How do I connect an MCP server to the tool I use?
  - How do I judge whether an MCP server is safe to use?
- [ ] Skills and project instructions
  - What goes in the project instructions file?
  - What is a skill and when is it loaded?
  - How do I test that the agent follows my rules?
- [ ] Subagents and hooks
  - When is a subagent better than one long session?
  - What is a hook and what events can trigger it?
  - How do I run the tests after every change?

### Level 3: advanced

- [ ] Test and security review agents
  - Which checks should run on every change?
  - What can a review agent miss?
  - How does it work together with CI?
- [ ] Agent safety and permissions
  - Which commands need my approval?
  - How do I keep secrets away from the agent?
  - How do I review a large change before merging?

## Career

### Level 1: basics

- [ ] Portfolio and project README
  - What should someone understand in one minute?
  - How do I show what I built and what I decided?
  - How do I write about what broke?
- [ ] Explaining a project end to end
  - What problem does it solve and for whom?
  - Which decisions did I make and why?
  - What would I do differently?

### Level 2: intermediate

- [ ] Spoken English, practiced every week
  - Can I present a project out loud without reading?
  - Which words do I keep missing?
  - Can I ask to repeat or clarify a question?
- [ ] Finding remote jobs and applying
  - How do I filter for LATAM and worldwide positions?
  - How do I tell if a company hires from Brazil?
  - How do I keep track of applications and replies?

### Level 3: advanced

- [ ] AI system design interview
  - Which questions do I ask before proposing a design?
  - How do I explain the trade-offs between quality, cost and latency?
  - How do I say how I would evaluate and monitor the system?
