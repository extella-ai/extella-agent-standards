<!-- source: AGENT_METHOD.md sha256:65a7d2ac72c1243b378934912c2689cf7cca8a1466d30c4272e19c7fdae9052e -->

# Building agents on Extella: what the measurements showed

Instructions for agents (Claude, Codex and others) that build agents and apps on Extella. Compiled on 10.11.2026 from measurements taken September–November 2026, extended on 15.11.2026 (expert versions in §5, accepting an agent's work in §8a), 20.11.2026 (guard expert, §3c) and 07.12.2026 (reconciled with rules H122–H163 of the requirements). Every rule below was checked in practice; where it rests on a single experience, that is stated.

**Status: same as `LAB.md`.** The measurements were taken on our own tasks, and the task worlds are synthetic (limits in §7a). This is a method and numbers, not canon: mandatory requirements live in `DEPLOY_REQUIREMENTS.md`. The platform facts in §5 were taken on the live platform; if a fact is more than a month old, re-check it.

Before you start, read the README, `AGENT_BUILD_GUIDE.md`, `APP_FROM_MODULES.md` and `CSPL_GUIDE.md`. This file does not replace them; it adds what the measurements showed: what works, what doesn't, and why.

## 1. The main principle

**The model decides, code computes, the environment keeps order and data.**

A small model (Qwen 9B on a laptop) understands text well and chooses what to do. It is bad at computing over many rows at once and bad at holding a long sequence of steps. Give everything exact to an expert (a saved program). The order of calls is held by the environment, not by the model.

Numbers from the measurements (50 variants of each task, scored against a reference):

| task | model alone | model + checks without code | model + expert, order held by the environment |
|---|---|---|---|
| approving an order against 13 rules | 1 of 50 | rules and concepts: 4–5 of 50 | 50 of 50 |
| weekly purchasing plan for a chain (3 stores, 6 items, 3 suppliers) | 3 of 50, overpaying +88 % | fewer violations, overpaying +120…159 % | 50 of 50, on par with the optimizer |
| same, expert written by a large model | | | 20 of 20, 5 % cheaper than the optimizer |

The confirmed conclusion: **experts and languages work as a mechanism, and their author sets their quality.** The small model reliably calls an expert and does not spoil the result. If the author writes a better expert or language, every agent that uses them immediately works better, with no retraining.

The "model + checks without code" column shows a bad language, not a bad method: our purchasing language worked at the level of quantities, so the model still did the computing itself. How to build a language properly: §3a.

## 2. What an agent is made of and what each part gives

| part | what it is | what it gives, measured | when to use |
|---|---|---|---|
| agent | model + instructions + tools | the base | always; on instructions see §5 |
| rules | short directions to the agent | knowing the rules barely raises a small model's accuracy: 4–5 of 50 | few and short; other people's profile rules get in the way |
| concepts | the agent's knowledge cards: facts (products, deadlines, reference data), translation of task phrases into words of the language, a ready sequence of calls | facts: the "deadline" field 5 → 38 of 50; without cards the model invents facts in 43 of 50. Translating phrases into words of the language: 21 → 26 of 30. A ready sequence of calls: 10 → 50 of 50 (measured 04.11–02.12.2026, H149) | for facts the model doesn't know, for the words of the language and for the order of calls without computation; in large thematic blocks, not dozens of cards; keep the query to a concept short and specific |
| expert | a saved program (Python, fython) | exact computation: 50 of 50 | anything that is computed, checked, optimized |
| handler (narrow language) | a task language + a program that executes and checks it | NVIDIA Nemotron on 3D parts: 0 of 30 in Python, 17 of 30 in the task language | when the model has to write a program, not pick a call |
| device | the machine where the expert runs (`targets`) | data stays where it is | pass `targets` when the expert needs the device's files, programs or data; a self-contained expert runs in the cloud without `targets` (§5, H135) |
| sleep | fine-tuning the small model on its own corrections | 4B: 56 → 88 % of corrections. A negative result from one measurement: training on "correct vs. error" pairs gave 41.4 % correct, with ten times more dangerous answers. The handler serves as a filter for the teacher's examples: 7 of 800 rejected | last, if an order or form error remains after the experts; train on corrections, not on "correct vs. error" pairs |

## 3. Order of building an agent

1. **Break the task down.** Write out what in it is exact (computation, checks, optimization, reconciliation) and what is linguistic (understand a note, pick an option, explain). The exact part goes to experts, the linguistic part stays with the model.
2. **Reference and examples first.** Before building, collect a set of tasks with correct answers or a scoring method (50 if possible) and write down your prediction of the outcome. Without this you can't tell whether things got better. Examples here mean the tasks of the set, not lines in the model's prompt: a small model hands in an example from the prompt as its answer (§3a item 7).
3. **Experts for the exact part.** The best expert is written by a large model when it gets the separate task "do this as well as possible": in our measurement it wrote a stochastic optimization in 15–20 minutes that beat our fast optimizer by 5 %. Check the expert on the example set and at scale: that same code broke on a chain of more than 9 stores because it parsed store numbers as a single digit.
4. **If the model assembles a solution from parts, build a task language per §3a.** Its checks must check meaning, not form. If a check lets through a plan that does not cover demand, the model learns to write short safe plans: fewer violations, worse money (+159 %). A refusal must say what is wrong and in which line: "milk, S2, Friday, 340 l short".
5. **The environment holds the order of calls.** Give the model tools step by step: one tool is open on a step, the rest are unavailable. If the model answers without calling the required tool, reply "Call X first". Data the model could distort is filled in by the environment, not by the model. On the orders task this gave 50 of 50 instead of 12 of 50.
6. **Leave decisions to the model.** Choosing a strategy, reading a note ("festival near store S2 on Friday"), answering a person. In purchasing, reading the notes saved another 3 % on holiday weeks.
7. **Rules: few.** Each rule must change something in behaviour. Don't copy general profile rules into the agent. The platform inserts every rule into every call, and it is paid for in tokens on every turn (H137).
8. **Concepts: for facts, words of the language and the order of calls.** Catalog, reference data, deadlines, codes; translation of task phrases into words of the language; a ready sequence of calls without computation. Keep them in large blocks: after 35 small concepts were merged into 14 large ones the agent wrote a series in 75 seconds, while before the run was cut off at 120 seconds. A constraint that must always hold goes into the check of an expert or a handler: the model reads a concept as a request (measured 04.11–02.12.2026, H149).
9. **Sleep: last,** and only on what is visible in the corrections log.
10. **Run it as a ladder.** Add one part at a time and measure each step on the same set. Write the result next to the prediction, including the predictions that didn't come true.

## 3a. How to design a task language

A task language is needed when the model must compose a new solution from parts: a part, a circuit, a route, a contract. If it is enough for the model to choose a call and its parameters, use an expert.

1. **The level of intent, not of result.** The model writes what is needed ("a socket with clearance here", "S1 milk: cover demand with a 1.1 margin, buy from Wholesale", "festival on Friday near S2, ×1.8"), and the language derives the exact quantities. If in the language the model writes numbers that need computing, the language is bad: in purchasing such a language gave +120…159 % against the optimizer; a strategy-level language gave +4.7 %.
2. **Precision is built into the language.** Joints, clearances, supports, minimum orders, shelf lives are built and enforced by the language itself. The language must have no words that can express a violation. A check after generation stays, but for what cannot be built in.
3. **An error names the line and the reason and says what is allowed instead.** That way the model fixes the program on the second attempt (in 3D: 4–6 tasks of 30 solved after the first error). A general error without a line does not help: in Python the model sent the same program again. A line and a reason are not enough (measured 03.11–23.11.2026, H148): a refusal also lists the allowed values and, where possible, gives a ready correct construction. No prompt version wrote the `holds` construction in 14 requests; once the refusal started offering a ready line, both versions wrote it (4 of 8 correct each). On malformed input the handler answers with a refusal carrying a code and a reason, not with an exception: a number in place of a dictionary crashed the check on the second day of a run, and once the refusal code `form` appeared, 298 refusals became visible.
4. **The language grows from the model's errors.** Each model error either corrects existing grammar tokens or creates new ones; depending on the error type a check is added as well (forma 3.0 → 3.1 → v31e added print and joint rules). This is done automatically by a separate agent set up for such edits, and a strong model suits it best: a strong model tunes the language for a weak one (platform architect, 10.11.2026). The language adapts to the model; the model is not retrained.
4a. **A rule as a forbidden combination.** The platform architect's example: the language has an action `go` and a signal `red`. The check forbids them to stand together and replies "you may only go on green". This way one persistent model error is closed by one language rule. This is what "read 10 as 15" means: don't change the model, write a rule that brings its answer to the required one.
4b. **The customer defines correctness.** What counts as correct is decided by an industry reference (benchmark) or a person at the company. If the company counts differently from the industry, the language and checks are built for the company.
5. **One language per domain.** The same word means different things in different tasks, so a language and its handler live in their own container.
6. **A library of helpers on a general language does not replace a task language.** Python with `grow` and `check` helpers gave 0 of 30 where the task language gave 17 of 30: the model still had words it could get wrong.
7. **A small model hands in an example from the prompt as its answer.** Measured 04.11–02.12.2026 (H149): the model pasted the example "point 3 load up to 12 kg" verbatim into 19 intents of 30; with numbers in the example the score was 2616, without them 2862. Write a command example with placeholders N and K, or with the caption "an example for a different case, don't copy the numbers". Don't put ready lines of the language into the prompt: the handler itself lists the moves allowed in the current state.

## 3b. What a handler does

A handler executes a task language: the model invents, the handler does everything else with its program. Functions we have checked in practice:

| function | what it does | example |
|---|---|---|
| parsing | reads the program, finds unknown words | the purchasing language |
| checking | rules and constraints, refusal with line number and reason | forma, the 13 order rules |
| turning intent into exact quantities | "a socket with clearance" becomes geometry | forma: joints, 45° supports |
| execution | builds the part, computes the plan, runs a command on the machine | forma, the ee_shell and ee_interp handlers |
| simulation before answering | runs the result through scenarios | 200 week scenarios in purchasing |
| feedback to the model | error by line, the program with marks at the wrong lines | forma v3 |
| calling others | other experts and languages, other machines, a model inside the handler | ship → customs, notes via Ollama with a response schema |

**When to check (platform architect's answer, 10.11.2026).** By default the check looks at the finished program and returns an error. For very small models (around 1B) it is better to check during generation, in chunks or down to every token; the price is speed, since generation and checking alternate. In our measurements on 9B the check always ran after generation, except for the notes handler, where the model was given a response schema.

**Adjust or refuse (measured 03.11–23.11.2026, H148).** A handler has two modes, and they must not be mixed. Where nobody named the quantity, the handler may adjust the value and reports it in the `adjusted` field: line, was, became, reason. A quantity named in the task is not adjusted: only a refusal with the line and the reason. In the measurement, adjusting raised assembly from 6 to 18 of 24 tasks, while task completion fell from 6 to 5: the adjustment changed a wall whose size was named in the task.

**A handler is assembled from experts (T3D).** In the latest version of T3D the handler assembles its body from experts at install time (via `get`). The body can differ between companies depending on parameters: if a company considers something else correct, an expert changes and the handler is built differently for it. The idea is described from the platform architect's words. The path has been partly tested (measured 12–14.11.2026, H145): a language of 102 modules installed in 459 seconds. Two traps were found. First: the loader fetches the language's experts on behalf of the device's default agent, not the product's agent, so check a 500 "Expert not found" answer during language install first with the question "on whose behalf does the loader run". Second: the language's modules execute in one namespace, so don't write a `from <module> import` line in them and give functions unique names. A handler body that differs between companies we have not tested.

**Isolation in the CSPL sense.** Each computation and each meaning lives in its own container, both at the action level and at the level of computations and libraries. So any part can be thrown away and redone without touching the rest. This is not protection of programs from each other but a split of the work into replaceable parts.

**Careful with "hallucinations are impossible".** The check doesn't let the model break what is written in the language and the rules. But within what is allowed the model can still choose badly: in purchasing, short plans passed the form check and cost 159 % more. Outside, say "breaking the written rules is impossible", not "hallucinations are impossible".

## 3c. Guard expert

There is one handler for the whole class of experts and programs (§3b). One change to the handler changes the behaviour of all of them at once, so it is checked as a migration of the whole class, not as an edit of one file. This is the requirement of `AGENT_ARCHITECTURE.md` §3.17; here is how to meet it.

**The guard expert** is a gatekeeper expert. Before a new handler version is registered, it runs every saved program of the class on it, compares each answer with its etalon, and allows registration only if none broke.

What it needs:
1. **A programs folder.** Every program the language has already executed in work or in acceptance is saved as a file. A program that is not in the folder is not protected when the handler is replaced.
2. **An etalon for every program:** the full expected handler answer. A refusal is an etalon too: a program the language must reject is stored with the expected refusal text and line number.
3. **Cases for past defects and the middle of the range** (§8a): not only the edges of thresholds, but also values between them.
4. **Release rule:** register only a version with `register: true`. Keep the previous version for rollback. Record in the release log the handler version, the number of programs checked and the list of mismatches.

**Strength of the check (measured 28.10.2026, H147).** The check before replacing a handler was tried on 272 corrupted versions and 453 programs. The "programs are accepted" check let through 102 harmful versions, with invariants 58, with programs with a known result 4. On a separate exam the check let through 13 of 34. So four more items are added to the four above:
5. **Invariants.** The class invariants are compared, not only the "program accepted" sign.
6. **A set of programs with a known result.** A match with the handler's previous answer alone is not enough.
7. **Testing the check itself** on deliberately corrupted handler versions.
8. **Separate tuning and exam sets.** The set the check was tuned on does not serve as its exam.

Outside, state the number of cases checked, not "the check will not miss an error".

Sample (not checked on the platform, this is a sketch; plug in a call to your handler). It compares only `got == want`: it has no invariants, no set with a known result and no test of the check itself; add them per items 5–8:

```python
import json
import os


def guard(new_handler, programs_dir, etalons_dir):
    """Runs every saved program on the new handler version."""
    results = []
    for name in sorted(os.listdir(programs_dir)):
        with open(os.path.join(programs_dir, name), encoding="utf-8") as f:
            program = f.read()
        with open(os.path.join(etalons_dir, name + ".json"), encoding="utf-8") as f:
            want = json.load(f)
        try:
            got = new_handler(program)
        except Exception as e:  # a handler crash is a result too
            got = {"error": str(e)}
        results.append({"program": name, "ok": got == want, "got": got, "want": want})
    broken = [r for r in results if not r["ok"]]
    return {"register": not broken, "checked": len(results), "broken": broken}
```

A mismatch is not fixed by editing the etalon until a person has decided which answer is right: the new one or the old one. If the new one is right, the etalon is changed as a separate entry with a reason. Without this the guard expert turns into a rubber stamp.

## 4. Large and small model

Comparison on purchasing (10 identical variants, scored by one function):

| who solves | correct | price vs. optimizer | at 30 stores | five repeats of one input |
|---|---|---|---|---|
| large model in its head | 10 of 10 | −1.1 % | 1 violation in 2, 3–4 % more expensive than the expert | 5 different plans, price within 1.4 % |
| large model writes its own code | 10 of 10 | −5.0 % | | |
| small model + expert from the large one | 20 of 20 | −4.9 % | no violations | one and the same plan |

What follows:
- Don't claim that a small model with the environment is smarter than a large one. At small scale the large model manages in its head.
- The best role for the large model: **author of the expert, once.** The small model runs that expert every day on the customer's machine: no cloud, no tokens, one answer per input.
- The gap grows with scale: the large model in its head starts breaking rules, the expert doesn't.

## 5. Technical platform rules

Checked on the live platform. If a fact is more than a month old, re-check it before building on it.

**Calls**
- REST: `POST https://api.extella.ai/api/expert/run` with `{"name", "params", "targets": [device_id]}`. Always pass `targets` when the expert needs the device's files, programs or data. Without it such a call goes to the wrong place: the author's machine, the cloud, or the agent's default device. A self-contained expert (the data is in the code, it reads no files) runs in the cloud with `X-Agent-Id` and without `targets`: three measurements on 19–20.11.2026, from 3.2 to 7 seconds per call (H135).
- `targets` takes the **device_id**, not the `target_id` from `search_targets`. With a `target_id` you get "Target … is unavailable" while the device is alive.
- A long call (in the measurements, from about 50 seconds) returns a `task_id` and the line "deferred, use task_id as reference". That is neither the result nor an error: poll `tasks/check` by `task_id` until the outcome arrives, and set your own waiting ceiling. The computation on the device keeps running meanwhile, and a repeated call of the same computation leaves a second process (measured 14–28.11.2026, H127). Build the time limit into the expert's program itself.
- The status of an agent run is read at a different address, not `tasks/check`: a background `agent/run` (`"background": true`) returns a `task_id`, and the status comes from `/api/agent/run/status`, POST only (`GET` answers 405), with the `task_id` both in the query string and in the body. There is no way to cancel a run (measured 13–28.11.2026, H131).
- Write the time of a call to a device with its date, path and spread (H134); the earlier line "5–9 seconds" stood here without a date or a path. Measurements: 02.10.2026 a call took 7–9 seconds, of which the handler took 0.07; 08.11.2026 75 expert calls on a server, median 1.7 seconds, worst 2.9; 15.11.2026 a run on a laptop took 9.0–9.4 seconds; 23.11.2026 a full round trip took 3.0–6.4 seconds; 27.11.2026 the platform answered in 50 seconds each. The time goes to the queue and the listener's polling, not to execution. A device executes calls one after another (measured 14.11.2026, H127): 1 call 2.78 seconds, 8 simultaneous 8.80, a ceiling of about 0.85 calls per second, no more than 4–5 threads per device. Don't make a hundred small calls through the platform one by one: run the fan-out inside a single expert on the device.
- The `app-agent/run` response is nested four layers deep (text, OS envelope, core envelope, the expert's JSON string). A parser limited to four steps loses the last layer: leave headroom and test on a real response.

**Experts**
- The platform calls **the first function in the expert's file**, not the function named after the expert. Put the function you need first, helper code below.
- Packages: `$extens("include.py")`, then `include("import X", ["extella-pip install X==version"])`. Pin the version: `pulp` 3.x changed its interface, and code written for 2.9 fails.
- `expert/save` cuts off the trailing newline. Compare `code.rstrip("\n") == expert_code.rstrip("\n")`.
- Save a product's expert in the product agent's scope (`X-Agent-Id`, `global: false`) and read it back after writing.
- The platform does not pass the API key to an expert. Call the model from an expert via the product agent's `/api/agent/run`. Don't put the key itself into the call parameters or into the expert's default parameters (the latter seen once, 12.11.2026): the expert reads a secret on the device (H162).

**Handlers (narrow languages)**
- Registration: a fython expert holding the handler text calls `disnet.Disnet(url="https://disnet.extella.ai").container(code=…, func_name=language, container_path=language, kwargs=…, cspl_type="fython", push=False)`.
- The handler text must contain no backslash at all: `chr(10)` instead of `"\n"`, `[0-9]` instead of `\d`. Otherwise registration "succeeds" and the call gives "'str' object is not callable". This answer has two more causes (measured 12.11 and 25.11.2026, H143): the language's handler is not registered on the target device; the previous link of the install chain did not come up (the base container `cspl_builder_code` is missing). On 25.11 the backslash was named as the cause first, and a check disproved it. Order of checking: the expert's `cspl` value and the handler's presence on the device, then the install chain, and only after that the backslash.
- After registration check: `type(disnet.Disnet(save_directory=…).run(container_path=language))` must be function. The same call is the standard and the only working way to call a handler from an expert and from another handler on the same device (measured 27.10, 05.11, 15.11 and 02.12.2026, H146). Don't build on `include`, `run_expert`, `call_expert` inside expert code or on calling an expert by name.
- The built-in modes `shell`, `interpreter`, `parallel_task`, `wait_tasks` don't exist on devices. You need your own handlers. Needs re-checking: `EXTELLA_AI_ONBOARDING.md` describes installing the nohup and shell handlers as a step of preparing a new device, and on 06.11.2026 it was seen once that `cspl_builder_code` is not built in either and is put in place by an installer; the discrepancy has not been resolved live, noted 07.12.2026. Until it is measured, check that the mode is present on the target device.
- The listener on a Mac runs with its own Python and without Homebrew in PATH. Call external programs by full path.

**Agent**
- The agent's `instructions` field belongs to its author: rewriting it is allowed, it is the author's right. Know the price: the field holds the platform core (~109 thousand characters), and writing `agent/update {"instructions": …}` replaces it entirely. In every `agent/update` also pass the full `tools` and `mcpServerNames` lists: a call with the `instructions` field alone reset them with no error message (measured 20.10 and 04.11.2026, H139). Read the agent back after the update. This standard's baseline is to keep the core and add your hints as a rule (`add_rule`). The price of this path: the core takes about 30 thousand tokens and goes to the model on every step of the agent, and every rule is paid for in every call as well (H136, H137). Rules are added by the author; on an agent handed to a customer the `add_rule` tool is removed (H138). Rewrite the instructions when you deliberately change the agent's behaviour, and keep them in a file so there is a way back.
- `/rules/list` returns the profile's general rules together with yours. A small model loops on them and drops to 0 of 50. In measurements and in working agents, filter the rules down to your own. The platform itself inserts every rule visible to the agent into every call; `list_rules` is not needed for that. The limit is 232 rules (32 system and 200 of your own); the 233rd is rejected with HTTP 500. In the 08.11.2026 measurement the rules reached the prompt only after platform tools were connected to the agent (measured 08.11–04.12.2026, H137). For a new agent `rules/list` returned 32 system entries with an empty `id`, and they cannot be addressed: pick your own rules by the `rule_id` values saved from the `rules/add` answer (measured 03–04.12.2026, H161).
- An agent is attached to a product only when the listing is created (`publish-stream` with `source_id`, `source_type=agent`, `attach_agent=1`).
- Installing from the store: `deploy_mode: new` copies the author's instructions and tools; `existing` doesn't carry them over and still reports success (measured 20.10–23.11.2026, H154). Do the first install of a product with an agent as a new agent. The `existing` mode is for updating an already installed product, with the identifier of the agent created at the first install. Write the instruction to install as a new agent as the first line of the listing description.

**Local model**
- There is one Ollama on the machine for everyone. Different `num_ctx` values across parallel clients cause starvation. Keep `num_ctx` at 4096 and don't run two heavy runs at once: a model step grows from a minute to 7–20 minutes.
- The agent runs in the cloud and does not see a local model by itself. Open a temporary public address for it only for the duration of the measurement and with an access key. After the measurement close the port, stop the tunnel and delete the key (measured 26.10.2026: an answer in 197 seconds, access removed right after the measurement; H141).

**Expert versions (a separate MCP build, 10.11.2026)**
- `save_expert` in this build saves an expert as versions (v1, v2, …) with a description of the change, like a commit.
- `diff_versions` shows the difference between versions: changed lines, how many added and removed, the description.
- The expert is checked before it is saved. A handler can be run partially, not only as a whole.
- Seen on the owner's screenshot: a local Qwen3.6-35B-A3B in LM Studio, through MCP, saved expert v1, ran it, saved v2 and showed the diff. We have not called these tools ourselves. Rollback (`rollback`) is not visible on the screenshot.
- How to use: before replacing an expert, save a new version, run it on the case set (§6, §8a) and compare it with the previous one. Read the diff before accepting a version from a model or an editing agent.

## 6. How to measure

- Write the prediction before the run, next to the protocol.
- Compute the reference separately and cache it; score with one function for all steps.
- 50 variants for the final result. 20 is fine for scouting, but write the rule for topping up to 50 in advance (for example, "adjacent steps differ by less than 20 points, so we top up both").
- Record predictions that didn't come true too. They are what moves understanding forward.
- Compare against a large model on the same data, otherwise the conclusion "the environment is needed" isn't proven.
- In the log of every run write the model name taken from the call's response, not from the settings and not from intent. Otherwise the result is attributed to the wrong model: on 17.11.2026 a day of measurements was attributed to one model while another one was answering (H140). The author chooses the model; the report names it exactly.
- Before comparing two variants, run one variant twice without changes and record the spread. A difference smaller than the spread is neither a win nor a loss: two byte-identical runs gave "got there in 4 rounds" and "did not get there in 7" (measured 14–30.11.2026, H152).
- The compared sides run within the same day and on the same bench. The same model, tasks and program set gave 49 and 30 solved of 60 two days apart.
- Keep a "code without a model" column in the measurement. If it gives the same result, the conclusion is about the program, not about the model.
- Before concluding "the model can't cope", check the task: after two facts were added to the task, check refusals fell from 54 % to 9 %. The remaining requirements for a comparison: H152.

## 7. What can be said outside

- Allowed: "a small model on the customer's machine with the Extella environment does the job at optimizer level, with one answer per input, without the cloud"; "a large model writes the expert once, a small one runs it every day".
- Not allowed: "a small model is smarter than a large one"; expert rollback as a finished feature until it has been checked. Expert versions and diff exist in a separate MCP build (§5); before mentioning them outside, find out which build has them and for whom.

## 7a. Limits of these conclusions

The measurements above are not the final word. What limits them:
- **Few domains.** Orders, purchasing, 3D parts, electrical panels. The purchasing and orders worlds are synthetic; we generated them ourselves.
- **The references are ours.** In purchasing the reference is computed by our own optimizer, so "0 % against the reference" on the step with that optimizer means "the model called it correctly", not "found the best plan".
- **Few models.** The small model is almost everywhere Qwen 9B (sleep on 4B), the large model is Claude as a subagent, NVIDIA Nemotron only in the forma measurement.
- **Small samples.** 50 variants per step, comparison with the large model on 10, repeats on one variant.
- **We made our own languages weak.** The purchasing language worked at the level of quantities; a good intent-level language (forma) was made by the platform architect, and we have not repeated it on our tasks.
- **Not measured:** constraining generation with a grammar, automatic evolution of the language from errors, the effect of program length on accuracy separately from the language level, other small models.
- **The platform core is closed.** `executor` and `disnet` are compiled. We know the behaviour from outside, not the internals, so we judge the inner mechanism of CSPL with caution.

If a new measurement disagrees with this file, trust the measurement and fix the file.

## 8a. How to accept an agent's work

Compiled on 15.11.2026 on the robot33 language: thirteen runs in one day, two of which reported work that never happened. This is one day and one agent: the rules below were checked on it; re-check them on other tasks.

**Rule: acceptance is held by code, not by the text of the answer.** It is the same principle as §3 item 5 on call order, applied to the result. Read the agent's report as a guess about what it did, not as proof.

What actually happened. The agent reported a save time of `2026-11-15T15:06:41` while the real one was `12:11:09`, and the reported time was 25 minutes in the future. The same answer contained a platform error `target unreachable (status: terminated)`, while the device answered our own request in 3.5 seconds. Not a single tool call was made during the run.

### Four acceptance levers, strongest first

| lever | what it gives | what it costs |
|---|---|---|
| acceptance as a separate file on your side | catches everything, including invented numbers | half an hour for the case set |
| expectations with numbers written down BEFORE the run | tells work apart from coincidence | ten minutes per run |
| a rule for the agent (`add_rule`) | lowers the frequency, does not remove the class | a minute |
| the agent's instructions | the author's right (§5), but a weak lever for acceptance: it does not remove the error class | the platform core is replaced entirely; without the instructions kept in a file there is no way back |

The order is not accidental: in the four-lever measurement rules give 4–5 of 50 and an expert gives 50 of 50. A "don't invent the date" rule is needed, but it is third in strength, not first.

### What to check with your own request

- **Modification time.** Note `updatedAt` before the run and compare after. If it did not change, there was no work, and nothing else needs checking.
- **Number of tool calls** in the answer's `output`. Zero calls alongside a story about the work is exactly this case.
- **`previous_response_id` in the answer.** `null` means the message went into an empty conversation: nothing it referred to reached the agent.
- **Every number in the report**, through your own run on the platform.

### A case set, not one run

Acceptance is a file that runs the cases itself and prints "matched N of M". The sample this rule was built on: 25 cases, exit code 2 if the expert did not change, 1 if there is a mismatch, 0 if accepted.

Each case is written for a defect that has already happened. On 15.11 there were five, all of one class: **a correct `ok`, a wrong number**.

```
overload 116 %                     ok=true
typo in a joint name               ok=true, time halved
joint limit over the whole pulse   three drives of five at the stop
pulse given as ticks               mid-travel five times past the stop
relative steps frozen              all steps to one point
```

This costs an order of magnitude more than a refusal, because it compiles and looks like work. So in the language there is always a refusal with the name, the number and the line number instead of a default substitution or silent clipping.

Check the **middle of the range** in the set, not only the edge. The case "overload 116 % is rejected" kept passing after the limit in code was raised from 70 to 100: the refusal stayed, while an 85 % load started to pass silently. The gap was found by acceptance that added a case right between the thresholds.

A sixth case of the same class: **a failed check with `ok: true`** (measured 20.10–03.12.2026, H147). With the requirement "mass no more than 25 g" and an actual 32.2 g the handler wrote `assert mass failed` and left `ok: true`, and the agent wrote "assembled correctly" in its report. A failed check, a skipped line and an unknown word return `ok: false`. In the language's acceptance keep a case that must return exactly a refusal, not `ok: true` with a warning.

What to add to the set (measured 12.11–06.12.2026, H153): unseen tasks of the same kind, edge inputs, recomputing the outcome from the decision log, and measuring the checker itself (repeat noise and the share of false remarks).

### Conversation chain

Send a task that needs tool calls **without** `previous_response_id`, as self-contained text. On a long chain the agent stops calling tools and starts retelling the work. Checked by elimination: the setup is intact (47 tools in place), the device is reachable, and the same task in an empty conversation runs with a call and the correct date.

The chain does not fail with an error. The run looks like an ordinary completed run, and that is what makes it most expensive.

### What to write in the agent's rules

Briefly, and only what changes behaviour. The working set on robot33:

1. Write the save time and the run result only from the tool's answer. Did not call `get_expert` — don't write a date. The call failed — send the error text verbatim.
2. Instead of a default substitution and instead of silent clipping, always a refusal with the name, the number and the line number.
3. Don't change a threshold or a rule nobody asked about. Don't rewrite a calculation that lives in another handler into this one.

## 8. Where the code and data are

The test benches, measurement protocols and experts from the tables above live in the team's internal repository and are not published. If you need a sample (a handler, a REST client that waits for deferred tasks, a handler registrar, the acceptance file from §8a), ask the Extella team for it.
