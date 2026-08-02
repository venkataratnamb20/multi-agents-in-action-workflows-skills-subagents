# Chaining Prompts for Agentic Reasoning

## Common components of an AI Agent:

1. Large Language Model (LLM): The "brain" for understanding, reasoning, acting.
2. Tools: External functions, APIs for interaction and enhanced capabilities.
3. Instructions: Guidelines (system prompts) defining behavior and goals.
4. Memory: Short-term (context) & Long-term (history) for learning and consistency.
5. Runtime/Orchestration Layer: Manages execution flow, tool usage, observation processing.

#### Topics
- **Sequential Prompting:** Using it for multi-step reasoning.
- **Task Chaining:** Connecting prompts by feeding one step's output to the next's input.
- **Gate Checks:** Using programmatic validation between steps for quality control.
- **Implementing Gate Checks:** Writing code for automatic verification.
- **Examples:** A prompt chain for a multi-part coding assignment (outline, code generation, validation, refinement).

1. **Sequential Prompting:** Breakdown the complex task into series of smaller, multiple subtasks
2. **Prompt Chaining:**
Feed one api output to the other
3. **Gate Checks:**
* Check the response direct to different actions (next step or raise errors and stop or try again)
* Checks using coding

**Different Checks:**
- Format checks
    - Structure
    - Length
    - Field
- Content checks
    - Keywords
    - Phrases
    - Topics
    - Relevency
- Logic Checks
    - Numerically
    - Logically
    - Code compile
    - Extracting data correctly
4.  