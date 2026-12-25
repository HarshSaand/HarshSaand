<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/signal-system-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/signal-system-light.svg">
  <img alt="Harsh Saand's animated signal map connecting semiconductor intelligence, speech, vision, and trustworthy AI" src="assets/signal-system-light.svg">
</picture>

# Harsh Saand

**I build AI systems for engineering problems that need more than a confident prediction.**

Process physics becomes a fast design tool. A wafer image becomes an inspectable review signal. A noisy system log becomes a traceable investigation path. I enjoy taking that journey from mechanism to model to interface, while being equally clear about where the result stops being reliable.

**For example:** I might combine process conditions with wafer imagery to understand a manufacturing outcome, or connect images, language, and system logs to investigate a problem from more than one source. The domain may change, but my approach stays consistent: define the inputs and assumptions, preserve the evidence behind each result, test realistic failure cases, and state clearly what the system cannot conclude.

<img alt="Recruiter introduction covering December 2026 graduation, role interests, Singapore preference, and international mobility" src="assets/recruiter-card.svg" width="100%">

[Email](mailto:harshsaand@yahoo.com) · [LinkedIn](https://www.linkedin.com/in/harsh-saand-961228230) · [Portfolio](https://harshsaand.github.io/) · [Start a technical conversation](https://github.com/HarshSaand/HarshSaand/issues/new?title=Technical%20conversation%3A%20&body=Hi%20Harsh%2C%0A%0AI%20was%20looking%20at%20...)

**Navigate:** [Start with a project](#start-with-a-project) · [Explore by field](#explore-by-field) · [How I approach a problem](#how-i-approach-a-problem) · [Technical stack](#technical-working-set) · [Get in touch](#lets-compare-notes)

---

## Start with a project

| If you are interested in… | Start here | What you will find |
|---|---|---|
| AI agents that handle payments | **[Within limits, still wrong](https://github.com/HarshSaand/within-limits)** | On 480 synthetic trap cases, a spending limit let 244 bad payments through from a 14B model; adding a match against company records cut that to 59 |
| Semiconductor inspection | **[SEM Review](https://github.com/HarshSaand/sem-review)** | Defect segmentation with editable masks: 0.941 mean Dice on 919 held-out public SEM images, mostly from one defect class |
| Computational lithography | **[LithoTwin](https://github.com/HarshSaand/lithotwin-computational-lithography)** | 0.902 IoU on 252 simulated clips, with much weaker results outside the training range |
| Semiconductor process modelling | **[ProcessTwin](https://github.com/HarshSaand/processtwin-semiconductor-ai)** | Simulator-backed oxidation and diffusion surrogates with out-of-range checks and inverse recipe search |
| Road-scene detection | **[Workzone Evidence](https://github.com/HarshSaand/workzone-evidence)** | A small work-zone object detector with a split audit and its failure cases kept visible |

Simulator results are not fab accuracy, and synthetic cases are not evidence from live payments.

## Explore by field

| Field | What I build | Where to browse |
|---|---|---|
| **Semiconductor intelligence** | Computational lithography, process surrogates, wafer map understanding, engineering diagnostics | [Semiconductor projects](https://harshsaand.github.io/#work) |
| **Speech and NLP** | Local transcription, translation, diarization, retrieval, and streaming risk signals | [Speech and language projects](https://harshsaand.github.io/#work) |
| **Computer vision and multimodal AI** | Spatial inspection, media integrity evidence, 3D reconstruction, and controlled visual generation | [Vision projects](https://harshsaand.github.io/#work) |
| **Finance and payments** | Agent payment controls, signal research, portfolio risk and trade-flow forecasting | [Within limits](https://github.com/HarshSaand/within-limits) · [FactorForge](https://github.com/HarshSaand/factorforge) · [FlowRisk](https://github.com/HarshSaand/flowrisk) |
| **Evaluation and model assurance** | Grouped splits, calibration, abstention, provenance, and reproducible stress testing | [Evaluation projects](https://harshsaand.github.io/#work) |

<details>
<summary><b>Recent repository activity</b></summary>

<!-- RECENT_WORK:START -->
**[Within Limits](https://github.com/HarshSaand/within-limits)**<br>
An invoice paying LLM agent can stay within its spending limit and still pay the wrong amount. Synthetic test of limit checks against three way record matching.<br>
<sub>Python / ai safety / fintech / Dec 2026</sub>

**[Spatial Wafer Prediction](https://github.com/HarshSaand/spatial-wafer-prediction)**<br>
Spatial wafer profile prediction with temporal process fusion and wafer level validation.<br>
<sub>Python / Dec 2026</sub>

**[Harshsaand.Github.Io](https://github.com/HarshSaand/HarshSaand.github.io)**<br>
Harsh Saand’s personal website featuring AI engineering experience, education, projects and results.<br>
<sub>HTML / Dec 2026</sub>

**[Wafer Process Signature Triage](https://github.com/HarshSaand/wafer-process-signature-triage)**<br>
Interpretable wafer map classification with spatial signatures, calibrated confidence and similar case retrieval.<br>
<sub>Python / anomaly triage / computer vision / Dec 2026</sub>

**[Workzone Evidence](https://github.com/HarshSaand/workzone-evidence)**<br>
Compact road work object detection with explicit validation limits and browser local inference.<br>
<sub>Python / Dec 2026</sub>

**[Safecross](https://github.com/HarshSaand/safecross)**<br>
Uncertainty aware pedestrian and cyclist risk prediction with an interpretable closed loop simulation demo.<br>
<sub>Python / Nov 2026</sub>
<!-- RECENT_WORK:END -->

</details>

## How I approach a problem

```text
understand what needs to work
        ↓
notice what could go wrong
        ↓
build the simplest useful version
        ↓
test it on realistic cases
        ↓
study the mistakes
        ↓
improve it or explain where it stops
```

**Start with the real problem.** Before choosing a model, I want to understand what someone is trying to decide, what evidence they have, and what a useful result would look like.

**Make the first version easy to inspect.** A smaller system is often more useful because I can see why it works, where it fails, and what should change next.

**Let mistakes guide the next step.** I test the difficult and uncertain cases, not only the examples the system already handles well.

**Keep the conclusion honest.** If the evidence is weak, the system should say so. A useful tool helps a person make a better decision without pretending to know more than it does.

<details>
<summary><b>More experiments and earlier builds</b></summary>

My broader work includes [multi agent Tileworld](https://github.com/HarshSaand/Multi-Agent-Tile-PJ), retrieval augmented generation, diffusion style transfer, disaster tweet classification, and geometric 3D reconstruction. Some are compact experiments; others grew into the systems above.

</details>

## Questions I want to keep chasing

- How can mechanistic models and learned surrogates work together with uncertainty that is actually calibrated?
- How should multimodal integrity systems behave under distribution shift, missing evidence, and deliberate attack?
- How can multilingual speech systems remain private, inspectable, and useful on constrained hardware?

## Technical working set

```text
Learning systems   PyTorch, Transformers, RAG, LoRA/PEFT, model evaluation
Speech and NLP     faster whisper, WhisperX, pyannote, multilingual translation
Vision             CNNs, diffusion models, geometric vision, 3D reconstruction
Engineering        Python, Java, REST APIs, Docker, Kubernetes, GPU computing
```

## Let’s compare notes

I am looking primarily for **full time positions starting February 2027** in applied AI/ML, research engineering, computer vision, semiconductor intelligence, and applications and data engineering. I am also happy to discuss research collaborations or a particularly relevant internship that concludes before full time availability.

If our questions overlap, [email me](mailto:harshsaand@yahoo.com), [connect on LinkedIn](https://www.linkedin.com/in/harsh-saand-961228230), or [start a technical conversation](https://github.com/HarshSaand/HarshSaand/issues/new?title=Technical%20conversation%3A%20&body=Hi%20Harsh%2C%0A%0AI%20was%20looking%20at%20...).


## Project reports

**[SurfaceCheck](https://github.com/HarshSaand/surfacecheck)** compares recorded RGB and 3D surface evidence, with editable inspection regions and exportable review packets. Its fixed study retains the finding that the tested fusion method underperformed RGB alone. [Read the illustrated report](https://github.com/HarshSaand/surfacecheck/blob/main/docs/PROJECT_REPORT.pdf).


Project repositories include a PDF report and an expandable Markdown explanation in `docs/`. These describe the problem, implemented method, logic flow, results, useful outputs and limitations.
