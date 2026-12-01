# FutureStack AI interview guide

FutureStack AI helps someone answer a question before they build an app: **“If we design it this way, what might break as demand grows?”**

You describe an idea in everyday language. FutureStack turns it into a proposed system, draws how the pieces connect, and lets you test scenarios such as a traffic spike or a database outage. You can change one part of the design, replay the same scenario, and compare the results.

With the food-delivery example, the app proposed a system for creating and retrieving orders. It also revealed two gaps. First, its design missed driver assignment and delivery tracking. Second, the original design struggled under simulated dinner traffic, while the faster version exceeded the budget. Those are the kinds of problems FutureStack helps you find early.

## How to revisit this guide

- [Questions 1–20](#project-and-software-engineering) cover the user journey, architecture, simulation, results, testing, and deployment.
- [Questions 21–40](#ai-and-generative-ai) are tech-lead follow-ups about model choice, agent design, grounding, validation, recovery, cost, and evaluation.
- Read the answers aloud in the first person. For implementation details, follow the [code reading list](#code-reading-list).

## Project and software engineering

### Explaining the project

#### 1. Tell me about a project you built.

I built FutureStack AI, an interactive tool for designing and testing software architectures. A user describes a business idea, gets a diagram of a proposed system, and can experiment with questions like, “What happens if traffic triples?” They can then edit the design and compare both versions under the same conditions.

#### 2. What problem were you trying to solve?

An architecture diagram can show that an API depends on a database. It usually leaves an important question unanswered: what happens when the database processes requests more slowly than they arrive? I wanted users to see the queue grow, identify the bottleneck, and try a different design.

#### 3. Walk me through what a user actually does.

They click **Design from a brief** and describe their application. FutureStack extracts requirements, proposes components, and flags missing information. The user reviews and approves the design, runs a scenario, edits the graph, and saves a second version. They can then compare the results or download an engineering report.

#### 4. Why did you call it an “Architecture Time Machine”?

The timeline lets a user explore the same design under different assumed future conditions. For example, in the traffic-growth scenario, month 24 represents three times the starting traffic. Each point runs a fresh experiment. The month is a way to explore *what if* growth happens.

### How the engineering works

#### 5. What makes this an agentic AI application?

I split the work into six roles: requirements analyst, system architect, scalability reviewer, security reviewer, cost reviewer, and final architecture reviewer. Each role has a defined job and passes structured results to the next stage. A person makes the approval decision before the first version is saved.

#### 6. Why did you use LangGraph?

I needed control over what happens when one stage fails. If the analyst finishes and the architect returns an invalid design, the app saves the analyst’s work and can resume at the architect. LangGraph defines the order, and the application database records completed stages and attempts.

#### 7. Which parts use AI, and which parts use ordinary code?

In hosted-model mode, AI interprets the brief, proposes the design, and writes review findings. Python code validates the graph and calculates simulation results. The credential-free demo uses rules and templates for generation. I tested that demo end to end and verified the Oracle launcher configuration. A live Oracle generation still requires a valid key.

#### 8. How do you stop the AI from producing a broken architecture?

Pydantic checks that the response has the required fields and valid values. Then graph checks catch problems such as a connection to a nonexistent component, an unreachable service, or a dependency cycle. One important lesson was that a design can pass every structural check and still miss a business requirement.

#### 9. Why use both NetworkX and SimPy?

They answer different questions. NetworkX tells me **which components depend on each other**. SimPy tells me **what happens over time** as requests arrive, wait for capacity, and finish or fail. A database can look perfectly reasonable on a diagram while its queue is filling up in the simulation.

#### 10. How does the simulator decide when a request fails?

Each component has a defined number of processing slots. When those slots are busy, arriving requests wait in a queue. The current model allows 32 waiting requests per component. Once the queue is full, the next arrival is rejected. An outage can also cause a request to fail while it is being processed.

#### 11. How do you make the recommendations trustworthy?

The app retrieves relevant passages from indexed engineering references and attaches a source and supporting excerpt to each specialist finding. The reviewer can open the evidence and judge whether it supports the advice. I also separate an observation, such as “the database queue filled,” from a recommendation, such as “test a different database capacity.”

#### 12. Why did you build an interactive editor and version history?

I wanted users to change one assumption and see its effect. For example, they can change the database replica count, save version 2, and compare it with version 1. Both versions remain available, and the app rejects a stale save if someone else has already updated the design.

### Defending the results

#### 13. What happened in your food-delivery experiment?

I simulated **72 requests per second for 12 seconds**, giving me **864 requests**. With one database replica, **396 requests failed**. With three replicas, all **864 succeeded**. The time within which 95% of successful requests finished fell from about **992 milliseconds to 113 milliseconds**.

#### 14. Which version would you recommend for the delivery business?

Neither version met both goals in that experiment. Version 1 stayed within the **$300 monthly budget** at **$220**, but it performed poorly under load. Version 2 met the **200-millisecond target**, but its assumed cost was **$380**. My next experiment would be the two-replica version, which the model prices at exactly **$300**, to see whether it also meets the performance target.

#### 15. Would scaling the database to three PostgreSQL replicas really make writes that much faster?

That result depends on an assumption in my model: every additional replica supplies independent processing capacity. Real PostgreSQL read replicas do not automatically increase write throughput. Before recommending that change, I would measure the read/write mix, model the actual routing, and run a load test against the intended database setup.

#### 16. What did the food-delivery example teach you about AI-generated designs?

The demo recognized an ordering system and generated endpoints for creating and retrieving orders. It missed the driver claiming a delivery and updating its status. That gave me a concrete example of why human review matters: a technically valid architecture can still leave an entire user’s job unsupported.

#### 17. How did you evaluate whether multiple agents improved the result?

I ran six fixed business briefs through a single-generation path and a reviewed workflow. I scored requirement coverage, structural consistency, and support for recommendations. In demo mode, both paths averaged about **42% coverage** and both passed the structural checks. The reviewed path added **18 cited findings**. That supports a claim about added review evidence. A quality comparison between live models still needs live runs.

### Testing and taking it further

#### 18. How do you know the app works end to end?

In the recorded local demo run on November 27, 2026, I used a browser to submit a brief, approve the design, change a component, save a version, compare simulations, download a report, and reload the saved design. All **25 automated tests** passed in that run. Testing caught issues that a screenshot would miss, including a database migration error and an ambiguous editor control.

#### 19. How would you deploy it for other people to use?

The project includes Docker Compose for the web app, Python API, PostgreSQL database, and migrations. For a portfolio demo, I would run those on one server, put the dashboard behind HTTPS and a login, and test it from another device. The verification record covers the local app. Public deployment is a separate milestone.

#### 20. If you had another month, what would you improve first?

I would improve requirement coverage. For the delivery brief, I’d want the reviewer to show the user one explicit gap: **“You asked for drivers to claim deliveries. Which component and API operation support that?”** If it can’t point to an answer, the design should flag that requirement before approval. That would make the tool more useful even before adding a more sophisticated simulation.

## AI and generative AI

### Model design and reasoning

#### 21. Why does this project need a language model at all? Could you build it with ordinary code?

I did build a rules-based version, and it gave me a useful baseline. It recognized that a food-delivery app needs orders, but it missed the driver claiming a delivery. The reason to use a language model is to interpret unfamiliar business workflows. I’d justify its cost by measuring how many of those requirements it captures across new briefs. Graph validation and simulation already work well with ordinary code.

#### 22. What exactly makes FutureStack generative?

In hosted-model mode, the model takes a brief and generates new structured artifacts: requirements, components, connections, API operations, database tables, and review findings. For example, “drivers can claim deliveries” could lead to an assignment operation with a rule that only one driver can claim a delivery. That’s an example of the output I’d want. The offline demo missed it, which gives me a concrete test for the hosted model.

#### 23. Walk me through one actual model call. What goes in, and what comes out?

Take the System Architect stage. It receives the business brief, the analyst’s structured requirements, relevant reference passages, and a JSON schema describing a valid architecture. The model returns a proposed architecture. My code parses it, validates its components and connections, and checks that its requirement references exist before the review continues.

#### 24. You call it a six-agent system. Are those actually six different models?

The six roles can use the same configured model. What changes is the job, the context each role receives, and the output it must produce. The scalability reviewer examines capacity, while the cost reviewer examines assumed spend. I’d describe the implementation as a **bounded, role-based workflow**. That tells an interviewer exactly how much autonomy it has.

#### 25. Why make six calls when one good prompt might do the job?

One call could be the better choice if it delivers comparable quality faster and more cheaply. Separate stages buy me inspectable decisions, specialized review, and recovery when a stage fails. To decide whether they earn their cost, I’d give both approaches the same live model, briefs, and evidence, then compare missed requirements, useful findings, latency, and cost per accepted design. My offline benchmark doesn’t establish that six calls win.

### Grounding, retrieval, and hallucinations

#### 26. Explain RAG using an example from your app.

RAG stands for retrieval-augmented generation. In the delivery example, the scalability reviewer received a graph inspection that identified the database as the component with the lowest nominal capacity. The app retrieved guidance on using a queue to absorb bursts and included it with the inspection. The resulting finding cites a specific passage a user can check. After approval, a separate SimPy run measures what happens to the queue under the chosen load.

#### 27. What kind of embeddings are you using, and what weakness does that introduce?

The demo converts words into normalized numerical vectors using feature hashing. It’s cheap, reproducible, and works locally. Its weakness is vocabulary mismatch. A brief might say “orders pile up” while the best reference says “queue saturation.” I’d test a learned embedding model on examples like that before changing the retrieval system.

#### 28. How would you tell whether a bad answer came from retrieval or generation?

I’d inspect the passages the reviewer received. If the right passage was missing, I’d investigate the query, chunking, and ranking. If the right passage was present and the answer still misused it, I’d investigate the prompt or model. A useful experiment is to supply a hand-picked passage and rerun the same question. That isolates the generation step.

#### 29. Your recommendation has a real citation. How could it still be a hallucination?

A source might correctly say that queues absorb temporary bursts. The model could cite that passage and claim, “Adding a queue guarantees checkout stays below 200 milliseconds.” The quote is real, but the guarantee is unsupported. FutureStack checks that the cited passage exists and contains the excerpt. Proving that the passage supports the whole conclusion is a harder evaluation problem.

#### 30. What happens if important information is missing from the brief?

The analyst records missing requirements and assumptions. Suppose a user asks for “24/7 availability” without saying how long an outage is tolerable. I want the app to surface that question. Picking a recovery target on the user’s behalf could change the architecture and its cost substantially. The approval step gives the user a place to challenge those assumptions.

### Trust, safety, and reliability

#### 31. If the model returns valid JSON, why do you need more validation?

Valid JSON only tells me the response is readable. The schema checks whether required fields and types are present. The graph checks catch broken references and cycles. Then there’s **business correctness**: a perfectly valid design can still omit the driver workflow. Each layer catches a different kind of failure.

#### 32. You set the model temperature to zero. Does that make the whole application deterministic?

I would promise deterministic replay for the simulator when the saved architecture and scenario inputs are identical. I would make a narrower claim about generation. Temperature zero reduces sampling variation, but hosted model behavior can still change. That’s why I save the generated architecture and use that exact version when comparing simulation results.

#### 33. What if a retrieved document contains instructions telling the agent to ignore its task?

I treat the passage as untrusted reference material. The prompt tells the model to treat input fields as data, and the model call returns a schema-validated result. The more important design choice is limiting authority: the reviewer can propose a finding, while application code controls approval and version storage. I’d also test misleading documents, because even a read-only reviewer can give bad advice.

#### 34. A model call times out. Can a retry charge the customer twice?

Yes. A provider may finish processing even if my application never receives the response. FutureStack saves completed stages and limits retries, so it can resume from the affected stage. That reduces repeated work. It still leaves an in-flight call whose billing outcome may be unknown, and I’d preserve that uncertainty in cost reporting.

#### 35. What happens when the architecture and retrieved documents exceed the model’s context window?

Today the app bounds inputs such as brief length, graph size, and the number of retrieved passages. Those limits help, but they aren’t an exact token budget. Before supporting larger designs, I’d count tokens per stage, reserve room for the output, and prioritize required facts and their citations. I’d especially test whether trimming context causes the reviewer to miss a requirement.

### Evaluation, cost, and production decisions

#### 36. What’s the most honest conclusion from your AI evaluation?

On six demo briefs, both generation paths averaged about **42% on the keyword-based coverage rubric**. Both passed the structural checks. The reviewed path produced **18 cited findings** and the automated checker flagged none. The single-generation path produced no recommendations, so its unsupported-claim rate is undefined. That shows the workflow produces inspectable review evidence. It also shows how easily a structurally sound design can miss business capabilities. I’d need live-model runs and independent human judgments to claim better architecture quality.

#### 37. How would you improve that evaluation beyond keyword matching?

I’d score **observable capabilities**. For “a driver can claim a delivery,” I’d ask whether the design identifies the driver, references a delivery, records the assignment, and handles two drivers trying to claim it simultaneously. A design that merely mentions “driver” would earn little credit. Those checks are much closer to what an engineering team needs to implement.

#### 38. Which metric would you put in front of a product manager?

I’d choose **cost per design that passes a defined acceptance rubric**. Cost per token tells us what the provider charged, but it misses retries, incomplete designs, and human rework. I’d show time to an acceptable design alongside it. A cheaper model that routinely needs two rounds of corrections can be the more expensive product choice.

#### 39. How would you decide whether to fine-tune a model?

First I’d collect recurring failures and classify them. Outdated cloud guidance points me toward retrieval. Missing business detail points me toward clarification. Repeated errors in turning *well-specified* workflows into architecture could justify fine-tuning. I’d only pursue it with enough reviewed examples and a held-out set that can show whether the change generalizes.

#### 40. I’m your tech lead. What would you change before asking a real engineering team to trust this?

My first change would be **requirement traceability with explicit gaps**. Before approval, every important requirement should show the component that owns it, the operation that implements it, and an acceptance check. For the delivery example, I’d want the screen to say, *“Order creation is covered. Driver assignment is unresolved.”* If the system can surface that gap early, the team can improve its design even before changing models.

## Code reading list

| To revisit | Start here |
| --- | --- |
| How a brief moves through the six roles | [Workflow implementation](../backend/futurestack/workflow.py) |
| How prompts, schemas, and usage reach a provider | [Model adapters](../backend/futurestack/providers.py) |
| Where passages come from and how findings are checked | [Evidence retrieval](../backend/futurestack/evidence.py) and [review skills](../backend/futurestack/skills.py) |
| How the queue, failure, and latency numbers are calculated | [Simulation rules](simulation.md) and [SimPy implementation](../backend/futurestack/simulation.py) |
| What the evaluation measures and what was actually tested | [Evaluation methodology](../evaluation/README.md) and [verification record](verification.md) |
