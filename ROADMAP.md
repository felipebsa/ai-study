# Roadmap

[Português](ROADMAP.pt-BR.md)

Topics I want to study, by area and level. Suggested order: fundamentals first, then agents, then AI-assisted web, with 3D and animation last. I tick a topic when I have studied it and written the note.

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
  - How does cost grow with context size?
  - How do I compare two models on my own task?

## Agents

### Level 1: basics

- [ ] What is an agent
  - What is the loop of an agent step by step?
  - What is the difference between a chat and an agent?
  - Where do agents fail most often?
- [ ] Tools and function calling
  - How is a tool described to the model?
  - Who runs the tool, the model or my code?
  - How do I handle a tool that fails?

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

## AI-assisted web

### Level 1: basics

- [ ] Briefing the AI for design
  - Which details make a brief specific: palette, type, references, tone?
  - How do I describe the business and its customers?
  - How do I record the decisions so the next session follows them?

### Level 2: intermediate

- [ ] Avoiding the generic AI look
  - Which layouts and phrases make a site look generated?
  - How do real photos, real copy and a strict palette change the result?
  - How do I give the AI references to follow?
- [ ] Reviewing AI output
  - What is my review checklist for frontend code?
  - How do I check the result on a phone and on a slow connection?
  - How do I verify that the site still works after an AI edit?
- [ ] Capturing business rules
  - Which questions reveal the rules of a business?
  - How do I write a rule so it can become a test?
  - Which rules belong in the back end and which in the screen?

### Level 3: advanced

- [ ] 3D on the web
  - What are a scene, a camera, a mesh and a light?
  - What does React Three Fiber add on top of Three.js?
  - How do I load a 3D model and keep it small?
- [ ] Animation with GSAP and CSS
  - When is CSS enough?
  - How does scroll-driven animation work?
  - How do I avoid janky animation?
- [ ] Performance budget for 3D
  - How do I load 3D only when it is needed?
  - What file sizes are acceptable for a client page?
  - What is the fallback when the device cannot render the scene?
