# AI Policy for FRC Season 2027

### AGENTS.md

Due to LLMs being quite varied in many aspects, such as their parameter size, context window size, and hardcoded rules, and how they are non-deterministic programs, it is generally a bad idea to lazily prompt them into writing code. It should go without saying that every line of code a model writes should be well-understood by the human prompting it, and within the bounds set for the model.

 As such, there is an open standard of regulation: AGENTS.md documents. These should ideally be placed within each directory that one is working in, such that an agent has good information on the specifics of what working in that directory entails. 

 - In this context, AGENTS.MD can be situated within directories for autonomous/teleoperated code, and vision, each with guidelines pertaining to each part's unique needs.

 - Example: One at src\main\java\frc\robot, for teleoperated code, one at src\main\java\frc\robot\vision for vision, and one at src\main\java\frc\robot\trajectory for auton.

Here is an example of how one is formatted: https://agents.md/#examples

### GENERAL AND BASIC CONSIDERATIONS

 - If you use a code generation model, make sure you at least tell it to mark each object/method it makes with a JavaDoc comment explaining the non-obvious aspects of the code, which model was used (eg. Opus 5.5), and what level of human review it has undergone (None, Low, Medium, High). Any AGENTS.md document inside the directory it works in will have more specific guidelines, but this is the bare minimum. 

 - *Never* let AI commit/push code it has made, especially before human review. AGENTS.md documents should explicitly say this, and prompters should reiterate it for good measure. All commits/commit messages should be human made, and sufficiently detailed.

AI should be completely avoided for generating code meant for training/learning purposes, but can be used (cautiously) as a source of help.

### MCP (Model Context Protocol)

MCPs (Model Context Protocols) are a natural next step to ensure agents only use information from a context-specific "database" of sorts; only from what you give it and not from what it can find on the internet. 

 - A filesystem MCP server can hold all necessary documentation needed to code, and nothing more. In doing so, an agent does not need to waste tokens scraping the web for the same, or inferior information. It can also offload some of its context, preventing uneccessary compaction.

 - An additional rule can be set in the interface one uses for vibe-coding, preventing the model from conducting web searches.