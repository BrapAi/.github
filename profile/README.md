Rules
• The top of the README must answer three questions in 10 seconds: what is it, why should I care, how do I try it.
• Put a short demo GIF (crash, resume, risky action held) right under the title.
• Keep it under about 300 lines. Move detail to the docs.
• Every claim needs a number or a demo behind it. No words like perfect, 100%, or unbreakable.
• Include an Honest limits section. It builds trust with developers.
Sections, in this order
1.  Title, one-line pitch, and badges (CI status, PyPI version, license, Hugging Face link)
2.  Demo GIF
3.  The problem (3 sentences)
4.  What BrapAI does (5 short points)
5.  Quickstart (3 steps)
6.  How it works (one simple diagram)
7.  Free vs Pro table
8.  Models (link to Hugging Face, key numbers)
9.  Honest limits
10.  Security and privacy
11.  Roadmap (link to ROADMAP.md)
12.  Community and contributing
13.  License
Draft text you can adapt
One-line pitch:
BrapAI is the reliability and safety layer for AI agents. Long jobs never lose their place, risky actions get stopped, and it runs on your machine with our own small models and no third-party AI API.
The problem:
AI agents fail quietly on long jobs. They crash and forget where they were, repeat steps, and sometimes obey instructions hidden in the data they read. Nobody finds out until the damage is done.
What BrapAI does:
• Remembers: every action is recorded in an append-only log.
• Resumes: after a crash, work continues from the exact step with nothing lost or repeated.
• Guards: risky or off-goal actions are held for approval.
• Summarizes: the manager gets a short digest, and a notification only when a decision is needed.
• Archives: when the job finishes, the encrypted log stays in your own storage.
Quickstart (confirm the exact names once the package is published):
1.  Install with pip (pip install brapai)
2.  Run the demo (brapai demo)
3.  Wrap one of your agent’s tool functions with the BrapAI guard
Free vs Pro (table to include):
• Free: event log, checkpoint and resume, rule guard plus open base model, terminal or email digest, local vault, community support
• Pro: drift detector and tunable policies, Slack and email approvals with buttons, advanced memory and search, cloud vault and audit export, seats and roles, email support
Honest limits (keep this section, adjust the details):
• BrapAI reduces risk. It does not guarantee safety.
• The risk model can miss attacks and can flag harmless actions. Current numbers are on the model card.
• Evaluation so far uses our own test set. Independent tests are welcome.
• If the model cannot load, high-risk actions are held rather than allowed.
• This is alpha software. Expect changes between 0.x versions.
Security and privacy:
• No telemetry unless you turn it on.
• Your logs stay on your storage.
• Report vulnerabilities to security@ your domain (see SECURITY.md).
Also keep in the repo: LICENSE (Apache-2.0 for the open core, after you confirm with a lawyer), SECURITY.md, CONTRIBUTING.md, CODE_OF_CONDUCT.md, issue templates, and a CHANGELOG.
