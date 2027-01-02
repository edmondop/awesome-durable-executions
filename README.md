# awesome-durable-executions

A collection of resources about Durable Executions (or Durable Functions,
if you prefer)

# Available implementations

- [AWS Durable Lambda](https://docs.aws.amazon.com/lambda/latest/dg/durable-functions.html)
- [AWS Simple Workflow Service](https://aws.amazon.com/swf/)
- [Azure Durable Functions](https://docs.microsoft.com/en-us/azure/azure-functions/durable/durable-functions-overview)
- [Cadence](https://cadenceworkflow.io/)
- [Cloudflare](https://blog.cloudflare.com/building-workflows-durable-execution-on-workers/)
- [Conductor](https://conductor-oss.org/)
- [Dapr](https://dapr.io/)
- [DBOS](https://www.dbos.dev/)
- [Flawless](https://flawless.run/)
- [Golem](https://golem.cloud/)
- [Infinitic](https://infinitic.io/)
- [Inngest](https://www.inngest.com/)
- [Kian Runtime](https://github.com/flyer103/kian-runtime)
- [Kitaru](https://kitaru.ai/)
- [mcpd](https://mcpd.sh/docs/workflows)
- [Resonate](https://resonatehq.io/)
- [Restate](https://restate.dev)
- [rewindable](https://github.com/milad-ahmd/rewindable)
- [Submilli](https://submilli.ai/)
- [Temporal](https://temporal.io/)
- [Tangle Workflows](https://docs.tangle.tools/sandbox/workflows)
- [Troupekit](https://github.com/ChaoticQubit/troupekit)
- [Workhorse](https://workhorse.run/)

# Higher level products built on top of Durable Executions

- [Aixle Flow](https://github.com/AixleHQ/flow)
- [Autokitteh](https://autokitteh.com/)
- [Diagrid](https://www.diagrid.io/platform)
- [Quarkus Temporal](https://github.com/quarkiverse/quarkus-temporal)

# How Durable Executions works?

- [10 Reasons to use Durable Functions](https://markheath.net/post/10-reasons-durable-functions)
- [How Inngest functions are executed: Durable execution](https://www.inngest.com/docs/learn/how-functions-are-executed)
- [Temporal Decoded: How it works](https://temporal.io/how-it-works)
- [Temporal Service (Architecture Description)](https://docs.temporal.io/temporal-service)
- [What is Durable Computing](https://www.golem.cloud/post/what-is-durable-computing)
- [Why Your Application Need Durable Execution](https://orkes.io/blog/why-your-applications-need-durable-execution/)
- [Why we built Restate](https://restate.dev/blog/why-we-built-restate/)
- [Restate Architecture](https://docs.restate.dev/references/architecture)
- [Why Golem](https://learn.golem.cloud/why-golem)
- [DBOS - Why Durable Execution Should Be Lightweight](https://www.dbos.dev/blog/what-is-lightweight-durable-execution)
- [Principles of Durable Executions](https://www.inngest.com/blog/principles-of-durable-execution)
- [Durable Executions versus Session Backends](https://crabmusket.net/2024/durable-execution-versus-session-backends/)
- [What is Durable Execution?](https://www.resonatehq.io/durable-execution)

# Tutorial and courses

- [Golem fundamentals](https://learn.golem.cloud/fundamentals)
- [Temporal 101: Introducing the Temporal Platform](https://learn.temporal.io/courses/temporal_101/)
- [Temporal 102: Exploring Durable Executions](https://learn.temporal.io/courses/temporal_102/)
- [Tour of Restate](https://docs.restate.dev/get_started/tour/)
- [Learn DBOS Python](https://docs.dbos.dev/python/programming-guide)
- [Dapr Workflow: Use durable execution to build reliable distributed applications](https://www.diagrid.io/dapr-university#dapr-workflow)
- [Resonate Quickstart](https://docs.resonatehq.io/get-started/quickstart)

# Conferences

- [Temporal Replay.io 2023](https://temporal.io/replay-2023)
- [Temporal Replay.io 2024](https://replay.temporal.io/)

# Quickstarts and examples

Some of this examples are available in multiple programming languages, for simplicity we link only one of them

- [Azure - Create a Durable Functions App (C#, Javascript, TypeScript, Python, Powershell)](https://learn.microsoft.com/en-us/azure/azure-functions/durable/durable-functions-isolated-create-first-csharp?pivots=code-editor-vscode)
- [Golem Quickstart](https://learn.golem.cloud/quickstart)
- [Restate examples](https://github.com/restatedev/examples)
- [Temporal - Code Samples (Java, Go, Python, Typescript)](https://github.com/temporalio/samples-java)
- [Temporal - Order Management Reference Application](https://temporal.io/blog/oms-a-temporal-reference-application-for-order-management-systems)
- [Your first Functions (Ingest)](https://www.inngest.com/docs/learn/inngest-functions)
- [KitteHub - AutoKitteh Examples](https://github.com/autokitteh/kittehub)
- [Quarkus Temporal Petstore](https://github.com/melloware/quarkus-temporal-petstore)
- [Get Started with DBOS](https://docs.dbos.dev/quickstart)
- [DBOS Examples](https://docs.dbos.dev/examples)
- [Dapr Quickstarts: Workflow](https://github.com/dapr/quickstarts/tree/master/tutorials/workflow)
- [Resonate examples](https://github.com/resonatehq-examples)

# Blog posts, videos and other resources

- [Durable execution for AI agents: a vendor-neutral guide](https://durableexecutionguide.com/durable-execution-for-ai-agents) - What a durable execution engine records, where six of them keep it, and what an agent's run resumes from when the record is a git branch.

- [Awesome Temporal](https://github.com/temporalio/awesome-temporal)
- [How I solved a distributed queue problem after 15 years](https://www.dbos.dev/blog/durable-queues)
- [Durable Execution: Justifying the Bubble - Chris Riccomini](https://materializedview.io/p/durable-execution-justifying-the-bubble)
- [The Emerging Landscape of Durable Computing - John A. De Goes](https://www.golem.cloud/post/the-emerging-landscape-of-durable-computing)
- [Enabling Faster Financial Partnership Integrations Using Cadence at Doordash](https://careers.doordash.com/blog/enabling-faster-financial-partnership-integrations-using-cadence/)
- [Ensuring Deterministic Execution in Modern Language Runtimes](https://www.youtube.com/watch?v=ZEN6m27JIrg)
- [How Netflix uses Temporal](https://temporal.io/resources/on-demand/netflix)
- [We replaced 400 lines of StepFunctions ASL with 40 lines of TypeScript making Lambdas suspendable](https://restate.dev/blog/we-replaced-400-lines-of-stepfunctions-asl-with-40-lines-of-typescript-by-making-lambdas-suspendable)
- [AutoKitteh YouTube](https://www.youtube.com/@autokitteh-mo5sb)
- [Improving Platform Resilience At Cloudflare (with Temporal)](https://blog.cloudflare.com/improving-platform-resilience-at-cloudflare/)
- [Distributed Asynchronous Await • A new programming model for distributed applications - by D. Tornow]( https://youtu.be/hofEKFZtBj8?si=io6OTVU0g8OM19M2)
- [Quarkus Temporal YouTube](https://youtu.be/XICZxuaeYwI)
- [Moving from AWS Lambda to DBOS: Embracing Truly Serverless Development](https://www.tmg.io/insights/articles/moving-to-dbos/)
- [Lambda durable functions: Real implementation notes](https://depot.dev/blog/lambda-durable-implementation)
- [Observing Lambda durable functions](https://depot.dev/blog/observing-lambda-durable-functions)
- [Exactly-Once Event Processing Made Easy with Apache Kafka and DBOS](https://www.dbos.dev/blog/exactly-once-apache-kafka-processing)
- [Persistent Serverless State Machines with XState and Restate](https://restate.dev/blog/persistent-serverless-state-machines-with-xstate-and-restate/)
- [Understanding Durable Executions in Hatchet](https://docs.hatchet.run/home/features/durable-execution)
- [The Anatomy of a Durable Execution From First Principles](https://www.restate.dev/blog/building-a-modern-durable-execution-engine-from-first-principles)
- [The Rise of Durable Execution Engine from Kai Waehner](https://www.kai-waehner.de/blog/2025/06/05/the-rise-of-the-durable-execution-engine-temporal-restate-in-an-event-driven-architecture-apache-kafka/)
- [An in-depth guide to Dapr workflow patterns in .NET](https://www.diagrid.io/blog/in-depth-guide-to-dapr-workflow-patterns)
- [SE Radio 681: Qian Li on DBOS Durable Execution/Serverless Computing Platform](https://www.youtube.com/watch?v=Vq7KErd5UrE)
- [SE Radio 596: Maxim Fateev on Durable Execution with Temporal](https://se-radio.net/2023/12/se-radio-596-maxim-fateev-on-durable-execution-with-temporalse-radio-596/)
- [Temporal: Designing a Workflow Engine from First Principles](https://www.youtube.com/watch?v=t524U9CixZ0)
- [Deterministic Simulation Testing](https://journal.resonatehq.io/p/deterministic-simulation-testing)

# Community extensions and tooling

- [Temporal Large Payload Codec by DataDog](https://github.com/DataDog/temporal-large-payload-codec)
- [temporal-sdk-blood](https://github.com/mikeacjones/temporal-sdk-blood) - Unofficial, idiomatic Temporal SDK for the Blood programming language built on Temporal Core, using pure zero-capability workflows, typed effects, and TLA+/TLC formal verification. MIT.
- [LedgerGuard - plan-bound approvals and execution keys so retried AI-agent side effects do not run twice (TypeScript, Postgres, pre-1.0)](https://github.com/Val1-IT/Arvanta-Ledgerguard)
- [Diagrid agent integrations](https://docs.dapr.io/developing-ai/agent-integrations/) - run AI agents as Dapr Workflows so a run resumes after a crash; packages for Microsoft Agent Framework (.NET), LangGraph, Deep Agents, Strands Agents, CrewAI, Google ADK, Claude Agent SDK, OpenAI Agents SDK, Pydantic AI and HolmesGPT (commercial, BSL 1.1).
- [Solid Objects](https://github.com/cardmagic/solid-objects-js) - SQL-backed virtual actors for Node.js and Rails (npm and RubyGems): one owner per entity, competing commands run in order, retried commands do not repeat effects, follow-up work commits with the state change, and per-entity timers. State stays in SQLite, PostgreSQL, or MySQL.
- [Call4Agents](https://github.com/salahmakboul/call4agents) - Records each approved agent action before it runs, so a crash and resume does not repeat it (e.g. pay twice). Python, Apache-2.0.
- [Approval-bound Change Gateway](https://github.com/ms1ny-hue/approval-bound-change-gateway) - Node.js and SQLite reference for approval tied to a record revision, transactional outbox receipts, independent consumer deduplication, and stale or uncertain updates. MIT.

# Online communities

- [Cadence Slack Channel](http://t.uber.com/cadence-slack)
- [Dapr Community](https://dapr.io/community/)
- [Golem Discord Channel](https://discord.com/invite/UjXeH8uG4x)
- [Restate Discord Channel](https://discord.com/invite/skW3AZ6uGd)
- [Temporal Slack channel](https://t.mp/slack)
- [AutoKitteh Discord](https://discord.com/invite/UhnJuBarZQ)
- [Resonate Discord](https://resonatehq.io/discord)
- [DBOS Discord Server](https://discord.com/invite/jsmC6pXGgX)
- [Inngest](https://www.inngest.com/discord)
