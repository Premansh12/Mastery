# Mastery Learning Skill

A structured agentic custom skill designed for Google Antigravity, Claude Code, and other LLM coding assistants to teach hard, niche, teacher-less technical or scientific topics (e.g. control systems, structural biology, quantum computing) to a high professional level.

It leverages cognitive science principles—retrieval practice, generation-before-explanation, diagnostic pretests, fading scaffolding, and spaced repetition—to guide a learner from novice to expert fluency without simplifying terminology.

---

## Installation

You can install the Mastery Learning skill into your workspace automatically via the `skills` CLI or manually by extracting the skill archive.

### Method 1: Automatic Installation (Recommended)
Run the following command in the root of your project workspace to fetch and install the skill:

```bash
npx skills add Premansh12/Mastery
```

This installs the skill and its supporting files into `.agents/skills/mastery-learning/` inside your project.

*Alternative Installer CLI:*
If using the older `skill` package CLI:
```bash
SKILL_BASE_URL=https://github.com/Premansh12/Mastery/tree/main npx skill skills/mastery-learning
```

### Method 2: Manual Installation
1. Download the [mastery-learning.skill](https://github.com/Premansh12/Mastery/raw/main/mastery-learning.skill) zip bundle from this repository.
2. Create the target skills directory for your coding assistant (e.g., `.agents/skills/` for Antigravity/Claude Code, or `.codebuddy/skills/` for Codebuddy).
3. Unzip the contents of `mastery-learning.skill` into that directory:
   ```bash
   unzip -o mastery-learning.skill -d .agents/skills/
   ```
4. Verify that `SKILL.md`, `references/`, and `assets/` folders exist under `.agents/skills/mastery-learning/`.

---

## Detailed Feature Summary

The Mastery Learning Skill is built on validated cognitive science principles to transform coding assistants into active tutors rather than passive text generators. Below is a detailed breakdown of its core features and under-the-hood mechanisms:

### 1. Interactive Onboarding & Custom Blueprints (`MISSION.md`)
*   **The Problem:** Traditional LLM learning plans are rigid and fail to adapt to a user's background, available tools, or learning objectives.
*   **The Solution:** The skill starts with an interactive diagnostic intake to establish motivation, preferred notes pacing, primary/secondary resource preferences (e.g., tool manuals, scientific blogs), and companion sandbox toggles.
*   **Artifact Output:** The resolved parameters are persisted in `MISSION.md` as a **Custom Learning Blueprint**, serving as the source-of-truth configuration for all future sessions on the topic.

### 2. Expanded Trusted Sources Policy (`TRUSTED-SOURCES.md`)
*   **The Problem:** Web-browsing LLMs often fetch shallow SEO-optimized blog posts, generic code snippets, or spam academic lists.
*   **The Solution:** The skill filters search queries and references strictly through the domain policy specified in [TRUSTED-SOURCES.md](file:///Users/premanshpanigrahi/Desktop/Learn/TRUSTED-SOURCES.md).
*   **Fallback Protocol:** If a lesson covers a domain not listed in the policy, the agent must run the domain check protocol (identifying flagship journals, governing bodies, regulatory/standards sources, and databases) and obtain user approval before extending the list.

### 3. Active Pedagogical Formatting (`lessons/`)
All generated lessons are self-contained HTML pages leveraging custom responsive CSS/JS, designed around active learning patterns:
*   **Generation-Before-Explanation:** Leverages the cognitive *generation effect*. Interactive `predict-before-reveal` boxes force the learner to predict a concept or mechanism before reading the formal explanation.
*   **Fading Scaffolding (Expertise-Reversal Effect):** Notes dynamically shift based on learner performance. A novice receives high-scaffold explanations (worked examples, diagrams, and structural analogies). As competency builds, worked examples fade in favor of direct problem-solving challenges.
*   **Structural Analogies & Pacing:** Concepts are explained using analogies mapping the *mechanism* (not just surface features). Lessons are spacious and paced, avoiding dense, compressed text.
*   **Just-in-Time Margin Glossaries:** A two-column editorial layout keeps actual field terminology clear via inline margin notes, backed by a comprehensive glossary section at the footer.

### 4. Interactive Companion Sandboxes (`practice-sandbox`)
*   To avoid workspace clutter, automatic creation of interactive sandboxes is disabled.
*   **On-Request Creation:** The agent will invoke the sibling `practice-sandbox` skill to construct a localized HTML/Canvas sandbox *only* when explicitly requested by the user (e.g., to interactively manipulate physical or biochemical parameters).

### 5. Client-Side Quiz & Gap Engine (`learning-records/`)
*   **Active Diagnostics:** Every lesson concludes with a 5–8 question generation-based quiz (predictive scenarios, not multiple-choice).
*   **Self-Owned Grading:** The HTML file features an offline JavaScript grading engine that marks correctness and maps incorrect answers to specific core concepts.
*   **Copy-Ready Gap Reports:** Missed questions generate a structured gap-report list in copy-pasteable format (e.g., instructing the agent exactly what concepts to re-teach).
*   **Learning Ledger:** Diagnostic scores, pretest scaffolding levels, and conceptual gaps are documented chronologically in [learning-records/](file:///Users/premanshpanigrahi/Desktop/Learn/learning-records/) to maintain continuity.

### 6. Spaced Repetition via Hermes Cron (`review-state/`)
*   **Unattended Prompts:** Once concepts are mastered, the optional spaced repetition module schedules automated review prompts via a Hermes Agent (Nous Research) cron job, pushing queries straight to Telegram/Discord.
*   **Interval Optimization:** Computes review intervals using a custom ease/streak algorithm, saving state in `review-state/*.json` files.
*   **Active Retrieval:** Generates *freshly phrased* questions rather than repeating quiz questions verbatim to test actual semantic recall.

---

## Directory Structure

When running, the skill manages the following directory tree within the user's workspace:

```
MISSION.md              — the topic, blueprint settings, and learning goal
learning-records/       — markdown files tracking pretest logs, quiz scores, and concept gaps per sub-topic
lessons/                — the generated HTML lessons featuring editorial layouts, definitions, and quizzes
review-state/           — concept state logs tracked for spaced repetition (on confirmation only)
scripts/                — verification and check scripts (e.g., review_check.py)
```

---

## Step-by-Step Example Workflow

The diagram below details the operational loop of the skill, demonstrating how diagnostic states, lesson generation, and spaced reviews interact:

```mermaid
sequenceDiagram
    autonumber
    actor Learner as User
    participant Agent as Coding Assistant (Skill)
    participant Workspace as Local Filesystem
    participant Hermes as Hermes Cron (VPS)

    %% Phase 1 & 2
    Learner->>Agent: "Teach me molecular docking with AutoDock Vina"
    Note over Agent: Check if MISSION.md exists. If not, trigger Intake.
    Agent->>Learner: Ask Motivation, Sources preference, Sandbox toggle, Spacing details
    Learner->>Agent: "I want to run docking simulations. Use university slides & docs."
    Agent->>Workspace: Create MISSION.md (Blueprint) & Propose Syllabus
    Learner->>Agent: Approve syllabus

    %% Phase 3 & 4 & 5
    loop For each Sub-topic (e.g., Scoring Functions)
        Agent->>Learner: Diagnostic Pretest (Generation-based query)
        Learner->>Agent: Respond to pretest (User demonstrates partial knowledge)
        Note over Agent: Set starting scaffolding level to "Moderate" (Fading rules)
        Agent->>Workspace: Search TRUSTED-SOURCES.md -> Query pdb.org / scripps.edu
        Agent->>Workspace: Generate lessons/scoring-functions.html (Spacious notes, predict-boxes)
        Agent->>Learner: Deliver lesson link

        %% Phase 6
        Learner->>Workspace: Opens HTML, reads, completes embedded quiz
        Workspace-->>Learner: Marks answers inline & generates Copy-Ready Gap Report
        Learner->>Agent: Paste Gap Report: "I missed empirical terms and atom typing"
        Agent->>Learner: Re-teaches missed concepts via fresh analogies/examples
    end

    %% Phase 7
    Learner->>Agent: "Set up spaced repetition for molecular docking"
    Agent->>Workspace: Create review-state/scoring-functions.json & scripts/review_check.py
    Note over Hermes: Configured Cron runs daily
    Hermes->>Workspace: Reads review-state/*.json (Identify due items)
    Workspace-->>Hermes: Returns due concept: "empirical scoring function"
    Hermes->>Learner: Push notification: "Explain the visual/empirical energy components of Vina's score"
    Learner->>Hermes: Reply (User explanation)
    Hermes->>Workspace: Grade explanation, update ease/streak, write to review-state/*.json
```

### Narrative Workflow: Molecular Docking with AutoDock Vina

1.  **Intake & Blueprinting:** The user starts the topic. The agent presents 4 onboarding questions. The user indicates they want to dock small molecules to protein structures, prefers official Scripps Vina documentation + academic slides, and disables automatic sandboxes. The agent writes this to `MISSION.md` and proposes a 4-part syllabus:
    1.  *Molecular Mechanics & Force Fields*
    2.  *Grid Parameter Files & Receptor Preparation*
    3.  *Empirical Scoring Functions (Vina)*
    4.  *Stochastic Global Optimization (Lamarckian GA vs. Iterative Local Search)*
2.  **Pretesting & Generating Lesson:** The user approves the syllabus. The agent asks: *"Explain what happens to electrostatic terms when preparing a receptor PDBQT file vs. a standard PDB file."* The user responds correctly about charge addition, setting a faded scaffolding level. The agent creates `lessons/receptor-preparation.html` referencing only `.gov` and `scripps.edu` domains, featuring margin glossaries and a click-to-reveal prediction box about Gasteiger charges.
3.  **Quiz & Gap Loop:** The user completes the lesson and the 6-question quiz. They miss the question on *rigid vs. flexible sidechains*. The HTML page displays a paste-ready block:
    ```
    GAP REPORT: Concept [Sidechain Flexibility] was missed.
    Instruction: Re-explain the rotational degrees of freedom constraint in PDBQT sidechains with a concrete analogy.
    ```
    The user pastes this into the agent chat, resolving the gap in a single turn.

---

## Prompting Techniques

Get the absolute most out of the Mastery Learning Skill by using these copy-pasteable templates to guide the agent:

### 1. Onboarding a New Subject
Use this to trigger the skill for a fresh topic with explicit custom references:
```text
I want to start a new learning mission.
Topic: [Subject, e.g., Kalman Filters for UAV GNC]
Motivation: [Goal, e.g., I need to implement a state estimator in C++ next month]
Preferred Sources: [e.g., academic lecture slides, aerospace manuals, NTRS reports]
Attached documents: [Reference paths or links]
Sandbox Preference: [Only on explicit request / disabled]
```

### 2. Requesting an Interactive Sandbox
If a spatial or dynamic concept is hard to grasp, request a sandbox directly:
```text
I am struggling to visualize the [specific mechanism, e.g., phase delay in feedback loops].
Please invoke the `practice-sandbox` skill to construct an interactive HTML simulation for me to test parameter changes in real time.
```

### 3. Submitting a Gap Report
Use the exact block generated by the HTML lesson quiz to re-teach missed concepts:
```text
I have finished the lesson quiz. Here is my gap report:
=== GAP REPORT START ===
[Paste the copied gap report block here]
=== GAP REPORT END ===
Re-teach these concepts using a different structural analogy and clear derivations.
```

### 4. Fine-tuning Scaffolding / Pacing
If a lesson feels too complex or too basic, recalibrate the agent:
```text
The pacing of this lesson is too [dense / slow]. For the next sub-topic, please [fade scaffolding further by removing basic worked examples / increase explanations and provide a mechanical analogy].
```

---

## Integration Suggestions

### 1. IDE Configuration (Google Antigravity & Claude Code)
Ensure the custom skill is active and mapped properly in your workspace.
*   **Skill Path:** Put `SKILL.md` in your customization root (`.agents/skills/mastery-learning/SKILL.md` for project scope, or global `~/.gemini/config/skills/mastery-learning/SKILL.md`).
*   **Custom Prompting Rule:** Add this block to your local `AGENTS.md` (or workspace rules configuration) to keep the agent strictly aligned:
    ```markdown
    - When a user asks to learn a technical topic, always activate the `mastery-learning` skill.
    - Strictly enforce the domain-level source filtering specified in `TRUSTED-SOURCES.md`.
    - Never auto-generate sandboxes unless requested by name.
    ```

### 2. Spaced Repetition Setup with Hermes Agent
To get daily reviews pushed to your messaging app (Telegram/Discord):
1.  **Deploy Hermes:** Ensure your self-hosted [Hermes Agent]((https://github.com/NousResearch/hermes-agent)) instance is running and has access to your learn directory workspace.
2.  **The Cron Trigger:** Add a cron line to your Hermes scheduler configuration:
    ```bash
    0 9 * * * python3 /path/to/Learn/scripts/review_check.py
    ```
3.  **Review Check Script:** The `scripts/review_check.py` script automatically runs daily, processes your `review-state/*.json` files to check which concepts are due (`today >= last_reviewed + interval_days`), and prints a list of questions to Hermes.
4.  **Grading Loop:** When you reply to Hermes with an explanation, it calls the script with the `--grade` flag, which prompts the underlying LLM to evaluate your recall, updates the state (ease, streak, and interval), and saves the updated JSON file back to your workspace.

---

## Design and Typography Specs

Generated lessons use a highly legible, premium editorial theme:

- **Display Font**: `Instrument Serif` (editorial headers)
- **Body Font**: `Host Grotesk` (high accessibility contrast)
- **Mono Font**: `M PLUS Code Latin` (code and parameters)
- **Theme Palette**: *Blackberry Cream* editorial colors:
  - `--paper`: `#ebf5ee` (Mint Cream background)
  - `--paper-2`: `#bfd1e5` (Pale Sky cards)
  - `--rule`: `#d8bfaa` (Desert Sand separators)
  - `--ink`: `#542344` (Blackberry Cream primary text)
  - `--accent-2`: `#88305c` (Lighter accent for italicized highlights)
- **Highlights**: Key terms are highlighted by italicizing and wrapping in `em` tags to map to the secondary accent.
