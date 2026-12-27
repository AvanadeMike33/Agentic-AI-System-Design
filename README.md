Agentic AI Systems
Multi-Agent Technical Issue Analysis and Decision Support System Michele Giammarini 

Project overview
This project implements a semi-autonomous, rule-based multi-agent workflow for investigating software engineering questions using public GitHub issue data. It separates request classification, technical retrieval and ranking, safety checks, memory, and coordination. The research question is whether such a system can provide useful external evidence while preserving transparent decisions and human oversight.

Architecture and agent personas
Orchestrator validates input, classifies, selects an agent from configured persona capabilities, authorizes GitHub read access, executes the technical agent, and records the outcome. ClassifierAgent uses keyword rules for sector (tech, legal, medical, finance, general) and heuristic English/Italian detection. TechAgent retrieves and ranks GitHub issues by keyword overlap. GitHubTool is read-only. SafetyGuard enforces input and action restrictions. MemoryManager stores session-level request records.





Architecture diagram reproduced from the project notebook.

Implementation choices
Python, Requests, and the GitHub REST API are used without an LLM API. The configured request timeout is 15 seconds, the initial issue sample is limited to 5 open recently updated entries, and user input is limited to 500 characters. Retrieved pull requests are excluded. The system never modifies repositories or publishes messages.
 
Evaluation, evidence and limitations
Observed notebook outputs, not an independent production benchmark

Real-world technical test
For “Why does pandas groupby rolling correlation return incorrect values?”, the workflow classified the request as tech/en, selected TechAgent via persona-aware routing, authorized GitHub read-only access, and returned three public issues. The output recorded success and a six-step decision log.

Issue	Observed title / relationship	Score
#73279	groupby().rolling().corr() uses values from another group	4
#59350	groupby then resample with unordered index	2
#57312	sort_values consistency; only loosely related	1
A second technical request about a Python DataFrame merge error also returned success, but its top-ranked issue concerned sort_values. This shows that a positive keyword-overlap score does not guarantee semantic relevance.

Safety and end-to-end checks
•	Unsupported medical and legal requests returned unsupported; no operational agent was selected.
•	Empty input and a 600-character input returned rejected.
•	Removing TechAgent’s GitHub retrieval capability returned blocked.
•	An unauthorized forum_publish action was denied; a controlled GitHubTool failure returned tool_error without invented issue data.
•	The five-request end-to-end run increased session memory from 6 to 10 records (four new records); the rejected empty request was not saved.

Limitations and human oversight
Only TechAgent is operational for external retrieval. Sector and language classification are heuristic, and the issue sample is small and sorted by recent updates rather than searched across the repository. Ranking relies on lexical overlap and can produce irrelevant matches. GitHub issue discussions are contextual evidence, not verified fixes. Memory is not persistent; testing covers a small number of scenarios and does not establish production reliability. Any future write, publication, messaging, or consequential action requires human review.


The notebook demonstrates a functioning semi-autonomous coordination pipeline with real public data, explicit routing, safety controls, and traceable outcomes. The controlled tests show that unsupported requests and tool failures receive bounded responses. Persona configuration affects routing decisions rather than serving only as documentation. However, relevance quality and limited retrieval coverage constrain practical usefulness. Future work should improve issue search, semantic ranking, repeatable evaluation, and persistent audit storage before deployment.

References 
GitHub. (n.d.). REST API endpoints for issues. https://docs.github.com/en/rest/issues/issues
pandas-dev. (n.d.). pandas: Issues [GitHub repository]. https://github.com/pandas-dev/pandas/issues Python Software Foundation. (n.d.). Python documentation. https://docs.python.org/3/
