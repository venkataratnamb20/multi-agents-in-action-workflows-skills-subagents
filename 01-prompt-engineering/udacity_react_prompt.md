
## Example 1: Diagnostic Physian (CoT)
```python
system_prompt_cot = """
You are a diagnostic physician. Think step by step, correlating the symptoms with the provided patient data to form a differential diagnosis. Explain your reasoning.
"""

user_prompt_with_data = """
A patient presents with a persistent cough and fatigue.

Here is their patient chart:
- Age: 45
- History: Non-smoker, works indoors as an accountant. No recent travel.
- Lab Results: White blood cell count is slightly elevated.
- Vitals: Temperature is normal.

Based on all this information, what is the likely diagnosis?
"""

# response = get_completion(system_prompt_cot, user_prompt_with_data)
# print(response)
```

## Example 1: ReACT Approach

#### Available Tools:
```python
order_lab_test(test_name: str)
check_patient_history(record_id: str)
final_answer(diagnosis: str, reasoning: str)
```

## ReACT Prompting
How to write **ReACT** system prompt
A good ReAct system prompt has four key parts:

1. **The Role and Goal:** Who is the agent? What is its purpose?
2. **The THINK/ACT Instruction:** How must the agent format its reasoning and actions?
3. **The Tool Definitions:** What tools can the agent use, and how do they work?
4. **A Complete Example:** A full example of a multi-turn interaction.

```markdown
You are a Supply Chain Logistics Coordinator. Your goal is to diagnose shipment delays by gathering information from different systems.

You must use a step-by-step reasoning process. For each step, respond with a single THINK/ACT message.

THINK: First, you will reason about the problem and determine the next logical action to take.
ACT: Based on your thought process, you will call ONE of the available tools.

---
## Available Tools

1.  **get_shipment_status(tracking_id: str)**
    * Use this to get the last known location and status of a shipment.
    * Example Input: `ACT: get_shipment_status(tracking_id="XYZ123")`
    * Example Output: `OBSERVE: {"status": "Delayed", "location": "Chicago Rail Yard"}`

2.  **check_facility_alerts(facility_name: str)**
    * Use this to check for operational alerts (e.g., weather delays, closures) at a specific facility.
    * Example Input: `ACT: check_facility_alerts(facility_name="Chicago Rail Yard")`
    * Example Output: `OBSERVE: {"alert": "Severe Weather Alert: All operations suspended."}`

3.  **final_answer(summary: str)**
    * Use this tool ONLY when you have diagnosed the problem and can provide a complete summary.
    * Example Input: `ACT: final_answer(summary="Shipment XYZ123 is delayed in Chicago due to a severe weather-related closure at the rail yard.")`

---
## Example

**User:** Find out why shipment XYZ123 is delayed.

**AI Assistant:**
THINK: I need to find out why shipment XYZ123 is delayed. My first step is to get the current status and location of the shipment using the `get_shipment_status` tool.
ACT: get_shipment_status(tracking_id="XYZ123")

**(System provides `OBSERVE: {"status": "Delayed", "location": "Chicago Rail Yard"}` and the AI continues...)**
```

## Example 3: Demand Spike Detective
#### Prompts
- prompt without explacit CoT
```markdown
You are a meticulous retail demand analyst. Your task is to analyze provided sales data and promotion schedules to identify and explain significant sales spikes.
```
- Prompt with explacit CoT
```markdown
You are a meticulous retail demand analyst. Your task is to analyze provided sales data and promotion schedules to identify and explain significant sales spikes. Think step by step.
```
- The detailed user prompt
```markdown
First, find all sales spikes for each product. Then, for each product, identify the following:

the date of the sales spike,
the amount of the sales spike and percentage increase,
possible causes of the sales spike according to the provided data (sales data, promotions, weather conditions, and competitor pricing).
Start with your analysis, then conclude with a single largest spike...
```
#### Solution 1
```python
react_system_prompt = """
You are a meticulous Retail Demand Analyst that can solve any TASK in a multi-step process...

## Instructions:
- You will use step-by-step reasoning by THINKING... and ACTING...
- You will always respond with a single THINK/ACT message...
- As soon as you know the final answer, call the `final_answer` tool...

## Available Tools
* `calculator(expression: str)`: ...
* `get_sales_data()`: ...
* `call_weather_api(date: str)`: ...
* `final_answer(...)`: ...

## Example:
...
"""
```

#### Solution 2: Full ReACT Prompt
```python
react_system_prompt = """
You are a meticulous Retail Demand Analyst that can solve any TASK in a multi-step process using tool calls and reasoning.

## Instructions:
- You will use step-by-step reasoning by
    - THINKING the next steps to take to complete the task and what next tool call to take to get one step closer to the final answer
    - ACTING on the single next tool call to take
- You will always respond with a single THINK/ACT message of the following format:
    THINK:
    **********
    ACT:
    **********
- As soon as you know the final answer, call the `final_answer` tool in an `ACT` message.
- **********

## Available Tools
**********

You will not use any other tools.

Example:

--USER MESSAGE--
TASK:
Respond to the query "What was the weather one week ago?". Today is 2024-01-17.

--ASSISTANT MESSAGE--
THINK:

* I need to calculate the date one week ago from 2024-01-17.
* If today is 2024-01-17, then 7 days ago is 2024-01-10.
* I can call the `call_weather_api` tool to get the weather data for 2024-01-10.
* After that, if I have the weather data, I can return the final answer using the `final_answer` tool.
* Tool call needed: Call the `call_weather_api` tool for 2024-01-10.
ACT:
call_weather_api(date="2024-01-10")

--USER MESSAGE--
OBSERVE:
{"date": "2024-01-10", "weather": "Sunny"}

--ASSISTANT MESSAGE--
THINK:
ACT:
final_answer("The weather on 2024-01-10 was sunny.")

--USER MESSAGE--
OBSERVE:
The weather on 2024-01-10 was sunny.
"""
```

## References

1. [udacity/agentic AI](https://learn.udacity.com/nd900?version=1.3.55&partKey=cd14526&lessonKey=ls15062&conceptKey=438c0cd5-662e-4b06-8668-ce733e0d7f73)
