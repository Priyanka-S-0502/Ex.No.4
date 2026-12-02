# Ex.No.4-EXP 4 Generate the Prompt and evaluate that for following prompt patterns - Zero-shot Prompting.•	Few-shot Prompting - Chain of Thought -	Persona Pattern - Reverse Prompting - Graph Prompting - Active Prompting
### NAME: PRIYANKA S
### DATE: 02-12-2026
### REGISTER NUMBER : 212224040255
### Aim: To write the prompt for the following prompt types and compare that with different AI tools and evaluate that using any one evaluation method (Ex. Rubrics). Zero-shot Prompting.•	Few-shot Prompting - Chain of Thought -	Persona Pattern - Reverse Prompting - Graph Prompting - Active Prompting 
## Explanation

**Case study (Unit 5): Smart Irrigation.** A 0.5-hectare tomato farm uses soil-moisture sensors, an ESP32 controller, a weather API and solenoid valves to decide *when* and *how long* to irrigate.

**Main objectives**
- Save water by irrigating only when needed
- Use weather forecasts to avoid wasted irrigation
- Enable real-time monitoring and automatic valve control
- Keep the system working even when connectivity fails

### Pattern summary

| Pattern | Idea | Best for |
|---|---|---|
| **Zero-shot** | Ask directly, no examples | Simple, well-defined decisions |
| **Few-shot** | Give a few input→output examples first | Consistent format and rules |
| **Chain of Thought** | Ask the model to reason step by step | Calculations, multi-step logic |
| **Persona** | Assign the model an expert role | Tone, domain depth, audience fit |
| **Reverse** | Give the output, ask for the prompt that produces it | Prompt design, reusing good outputs |
| **Graph** | Describe the system as nodes and edges | Dependencies, fault tracing |
| **Active** | Model finds what it is unsure of and asks first | Ambiguous or incomplete requirements |

---

## Procedure

> Outputs were generated with **Claude**. Sensor values and thresholds are sample values.

### 1. Zero-shot Prompting

**Prompt**
```
Soil moisture is 28% (irrigation threshold is 35%) and the forecast shows a 70% chance of rain in the next 6 hours. Reply with IRRIGATE or SKIP and a one-line reason.
```
**Output**
> **SKIP.** Moisture is below the threshold, but heavy rain is likely within 6 hours; recheck the sensor after the rain window and irrigate only if it is still below 35%.

### 2. Few-shot Prompting

**Prompt**
```
Decide the irrigation action.
Moisture 45%, rain chance 20%  -> SKIP
Moisture 30%, rain chance 10%  -> IRRIGATE 20 min
Moisture 32%, rain chance 80%  -> DELAY 6 h, recheck
Moisture 25%, rain chance 5%, temperature 38°C ->
```
**Output**
> IRRIGATE 30 min (larger moisture deficit and high temperature increase evaporation, so run longer than the 20 min example).

### 3. Chain of Thought

**Prompt**
```
A 0.5-hectare plot needs 5 mm of water. The drip system is 90% efficient and the pump delivers 5,000 litres per hour. Think step by step and find how long the pump must run.
```
**Output**
> 1. Area = 0.5 ha = 5,000 m².
> 2. 1 mm of water over 1 m² = 1 litre, so 5 mm needs 5,000 × 5 = **25,000 L**.
> 3. With 90% efficiency, pumped volume = 25,000 ÷ 0.9 ≈ **27,778 L**.
> 4. Run time = 27,778 ÷ 5,000 ≈ 5.56 h.
>
> **Answer: about 5 hours 33 minutes.**

### 4. Persona Pattern

**Prompt**
```
Act as an agricultural IoT engineer talking to a farmer with no technical background. In 3 sentences, explain why we place soil-moisture sensors at two depths.
```
**Output**
> Think of the soil like a glass of water with two levels to check. The shallow sensor shows what the young roots can drink right now, while the deeper sensor shows whether water is reaching the roots below. Using both stops us from over-watering (waste) or stopping too early (stressed plants).

### 5. Reverse Prompting

**Prompt**
```
Here is an output I liked:
"Zone A: 06:00, 20 min | Zone B: 06:30, 15 min | Zone C: SKIP (rain expected)"
Write the prompt that would produce an output in exactly this format.
```
**Output**
> "You are a smart irrigation controller. Given each zone's soil moisture, threshold and rain forecast, produce a one-line schedule in this format: `Zone X: HH:MM, N min`, or `Zone X: SKIP (reason)`. Stagger zones 30 minutes apart starting at 06:00. Output the schedule only."

