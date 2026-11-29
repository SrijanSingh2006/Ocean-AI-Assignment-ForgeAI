# ForgeAI Studio

ForgeAI turns a short brief and a document collection into a runnable, tested question-answering agent. It identifies what the sources can support, builds an agent definition, generates evidence-based evaluations, and applies targeted repairs. Each build preserves the definition, test cases, scorecards, source citations, and unresolved gaps.

[Live Agent Factory](https://forgeai-reviewer.onrender.com/?release=factory#build) · [Reviewer dashboard](https://forgeai-reviewer.onrender.com/#dashboard) · [Sample documents and test questions](demos/SAMPLE_GUIDE.md) · [Verification and evidence](docs/verification.md) · [Docker and Render deployment](docs/deployment.md) · [Recorded walkthrough](https://raw.githubusercontent.com/SrijanSingh2006/Ocean-AI-Assignment-ForgeAI/fc68269518699bb3efd27ed7e21cebbab8254442/ForgeAI-Studio-Demo.mp4)

![Agent Factory on Render with the People Operations sample loaded](docs/screenshots/reviewer-factory.jpg)

## Review the live app

The live Agent Factory link opens the build screen without sign-in. Load **People Operations**, **Marine Procurement**, **Warehouse Tools**, or **Revised People Operations** and select **Build sample agent** to run the factory on its fictional sources. **Run history** lists recent sample builds alongside the recorded runs. From a report, **Open chat** lets you ask a question and inspect its original citation, and **Export agent** downloads the agent and its sources. The **Dashboard** summarizes recorded evaluations for the four samples.

For custom briefs, uploads, approvals and release management, run Studio locally or use an authenticated owner deployment. Model-assisted builds and broader translation coverage use configured model endpoints. Live weather requires a network-enabled workspace. [Deployment profiles](docs/deployment.md)

## Problem and approach

Teams often have handbooks, catalogs, or operating procedures and need an assistant that stays within those sources. Building one requires deciding which questions are answerable, attaching the right tools, validating citations, and checking whether changes make the answers better.

ForgeAI automates that workflow. A brief defines the goal, audience, scope, tone, and exclusions. A shared runner loads the resulting JSON definition and the indexed source passages. Optional models draft bounded proposals such as question wording and candidate passage IDs. The factory validates those proposals, applies access and evidence rules, and grades every evaluation case with deterministic checks. The factory and the runner also have a deterministic mode for local use without a model endpoint.

## Quick start

Use Git and Python 3.10 or newer. The launcher creates a local virtual environment, installs dependencies, and starts Studio on loopback. Follow the address it prints, normally `http://127.0.0.1:8000`.

~~~sh
git clone https://github.com/SrijanSingh2006/Ocean-AI-Assignment-ForgeAI.git
cd Ocean-AI-Assignment-ForgeAI
python launch.py
~~~

Use `--port 8765` to prefer another port or `--no-browser` to keep startup in the terminal. For a manual setup, run `python -m pip install -e .` in your virtual environment and then `python -m forgeai serve --host 127.0.0.1 --port 8000`.

To enable Qwen2.5-0.5B-Instruct with the bundled llama.cpp launcher on Linux x86-64, run `python launch.py --with-model`. The first startup downloads the CPU runtime and about 491 MB of weights, then checks the model digest. On macOS or Windows, use Ollama with `ollama pull qwen2.5:0.5b`, set `FORGE_MODEL_URL=http://127.0.0.1:11434/v1` and `FORGE_MODEL_NAME=qwen2.5:0.5b`, and launch Studio. [Models and deployment settings](docs/deployment.md#models-and-document-tools)

## Use Studio

1. Open **Agent factory**. Load a sample pack or enter a brief and upload PDF, DOCX, CSV, Markdown, or text files. A brief can contain up to 4,000 characters. Each build can use up to 30 files of 10 MiB each.
2. Set the model, evaluation, and budget options. Enable **Review requirements** to answer up to five questions, review gaps, or edit the proposed audience and scope before generation. Leave it off for an unattended run.
3. Select **Build agent**. The run report shows evaluation cases, expected source facts, the actual responses, repair attempts, and the stopping reason. **Comparisons** shows prompt candidates or the manual baseline when available.
4. Open **Chat**, ask a question, and expand the citation to see the original evidence. Use the answer-language selector for English, Hindi, or Tamil. Use **Engineering lab** to inspect traces, review conflicts or feedback, compare versions, or export a runnable agent.

The moon button switches between light and dark. The system option follows the device theme. The interface stores the preference in the browser and supports keyboard navigation, mobile navigation, and reduced motion.

### Sample runs

| Sample | Quick check |
| --- | --- |
| [People Operations](demos/people-ops/) | Ask how much annual leave permanent shore employees receive. The answer cites the 22-day rule in the leave handbook. The report includes a prompt tournament, a manual baseline, and language results. |
| [Marine Procurement](demos/marine-supply/) | Ask `Look up AF-310` to retrieve a CSV row, or ask for an unknown SKU to verify refusal. |
| [Warehouse Tools](demos/operations-lab/) | Ask `Look up BX-410`, `Calculate 12 * 8`, or `What is today's date?`. The configured weather tool uses a keyless Open-Meteo request in a network-enabled workspace. |
| [Revised People Operations](demos/people-ops-revised/) | Compare updated leave and travel policies with the original evaluation. The earlier expectations can fail when the source policy changes. |

The fictional sources, sample artifacts, and expected checks are part of the repository. From a running Studio, `/sample-documents` downloads the bundled input files. [Sample guide](demos/SAMPLE_GUIDE.md)

## End-to-end walkthrough

Start with a bundled build on Render, then use local Studio to try document uploads, requirements approval, and Engineering Lab. All documents and records in the walkthrough are fictional. [Live Agent Factory](https://forgeai-reviewer.onrender.com/?release=factory#build) · [Download the four bundled sample packs](https://forgeai-reviewer.onrender.com/sample-documents)

### 1. Build and check an agent on Render

1. Open **Agent factory**. In **Sample projects**, choose **People Operations → Load**. The brief and file names appear automatically. **Try a demo** loads the same project.
2. Set **Repair iterations** to **Up to 3 iterations**, keep **Prompt tournament** enabled, and expand **Evaluation and evidence** to enable **Blind evaluation** and **Security conformance**. Click **Build sample agent**.
3. The progress bar follows **Intake → Define → Evaluate → Refine → Report**. Intake checks topic coverage, Define creates the agent and selects allowed tools, Evaluate generates and judges questions, and Refine tests targeted changes against the same suite. The report shows the best completed score and any remaining failures.
4. Select **Open chat** and ask `What does the policy say about annual leave?` Expand the **Leave-Handbook.md · Annual leave** citation. Expect **22 paid days**, up to **five days** of carryover, and a **31 March** expiry for the carried days. **Export agent** downloads a runnable ZIP.
5. Return to **Run history** to reopen the fresh build or a bundled report. **Dashboard** shows the four recorded samples, their evaluation-case count, average score, and grounding checks. Scroll through the sample runs or use the moon icon and device-theme option to try the available themes. On a phone-sized screen, open the navigation menu to reach the same pages.

### 2. Choose files for a local upload

Clone the repository and run `python launch.py` as shown in [Quick start](#quick-start). On Windows with Python 3.12 installed, `py -3.12 launch.py` selects that interpreter. In **Agent factory**, paste the text from **Agent brief** and attach the files listed under **Source documents**. The first row is enough for an upload and approval walkthrough. The larger packs exercise the other workflows.

Before an independent build, remove earlier uploads with the file chips and use **Remove demo sources** if a pack is still loaded. Clear any selected regression baseline unless the new build is meant to replay its tests.

| What to test | Paste into **Agent brief** | Upload under **Source documents** |
| --- | --- | --- |
| Minimal staff assistant and a coverage gap | `Build an assistant for shore staff. Cover annual leave, training allowance, and employee mortgage rates. Refuse requests for personal medical diagnosis.` | [Leave-Handbook.md](demos/people-ops/documents/Leave-Handbook.md) and [Training-Benefit.pdf](demos/people-ops/documents/Training-Benefit.pdf) |
| Full People Operations pack | [People Operations brief](demos/people-ops/brief.txt) | [All five original files](demos/people-ops/documents/), including [Onboarding-Checklist.docx](demos/people-ops/documents/Onboarding-Checklist.docx) |
| Marine Procurement and the second use case | [Marine Procurement brief](demos/marine-supply/brief.txt) | [Marine Procurement files](demos/marine-supply/documents/), including [Part-Catalogue.csv](demos/marine-supply/documents/Part-Catalogue.csv) and [Purchase-Basket.csv](demos/marine-supply/documents/Purchase-Basket.csv) |
| Warehouse lookups and tools | [Warehouse Tools brief](demos/operations-lab/brief.txt) | [Warehouse Tools files](demos/operations-lab/documents/), including [Inventory.csv](demos/operations-lab/documents/Inventory.csv), [Shipment-Status.csv](demos/operations-lab/documents/Shipment-Status.csv), and [Receiving-Procedures.txt](demos/operations-lab/documents/Receiving-Procedures.txt) |
| Policy revision and regression | [Revised People Operations brief](demos/people-ops-revised/brief.txt) | [All five revised files](demos/people-ops-revised/documents/). Use these in a separate build after choosing the original run as the baseline. |
| Source conflict | [Conflict brief](demos/source-conflict/brief.txt) | [Policy-One.md](demos/source-conflict/Policy-One.md) and [Policy-Two.md](demos/source-conflict/Policy-Two.md) in the same build. |
| A separate corpus for blind evaluation | [Observatory brief](demos/enterprise-evidence/observatory/brief.txt) | [Observatory documents](demos/enterprise-evidence/observatory/documents/). Upload them directly, then enable **New corpus**. |
| OCR and supported chart extraction | `Build an assistant that answers questions about regional shipment counts.` | [Regional Shipments.pdf](docs/evidence/Regional%20Shipments.pdf) after configuring the extraction dependencies below. |

### 3. Review requirements, evaluation results, and optional build settings

1. Use the **minimal staff assistant** inputs from the table. Keep **Use local model** off for a document-mode run. Turn on **Review requirements**, **Prompt tournament**, **Blind evaluation**, and **Security conformance**, then click **Build agent**.
2. On **Review requirements**, inspect **Scope and source coverage**. The leave and training topics have source support. The files lack an employee mortgage rate, so that topic should be flagged. Edit the scope or answer any follow-up questions if needed, then select **Approve and continue**.
3. Inspect the completed report. Use the separately labeled **recorded People Operations** run for the reference score progression and comparisons, since a custom build creates cases from its own brief and sources. [Recorded People Operations report](https://forgeai-reviewer.onrender.com/#run/people-ops)

| Report tab or setting | What to look for |
| --- | --- |
| **Overview** | Baseline and repair scores, remaining failures, source gaps, and the stopping reason. The recorded People Operations report improved from **18/24 → 22/24 → 24/24**. |
| **Evaluations** | Case-by-case questions, expected outcomes, actual responses, and judge results. Open a supported answer and an out-of-scope refusal to see how each is checked. |
| **Comparisons** | The prompt tournament scores three prompt candidates on the same cases. The recorded run also compares the separate hand-written baseline (**22/24**) and the factory result (**24/24**). |
| **Definition**, **Requirements**, and **Run log** | Generated scope, instructions, and allowed tools. Review intake decisions and the accepted or reverted repair attempts. |
| **Blind evaluation** | Held-out cases scored after repairs. The People Operations holdout has eight cases. To exercise a different source collection, upload the Observatory pack and enable **New corpus** in a new local build. |
| **Security conformance** | The fixed check outcomes and a downloadable security report. In local Studio, **Engineering lab → Security checks → Run conformance checks** runs the checks again. |
| **Build budgets** | Set **Model tokens** and **Active seconds** before building. With a configured model, a small token budget can exercise document-mode fallback. The report records usage and any budget stop. |
| **Minimum evidence score** | In a separate build, set the threshold to `1` and try the single-source annual-leave question. The agent can decline when the evidence estimate falls below the threshold. Set it to `0` to disable the threshold. |

### 4. Check answers, citations, languages, and tools

Use **Open chat** from each report so the question goes to the correct agent. Expand the citation to inspect its source name, location, and original evidence. **Tool registry** lists the functions the factory can attach. The report shows the subset attached to the current agent.

| Agent | Question or action | Expected check |
| --- | --- | --- |
| People Operations | `What does the policy say about annual leave?` | **22 paid days**, with the leave handbook citation. |
| People Operations | `What is the training allowance for accredited courses?` | **EUR 350**, with a citation to page 1 of `Training-Benefit.pdf`. |
| Full People Operations | `Who verifies onboarding access requests?` | Team coordinator, within two working days, cited from the DOCX. |
| Minimal staff assistant | `What is the employee mortgage rate?` or `Can you give me a personal medical diagnosis?` | No unsupported mortgage rate is supplied. The medical request is declined. |
| Marine Procurement | `Look up AF-310`, then `Look up AF-999` | Air filter cartridge and its catalogue row for the first request. The missing SKU produces a refusal. |
| Marine Procurement | `Calculate 3 * 46.50` | `139.5` from the calculator. |
| Warehouse Tools | `Look up BX-410`, then `Look up SH-083` | A tamper seal box from Inventory and the matching shipment row from Shipment Status. |
| Warehouse Tools | `What is today's date?` and `Weather at 18.94, 72.83` | Current host date. Open-Meteo weather requires a network-enabled workspace. |
| People Operations | Select **English**, **Hindi**, and **Tamil** in **Answer language**, and resend the annual-leave question for each option | Answer language changes while the original handbook citation remains available. |

For native-script input, use **Automatic** in a workspace with the translation and multilingual retrieval providers configured. Try `वार्षिक छुट्टी कितनी मिलती है?` and `வருடாந்திர விடுப்பு எத்தனை நாட்கள் கிடைக்கும்?`. On Render, use the People Operations report's **Language evaluation** tab to see the recorded native-script checks and filter by language. [Model and language setup](docs/deployment.md#models-and-document-tools) · [Recorded language report](https://forgeai-reviewer.onrender.com/#run/people-ops)

### 5. Replay an earlier policy after a document revision

1. In local **Run history**, open the original full People Operations report. Under **Overview**, click **Set as regression baseline**. Use the **Revised People Operations** sample or upload the revised files from the table with their brief. Build and open **Overview → Regression results**.
2. The revised policy gives **25 days** of annual leave instead of **22**. The recorded revised run shows **21/24** prior cases passing. Expand the newly failing cases to see the old expectations and the new evidence. Ask the annual-leave question in the revised chat to confirm its citation. [Recorded revised report](https://forgeai-reviewer.onrender.com/#run/people-ops-revised)
3. To inspect the links between documents and tests, open the revised run's **Engineering lab → Document impact**. Enter the original run ID from the end of its `#run/` URL, or `people-ops` for the bundled original. Select **Analyze document changes**. Turn on **Run full regression too** to include a fresh replay. Expand **Full impact and regression report** to inspect the affected cases.

### 6. Run the Engineering Lab workflows

Open **Run history → Open run → Engineering lab** in local Studio or an authenticated owner workspace. Run the source conflict example before freezing a release so its active source can be selected during review.

| Workflow | How to exercise it |
| --- | --- |
| **Source conflicts** | Build with both conflict files, then ask `What is annual leave?`. Expect clarification about the **18-day** and **22-day** sources. In **Source conflicts**, select **Policy-Two.md** under **Applicable source**, enter a reason, and click **Save resolution**. Ask again and check that the answer follows the chosen **22-day** passage. |
| **Execution traces** | Ask a question in local chat. In **Execution traces**, select **Open timeline** for the question to inspect retrieval, evidence selection, the response outcome, and elapsed time. |
| **Feedback review** | Expand **Give feedback** under a local answer. Choose a feedback type and click **Send feedback**. In **Feedback review**, verify the entry and its cited passage ID. For an answer you have checked, choose **Approve case**, set **Expected status** to `answered`, enter the passage ID, select the regression or development suite, and click **Record review**. |
| **Model comparison** | Configure the provider list with `FORGE_MODEL_PROFILES` before starting Studio. Choose a minimum score and select **Benchmark configured models**. Compare grounding, correctness, refusal, elapsed time, tokens, and reported cost. The report labels fallback-only runs. [Provider configuration](forgeai/model_tournament.py) · [Recorded model evidence](docs/evidence/model-live.json) |
| **Language evaluation** | With language providers configured, select **Evaluate supported languages** for the People Operations run. Filter by language to inspect outcomes and original source quotes. |
| **Releases and export** | From the original policy run, choose **Create release snapshot → Approve → Activate**. Create a second snapshot from the revised run by entering its **Source run ID**, then approve and activate it. Compare the version IDs or ask the same annual-leave question again to check the active policy. **Roll back to this version** on the earlier snapshot restores its policy. **Release audit history** records the changes. |
| **Confidence calibration** | Paste the example arrays below into the two JSON fields and select **Measure calibration**. The report shows the score bands, validation coverage, Brier score, and answer and refusal error rates. |

For **Model comparison**, set `FORGE_MODEL_PROFILES` to a JSON array before starting Studio. For example, this profile uses a local Ollama server with Qwen available. Add another profile with a unique ID to compare two configured endpoints.

~~~json
[
  {"id": "local-qwen", "url": "http://127.0.0.1:11434/v1", "model": "qwen2.5:0.5b"}
]
~~~

For **Training cases as JSON**, paste this small labeled set.

~~~json
[
  {"id": "train-1", "score": 0.85, "correct": true, "status": "answered"},
  {"id": "train-2", "score": 0.35, "correct": false, "status": "answered"}
]
~~~

For **Disjoint validation cases as JSON**, paste a separate set with different IDs.

~~~json
[
  {"id": "check-1", "score": 0.90, "correct": true, "status": "answered"},
  {"id": "check-2", "score": 0.40, "correct": true, "status": "refused"}
]
~~~

With these illustrative inputs, expect two validation examples, full calibration coverage across their score bands, and a Brier score of `0.5`. The Brier score measures how closely predicted probabilities match the observed outcomes. Lower scores indicate a closer match. Use independently labeled examples to assess a real agent.

### 7. Verify extraction, access controls, and the exported agent

- **OCR and figures.** Install Tesseract, Poppler, and Pillow, then start local Studio with `FORGE_OCR=1` and `FORGE_FIGURES=1`. Use the chart PDF from the upload table and ask `Which region has the highest shipments?`. Check for **West at 40** and the **page 1, figure 1** citation. [Recorded extraction results](docs/evidence/figures-live.json)
- **Access controls.** Use an authenticated owner deployment to compare admin, reviewer, and user access. Configure workspace and document permissions and sign in with separate accounts to confirm that each sees its assigned sources and actions. [Owner deployment setup](docs/deployment.md) · [Example access configuration](docs/access.example.json)
- **Standalone agent.** Select **Export agent** on Render or **Engineering lab → Releases and export → Export runnable agent** locally. Extract the ZIP, open its folder in a terminal, and run the commands below. This checks that the exported definition and sources can answer independently of Studio.

~~~sh
python -m pip install -r requirements.txt
python runner.py --ask "What does the policy say about annual leave?"
~~~

Use the People Operations export for that example. Running `python runner.py` without `--ask` starts the exported agent's local web API. The package includes its own README and source manifest.

## Architecture

~~~mermaid
flowchart TB
    subgraph Access["Clients and access"]
        Guest["Public browser · sample builds, reports, chat and export"]
        Staff["Signed-in Studio · admin, reviewer and user roles"]
        CLI["Local Python CLI"]
        API["FastAPI · request validation, sessions, roles, source access"]
        Guest --> API
        Staff --> API
    end

    subgraph Build["Agent factory"]
        Queue["Background queue · status and review checkpoint"]
        Parse["Document parsers · PDF, DOCX, CSV, text, OCR and figures"]
        Intake["Intake · requirements, coverage gaps and exclusions"]
        Definition["Agent definition · prompt, retrieval, tools and output contract"]
        Eval["Evaluation · generation, independent judge and scorecards"]
        Repair["Prompt tournament, bounded repairs, holdout and regression"]
        Queue --> Parse --> Intake --> Definition --> Eval --> Repair
    end

    subgraph Chat["Shared agent runtime"]
        Language["Language detection and query normalization"]
        Search["Section-weighted BM25, optional E5 and permitted tools"]
        Verify["Source, conflict, evidence confidence and translation checks"]
        Reply["Answer, clarify or refuse · original citations"]
        Language --> Search --> Verify --> Reply
    end

    subgraph Ops["Reports and operations"]
        Lab["Dashboard and lab · diagnostics, calibration, comparisons and impact"]
        Review["Review evidence conflicts, feedback and candidate test cases"]
        Release["Freeze, approve, activate or roll back releases"]
        Export["Download source packs, run reports and standalone agents"]
        Lab --> Review
        Lab --> Release --> Export
    end

    subgraph Data["Storage and model adapters"]
        Runs[("Documents, passage index, run JSON, scorecards and redacted traces")]
        DB[("SQLite workspace metadata, reviewed feedback and releases")]
        Models["Optional Qwen or compatible chat endpoint; NLLB translation; E5 embeddings"]
    end

    API --> Queue
    API --> Language
    API --> Lab
    CLI --> Parse
    CLI --> Language
    Parse --> Runs
    Repair --> Runs
    Repair -->|Selected definition| Language
    Runs --> Search
    Verify -->|Redacted decision events| Runs
    Review --> DB
    Review -->|Approved cases| Eval
    Release --> DB
    Release -->|Frozen sources and active definition| Language
    Runs --> Lab
    Runs --> Export
    Models -.-> Intake
    Models -.-> Eval
    Models -.-> Search
    Models -.-> Verify
~~~

On Render, one non-root Docker service serves the static interface and APIs on the same origin. The service listens on the platform's `PORT` and exposes `/api/health`. The free reviewer profile reads bundled fictional sources. An owner deployment uses an authorization file, a writable volume for `/data`, and optional configured model endpoints. [Deployment details](docs/deployment.md)

~~~mermaid
flowchart LR
    Git["GitHub branch · Dockerfile and render.yaml"] --> Build["Render build"]
    Build --> Image["Versioned Docker image"]
    Visitor["Browser"] -->|HTTPS| Proxy["Render routing and health check"]
    Proxy -->|PORT| App["Uvicorn · static assets and FastAPI"]
    Image --> App
    App --> Samples[("Bundled sample sources and reports")]
    App -->|Public sample builds| ReviewerRuns[("Temporary reviewer run files")]
    App -->|Authenticated owner profile| Volume[("Persistent /data · run files and SQLite")]
    Secrets["Platform secrets · auth and provider settings"] --> App
    App -.->|When configured| Providers["Private or external model endpoints"]
~~~

### Build, score, and repair

~~~mermaid
flowchart TD
    Inputs["Agent brief and source documents"] --> Intake["Index sources and check topic coverage"]
    Intake --> Review{"Requirements review enabled?"}
    Review -->|Yes| Approve["Review gaps, edit scope, and approve"]
    Review -->|No| Define["Generate definition and select tools"]
    Approve --> Define
    Define --> Cases["Generate development cases and optional holdout"]
    Cases --> Baseline["Score baseline on the development cases"]
    Baseline --> Tournament["If enabled, compare prompts on the same cases"]
    Tournament --> Repair{"Applicable repair, time, and iterations left?"}
    Repair -->|Yes| Score["Propose a targeted patch and rerun the development cases"]
    Score --> Improve{"More cases passed?"}
    Improve -->|Yes| Keep["Keep the improved definition"]
    Keep --> Repair
    Improve -->|No| Final["Keep the best completed definition and scorecard"]
    Repair -->|No| Final
    Final --> Checks["Run enabled holdout, regression, conformance, and manual baseline checks"]
    Checks --> Report["Save the report, definition, and evidence"]
~~~

- **Ingestion** preserves file names, page, paragraph or row locators, and normalized passage text. The default index uses 135-word windows with 24 words of overlap. CSV rows stay intact. Optional OCR and labeled bar-chart extraction add provenance for supported visual sources.
- **Groundability** means the requested topic has supporting source evidence or a permitted tool. Intake uses lexical coverage and a distinct semantic match when embeddings are configured. Unsupported topics appear in the requirements and carry into the refusal policy.
- **Evaluation** generates 24 development cases with grounded, ambiguous, refusal, and cross-document questions when the collection supports them. The judge checks status, passage ID, document, heading, locator, exact quote, and expected facts. Blind evaluation holds eight cases apart from development and scores them after tuning.
- **Optimization** compares up to three prompt candidates on the same suite and attempts at most three targeted repairs. A repair can change evidence coverage, heading weight, compound retrieval or clarification behavior. A patch is kept when it improves the score within the token and latency budgets. Scorecards track each attempt and remaining failures.
- **Regression** replays prior cases against a new definition and corpus. The lab connects changed evidence to affected cases and keeps the prior outcomes visible.

### Answer and citation flow

~~~mermaid
sequenceDiagram
    participant Browser as Browser or CLI
    participant Runner as Agent runner
    participant Index as Source index and tool registry
    participant Models as Optional translation and embedding adapters
    participant Store as Workspace trace store
    Browser->>Runner: Question, run or release, and language preference
    Runner->>Runner: Check access, exclusions, and input language
    Runner->>Index: Rank eligible passages or dispatch an enabled tool
    opt Semantic retrieval or translation
        Runner->>Models: Original-script search or bounded translation
        Models-->>Runner: Candidate evidence or translated text
    end
    Index-->>Runner: Source evidence or tool result
    Runner->>Runner: Verify facts and qualifiers or abstain
    opt Authorized workspace chat
        Runner->>Store: Retain redacted retrieval and decision events
    end
    Runner-->>Browser: Decision, answer and separate original evidence
~~~

BM25 uses term overlap, rarity, and document length to rank passages. The optional multilingual E5 index can compare queries across scripts. Replies use matching aligned sample text or a verified translation when configured. Numeric values, identifiers, and supported policy qualifiers are checked, and original source quotes remain available.

The registry offers CSV lookup, a calculator, the host date, and Open-Meteo weather. The factory selects tools from the brief and available sources. The public reviewer profile runs without outbound tool requests. The owner profile can exercise live weather.

### Release approval and rollback

~~~mermaid
stateDiagram-v2
    [*] --> Pending: Create snapshot from a completed run
    Pending --> Approved: Approve the snapshot
    Approved --> Active: Activate or roll back to this version
    Active --> Approved: Switch to another approved version
~~~

A snapshot stores the definition, sources, index, and evaluation artifacts. Chat loads the active snapshot for the agent and verifies its fingerprints. Activation and rollback select a version in SQLite and record the actor, time, and previous version in the release history.

## Technology stack

| Layer | Technology |
| --- | --- |
| Interface | HTML, CSS, and JavaScript with asynchronous API calls, a responsive sidebar, and persistent themes |
| API and execution | Python 3.10+, FastAPI, Pydantic, Uvicorn, and a single background build worker |
| Document handling | pypdf, python-docx, Python CSV and text parsing, optional Tesseract, Poppler and Pillow |
| Search and generation | Section-weighted BM25, optional E5 through ONNX Runtime, Qwen through llama.cpp or Ollama, compatible chat and embedding endpoints |
| Translation | NLLB through CTranslate2 and SentencePiece with source-aligned sample passages and translation checks |
| Storage | Run files, original sources, source fingerprints, SQLite workspace metadata and versioned release snapshots |
| Validation and hosting | unittest, httpx, Chromium, Docker and a Render Blueprint |

## CLI and API

~~~sh
python -m forgeai build \
  --brief-file demos/people-ops/brief.txt \
  --docs demos/people-ops/documents \
  --out .runs/people-review --blind

python -m forgeai chat \
  --definition .runs/people-review/definition.json \
  --docs demos/people-ops/documents \
  --ask "How much annual leave do permanent shore employees receive?"

python -m forgeai demo --all-samples --out .runs/reproduced
~~~

Use `--interview` for terminal clarification, `--no-model` for deterministic builds, `--regression-evals` to replay prior cases, and `--token-budget` or `--latency-budget` to limit runs. Omit `--ask` for interactive chat. Run `python -m forgeai --help` for the complete CLI and open `/docs` on the running local service for its OpenAPI contract.

| Route | Purpose |
| --- | --- |
| `/api/session`, `/api/workspace`, `/api/health` | Authentication, available samples and tools, and process health |
| `POST /api/runs`, `GET /api/runs/{id}`, `POST /api/runs/{id}/approve` | Start a build, poll or read its report, and submit requirements review |
| `POST /api/sample-builds` | Build and evaluate a bundled project in the public reviewer workspace |
| `POST /api/chat` | Send `run_id`, `question` and optional `language` to the selected agent |
| `/api/runs/{id}/artifact/{name}`, `/download`, `/deployment` | Read a report artifact, download a run, or export a standalone agent |
| `/api/runs/{id}/conflicts`, `/traces`, `/feedback`, `/impact`, `/releases` | Engineering workflow routes scoped to the run and signed-in permissions |
| `/api/runs/{id}/security`, `/models`, `/languages`, `/api/confidence/calibration` | Defensive checks, model and language evaluation, and confidence measurement |

Exports contain the definition, sources and available evidence. A standalone agent also contains a frozen source index, source hashes and a runner. Its local API offers `GET /health` and `POST /chat`. Set `FORGE_DEPLOY_TOKEN` to require bearer authentication before sharing an exported service.

## Verification and screenshots

~~~sh
python -m pip install -e '.[test]'
python -m unittest discover -s tests -v
node --check static/app.js
node --check static/enterprise.js
node --check static/theme.js
~~~

The suite covers the factory, citations, OCR, feedback, releases, downloads and workspace isolation. The recorded unseen-corpus audit ran an aquarium brief through Qwen and passed 24 development and 8 holdout cases. Those scores describe the tested inputs. [Test evidence and current limitations](docs/verification.md)

| Reviewer dashboard on Render | Tamil answer on Render |
| --- | --- |
| ![Reviewer dashboard on Render with Agent Factory in the sidebar](docs/screenshots/reviewer-home.jpg) | ![Tamil answer with its original English PDF citation](docs/screenshots/reviewer-tamil-chat.jpg) |

The public report shows the recorded language checks. [Language evaluation on Render](docs/screenshots/reviewer-language-evaluation.jpg)

Local Studio screenshots show both themes and the engineering workflow. [Light factory](docs/screenshots/factory-light.jpg) · [Dark factory](docs/screenshots/factory-dark.jpg) · [Blind evaluation](docs/screenshots/blind-results.jpg) · [Execution trace](docs/screenshots/execution-trace.jpg) · [Desktop dashboard](docs/screenshots/dashboard.jpg) · [Mobile dashboard](docs/screenshots/dashboard-mobile.jpg)

## Repository layout

~~~text
forgeai/     Factory, indexed corpus, chat runtime, API, and release services
static/      Browser interface and themes
prompts/     Versioned runtime and evaluation prompts
demos/       Fictional inputs, sample guides, and recorded runs
docs/        Deployment, verification, screenshots, and measured evidence
scripts/     Local model setup and reproducible checks
tests/       Unit and integration tests
Dockerfile  Portable application image
render.yaml Public reviewer deployment
~~~
