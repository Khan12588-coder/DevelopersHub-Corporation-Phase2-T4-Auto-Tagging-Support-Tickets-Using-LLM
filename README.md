# Task 5: Auto Tagging Support Tickets Using LLM

## 🎯 Objective
The primary core goal of this task is to design an automated text classification engine capable of parsing free-form conversational IT support requests and identifying/ranking the top 3 most relevant tags using advanced Prompt Engineering techniques on Large Language Models (LLMs).

## 📊 Evaluation Parameters
- **Categories Range:** `Network Issue`, `Billing Error`, `Account Access`, `Hardware Failure`, `Software Bug`, `General Query`.
- **Framework Strategy:** Direct comparative evaluation tracking performance improvements between **Zero-Shot Learning** configurations and **Few-Shot Learning** context examples.

## 🛠️ Methodology & Approach
1. **Prompt Topography Design:** Crafted specialized contextual constraints restricting raw generation output shapes to strict JSON structural boundaries (`{"tags": [...]}`).
2. **In-Context Learning (Few-Shot):** Injected multiple contextual example chains (query-response targets) to train the localized transformer logic on multi-label priority mapping constraints without model weights manipulation.
3. **Structured Response Formatting:** Set `response_format={"type": "json_object"}` inside OpenAI client instances to completely rule out raw text chat responses during execution.
4. **Web UI Module:** Constructed a dual-column Streamlit workbench containing preset templates alongside live parsing inputs.

## 🚀 Key Results & Observations
- **Few-Shot Dominance:** While Zero-Shot models categorize basic requests efficiently, injecting Few-Shot templates improves operational precision for complex and ambiguous customer service text streams.
- **Strict Output Schema:** Forcing structured JSON mode guarantees flawless automation connectivity with downstream relational systems.

## 💻 How to Run Locally
1. Install the prerequisite modules:
   ```bash
   pip install streamlit openai json