### 6. Graph Prompting

**Prompt**
```
System graph:
Soil Sensor -> ESP32 -> Wi-Fi -> Cloud Decision Engine -> Valve Controller -> Solenoid Valve
Weather API -> Cloud Decision Engine
If the Wi-Fi node fails, list which nodes are affected and suggest a fallback.
```
**Output**
> **Affected:** Cloud Decision Engine (no sensor data) and everything after it: Valve Controller and Solenoid Valve receive no commands. The Soil Sensor and ESP32 still work locally; the Weather API is unaffected but unreachable by the ESP32.
> **Fallback:** Run a local rule on the ESP32 (irrigate if moisture < 35%, with a maximum run time), cache the last weather forecast, and sync logs when Wi-Fi returns.

### 7. Active Prompting

**Prompt**
```
Design an irrigation schedule for my farm. Before answering, list the three things you are most uncertain about and ask me about them. Do not assume anything.
```
**Output**
> 1. **Crop and growth stage?** Water needs differ greatly between seedlings and fruiting plants.
> 2. **Soil type?** Sandy soil drains fast; clay holds water longer.
> 3. **Pump capacity and water source?** This decides how long each zone can run.
>
> Once you reply, I'll build the schedule.

---

## Comparison of AI Tools

> Claude outputs above are real. The ChatGPT and Gemini column is a general qualitative assessment, **not** a fresh run of these prompts. For a strict comparison, run all 7 prompts on each tool and re-score.

| Pattern | Claude | ChatGPT | Gemini |
|---|---|---|---|
| Zero-shot | Short, follows the format | Follows format, sometimes adds notes | May add extra tips |
| Few-shot | Copies example style closely | Copies style, may add explanation | Copies style, sometimes more verbose |
| Chain of Thought | Clear numbered steps, correct result | Detailed steps, correct, longer | Detailed with headings, longer |
| Persona | Stays in role, simple language | Stays in role, slightly longer | Stays in role, may add bullets |
| Reverse | Gives one usable prompt | Gives prompt plus explanation | May offer several prompt variants |
| Graph | Traces dependencies and fallback | Traces well, more detail | Detailed, structured lists |
| Active | Asks focused questions only | Asks questions, may add a draft | May ask more than three questions |

---

## Evaluation

**Method:** Rubric scoring (1 = poor, 5 = excellent).

| Criterion | What is checked |
|---|---|
| Reasoning | Is the logic sound and are the steps clear? |
| Correctness | Are the facts and calculations right? |
| Token usage | Is the response efficient for what was needed? (5 = concise, no waste) |

### Scores (Claude outputs)

Token counts are **rough estimates** (prompt + output), not exact measurements.

| Pattern | Reasoning | Correctness | Token usage | Approx. tokens | **Total /15** |
|---|:-:|:-:|:-:|:-:|:-:|
| Zero-shot | 3 | 5 | 5 | ~70 | **13** |
| Few-shot | 4 | 5 | 5 | ~110 | **14** |
| Chain of Thought | 5 | 5 | 3 | ~190 | **13** |
| Persona | 4 | 5 | 4 | ~130 | **13** |
| Reverse | 4 | 4 | 4 | ~140 | **12** |
| Graph | 5 | 4 | 3 | ~170 | **12** |
| Active | 4 | 5 | 4 | ~130 | **13** |

### Scores by AI tool (estimated)

| AI Tool | Reasoning | Correctness | Token usage | **Total /15** |
|---|:-:|:-:|:-:|:-:|
| Claude | 4 | 5 | 4 | **13** |
| ChatGPT | 5 | 5 | 3 | **13** |
| Gemini | 4 | 4 | 3 | **11** |

### Observations

- **Zero-shot** is cheapest but gives the least reasoning.
- **Few-shot** gives the most consistent format for a small token cost.
- **Chain of Thought** gives the best reasoning and a correct calculation, but costs the most tokens.
- **Persona** adapts tone to the audience without changing the facts.
- **Reverse** is useful for turning a good output into a reusable prompt.
- **Graph** is strong for fault tracing, but the graph itself adds tokens.
- **Active** avoids wrong assumptions by asking first, at the cost of one extra turn.
- Thresholds and durations are examples; a real system must calibrate them for the crop, soil and climate.

---

## Result

Thus, the various prompt patterns (Zero-shot, Few-shot, Chain of Thought, Persona, Reverse, Graph and Active Prompting) were executed successfully for the Smart Irrigation case study and evaluated on reasoning, correctness and token usage.
