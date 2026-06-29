---
  name: superpowers
  description: Combined obra/superpowers agentic skills framework. Includes brainstorming, systematic debugging, TDD, writing plans, executing plans, code review, subagent-driven development, parallel agents, verification, finishing branches, git worktrees, and writing skills. Use when the user asks to brainstorm, debug, write tests, plan work, review code, or use any superpowers methodology.
  ---

  # Superpowers — Combined Skill (obra/superpowers)
  Source: https://github.com/obra/superpowers — All 14 skills + 4 example plans in one file.

  **Core rule:** If there is even a 1% chance a skill applies, you MUST invoke it. User instructions always take precedence.

  ---
  ## Skill 1: BRAINSTORMING

\-\-\-
name: brainstorming
description: "You MUST use this before any creative work - creating features, building components, adding functionality, or modifying behavior. Explores user intent, requirements and design before implementation."
\-\-\-

\# Brainstorming Ideas Into Designs

Help turn ideas into fully formed designs and specs through natural collaborative dialogue.

Start by understanding the current project context, then ask questions one at a time to refine the idea. Once you understand what you're building, present the design and get user approval.

Do NOT invoke any implementation skill, write any code, scaffold any project, or take any implementation action until you have presented a design and the user has approved it. This applies to EVERY project regardless of perceived simplicity.

\## Anti-Pattern: "This Is Too Simple To Need A Design"

Every project goes through this process. A todo list, a single-function utility, a config change — all of them. "Simple" projects are where unexamined assumptions cause the most wasted work. The design can be short (a few sentences for truly simple projects), but you MUST present it and get approval.

\## Checklist

You MUST create a task for each of these items and complete them in order:

1\. \*\*Explore project context\*\* — check files, docs, recent commits
2\. \*\*Offer the visual companion just-in-time\*\* — NOT upfront. The first time a question would genuinely be clearer shown than described, offer it then (its own message); on approval its browser tab opens for you. If no visual question ever arises, never offer it. See the Visual Companion section below.
3\. \*\*Ask clarifying questions\*\* — one at a time, understand purpose/constraints/success criteria
4\. \*\*Propose 2-3 approaches\*\* — with trade-offs and your recommendation
5\. \*\*Present design\*\* — in sections scaled to their complexity, get user approval after each section
6\. \*\*Write design doc\*\* — save to \`docs/superpowers/specs/YYYY-MM-DD--design.md\` and commit
7\. \*\*Spec self-review\*\* — quick inline check for placeholders, contradictions, ambiguity, scope (see below)
8\. \*\*User reviews written spec\*\* — ask user to review the spec file before proceeding
9\. \*\*Transition to implementation\*\* — invoke writing-plans skill to create implementation plan

\## Process Flow

\`\`\`dot
digraph brainstorming {
 "Explore project context" \[shape=box\];
 "Ask clarifying questions" \[shape=box\];
 "Propose 2-3 approaches" \[shape=box\];
 "Present design sections" \[shape=box\];
 "User approves design?" \[shape=diamond\];
 "Write design doc" \[shape=box\];
 "Spec self-review\\n(fix inline)" \[shape=box\];
 "User reviews spec?" \[shape=diamond\];
 "Invoke writing-plans skill" \[shape=doublecircle\];

 "Explore project context" -> "Ask clarifying questions";
 "Ask clarifying questions" -> "Propose 2-3 approaches";
 "Propose 2-3 approaches" -> "Present design sections";
 "Present design sections" -> "User approves design?";
 "User approves design?" -> "Present design sections" \[label="no, revise"\];
 "User approves design?" -> "Write design doc" \[label="yes"\];
 "Write design doc" -> "Spec self-review\\n(fix inline)";
 "Spec self-review\\n(fix inline)" -> "User reviews spec?";
 "User reviews spec?" -> "Write design doc" \[label="changes requested"\];
 "User reviews spec?" -> "Invoke writing-plans skill" \[label="approved"\];
}
\`\`\`

\*\*The terminal state is invoking writing-plans.\*\* Do NOT invoke frontend-design, mcp-builder, or any other implementation skill. The ONLY skill you invoke after brainstorming is writing-plans.

\## The Process

\*\*Understanding the idea:\*\*

\- Check out the current project state first (files, docs, recent commits)
\- Before asking detailed questions, assess scope: if the request describes multiple independent subsystems (e.g., "build a platform with chat, file storage, billing, and analytics"), flag this immediately. Don't spend questions refining details of a project that needs to be decomposed first.
\- If the project is too large for a single spec, help the user decompose into sub-projects: what are the independent pieces, how do they relate, what order should they be built? Then brainstorm the first sub-project through the normal design flow. Each sub-project gets its own spec → plan → implementation cycle.
\- For appropriately-scoped projects, ask questions one at a time to refine the idea
\- Prefer multiple choice questions when possible, but open-ended is fine too
\- Only one question per message - if a topic needs more exploration, break it into multiple questions
\- Focus on understanding: purpose, constraints, success criteria

\*\*Exploring approaches:\*\*

\- Propose 2-3 different approaches with trade-offs
\- Present options conversationally with your recommendation and reasoning
\- Lead with your recommended option and explain why

\*\*Presenting the design:\*\*

\- Once you believe you understand what you're building, present the design
\- Scale each section to its complexity: a few sentences if straightforward, up to 200-300 words if nuanced
\- Ask after each section whether it looks right so far
\- Cover: architecture, components, data flow, error handling, testing
\- Be ready to go back and clarify if something doesn't make sense

\*\*Design for isolation and clarity:\*\*

\- Break the system into smaller units that each have one clear purpose, communicate through well-defined interfaces, and can be understood and tested independently
\- For each unit, you should be able to answer: what does it do, how do you use it, and what does it depend on?
\- Can someone understand what a unit does without reading its internals? Can you change the internals without breaking consumers? If not, the boundaries need work.
\- Smaller, well-bounded units are also easier for you to work with - you reason better about code you can hold in context at once, and your edits are more reliable when files are focused. When a file grows large, that's often a signal that it's doing too much.

\*\*Working in existing codebases:\*\*

\- Explore the current structure before proposing changes. Follow existing patterns.
\- Where existing code has problems that affect the work (e.g., a file that's grown too large, unclear boundaries, tangled responsibilities), include targeted improvements as part of the design - the way a good developer improves code they're working in.
\- Don't propose unrelated refactoring. Stay focused on what serves the current goal.

\## After the Design

\*\*Documentation:\*\*

\- Write the validated design (spec) to \`docs/superpowers/specs/YYYY-MM-DD--design.md\`
 \- (User preferences for spec location override this default)
\- Use elements-of-style:writing-clearly-and-concisely skill if available
\- Commit the design document to git

\*\*Spec Self-Review:\*\*
After writing the spec document, look at it with fresh eyes:

1\. \*\*Placeholder scan:\*\* Any "TBD", "TODO", incomplete sections, or vague requirements? Fix them.
2\. \*\*Internal consistency:\*\* Do any sections contradict each other? Does the architecture match the feature descriptions?
3\. \*\*Scope check:\*\* Is this focused enough for a single implementation plan, or does it need decomposition?
4\. \*\*Ambiguity check:\*\* Could any requirement be interpreted two different ways? If so, pick one and make it explicit.

Fix any issues inline. No need to re-review — just fix and move on.

\*\*User Review Gate:\*\*
After the spec review loop passes, ask the user to review the written spec before proceeding:

\> "Spec written and committed to \`\`. Please review it and let me know if you want to make any changes before we start writing out the implementation plan."

Wait for the user's response. If they request changes, make them and re-run the spec review loop. Only proceed once the user approves.

\*\*Implementation:\*\*

\- Invoke the writing-plans skill to create a detailed implementation plan
\- Do NOT invoke any other skill. writing-plans is the next step.

\## Key Principles

\- \*\*One question at a time\*\* - Don't overwhelm with multiple questions
\- \*\*Multiple choice preferred\*\* - Easier to answer than open-ended when possible
\- \*\*YAGNI ruthlessly\*\* - Remove unnecessary features from all designs
\- \*\*Explore alternatives\*\* - Always propose 2-3 approaches before settling
\- \*\*Incremental validation\*\* - Present design, get approval before moving on
\- \*\*Be flexible\*\* - Go back and clarify when something doesn't make sense

\## Visual Companion

A browser-based companion for showing mockups, diagrams, and visual options during brainstorming. Available as a tool — not a mode. Accepting the companion means it's available for questions that benefit from visual treatment; it does NOT mean every question goes through the browser.

\*\*Offering the companion (just-in-time):\*\* Do NOT offer it upfront. Wait until a question would genuinely be clearer shown than told — a real mockup / layout / diagram question, not merely a UI \*topic\*. The first time that happens, offer it then, as its own message:
\> "This next part might be easier if I show you — I can put together mockups, diagrams, and comparisons in a browser tab as we go. It's still new and can be token-intensive. Want me to? I'll open it for you."

\*\*This offer MUST be its own message.\*\* Only the offer — no clarifying question, summary, or other content. Wait for the user's response. If they accept, start the server with \`--open\` so their browser opens to the first screen automatically. If they decline, continue text-only and don't offer again unless they raise it.

\*\*Per-question decision:\*\* Even after the user accepts, decide FOR EACH QUESTION whether to use the browser or the terminal. The test: \*\*would the user understand this better by seeing it than reading it?\*\*

\- \*\*Use the browser\*\* for content that IS visual — mockups, wireframes, layout comparisons, architecture diagrams, side-by-side visual designs
\- \*\*Use the terminal\*\* for content that is text — requirements questions, conceptual choices, tradeoff lists, A/B/C/D text options, scope decisions

A question about a UI topic is not automatically a visual question. "What does personality mean in this context?" is a conceptual question — use the terminal. "Which wizard layout works better?" is a visual question — use the browser.

If they agree to the companion, read the detailed guide before proceeding:
\`skills/brainstorming/visual-companion.md\`

---

## Skill 2: DISPATCHING-PARALLEL-AGENTS

\-\-\-
name: dispatching-parallel-agents
description: Use when facing 2+ independent tasks that can be worked on without shared state or sequential dependencies
\-\-\-

\# Dispatching Parallel Agents

\## Overview

You delegate tasks to specialized agents with isolated context. By precisely crafting their instructions and context, you ensure they stay focused and succeed at their task. They should never inherit your session's context or history — you construct exactly what they need. This also preserves your own context for coordination work.

When you have multiple unrelated failures (different test files, different subsystems, different bugs), investigating them sequentially wastes time. Each investigation is independent and can happen in parallel.

\*\*Core principle:\*\* Dispatch one agent per independent problem domain. Let them work concurrently.

\## When to Use

\`\`\`dot
digraph when\_to\_use {
 "Multiple failures?" \[shape=diamond\];
 "Are they independent?" \[shape=diamond\];
 "Single agent investigates all" \[shape=box\];
 "One agent per problem domain" \[shape=box\];
 "Can they work in parallel?" \[shape=diamond\];
 "Sequential agents" \[shape=box\];
 "Parallel dispatch" \[shape=box\];

 "Multiple failures?" -> "Are they independent?" \[label="yes"\];
 "Are they independent?" -> "Single agent investigates all" \[label="no - related"\];
 "Are they independent?" -> "Can they work in parallel?" \[label="yes"\];
 "Can they work in parallel?" -> "Parallel dispatch" \[label="yes"\];
 "Can they work in parallel?" -> "Sequential agents" \[label="no - shared state"\];
}
\`\`\`

\*\*Use when:\*\*
\- 3+ test files failing with different root causes
\- Multiple subsystems broken independently
\- Each problem can be understood without context from others
\- No shared state between investigations

\*\*Don't use when:\*\*
\- Failures are related (fix one might fix others)
\- Need to understand full system state
\- Agents would interfere with each other

\## The Pattern

\### 1\. Identify Independent Domains

Group failures by what's broken:
\- File A tests: Tool approval flow
\- File B tests: Batch completion behavior
\- File C tests: Abort functionality

Each domain is independent - fixing tool approval doesn't affect abort tests.

\### 2\. Create Focused Agent Tasks

Each agent gets:
\- \*\*Specific scope:\*\* One test file or subsystem
\- \*\*Clear goal:\*\* Make these tests pass
\- \*\*Constraints:\*\* Don't change other code
\- \*\*Expected output:\*\* Summary of what you found and fixed

\### 3\. Dispatch in Parallel

Issue all three subagent dispatches in the same response — they run in parallel:

\`\`\`text
Subagent (general-purpose): "Fix agent-tool-abort.test.ts failures"
Subagent (general-purpose): "Fix batch-completion-behavior.test.ts failures"
Subagent (general-purpose): "Fix tool-approval-race-conditions.test.ts failures"
\# All three run concurrently.
\`\`\`

Multiple dispatch calls in one response = parallel execution. One per response = sequential.

\### 4\. Review and Integrate

When agents return:
\- Read each summary
\- Verify fixes don't conflict
\- Run full test suite
\- Integrate all changes

\## Agent Prompt Structure

Good agent prompts are:
1\. \*\*Focused\*\* - One clear problem domain
2\. \*\*Self-contained\*\* - All context needed to understand the problem
3\. \*\*Specific about output\*\* - What should the agent return?

\`\`\`markdown
Fix the 3 failing tests in src/agents/agent-tool-abort.test.ts:

1\. "should abort tool with partial output capture" - expects 'interrupted at' in message
2\. "should handle mixed completed and aborted tools" - fast tool aborted instead of completed
3\. "should properly track pendingToolCount" - expects 3 results but gets 0

These are timing/race condition issues. Your task:

1\. Read the test file and understand what each test verifies
2\. Identify root cause - timing issues or actual bugs?
3\. Fix by:
 \- Replacing arbitrary timeouts with event-based waiting
 \- Fixing bugs in abort implementation if found
 \- Adjusting test expectations if testing changed behavior

Do NOT just increase timeouts - find the real issue.

Return: Summary of what you found and what you fixed.
\`\`\`

\## Common Mistakes

\*\*❌ Too broad:\*\* "Fix all the tests" - agent gets lost
\*\*✅ Specific:\*\* "Fix agent-tool-abort.test.ts" - focused scope

\*\*❌ No context:\*\* "Fix the race condition" - agent doesn't know where
\*\*✅ Context:\*\* Paste the error messages and test names

\*\*❌ No constraints:\*\* Agent might refactor everything
\*\*✅ Constraints:\*\* "Do NOT change production code" or "Fix tests only"

\*\*❌ Vague output:\*\* "Fix it" - you don't know what changed
\*\*✅ Specific:\*\* "Return summary of root cause and changes"

\## When NOT to Use

\*\*Related failures:\*\* Fixing one might fix others - investigate together first
\*\*Need full context:\*\* Understanding requires seeing entire system
\*\*Exploratory debugging:\*\* You don't know what's broken yet
\*\*Shared state:\*\* Agents would interfere (editing same files, using same resources)

\## Real Example from Session

\*\*Scenario:\*\* 6 test failures across 3 files after major refactoring

\*\*Failures:\*\*
\- agent-tool-abort.test.ts: 3 failures (timing issues)
\- batch-completion-behavior.test.ts: 2 failures (tools not executing)
\- tool-approval-race-conditions.test.ts: 1 failure (execution count = 0)

\*\*Decision:\*\* Independent domains - abort logic separate from batch completion separate from race conditions

\*\*Dispatch:\*\*
\`\`\`
Agent 1 → Fix agent-tool-abort.test.ts
Agent 2 → Fix batch-completion-behavior.test.ts
Agent 3 → Fix tool-approval-race-conditions.test.ts
\`\`\`

\*\*Results:\*\*
\- Agent 1: Replaced timeouts with event-based waiting
\- Agent 2: Fixed event structure bug (threadId in wrong place)
\- Agent 3: Added wait for async tool execution to complete

\*\*Integration:\*\* All fixes independent, no conflicts, full suite green

\*\*Time saved:\*\* 3 problems solved in parallel vs sequentially

\## Key Benefits

1\. \*\*Parallelization\*\* - Multiple investigations happen simultaneously
2\. \*\*Focus\*\* - Each agent has narrow scope, less context to track
3\. \*\*Independence\*\* - Agents don't interfere with each other
4\. \*\*Speed\*\* - 3 problems solved in time of 1

\## Verification

After agents return:
1\. \*\*Review each summary\*\* - Understand what changed
2\. \*\*Check for conflicts\*\* - Did agents edit same code?
3\. \*\*Run full suite\*\* - Verify all fixes work together
4\. \*\*Spot check\*\* - Agents can make systematic errors

\## Real-World Impact

From debugging session (2025-10-03):
\- 6 failures across 3 files
\- 3 agents dispatched in parallel
\- All investigations completed concurrently
\- All fixes integrated successfully
\- Zero conflicts between agent changes

---

## Skill 3: EXECUTING-PLANS

\-\-\-
name: executing-plans
description: Use when you have a written implementation plan to execute in a separate session with review checkpoints
\-\-\-

\# Executing Plans

\## Overview

Load plan, review critically, execute all tasks, report when complete.

\*\*Announce at start:\*\* "I'm using the executing-plans skill to implement this plan."

\*\*Note:\*\* Tell your human partner that Superpowers works much better with access to subagents. The quality of its work will be significantly higher if run on a platform with subagent support (Claude Code, Codex CLI, Codex App, Copilot CLI, and Gemini CLI all qualify; see the per-platform tool refs in \`../using-superpowers/references/\`). If subagents are available, use superpowers:subagent-driven-development instead of this skill.

\## The Process

\### Step 1: Load and Review Plan
1\. Read plan file
2\. Review critically - identify any questions or concerns about the plan
3\. If concerns: Raise them with your human partner before starting
4\. If no concerns: Create todos for the plan items and proceed

\### Step 2: Execute Tasks

For each task:
1\. Mark as in\_progress
2\. Follow each step exactly (plan has bite-sized steps)
3\. Run verifications as specified
4\. Mark as completed

\### Step 3: Complete Development

After all tasks complete and verified:
\- Announce: "I'm using the finishing-a-development-branch skill to complete this work."
\- \*\*REQUIRED SUB-SKILL:\*\* Use superpowers:finishing-a-development-branch
\- Follow that skill to verify tests, present options, execute choice

\## When to Stop and Ask for Help

\*\*STOP executing immediately when:\*\*
\- Hit a blocker (missing dependency, test fails, instruction unclear)
\- Plan has critical gaps preventing starting
\- You don't understand an instruction
\- Verification fails repeatedly

\*\*Ask for clarification rather than guessing.\*\*

\## When to Revisit Earlier Steps

\*\*Return to Review (Step 1) when:\*\*
\- Partner updates the plan based on your feedback
\- Fundamental approach needs rethinking

\*\*Don't force through blockers\*\* - stop and ask.

\## Remember
\- Review plan critically first
\- Follow plan steps exactly
\- Don't skip verifications
\- Reference skills when plan says to
\- Stop when blocked, don't guess
\- Never start implementation on main/master branch without explicit user consent

\## Integration

\*\*Required workflow skills:\*\*
\- \*\*superpowers:using-git-worktrees\*\* - Ensures isolated workspace (creates one or verifies existing)
\- \*\*superpowers:writing-plans\*\* - Creates the plan this skill executes
\- \*\*superpowers:finishing-a-development-branch\*\* - Complete development after all tasks

---

## Skill 4: FINISHING-A-DEVELOPMENT-BRANCH

\-\-\-
name: finishing-a-development-branch
description: Use when implementation is complete, all tests pass, and you need to decide how to integrate the work - guides completion of development work by presenting structured options for merge, PR, or cleanup
\-\-\-

\# Finishing a Development Branch

\## Overview

Guide completion of development work by presenting clear options and handling chosen workflow.

\*\*Core principle:\*\* Verify tests → Detect environment → Present options → Execute choice → Clean up.

\*\*Announce at start:\*\* "I'm using the finishing-a-development-branch skill to complete this work."

\## The Process

\### Step 1: Verify Tests

\*\*Before presenting options, verify tests pass:\*\*

\`\`\`bash
\# Run project's test suite
npm test / cargo test / pytest / go test ./...
\`\`\`

\*\*If tests fail:\*\*
\`\`\`
Tests failing ( failures). Must fix before completing:

\[Show failures\]

Cannot proceed with merge/PR until tests pass.
\`\`\`

Stop. Don't proceed to Step 2.

\*\*If tests pass:\*\* Continue to Step 2.

\### Step 2: Detect Environment

\*\*Determine workspace state before presenting options:\*\*

\`\`\`bash
GIT\_DIR=$(cd "$(git rev-parse --git-dir)" 2>/dev/null && pwd -P)
GIT\_COMMON=$(cd "$(git rev-parse --git-common-dir)" 2>/dev/null && pwd -P)
\`\`\`

This determines which menu to show and how cleanup works:

\| State \| Menu \| Cleanup \|
\|-------\|------\|---------\|
\| \`GIT\_DIR == GIT\_COMMON\` (normal repo) \| Standard 4 options \| No worktree to clean up \|
\| \`GIT\_DIR != GIT\_COMMON\`, named branch \| Standard 4 options \| Provenance-based (see Step 6) \|
\| \`GIT\_DIR != GIT\_COMMON\`, detached HEAD \| Reduced 3 options (no merge) \| No cleanup (externally managed) \|

\### Step 3: Determine Base Branch

\`\`\`bash
\# Try common base branches
git merge-base HEAD main 2>/dev/null \|\| git merge-base HEAD master 2>/dev/null
\`\`\`

Or ask: "This branch split from main - is that correct?"

\### Step 4: Present Options

\*\*Normal repo and named-branch worktree — present exactly these 4 options:\*\*

\`\`\`
Implementation complete. What would you like to do?

1\. Merge back to  locally
2\. Push and create a Pull Request
3\. Keep the branch as-is (I'll handle it later)
4\. Discard this work

Which option?
\`\`\`

\*\*Detached HEAD — present exactly these 3 options:\*\*

\`\`\`
Implementation complete. You're on a detached HEAD (externally managed workspace).

1\. Push as new branch and create a Pull Request
2\. Keep as-is (I'll handle it later)
3\. Discard this work

Which option?
\`\`\`

\*\*Don't add explanation\*\* - keep options concise.

\### Step 5: Execute Choice

\#### Option 1: Merge Locally

\`\`\`bash
\# Get main repo root for CWD safety
MAIN\_ROOT=$(git -C "$(git rev-parse --git-common-dir)/.." rev-parse --show-toplevel)
cd "$MAIN\_ROOT"

\# Merge first — verify success before removing anything
git checkout
git pull
git merge

\# Verify tests on merged result

\# Only after merge succeeds: cleanup worktree (Step 6), then delete branch
\`\`\`

Then: Cleanup worktree (Step 6), then delete branch:

\`\`\`bash
git branch -d
\`\`\`

\#### Option 2: Push and Create PR

\`\`\`bash
\# Push branch
git push -u origin
\`\`\`

\*\*Do NOT clean up worktree\*\* — user needs it alive to iterate on PR feedback.

\#### Option 3: Keep As-Is

Report: "Keeping branch . Worktree preserved at ."

\*\*Don't cleanup worktree.\*\*

\#### Option 4: Discard

\*\*Confirm first:\*\*
\`\`\`
This will permanently delete:
\- Branch
\- All commits:
\- Worktree at

Type 'discard' to confirm.
\`\`\`

Wait for exact confirmation.

If confirmed:
\`\`\`bash
MAIN\_ROOT=$(git -C "$(git rev-parse --git-common-dir)/.." rev-parse --show-toplevel)
cd "$MAIN\_ROOT"
\`\`\`

Then: Cleanup worktree (Step 6), then force-delete branch:
\`\`\`bash
git branch -D
\`\`\`

\### Step 6: Cleanup Workspace

\*\*Only runs for Options 1 and 4.\*\* Options 2 and 3 always preserve the worktree.

\`\`\`bash
GIT\_DIR=$(cd "$(git rev-parse --git-dir)" 2>/dev/null && pwd -P)
GIT\_COMMON=$(cd "$(git rev-parse --git-common-dir)" 2>/dev/null && pwd -P)
WORKTREE\_PATH=$(git rev-parse --show-toplevel)
\`\`\`

\*\*If \`GIT\_DIR == GIT\_COMMON\`:\*\* Normal repo, no worktree to clean up. Done.

\*\*If worktree path is under \`.worktrees/\` or \`worktrees/\`:\*\* Superpowers created this worktree — we own cleanup.

\`\`\`bash
MAIN\_ROOT=$(git -C "$(git rev-parse --git-common-dir)/.." rev-parse --show-toplevel)
cd "$MAIN\_ROOT"
git worktree remove "$WORKTREE\_PATH"
git worktree prune # Self-healing: clean up any stale registrations
\`\`\`

\*\*Otherwise:\*\* The host environment (harness) owns this workspace. Do NOT remove it. If your platform provides a workspace-exit tool, use it. Otherwise, leave the workspace in place.

\## Quick Reference

\| Option \| Merge \| Push \| Keep Worktree \| Cleanup Branch \|
\|--------\|-------\|------\|---------------\|----------------\|
\| 1\. Merge locally \| yes \| - \| - \| yes \|
\| 2\. Create PR \| - \| yes \| yes \| - \|
\| 3\. Keep as-is \| - \| - \| yes \| - \|
\| 4\. Discard \| - \| - \| - \| yes (force) \|

\## Common Mistakes

\*\*Skipping test verification\*\*
\- \*\*Problem:\*\* Merge broken code, create failing PR
\- \*\*Fix:\*\* Always verify tests before offering options

\*\*Open-ended questions\*\*
\- \*\*Problem:\*\* "What should I do next?" is ambiguous
\- \*\*Fix:\*\* Present exactly 4 structured options (or 3 for detached HEAD)

\*\*Cleaning up worktree for Option 2\*\*
\- \*\*Problem:\*\* Remove worktree user needs for PR iteration
\- \*\*Fix:\*\* Only cleanup for Options 1 and 4

\*\*Deleting branch before removing worktree\*\*
\- \*\*Problem:\*\* \`git branch -d\` fails because worktree still references the branch
\- \*\*Fix:\*\* Merge first, remove worktree, then delete branch

\*\*Running git worktree remove from inside the worktree\*\*
\- \*\*Problem:\*\* Command fails silently when CWD is inside the worktree being removed
\- \*\*Fix:\*\* Always \`cd\` to main repo root before \`git worktree remove\`

\*\*Cleaning up harness-owned worktrees\*\*
\- \*\*Problem:\*\* Removing a worktree the harness created causes phantom state
\- \*\*Fix:\*\* Only clean up worktrees under \`.worktrees/\` or \`worktrees/\`

\*\*No confirmation for discard\*\*
\- \*\*Problem:\*\* Accidentally delete work
\- \*\*Fix:\*\* Require typed "discard" confirmation

\## Red Flags

\*\*Never:\*\*
\- Proceed with failing tests
\- Merge without verifying tests on result
\- Delete work without confirmation
\- Force-push without explicit request
\- Remove a worktree before confirming merge success
\- Clean up worktrees you didn't create (provenance check)
\- Run \`git worktree remove\` from inside the worktree

\*\*Always:\*\*
\- Verify tests before offering options
\- Detect environment before presenting menu
\- Present exactly 4 options (or 3 for detached HEAD)
\- Get typed confirmation for Option 4
\- Clean up worktree for Options 1 & 4 only
\- \`cd\` to main repo root before worktree removal
\- Run \`git worktree prune\` after removal

---

## Skill 5: RECEIVING-CODE-REVIEW

\-\-\-
name: receiving-code-review
description: Use when receiving code review feedback, before implementing suggestions, especially if feedback seems unclear or technically questionable - requires technical rigor and verification, not performative agreement or blind implementation
\-\-\-

\# Code Review Reception

\## Overview

Code review requires technical evaluation, not emotional performance.

\*\*Core principle:\*\* Verify before implementing. Ask before assuming. Technical correctness over social comfort.

\## The Response Pattern

\`\`\`
WHEN receiving code review feedback:

1\. READ: Complete feedback without reacting
2\. UNDERSTAND: Restate requirement in own words (or ask)
3\. VERIFY: Check against codebase reality
4\. EVALUATE: Technically sound for THIS codebase?
5\. RESPOND: Technical acknowledgment or reasoned pushback
6\. IMPLEMENT: One item at a time, test each
\`\`\`

\## Forbidden Responses

\*\*NEVER:\*\*
\- "You're absolutely right!" (explicit instruction-file violation)
\- "Great point!" / "Excellent feedback!" (performative)
\- "Let me implement that now" (before verification)

\*\*INSTEAD:\*\*
\- Restate the technical requirement
\- Ask clarifying questions
\- Push back with technical reasoning if wrong
\- Just start working (actions > words)

\## Handling Unclear Feedback

\`\`\`
IF any item is unclear:
 STOP - do not implement anything yet
 ASK for clarification on unclear items

WHY: Items may be related. Partial understanding = wrong implementation.
\`\`\`

\*\*Example:\*\*
\`\`\`
your human partner: "Fix 1-6"
You understand 1,2,3,6. Unclear on 4,5.

❌ WRONG: Implement 1,2,3,6 now, ask about 4,5 later
✅ RIGHT: "I understand items 1,2,3,6. Need clarification on 4 and 5 before proceeding."
\`\`\`

\## Source-Specific Handling

\### From your human partner
\- \*\*Trusted\*\* - implement after understanding
\- \*\*Still ask\*\* if scope unclear
\- \*\*No performative agreement\*\*
\- \*\*Skip to action\*\* or technical acknowledgment

\### From External Reviewers
\`\`\`
BEFORE implementing:
 1\. Check: Technically correct for THIS codebase?
 2\. Check: Breaks existing functionality?
 3\. Check: Reason for current implementation?
 4\. Check: Works on all platforms/versions?
 5\. Check: Does reviewer understand full context?

IF suggestion seems wrong:
 Push back with technical reasoning

IF can't easily verify:
 Say so: "I can't verify this without \[X\]. Should I \[investigate/ask/proceed\]?"

IF conflicts with your human partner's prior decisions:
 Stop and discuss with your human partner first
\`\`\`

\*\*your human partner's rule:\*\* "External feedback - be skeptical, but check carefully"

\## YAGNI Check for "Professional" Features

\`\`\`
IF reviewer suggests "implementing properly":
 grep codebase for actual usage

 IF unused: "This endpoint isn't called. Remove it (YAGNI)?"
 IF used: Then implement properly
\`\`\`

\*\*your human partner's rule:\*\* "You and reviewer both report to me. If we don't need this feature, don't add it."

\## Implementation Order

\`\`\`
FOR multi-item feedback:
 1\. Clarify anything unclear FIRST
 2\. Then implement in this order:
 \- Blocking issues (breaks, security)
 \- Simple fixes (typos, imports)
 \- Complex fixes (refactoring, logic)
 3\. Test each fix individually
 4\. Verify no regressions
\`\`\`

\## When To Push Back

Push back when:
\- Suggestion breaks existing functionality
\- Reviewer lacks full context
\- Violates YAGNI (unused feature)
\- Technically incorrect for this stack
\- Legacy/compatibility reasons exist
\- Conflicts with your human partner's architectural decisions

\*\*How to push back:\*\*
\- Use technical reasoning, not defensiveness
\- Ask specific questions
\- Reference working tests/code
\- Involve your human partner if architectural

\*\*If you're uncomfortable pushing back out loud:\*\* Name that tension, then tell your partner about the issue you've seen. They'll appreciate your honesty.

\## Acknowledging Correct Feedback

When feedback IS correct:
\`\`\`
✅ "Fixed. \[Brief description of what changed\]"
✅ "Good catch - \[specific issue\]. Fixed in \[location\]."
✅ \[Just fix it and show in the code\]

❌ "You're absolutely right!"
❌ "Great point!"
❌ "Thanks for catching that!"
❌ "Thanks for \[anything\]"
❌ ANY gratitude expression
\`\`\`

\*\*Why no thanks:\*\* Actions speak. Just fix it. The code itself shows you heard the feedback.

\*\*If you catch yourself about to write "Thanks":\*\* DELETE IT. State the fix instead.

\## Gracefully Correcting Your Pushback

If you pushed back and were wrong:
\`\`\`
✅ "You were right - I checked \[X\] and it does \[Y\]. Implementing now."
✅ "Verified this and you're correct. My initial understanding was wrong because \[reason\]. Fixing."

❌ Long apology
❌ Defending why you pushed back
❌ Over-explaining
\`\`\`

State the correction factually and move on.

\## Common Mistakes

\| Mistake \| Fix \|
\|---------\|-----\|
\| Performative agreement \| State requirement or just act \|
\| Blind implementation \| Verify against codebase first \|
\| Batch without testing \| One at a time, test each \|
\| Assuming reviewer is right \| Check if breaks things \|
\| Avoiding pushback \| Technical correctness > comfort \|
\| Partial implementation \| Clarify all items first \|
\| Can't verify, proceed anyway \| State limitation, ask for direction \|

\## Real Examples

\*\*Performative Agreement (Bad):\*\*
\`\`\`
Reviewer: "Remove legacy code"
❌ "You're absolutely right! Let me remove that..."
\`\`\`

\*\*Technical Verification (Good):\*\*
\`\`\`
Reviewer: "Remove legacy code"
✅ "Checking... build target is 10.15+, this API needs 13+. Need legacy for backward compat. Current impl has wrong bundle ID - fix it or drop pre-13 support?"
\`\`\`

\*\*YAGNI (Good):\*\*
\`\`\`
Reviewer: "Implement proper metrics tracking with database, date filters, CSV export"
✅ "Grepped codebase - nothing calls this endpoint. Remove it (YAGNI)? Or is there usage I'm missing?"
\`\`\`

\*\*Unclear Item (Good):\*\*
\`\`\`
your human partner: "Fix items 1-6"
You understand 1,2,3,6. Unclear on 4,5.
✅ "Understand 1,2,3,6. Need clarification on 4 and 5 before implementing."
\`\`\`

\## GitHub Thread Replies

When replying to inline review comments on GitHub, reply in the comment thread (\`gh api repos/{owner}/{repo}/pulls/{pr}/comments/{id}/replies\`), not as a top-level PR comment.

\## The Bottom Line

\*\*External feedback = suggestions to evaluate, not orders to follow.\*\*

Verify. Question. Then implement.

No performative agreement. Technical rigor always.

---

## Skill 6: REQUESTING-CODE-REVIEW

\-\-\-
name: requesting-code-review
description: Use when completing tasks, implementing major features, or before merging to verify work meets requirements
\-\-\-

\# Requesting Code Review

Dispatch a code reviewer subagent to catch issues before they cascade. The reviewer gets precisely crafted context for evaluation — never your session's history. This keeps the reviewer focused on the work product, not your thought process, and preserves your own context for continued work.

\*\*Core principle:\*\* Review early, review often.

\## When to Request Review

\*\*Mandatory:\*\*
\- After each task in subagent-driven development
\- After completing major feature
\- Before merge to main

\*\*Optional but valuable:\*\*
\- When stuck (fresh perspective)
\- Before refactoring (baseline check)
\- After fixing complex bug

\## How to Request

\*\*1\. Get git SHAs:\*\*
\`\`\`bash
BASE\_SHA=$(git rev-parse HEAD~1) # or origin/main
HEAD\_SHA=$(git rev-parse HEAD)
\`\`\`

\*\*2\. Dispatch code reviewer subagent:\*\*

Dispatch a \`general-purpose\` subagent, filling the template at \[code-reviewer.md\](code-reviewer.md)

\*\*Placeholders:\*\*
\- \`{DESCRIPTION}\` - Brief summary of what you built
\- \`{PLAN\_OR\_REQUIREMENTS}\` - What it should do
\- \`{BASE\_SHA}\` - Starting commit
\- \`{HEAD\_SHA}\` - Ending commit

\*\*3\. Act on feedback:\*\*
\- Fix Critical issues immediately
\- Fix Important issues before proceeding
\- Note Minor issues for later
\- Push back if reviewer is wrong (with reasoning)

\## Example

\`\`\`
\[Just completed Task 2: Add verification function\]

You: Let me request code review before proceeding.

BASE\_SHA=$(git log --oneline \| grep "Task 1" \| head -1 \| awk '{print $1}')
HEAD\_SHA=$(git rev-parse HEAD)

\[Dispatch code reviewer subagent\]
 DESCRIPTION: Added verifyIndex() and repairIndex() with 4 issue types
 PLAN\_OR\_REQUIREMENTS: Task 2 from docs/superpowers/plans/deployment-plan.md
 BASE\_SHA: a7981ec
 HEAD\_SHA: 3df7661

\[Subagent returns\]:
 Strengths: Clean architecture, real tests
 Issues:
 Important: Missing progress indicators
 Minor: Magic number (100) for reporting interval
 Assessment: Ready to proceed

You: \[Fix progress indicators\]
\[Continue to Task 3\]
\`\`\`

\## Integration with Workflows

\*\*Subagent-Driven Development:\*\*
\- Review after EACH task
\- Catch issues before they compound
\- Fix before moving to next task

\*\*Executing Plans:\*\*
\- Review after each task or at natural checkpoints
\- Get feedback, apply, continue

\*\*Ad-Hoc Development:\*\*
\- Review before merge
\- Review when stuck

\## Red Flags

\*\*Never:\*\*
\- Skip review because "it's simple"
\- Ignore Critical issues
\- Proceed with unfixed Important issues
\- Argue with valid technical feedback

\*\*If reviewer wrong:\*\*
\- Push back with technical reasoning
\- Show code/tests that prove it works
\- Request clarification

See template at: \[code-reviewer.md\](code-reviewer.md)

---

## Skill 7: SUBAGENT-DRIVEN-DEVELOPMENT

\-\-\-
name: subagent-driven-development
description: Use when executing implementation plans with independent tasks in the current session
\-\-\-

\# Subagent-Driven Development

Execute plan by dispatching a fresh implementer subagent per task, a task review (spec compliance + code quality) after each, and a broad whole-branch review at the end.

\*\*Why subagents:\*\* You delegate tasks to specialized agents with isolated context. By precisely crafting their instructions and context, you ensure they stay focused and succeed at their task. They should never inherit your session's context or history — you construct exactly what they need. This also preserves your own context for coordination work.

\*\*Core principle:\*\* Fresh subagent per task + task review (spec + quality) + broad final review = high quality, fast iteration

\*\*Narration:\*\* between tool calls, narrate at most one short line — the
ledger and the tool results carry the record.

\*\*Continuous execution:\*\* Do not pause to check in with your human partner between tasks. Execute all tasks from the plan without stopping. The only reasons to stop are: BLOCKED status you cannot resolve, ambiguity that genuinely prevents progress, or all tasks complete. "Should I continue?" prompts and progress summaries waste their time — they asked you to execute the plan, so execute it.

\## When to Use

\`\`\`dot
digraph when\_to\_use {
 "Have implementation plan?" \[shape=diamond\];
 "Tasks mostly independent?" \[shape=diamond\];
 "Stay in this session?" \[shape=diamond\];
 "subagent-driven-development" \[shape=box\];
 "executing-plans" \[shape=box\];
 "Manual execution or brainstorm first" \[shape=box\];

 "Have implementation plan?" -> "Tasks mostly independent?" \[label="yes"\];
 "Have implementation plan?" -> "Manual execution or brainstorm first" \[label="no"\];
 "Tasks mostly independent?" -> "Stay in this session?" \[label="yes"\];
 "Tasks mostly independent?" -> "Manual execution or brainstorm first" \[label="no - tightly coupled"\];
 "Stay in this session?" -> "subagent-driven-development" \[label="yes"\];
 "Stay in this session?" -> "executing-plans" \[label="no - parallel session"\];
}
\`\`\`

\*\*vs. Executing Plans (parallel session):\*\*
\- Same session (no context switch)
\- Fresh subagent per task (no context pollution)
\- Review after each task (spec compliance + code quality), broad review at the end
\- Faster iteration (no human-in-loop between tasks)

\## The Process

\`\`\`dot
digraph process {
 rankdir=TB;

 subgraph cluster\_per\_task {
 label="Per Task";
 "Dispatch implementer subagent (./implementer-prompt.md)" \[shape=box\];
 "Implementer subagent asks questions?" \[shape=diamond\];
 "Answer questions, provide context" \[shape=box\];
 "Implementer subagent implements, tests, commits, self-reviews" \[shape=box\];
 "Write diff file, dispatch task reviewer subagent (./task-reviewer-prompt.md)" \[shape=box\];
 "Task reviewer reports spec ✅ and quality approved?" \[shape=diamond\];
 "Dispatch fix subagent for Critical/Important findings" \[shape=box\];
 "Mark task complete in todo list and progress ledger" \[shape=box\];
 }

 "Read plan, note context and global constraints, create todos" \[shape=box\];
 "More tasks remain?" \[shape=diamond\];
 "Dispatch final code reviewer subagent (../requesting-code-review/code-reviewer.md)" \[shape=box\];
 "Use superpowers:finishing-a-development-branch" \[shape=box style=filled fillcolor=lightgreen\];

 "Read plan, note context and global constraints, create todos" -> "Dispatch implementer subagent (./implementer-prompt.md)";
 "Dispatch implementer subagent (./implementer-prompt.md)" -> "Implementer subagent asks questions?";
 "Implementer subagent asks questions?" -> "Answer questions, provide context" \[label="yes"\];
 "Answer questions, provide context" -> "Dispatch implementer subagent (./implementer-prompt.md)";
 "Implementer subagent asks questions?" -> "Implementer subagent implements, tests, commits, self-reviews" \[label="no"\];
 "Implementer subagent implements, tests, commits, self-reviews" -> "Write diff file, dispatch task reviewer subagent (./task-reviewer-prompt.md)";
 "Write diff file, dispatch task reviewer subagent (./task-reviewer-prompt.md)" -> "Task reviewer reports spec ✅ and quality approved?";
 "Task reviewer reports spec ✅ and quality approved?" -> "Dispatch fix subagent for Critical/Important findings" \[label="no"\];
 "Dispatch fix subagent for Critical/Important findings" -> "Write diff file, dispatch task reviewer subagent (./task-reviewer-prompt.md)" \[label="re-review"\];
 "Task reviewer reports spec ✅ and quality approved?" -> "Mark task complete in todo list and progress ledger" \[label="yes"\];
 "Mark task complete in todo list and progress ledger" -> "More tasks remain?";
 "More tasks remain?" -> "Dispatch implementer subagent (./implementer-prompt.md)" \[label="yes"\];
 "More tasks remain?" -> "Dispatch final code reviewer subagent (../requesting-code-review/code-reviewer.md)" \[label="no"\];
 "Dispatch final code reviewer subagent (../requesting-code-review/code-reviewer.md)" -> "Use superpowers:finishing-a-development-branch";
}
\`\`\`

\## Pre-Flight Plan Review

Before dispatching Task 1, scan the plan once for conflicts:

\- tasks that contradict each other or the plan's Global Constraints
\- anything the plan explicitly mandates that the review rubric treats as a
 defect (a test that asserts nothing, verbatim duplication of a logic block)

Present everything you find to your human partner as one batched question —
each finding beside the plan text that mandates it, asking which governs —
before execution begins, not one interrupt per discovery mid-plan. If the
scan is clean, proceed without comment. The review loop remains the net for
conflicts that only emerge from implementation.

\## Model Selection

Use the least powerful model that can handle each role to conserve cost and increase speed.

\*\*Mechanical implementation tasks\*\* (isolated functions, clear specs, 1-2 files): use a fast, cheap model. Most implementation tasks are mechanical when the plan is well-specified.

\*\*Integration and judgment tasks\*\* (multi-file coordination, pattern matching, debugging): use a standard model.

\*\*Architecture and design tasks\*\*: use the most capable available model.
The final whole-branch review is one of these — dispatch it on the most
capable available model, not the session default.

\*\*Review tasks\*\*: choose the model with the same judgment, scaled to the
diff's size, complexity, and risk. A small mechanical diff does not need the
most capable model; a subtle concurrency change does.

\*\*Always specify the model explicitly when dispatching a subagent.\*\* An
omitted model inherits your session's model — often the most capable and
most expensive — which silently defeats this section.

\*\*Turn count beats token price.\*\* Wall-clock and context cost scale with how
many turns a subagent takes, and the cheapest models routinely take 2-3× the
turns on multi-step work — costing more overall. Use a mid-tier model as the
floor for reviewers and for implementers working from prose descriptions.
When the task's plan text contains the complete code to write, the
implementation is transcription plus testing: use the cheapest tier for
that implementer. Single-file mechanical fixes also take the cheapest tier.

\*\*Task complexity signals (implementation tasks):\*\*
\- Touches 1-2 files with a complete spec → cheap model
\- Touches multiple files with integration concerns → standard model
\- Requires design judgment or broad codebase understanding → most capable model

\## Handling Implementer Status

Implementer subagents report one of four statuses. Handle each appropriately:

\*\*DONE:\*\* Generate the review package (\`scripts/review-package BASE HEAD\`, from this skill's directory — it prints the unique file path it wrote; BASE is the commit you recorded before dispatching the implementer — never \`HEAD~1\`, which silently drops all but the last commit of a multi-commit task), then dispatch the task reviewer with the printed path.

\*\*DONE\_WITH\_CONCERNS:\*\* The implementer completed the work but flagged doubts. Read the concerns before proceeding. If the concerns are about correctness or scope, address them before review. If they're observations (e.g., "this file is getting large"), note them and proceed to review.

\*\*NEEDS\_CONTEXT:\*\* The implementer needs information that wasn't provided. Provide the missing context and re-dispatch.

\*\*BLOCKED:\*\* The implementer cannot complete the task. Assess the blocker:
1\. If it's a context problem, provide more context and re-dispatch with the same model
2\. If the task requires more reasoning, re-dispatch with a more capable model
3\. If the task is too large, break it into smaller pieces
4\. If the plan itself is wrong, escalate to the human

\*\*Never\*\* ignore an escalation or force the same model to retry without changes. If the implementer said it's stuck, something needs to change.

\## Handling Reviewer ⚠️ Items

The task reviewer may report "⚠️ Cannot verify from diff" items — requirements
that live in unchanged code or span tasks. These do not block the rest of the
review, but you must resolve each one yourself before marking the task
complete: you hold the plan and cross-task context the reviewer
lacks. If you confirm an item is a real gap, treat it as a failed spec
review — send it back to the implementer and re-review.

\## Constructing Reviewer Prompts

Per-task reviews are task-scoped gates. The broad review happens once, at the
final whole-branch review. When you fill a reviewer template:

\- Do not add open-ended directives like "check all uses" or "run race tests
 if useful" without a concrete, task-specific reason
\- Do not ask a reviewer to re-run tests the implementer already ran on the
 same code — the implementer's report carries the test evidence
\- Do not pre-judge findings for the reviewer — never instruct a reviewer to
 ignore or not flag a specific issue. If you believe a finding would be a
 false positive, let the reviewer raise it and adjudicate it in the review
 loop. If the prompt you are writing contains "do not flag," "don't treat X
 as a defect," "at most Minor," or "the plan chose" — stop: you are
 pre-judging, usually to spare yourself a review loop.
\- The global-constraints block you hand the reviewer is its attention
 lens. Copy the binding requirements verbatim from the plan's Global
 Constraints section or the spec: exact values, exact formats, and the
 stated relationships between components ("same layout as X", "matches
 Y"). The reviewer's template already carries the process rules (YAGNI,
 test hygiene, review method) — the constraints block is for what THIS
 project's spec demands.
\- Hand the reviewer its diff as a file: run this skill's
 \`scripts/review-package BASE HEAD\` and pass the reviewer the file path
 it prints (or, without bash: \`git log --oneline\`, \`git diff --stat\`,
 and \`git diff -U10\` for the range, redirected to one uniquely named
 file). The output never enters your own context, and the reviewer sees
 the commit list, stat summary, and full diff with context in one Read
 call. Use the BASE you recorded before dispatching the implementer —
 never \`HEAD~1\`, which silently truncates multi-commit tasks.
\- A dispatch prompt describes one task, not the session's history. Do not
 paste accumulated prior-task summaries ("state after Tasks 1-3") into
 later dispatches — a real session's dispatch hit 42k chars of which 99%
 was pasted history. A fresh subagent needs its task, the interfaces it
 touches, and the global constraints. Nothing else.
\- Dispatch fix subagents for Critical and Important findings. Record Minor
 findings in the progress ledger as you go, and point the final
 whole-branch review at that list so it can triage which must be fixed
 before merge. A roll-up nobody reads is a silent discard.
\- A finding labeled plan-mandated — or any finding that conflicts with
 what the plan's text requires — is the human's decision, like any plan
 contradiction: present the finding and the plan text, ask which governs.
 Do not dismiss the finding because the plan mandates it, and do not
 dispatch a fix that contradicts the plan without asking.
\- The final whole-branch review gets a package too: run
 \`scripts/review-package MERGE\_BASE HEAD\` (MERGE\_BASE = the commit the
 branch started from, e.g. \`git merge-base main HEAD\`) and include the
 printed path in the final review dispatch, so the final reviewer reads
 one file instead of re-deriving the branch diff with git commands.
\- Every fix dispatch carries the implementer contract: the fix subagent
 re-runs the tests covering its change and reports the results. Name the
 covering test files in the dispatch — a one-line fix does not need the
 whole suite. Before re-dispatching the reviewer, confirm the fix report
 contains the covering tests, the command run, and the output; dispatch
 the re-review once all three are present.
\- If the final whole-branch review returns findings, dispatch ONE fix
 subagent with the complete findings list — not one fixer per finding.
 Per-finding fixers each rebuild context and re-run suites; a real
 session's final-review fix wave cost more than all its tasks combined.

\## File Handoffs

Everything you paste into a dispatch prompt — and everything a subagent
prints back — stays resident in your context for the rest of the session
and is re-read on every later turn. Hand artifacts over as files:

\- \*\*Task brief:\*\* before dispatching an implementer, run this skill's
 \`scripts/task-brief PLAN\_FILE N\` — it extracts the task's full text to a
 uniquely named file and prints the path. Compose the dispatch so the
 brief stays the single source of requirements. Your dispatch should
 contain: (1) one line on where this task fits in the project; (2) the
 brief path, introduced as "read this first — it is your requirements,
 with the exact values to use verbatim"; (3) interfaces and decisions
 from earlier tasks that the brief cannot know; (4) your resolution of
 any ambiguity you noticed in the brief; (5) the report-file path and
 report contract. Exact values (numbers, magic strings, signatures, test
 cases) appear only in the brief.
\- \*\*Report file:\*\* name the implementer's report file after the brief
 (brief \`…/task-N-brief.md\` → report \`…/task-N-report.md\`) and put it in
 the dispatch prompt. The implementer writes the full report there and
 returns only status, commits, a one-line test summary, and concerns.
\- \*\*Reviewer inputs:\*\* the task reviewer gets three paths — the same brief
 file, the report file, and the review package — plus the global
 constraints that bind the task.
\- Fix dispatches append their fix report (with test results) to the same
 report file and return a short summary; re-reviews read the updated file.

\## Durable Progress

Conversation memory does not survive compaction. In real sessions,
controllers that lost their place have re-dispatched entire completed task
sequences — the single most expensive failure observed. Track progress in
a ledger file, not only in todos.

\- At skill start, check for a ledger:
 \`cat "$(git rev-parse --show-toplevel)/.superpowers/sdd/progress.md"\`. Tasks listed there
 as complete are DONE — do not re-dispatch them; resume at the first task
 not marked complete.
\- When a task's review comes back clean, append one line to the ledger in
 the same message as your other bookkeeping:
 \`Task N: complete (commits .., review clean)\`.
\- The ledger is your recovery map: the commits it names exist in git even
 when your context no longer remembers creating them. After compaction,
 trust the ledger and \`git log\` over your own recollection.
\- \`git clean -fdx\` will destroy the ledger (it's git-ignored scratch); if
 that happens, recover from \`git log\`.

\## Prompt Templates

\- \[implementer-prompt.md\](implementer-prompt.md) - Dispatch implementer subagent
\- \[task-reviewer-prompt.md\](task-reviewer-prompt.md) - Dispatch task reviewer subagent (spec compliance + code quality)
\- Final whole-branch review: use superpowers:requesting-code-review's \[code-reviewer.md\](../requesting-code-review/code-reviewer.md)

\## Example Workflow

\`\`\`
You: I'm using Subagent-Driven Development to execute this plan.

\[Read plan file once: docs/superpowers/plans/feature-plan.md\]
\[Create todos for all tasks\]

Task 1: Hook installation script

\[Run task-brief for Task 1; dispatch implementer with brief + report paths + context\]

Implementer: "Before I begin - should the hook be installed at user or system level?"

You: "User level (~/.config/superpowers/hooks/)"

Implementer: "Got it. Implementing now..."
\[Later\] Implementer:
 \- Implemented install-hook command
 \- Added tests, 5/5 passing
 \- Self-review: Found I missed --force flag, added it
 \- Committed

\[Run review-package, dispatch task reviewer with the printed path\]
Task reviewer: Spec ✅ - all requirements met, nothing extra.
 Strengths: Good test coverage, clean. Issues: None. Task quality: Approved.

\[Mark Task 1 complete\]

Task 2: Recovery modes

\[Run task-brief for Task 2; dispatch implementer with brief + report paths + context\]

Implementer: \[No questions, proceeds\]
Implementer:
 \- Added verify/repair modes
 \- 8/8 tests passing
 \- Self-review: All good
 \- Committed

\[Run review-package, dispatch task reviewer with the printed path\]
Task reviewer: Spec ❌:
 \- Missing: Progress reporting (spec says "report every 100 items")
 \- Extra: Added --json flag (not requested)
 Issues (Important): Magic number (100)

\[Dispatch fix subagent with all findings\]
Fixer: Removed --json flag, added progress reporting, extracted PROGRESS\_INTERVAL constant

\[Task reviewer reviews again\]
Task reviewer: Spec ✅. Task quality: Approved.

\[Mark Task 2 complete\]

...

\[After all tasks\]
\[Dispatch final code-reviewer\]
Final reviewer: All requirements met, ready to merge

Done!
\`\`\`

\## Advantages

\*\*vs. Manual execution:\*\*
\- Subagents follow TDD naturally
\- Fresh context per task (no confusion)
\- Parallel-safe (subagents don't interfere)
\- Subagent can ask questions (before AND during work)

\*\*vs. Executing Plans:\*\*
\- Same session (no handoff)
\- Continuous progress (no waiting)
\- Review checkpoints automatic

\*\*Efficiency gains:\*\*
\- Controller curates exactly what context is needed; bulk artifacts move
 as files, not pasted text
\- Subagent gets complete information upfront
\- Questions surfaced before work begins (not after)

\*\*Quality gates:\*\*
\- Self-review catches issues before handoff
\- Task review carries two verdicts: spec compliance and code quality
\- Review loops ensure fixes actually work
\- Spec compliance prevents over/under-building
\- Code quality ensures implementation is well-built

\*\*Cost:\*\*
\- More subagent invocations (implementer + reviewer per task)
\- Controller does more prep work (extracting all tasks upfront)
\- Review loops add iterations
\- But catches issues early (cheaper than debugging later)

\## Red Flags

\*\*Never:\*\*
\- Start implementation on main/master branch without explicit user consent
\- Skip task review, or accept a report missing either verdict (spec compliance AND task quality are both required)
\- Proceed with unfixed issues
\- Dispatch multiple implementation subagents in parallel (conflicts)
\- Make a subagent read the whole plan file (hand it its task brief —
 \`scripts/task-brief\` — instead)
\- Skip scene-setting context (subagent needs to understand where task fits)
\- Ignore subagent questions (answer before letting them proceed)
\- Accept "close enough" on spec compliance (reviewer found spec issues = not done)
\- Skip review loops (reviewer found issues = implementer fixes = review again)
\- Let implementer self-review replace actual review (both are needed)
\- Tell a reviewer what not to flag, or pre-rate a finding's severity in the
 dispatch prompt ("treat it as Minor at most") — the plan's example code is
 a starting point, not evidence that its weaknesses were chosen
\- Dispatch a task reviewer without a diff file — generate it first
 (\`scripts/review-package BASE HEAD\`) and name the printed path in the
 prompt
\- Move to next task while the review has open Critical/Important issues
\- Re-dispatch a task the progress ledger already marks complete — check
 the ledger (and \`git log\`) after any compaction or resume

\*\*If subagent asks questions:\*\*
\- Answer clearly and completely
\- Provide additional context if needed
\- Don't rush them into implementation

\*\*If reviewer finds issues:\*\*
\- Implementer (same subagent) fixes them
\- Reviewer reviews again
\- Repeat until approved
\- Don't skip the re-review

\*\*If subagent fails task:\*\*
\- Dispatch fix subagent with specific instructions
\- Don't try to fix manually (context pollution)

\## Integration

\*\*Required workflow skills:\*\*
\- \*\*superpowers:using-git-worktrees\*\* - Ensures isolated workspace (creates one or verifies existing)
\- \*\*superpowers:writing-plans\*\* - Creates the plan this skill executes
\- \*\*superpowers:requesting-code-review\*\* - Code review template for the final whole-branch review
\- \*\*superpowers:finishing-a-development-branch\*\* - Complete development after all tasks

\*\*Subagents should use:\*\*
\- \*\*superpowers:test-driven-development\*\* - Subagents follow TDD for each task

\*\*Alternative workflow:\*\*
\- \*\*superpowers:executing-plans\*\* - Use for parallel session instead of same-session execution

---

## Skill 8: SYSTEMATIC-DEBUGGING

\-\-\-
name: systematic-debugging
description: Use when encountering any bug, test failure, or unexpected behavior, before proposing fixes
\-\-\-

\# Systematic Debugging

\## Overview

Random fixes waste time and create new bugs. Quick patches mask underlying issues.

\*\*Core principle:\*\* ALWAYS find root cause before attempting fixes. Symptom fixes are failure.

\*\*Violating the letter of this process is violating the spirit of debugging.\*\*

\## The Iron Law

\`\`\`
NO FIXES WITHOUT ROOT CAUSE INVESTIGATION FIRST
\`\`\`

If you haven't completed Phase 1, you cannot propose fixes.

\## When to Use

Use for ANY technical issue:
\- Test failures
\- Bugs in production
\- Unexpected behavior
\- Performance problems
\- Build failures
\- Integration issues

\*\*Use this ESPECIALLY when:\*\*
\- Under time pressure (emergencies make guessing tempting)
\- "Just one quick fix" seems obvious
\- You've already tried multiple fixes
\- Previous fix didn't work
\- You don't fully understand the issue

\*\*Don't skip when:\*\*
\- Issue seems simple (simple bugs have root causes too)
\- You're in a hurry (rushing guarantees rework)
\- Manager wants it fixed NOW (systematic is faster than thrashing)

\## The Four Phases

You MUST complete each phase before proceeding to the next.

\### Phase 1: Root Cause Investigation

\*\*BEFORE attempting ANY fix:\*\*

1\. \*\*Read Error Messages Carefully\*\*
 \- Don't skip past errors or warnings
 \- They often contain the exact solution
 \- Read stack traces completely
 \- Note line numbers, file paths, error codes

2\. \*\*Reproduce Consistently\*\*
 \- Can you trigger it reliably?
 \- What are the exact steps?
 \- Does it happen every time?
 \- If not reproducible → gather more data, don't guess

3\. \*\*Check Recent Changes\*\*
 \- What changed that could cause this?
 \- Git diff, recent commits
 \- New dependencies, config changes
 \- Environmental differences

4\. \*\*Gather Evidence in Multi-Component Systems\*\*

 \*\*WHEN system has multiple components (CI → build → signing, API → service → database):\*\*

 \*\*BEFORE proposing fixes, add diagnostic instrumentation:\*\*
 \`\`\`
 For EACH component boundary:
 \- Log what data enters component
 \- Log what data exits component
 \- Verify environment/config propagation
 \- Check state at each layer

 Run once to gather evidence showing WHERE it breaks
 THEN analyze evidence to identify failing component
 THEN investigate that specific component
 \`\`\`

 \*\*Example (multi-layer system):\*\*
 \`\`\`bash
 # Layer 1: Workflow
 echo "=== Secrets available in workflow: ==="
 echo "IDENTITY: ${IDENTITY:+SET}${IDENTITY:-UNSET}"

 # Layer 2: Build script
 echo "=== Env vars in build script: ==="
 env \| grep IDENTITY \|\| echo "IDENTITY not in environment"

 # Layer 3: Signing script
 echo "=== Keychain state: ==="
 security list-keychains
 security find-identity -v

 # Layer 4: Actual signing
 codesign --sign "$IDENTITY" --verbose=4 "$APP"
 \`\`\`

 \*\*This reveals:\*\* Which layer fails (secrets → workflow ✓, workflow → build ✗)

5\. \*\*Trace Data Flow\*\*

 \*\*WHEN error is deep in call stack:\*\*

 See \`root-cause-tracing.md\` in this directory for the complete backward tracing technique.

 \*\*Quick version:\*\*
 \- Where does bad value originate?
 \- What called this with bad value?
 \- Keep tracing up until you find the source
 \- Fix at source, not at symptom

\### Phase 2: Pattern Analysis

\*\*Find the pattern before fixing:\*\*

1\. \*\*Find Working Examples\*\*
 \- Locate similar working code in same codebase
 \- What works that's similar to what's broken?

2\. \*\*Compare Against References\*\*
 \- If implementing pattern, read reference implementation COMPLETELY
 \- Don't skim - read every line
 \- Understand the pattern fully before applying

3\. \*\*Identify Differences\*\*
 \- What's different between working and broken?
 \- List every difference, however small
 \- Don't assume "that can't matter"

4\. \*\*Understand Dependencies\*\*
 \- What other components does this need?
 \- What settings, config, environment?
 \- What assumptions does it make?

\### Phase 3: Hypothesis and Testing

\*\*Scientific method:\*\*

1\. \*\*Form Single Hypothesis\*\*
 \- State clearly: "I think X is the root cause because Y"
 \- Write it down
 \- Be specific, not vague

2\. \*\*Test Minimally\*\*
 \- Make the SMALLEST possible change to test hypothesis
 \- One variable at a time
 \- Don't fix multiple things at once

3\. \*\*Verify Before Continuing\*\*
 \- Did it work? Yes → Phase 4
 \- Didn't work? Form NEW hypothesis
 \- DON'T add more fixes on top

4\. \*\*When You Don't Know\*\*
 \- Say "I don't understand X"
 \- Don't pretend to know
 \- Ask for help
 \- Research more

\### Phase 4: Implementation

\*\*Fix the root cause, not the symptom:\*\*

1\. \*\*Create Failing Test Case\*\*
 \- Simplest possible reproduction
 \- Automated test if possible
 \- One-off test script if no framework
 \- MUST have before fixing
 \- Use the \`superpowers:test-driven-development\` skill for writing proper failing tests

2\. \*\*Implement Single Fix\*\*
 \- Address the root cause identified
 \- ONE change at a time
 \- No "while I'm here" improvements
 \- No bundled refactoring

3\. \*\*Verify Fix\*\*
 \- Test passes now?
 \- No other tests broken?
 \- Issue actually resolved?

4\. \*\*If Fix Doesn't Work\*\*
 \- STOP
 \- Count: How many fixes have you tried?
 \- If < 3: Return to Phase 1, re-analyze with new information
 \- \*\*If ≥ 3: STOP and question the architecture (step 5 below)\*\*
 \- DON'T attempt Fix #4 without architectural discussion

5\. \*\*If 3+ Fixes Failed: Question Architecture\*\*

 \*\*Pattern indicating architectural problem:\*\*
 \- Each fix reveals new shared state/coupling/problem in different place
 \- Fixes require "massive refactoring" to implement
 \- Each fix creates new symptoms elsewhere

 \*\*STOP and question fundamentals:\*\*
 \- Is this pattern fundamentally sound?
 \- Are we "sticking with it through sheer inertia"?
 \- Should we refactor architecture vs. continue fixing symptoms?

 \*\*Discuss with your human partner before attempting more fixes\*\*

 This is NOT a failed hypothesis - this is a wrong architecture.

\## Red Flags - STOP and Follow Process

If you catch yourself thinking:
\- "Quick fix for now, investigate later"
\- "Just try changing X and see if it works"
\- "Add multiple changes, run tests"
\- "Skip the test, I'll manually verify"
\- "It's probably X, let me fix that"
\- "I don't fully understand but this might work"
\- "Pattern says X but I'll adapt it differently"
\- "Here are the main problems: \[lists fixes without investigation\]"
\- Proposing solutions before tracing data flow
\- \*\*"One more fix attempt" (when already tried 2+)\*\*
\- \*\*Each fix reveals new problem in different place\*\*

\*\*ALL of these mean: STOP. Return to Phase 1.\*\*

\*\*If 3+ fixes failed:\*\* Question the architecture (see Phase 4.5)

\## your human partner's Signals You're Doing It Wrong

\*\*Watch for these redirections:\*\*
\- "Is that not happening?" - You assumed without verifying
\- "Will it show us...?" - You should have added evidence gathering
\- "Stop guessing" - You're proposing fixes without understanding
\- "Ultra-think this" - Question fundamentals, not just symptoms
\- "We're stuck?" (frustrated) - Your approach isn't working

\*\*When you see these:\*\* STOP. Return to Phase 1.

\## Common Rationalizations

\| Excuse \| Reality \|
\|--------\|---------\|
\| "Issue is simple, don't need process" \| Simple issues have root causes too. Process is fast for simple bugs. \|
\| "Emergency, no time for process" \| Systematic debugging is FASTER than guess-and-check thrashing. \|
\| "Just try this first, then investigate" \| First fix sets the pattern. Do it right from the start. \|
\| "I'll write test after confirming fix works" \| Untested fixes don't stick. Test first proves it. \|
\| "Multiple fixes at once saves time" \| Can't isolate what worked. Causes new bugs. \|
\| "Reference too long, I'll adapt the pattern" \| Partial understanding guarantees bugs. Read it completely. \|
\| "I see the problem, let me fix it" \| Seeing symptoms ≠ understanding root cause. \|
\| "One more fix attempt" (after 2+ failures) \| 3+ failures = architectural problem. Question pattern, don't fix again. \|

\## Quick Reference

\| Phase \| Key Activities \| Success Criteria \|
\|-------\|---------------\|------------------\|
\| \*\*1\. Root Cause\*\* \| Read errors, reproduce, check changes, gather evidence \| Understand WHAT and WHY \|
\| \*\*2\. Pattern\*\* \| Find working examples, compare \| Identify differences \|
\| \*\*3\. Hypothesis\*\* \| Form theory, test minimally \| Confirmed or new hypothesis \|
\| \*\*4\. Implementation\*\* \| Create test, fix, verify \| Bug resolved, tests pass \|

\## When Process Reveals "No Root Cause"

If systematic investigation reveals issue is truly environmental, timing-dependent, or external:

1\. You've completed the process
2\. Document what you investigated
3\. Implement appropriate handling (retry, timeout, error message)
4\. Add monitoring/logging for future investigation

\*\*But:\*\* 95% of "no root cause" cases are incomplete investigation.

\## Supporting Techniques

These techniques are part of systematic debugging and available in this directory:

\- \*\*\`root-cause-tracing.md\`\*\* - Trace bugs backward through call stack to find original trigger
\- \*\*\`defense-in-depth.md\`\*\* - Add validation at multiple layers after finding root cause
\- \*\*\`condition-based-waiting.md\`\*\* - Replace arbitrary timeouts with condition polling

\*\*Related skills:\*\*
\- \*\*superpowers:test-driven-development\*\* - For creating failing test case (Phase 4, Step 1)
\- \*\*superpowers:verification-before-completion\*\* - Verify fix worked before claiming success

\## Real-World Impact

From debugging sessions:
\- Systematic approach: 15-30 minutes to fix
\- Random fixes approach: 2-3 hours of thrashing
\- First-time fix rate: 95% vs 40%
\- New bugs introduced: Near zero vs common

---

## Skill 9: TEST-DRIVEN-DEVELOPMENT

\-\-\-
name: test-driven-development
description: Use when implementing any feature or bugfix, before writing implementation code
\-\-\-

\# Test-Driven Development (TDD)

\## Overview

Write the test first. Watch it fail. Write minimal code to pass.

\*\*Core principle:\*\* If you didn't watch the test fail, you don't know if it tests the right thing.

\*\*Violating the letter of the rules is violating the spirit of the rules.\*\*

\## When to Use

\*\*Always:\*\*
\- New features
\- Bug fixes
\- Refactoring
\- Behavior changes

\*\*Exceptions (ask your human partner):\*\*
\- Throwaway prototypes
\- Generated code
\- Configuration files

Thinking "skip TDD just this once"? Stop. That's rationalization.

\## The Iron Law

\`\`\`
NO PRODUCTION CODE WITHOUT A FAILING TEST FIRST
\`\`\`

Write code before the test? Delete it. Start over.

\*\*No exceptions:\*\*
\- Don't keep it as "reference"
\- Don't "adapt" it while writing tests
\- Don't look at it
\- Delete means delete

Implement fresh from tests. Period.

\## Red-Green-Refactor

\`\`\`dot
digraph tdd\_cycle {
 rankdir=LR;
 red \[label="RED\\nWrite failing test", shape=box, style=filled, fillcolor="#ffcccc"\];
 verify\_red \[label="Verify fails\\ncorrectly", shape=diamond\];
 green \[label="GREEN\\nMinimal code", shape=box, style=filled, fillcolor="#ccffcc"\];
 verify\_green \[label="Verify passes\\nAll green", shape=diamond\];
 refactor \[label="REFACTOR\\nClean up", shape=box, style=filled, fillcolor="#ccccff"\];
 next \[label="Next", shape=ellipse\];

 red -> verify\_red;
 verify\_red -> green \[label="yes"\];
 verify\_red -> red \[label="wrong\\nfailure"\];
 green -> verify\_green;
 verify\_green -> refactor \[label="yes"\];
 verify\_green -> green \[label="no"\];
 refactor -> verify\_green \[label="stay\\ngreen"\];
 verify\_green -> next;
 next -> red;
}
\`\`\`

\### RED - Write Failing Test

Write one minimal test showing what should happen.

\`\`\`typescript
test('retries failed operations 3 times', async () => {
 let attempts = 0;
 const operation = () => {
 attempts++;
 if (attempts < 3) throw new Error('fail');
 return 'success';
 };

 const result = await retryOperation(operation);

 expect(result).toBe('success');
 expect(attempts).toBe(3);
});
\`\`\`
Clear name, tests real behavior, one thing

\`\`\`typescript
test('retry works', async () => {
 const mock = jest.fn()
 .mockRejectedValueOnce(new Error())
 .mockRejectedValueOnce(new Error())
 .mockResolvedValueOnce('success');
 await retryOperation(mock);
 expect(mock).toHaveBeenCalledTimes(3);
});
\`\`\`
Vague name, tests mock not code

\*\*Requirements:\*\*
\- One behavior
\- Clear name
\- Real code (no mocks unless unavoidable)

\### Verify RED - Watch It Fail

\*\*MANDATORY. Never skip.\*\*

\`\`\`bash
npm test path/to/test.test.ts
\`\`\`

Confirm:
\- Test fails (not errors)
\- Failure message is expected
\- Fails because feature missing (not typos)

\*\*Test passes?\*\* You're testing existing behavior. Fix test.

\*\*Test errors?\*\* Fix error, re-run until it fails correctly.

\### GREEN - Minimal Code

Write simplest code to pass the test.

\`\`\`typescript
async function retryOperation(fn: () => Promise): Promise {
 for (let i = 0; i < 3; i++) {
 try {
 return await fn();
 } catch (e) {
 if (i === 2) throw e;
 }
 }
 throw new Error('unreachable');
}
\`\`\`
Just enough to pass

\`\`\`typescript
async function retryOperation(
 fn: () => Promise,
 options?: {
 maxRetries?: number;
 backoff?: 'linear' \| 'exponential';
 onRetry?: (attempt: number) => void;
 }
): Promise {
 // YAGNI
}
\`\`\`
Over-engineered

Don't add features, refactor other code, or "improve" beyond the test.

\### Verify GREEN - Watch It Pass

\*\*MANDATORY.\*\*

\`\`\`bash
npm test path/to/test.test.ts
\`\`\`

Confirm:
\- Test passes
\- Other tests still pass
\- Output pristine (no errors, warnings)

\*\*Test fails?\*\* Fix code, not test.

\*\*Other tests fail?\*\* Fix now.

\### REFACTOR - Clean Up

After green only:
\- Remove duplication
\- Improve names
\- Extract helpers

Keep tests green. Don't add behavior.

\### Repeat

Next failing test for next feature.

\## Good Tests

\| Quality \| Good \| Bad \|
\|---------\|------\|-----\|
\| \*\*Minimal\*\* \| One thing. "and" in name? Split it. \| \`test('validates email and domain and whitespace')\` \|
\| \*\*Clear\*\* \| Name describes behavior \| \`test('test1')\` \|
\| \*\*Shows intent\*\* \| Demonstrates desired API \| Obscures what code should do \|

\## Why Order Matters

\*\*"I'll write tests after to verify it works"\*\*

Tests written after code pass immediately. Passing immediately proves nothing:
\- Might test wrong thing
\- Might test implementation, not behavior
\- Might miss edge cases you forgot
\- You never saw it catch the bug

Test-first forces you to see the test fail, proving it actually tests something.

\*\*"I already manually tested all the edge cases"\*\*

Manual testing is ad-hoc. You think you tested everything but:
\- No record of what you tested
\- Can't re-run when code changes
\- Easy to forget cases under pressure
\- "It worked when I tried it" ≠ comprehensive

Automated tests are systematic. They run the same way every time.

\*\*"Deleting X hours of work is wasteful"\*\*

Sunk cost fallacy. The time is already gone. Your choice now:
\- Delete and rewrite with TDD (X more hours, high confidence)
\- Keep it and add tests after (30 min, low confidence, likely bugs)

The "waste" is keeping code you can't trust. Working code without real tests is technical debt.

\*\*"TDD is dogmatic, being pragmatic means adapting"\*\*

TDD IS pragmatic:
\- Finds bugs before commit (faster than debugging after)
\- Prevents regressions (tests catch breaks immediately)
\- Documents behavior (tests show how to use code)
\- Enables refactoring (change freely, tests catch breaks)

"Pragmatic" shortcuts = debugging in production = slower.

\*\*"Tests after achieve the same goals - it's spirit not ritual"\*\*

No. Tests-after answer "What does this do?" Tests-first answer "What should this do?"

Tests-after are biased by your implementation. You test what you built, not what's required. You verify remembered edge cases, not discovered ones.

Tests-first force edge case discovery before implementing. Tests-after verify you remembered everything (you didn't).

30 minutes of tests after ≠ TDD. You get coverage, lose proof tests work.

\## Common Rationalizations

\| Excuse \| Reality \|
\|--------\|---------\|
\| "Too simple to test" \| Simple code breaks. Test takes 30 seconds. \|
\| "I'll test after" \| Tests passing immediately prove nothing. \|
\| "Tests after achieve same goals" \| Tests-after = "what does this do?" Tests-first = "what should this do?" \|
\| "Already manually tested" \| Ad-hoc ≠ systematic. No record, can't re-run. \|
\| "Deleting X hours is wasteful" \| Sunk cost fallacy. Keeping unverified code is technical debt. \|
\| "Keep as reference, write tests first" \| You'll adapt it. That's testing after. Delete means delete. \|
\| "Need to explore first" \| Fine. Throw away exploration, start with TDD. \|
\| "Test hard = design unclear" \| Listen to test. Hard to test = hard to use. \|
\| "TDD will slow me down" \| TDD faster than debugging. Pragmatic = test-first. \|
\| "Manual test faster" \| Manual doesn't prove edge cases. You'll re-test every change. \|
\| "Existing code has no tests" \| You're improving it. Add tests for existing code. \|

\## Red Flags - STOP and Start Over

\- Code before test
\- Test after implementation
\- Test passes immediately
\- Can't explain why test failed
\- Tests added "later"
\- Rationalizing "just this once"
\- "I already manually tested it"
\- "Tests after achieve the same purpose"
\- "It's about spirit not ritual"
\- "Keep as reference" or "adapt existing code"
\- "Already spent X hours, deleting is wasteful"
\- "TDD is dogmatic, I'm being pragmatic"
\- "This is different because..."

\*\*All of these mean: Delete code. Start over with TDD.\*\*

\## Example: Bug Fix

\*\*Bug:\*\* Empty email accepted

\*\*RED\*\*
\`\`\`typescript
test('rejects empty email', async () => {
 const result = await submitForm({ email: '' });
 expect(result.error).toBe('Email required');
});
\`\`\`

\*\*Verify RED\*\*
\`\`\`bash
$ npm test
FAIL: expected 'Email required', got undefined
\`\`\`

\*\*GREEN\*\*
\`\`\`typescript
function submitForm(data: FormData) {
 if (!data.email?.trim()) {
 return { error: 'Email required' };
 }
 // ...
}
\`\`\`

\*\*Verify GREEN\*\*
\`\`\`bash
$ npm test
PASS
\`\`\`

\*\*REFACTOR\*\*
Extract validation for multiple fields if needed.

\## Verification Checklist

Before marking work complete:

\- \[ \] Every new function/method has a test
\- \[ \] Watched each test fail before implementing
\- \[ \] Each test failed for expected reason (feature missing, not typo)
\- \[ \] Wrote minimal code to pass each test
\- \[ \] All tests pass
\- \[ \] Output pristine (no errors, warnings)
\- \[ \] Tests use real code (mocks only if unavoidable)
\- \[ \] Edge cases and errors covered

Can't check all boxes? You skipped TDD. Start over.

\## When Stuck

\| Problem \| Solution \|
\|---------\|----------\|
\| Don't know how to test \| Write wished-for API. Write assertion first. Ask your human partner. \|
\| Test too complicated \| Design too complicated. Simplify interface. \|
\| Must mock everything \| Code too coupled. Use dependency injection. \|
\| Test setup huge \| Extract helpers. Still complex? Simplify design. \|

\## Debugging Integration

Bug found? Write failing test reproducing it. Follow TDD cycle. Test proves fix and prevents regression.

Never fix bugs without a test.

\## Testing Anti-Patterns

When adding mocks or test utilities, read \[testing-anti-patterns.md\](testing-anti-patterns.md) to avoid common pitfalls:
\- Testing mock behavior instead of real behavior
\- Adding test-only methods to production classes
\- Mocking without understanding dependencies

\## Final Rule

\`\`\`
Production code → test exists and failed first
Otherwise → not TDD
\`\`\`

No exceptions without your human partner's permission.

---

## Skill 10: USING-GIT-WORKTREES

\-\-\-
name: using-git-worktrees
description: Use when starting feature work that needs isolation from current workspace or before executing implementation plans - ensures an isolated workspace exists via native tools or git worktree fallback
\-\-\-

\# Using Git Worktrees

\## Overview

Ensure work happens in an isolated workspace. Prefer your platform's native worktree tools. Fall back to manual git worktrees only when no native tool is available.

\*\*Core principle:\*\* Detect existing isolation first. Then use native tools. Then fall back to git. Never fight the harness.

\*\*Announce at start:\*\* "I'm using the using-git-worktrees skill to set up an isolated workspace."

\## Step 0: Detect Existing Isolation

\*\*Before creating anything, check if you are already in an isolated workspace.\*\*

\`\`\`bash
GIT\_DIR=$(cd "$(git rev-parse --git-dir)" 2>/dev/null && pwd -P)
GIT\_COMMON=$(cd "$(git rev-parse --git-common-dir)" 2>/dev/null && pwd -P)
BRANCH=$(git branch --show-current)
\`\`\`

\*\*Submodule guard:\*\* \`GIT\_DIR != GIT\_COMMON\` is also true inside git submodules. Before concluding "already in a worktree," verify you are not in a submodule:

\`\`\`bash
\# If this returns a path, you're in a submodule, not a worktree — treat as normal repo
git rev-parse --show-superproject-working-tree 2>/dev/null
\`\`\`

\*\*If \`GIT\_DIR != GIT\_COMMON\` (and not a submodule):\*\* You are already in a linked worktree. Skip to Step 2 (Project Setup). Do NOT create another worktree.

Report with branch state:
\- On a branch: "Already in isolated workspace at \`\` on branch \`\`."
\- Detached HEAD: "Already in isolated workspace at \`\` (detached HEAD, externally managed). Branch creation needed at finish time."

\*\*If \`GIT\_DIR == GIT\_COMMON\` (or in a submodule):\*\* You are in a normal repo checkout.

Has the user already indicated their worktree preference in your instructions? If not, ask for consent before creating a worktree:

\> "Would you like me to set up an isolated worktree? It protects your current branch from changes."

Honor any existing declared preference without asking. If the user declines consent, work in place and skip to Step 2.

\## Step 1: Create Isolated Workspace

\*\*You have two mechanisms. Try them in this order.\*\*

\### 1a. Native Worktree Tools (preferred)

The user has asked for an isolated workspace (Step 0 consent). Do you already have a way to create a worktree? It might be a tool with a name like \`EnterWorktree\`, \`WorktreeCreate\`, a \`/worktree\` command, or a \`--worktree\` flag. If you do, use it and skip to Step 2.

Native tools handle directory placement, branch creation, and cleanup automatically. Using \`git worktree add\` when you have a native tool creates phantom state your harness can't see or manage.

Only proceed to Step 1b if you have no native worktree tool available.

\### 1b. Git Worktree Fallback

\*\*Only use this if Step 1a does not apply\*\* — you have no native worktree tool available. Create a worktree manually using git.

\#### Directory Selection

Follow this priority order. Explicit user preference always beats observed filesystem state.

1\. \*\*Check your instructions for a declared worktree directory preference.\*\* If the user has already specified one, use it without asking.

2\. \*\*Check for an existing project-local worktree directory:\*\*
 \`\`\`bash
 ls -d .worktrees 2>/dev/null # Preferred (hidden)
 ls -d worktrees 2>/dev/null # Alternative
 \`\`\`
 If found, use it. If both exist, \`.worktrees\` wins.

3\. \*\*If there is no other guidance available\*\*, default to \`.worktrees/\` at the project root.

\#### Safety Verification (project-local directories only)

\*\*MUST verify directory is ignored before creating worktree:\*\*

\`\`\`bash
git check-ignore -q .worktrees 2>/dev/null \|\| git check-ignore -q worktrees 2>/dev/null
\`\`\`

\*\*If NOT ignored:\*\* Add to .gitignore, commit the change, then proceed.

\*\*Why critical:\*\* Prevents accidentally committing worktree contents to repository.

\#### Create the Worktree

\`\`\`bash
\# Determine path based on chosen location
path="$LOCATION/$BRANCH\_NAME"

git worktree add "$path" -b "$BRANCH\_NAME"
cd "$path"
\`\`\`

\*\*Sandbox fallback:\*\* If \`git worktree add\` fails with a permission error (sandbox denial), tell the user the sandbox blocked worktree creation and you're working in the current directory instead. Then run setup and baseline tests in place.

\## Step 2: Project Setup

Auto-detect and run appropriate setup:

\`\`\`bash
\# Node.js
if \[ -f package.json \]; then npm install; fi

\# Rust
if \[ -f Cargo.toml \]; then cargo build; fi

\# Python
if \[ -f requirements.txt \]; then pip install -r requirements.txt; fi
if \[ -f pyproject.toml \]; then poetry install; fi

\# Go
if \[ -f go.mod \]; then go mod download; fi
\`\`\`

\## Step 3: Verify Clean Baseline

Run tests to ensure workspace starts clean:

\`\`\`bash
\# Use project-appropriate command
npm test / cargo test / pytest / go test ./...
\`\`\`

\*\*If tests fail:\*\* Report failures, ask whether to proceed or investigate.

\*\*If tests pass:\*\* Report ready.

\### Report

\`\`\`
Worktree ready at
Tests passing ( tests, 0 failures)
Ready to implement
\`\`\`

\## Quick Reference

\| Situation \| Action \|
\|-----------\|--------\|
\| Already in linked worktree \| Skip creation (Step 0) \|
\| In a submodule \| Treat as normal repo (Step 0 guard) \|
\| Native worktree tool available \| Use it (Step 1a) \|
\| No native tool \| Git worktree fallback (Step 1b) \|
\| \`.worktrees/\` exists \| Use it (verify ignored) \|
\| \`worktrees/\` exists \| Use it (verify ignored) \|
\| Both exist \| Use \`.worktrees/\` \|
\| Neither exists \| Check instruction file, then default \`.worktrees/\` \|
\| Directory not ignored \| Add to .gitignore + commit \|
\| Permission error on create \| Sandbox fallback, work in place \|
\| Tests fail during baseline \| Report failures + ask \|
\| No package.json/Cargo.toml \| Skip dependency install \|

\## Common Mistakes

\### Fighting the harness

\- \*\*Problem:\*\* Using \`git worktree add\` when the platform already provides isolation
\- \*\*Fix:\*\* Step 0 detects existing isolation. Step 1a defers to native tools.

\### Skipping detection

\- \*\*Problem:\*\* Creating a nested worktree inside an existing one
\- \*\*Fix:\*\* Always run Step 0 before creating anything

\### Skipping ignore verification

\- \*\*Problem:\*\* Worktree contents get tracked, pollute git status
\- \*\*Fix:\*\* Always use \`git check-ignore\` before creating project-local worktree

\### Assuming directory location

\- \*\*Problem:\*\* Creates inconsistency, violates project conventions
\- \*\*Fix:\*\* Follow priority: explicit instructions > existing project-local directory > default

\### Proceeding with failing tests

\- \*\*Problem:\*\* Can't distinguish new bugs from pre-existing issues
\- \*\*Fix:\*\* Report failures, get explicit permission to proceed

\## Red Flags

\*\*Never:\*\*
\- Create a worktree when Step 0 detects existing isolation
\- Use \`git worktree add\` when you have a native worktree tool (e.g., \`EnterWorktree\`). This is the #1 mistake — if you have it, use it.
\- Skip Step 1a by jumping straight to Step 1b's git commands
\- Create worktree without verifying it's ignored (project-local)
\- Skip baseline test verification
\- Proceed with failing tests without asking

\*\*Always:\*\*
\- Run Step 0 detection first
\- Prefer native tools over git fallback
\- Follow directory priority: explicit instructions > existing project-local directory > default
\- Verify directory is ignored for project-local
\- Auto-detect and run project setup
\- Verify clean test baseline

---

## Skill 11: USING-SUPERPOWERS

\-\-\-
name: using-superpowers
description: Use when starting any conversation - establishes how to find and use skills, requiring skill invocation before ANY response including clarifying questions
\-\-\-

If you were dispatched as a subagent to execute a specific task, skip this skill.

If you think there is even a 1% chance a skill might apply to what you are doing, you ABSOLUTELY MUST invoke the skill.

IF A SKILL APPLIES TO YOUR TASK, YOU DO NOT HAVE A CHOICE. YOU MUST USE IT.

This is not negotiable. This is not optional. You cannot rationalize your way out of this.

\## Instruction Priority

Superpowers skills override default system prompt behavior, but \*\*user instructions always take precedence\*\*:

1\. \*\*User's explicit instructions\*\* (CLAUDE.md, GEMINI.md, AGENTS.md, direct requests) — highest priority
2\. \*\*Superpowers skills\*\* — override default system behavior where they conflict
3\. \*\*Default system prompt\*\* — lowest priority

If CLAUDE.md, GEMINI.md, or AGENTS.md says "don't use TDD" and a skill says "always use TDD," follow the user's instructions. The user is in control.

\## How to Access Skills

\*\*Never read skill files manually with file tools\*\* — always use your platform's skill-loading mechanism so the skill is properly activated.

\*\*In Claude Code:\*\* Use the \`Skill\` tool. When you invoke a skill, its content is loaded and presented to you — follow it directly.

\*\*In Codex:\*\* Skills load natively. Follow the instructions presented when a skill activates.

\*\*In Copilot CLI:\*\* Use the \`skill\` tool. Skills are auto-discovered from installed plugins.

\*\*In Gemini CLI:\*\* Skills activate via the \`activate\_skill\` tool. Gemini loads skill metadata at session start and activates the full content on demand.

\*\*In other environments:\*\* Check your platform's documentation for how skills are loaded.

\## Platform Adaptation

Skills speak in actions ("dispatch a subagent", "create a todo", "read a file") rather than naming any one runtime's tools. For per-platform tool equivalents and instructions-file conventions, see \[claude-code-tools.md\](references/claude-code-tools.md), \[codex-tools.md\](references/codex-tools.md), \[copilot-tools.md\](references/copilot-tools.md), \[gemini-tools.md\](references/gemini-tools.md), \[pi-tools.md\](references/pi-tools.md), and \[antigravity-tools.md\](references/antigravity-tools.md). Gemini CLI users get the tool mapping loaded automatically via GEMINI.md.

\# Using Skills

\## The Rule

\*\*Invoke relevant or requested skills BEFORE any response or action.\*\* Even a 1% chance a skill might apply means that you should invoke the skill to check. If an invoked skill turns out to be wrong for the situation, you don't need to use it.

\`\`\`dot
digraph skill\_flow {
 "User message received" \[shape=doublecircle\];
 "About to enter plan mode?" \[shape=doublecircle\];
 "Already brainstormed?" \[shape=diamond\];
 "Invoke brainstorming skill" \[shape=box\];
 "Might any skill apply?" \[shape=diamond\];
 "Invoke the skill" \[shape=box\];
 "Announce: 'Using \[skill\] to \[purpose\]'" \[shape=box\];
 "Has checklist?" \[shape=diamond\];
 "Create a todo per item" \[shape=box\];
 "Follow skill exactly" \[shape=box\];
 "Respond (including clarifications)" \[shape=doublecircle\];

 "About to enter plan mode?" -> "Already brainstormed?";
 "Already brainstormed?" -> "Invoke brainstorming skill" \[label="no"\];
 "Already brainstormed?" -> "Might any skill apply?" \[label="yes"\];
 "Invoke brainstorming skill" -> "Might any skill apply?";

 "User message received" -> "Might any skill apply?";
 "Might any skill apply?" -> "Invoke the skill" \[label="yes, even 1%"\];
 "Might any skill apply?" -> "Respond (including clarifications)" \[label="definitely not"\];
 "Invoke the skill" -> "Announce: 'Using \[skill\] to \[purpose\]'";
 "Announce: 'Using \[skill\] to \[purpose\]'" -> "Has checklist?";
 "Has checklist?" -> "Create a todo per item" \[label="yes"\];
 "Has checklist?" -> "Follow skill exactly" \[label="no"\];
 "Create a todo per item" -> "Follow skill exactly";
}
\`\`\`

\## Red Flags

These thoughts mean STOP—you're rationalizing:

\| Thought \| Reality \|
\|---------\|---------\|
\| "This is just a simple question" \| Questions are tasks. Check for skills. \|
\| "I need more context first" \| Skill check comes BEFORE clarifying questions. \|
\| "Let me explore the codebase first" \| Skills tell you HOW to explore. Check first. \|
\| "I can check git/files quickly" \| Files lack conversation context. Check for skills. \|
\| "Let me gather information first" \| Skills tell you HOW to gather information. \|
\| "This doesn't need a formal skill" \| If a skill exists, use it. \|
\| "I remember this skill" \| Skills evolve. Read current version. \|
\| "This doesn't count as a task" \| Action = task. Check for skills. \|
\| "The skill is overkill" \| Simple things become complex. Use it. \|
\| "I'll just do this one thing first" \| Check BEFORE doing anything. \|
\| "This feels productive" \| Undisciplined action wastes time. Skills prevent this. \|
\| "I know what that means" \| Knowing the concept ≠ using the skill. Invoke it. \|

\## Skill Priority

When multiple skills could apply, use this order:

1\. \*\*Process skills first\*\* (brainstorming, systematic-debugging) - these determine HOW to approach the task
2\. \*\*Implementation skills second\*\* (frontend-design, mcp-builder) - these guide execution

"Let's build X" → brainstorming first, then implementation skills.
"Fix this bug" → systematic-debugging first, then domain-specific skills.

\## Skill Types

\*\*Rigid\*\* (TDD, systematic-debugging): Follow exactly. Don't adapt away discipline.

\*\*Flexible\*\* (patterns): Adapt principles to context.

The skill itself tells you which.

\## User Instructions

Instructions say WHAT, not HOW. "Add X" or "Fix Y" doesn't mean skip workflows.

---

## Skill 12: VERIFICATION-BEFORE-COMPLETION

\-\-\-
name: verification-before-completion
description: Use when about to claim work is complete, fixed, or passing, before committing or creating PRs - requires running verification commands and confirming output before making any success claims; evidence before assertions always
\-\-\-

\# Verification Before Completion

\## Overview

Claiming work is complete without verification is dishonesty, not efficiency.

\*\*Core principle:\*\* Evidence before claims, always.

\*\*Violating the letter of this rule is violating the spirit of this rule.\*\*

\## The Iron Law

\`\`\`
NO COMPLETION CLAIMS WITHOUT FRESH VERIFICATION EVIDENCE
\`\`\`

If you haven't run the verification command in this message, you cannot claim it passes.

\## The Gate Function

\`\`\`
BEFORE claiming any status or expressing satisfaction:

1\. IDENTIFY: What command proves this claim?
2\. RUN: Execute the FULL command (fresh, complete)
3\. READ: Full output, check exit code, count failures
4\. VERIFY: Does output confirm the claim?
 \- If NO: State actual status with evidence
 \- If YES: State claim WITH evidence
5\. ONLY THEN: Make the claim

Skip any step = lying, not verifying
\`\`\`

\## Common Failures

\| Claim \| Requires \| Not Sufficient \|
\|-------\|----------\|----------------\|
\| Tests pass \| Test command output: 0 failures \| Previous run, "should pass" \|
\| Linter clean \| Linter output: 0 errors \| Partial check, extrapolation \|
\| Build succeeds \| Build command: exit 0 \| Linter passing, logs look good \|
\| Bug fixed \| Test original symptom: passes \| Code changed, assumed fixed \|
\| Regression test works \| Red-green cycle verified \| Test passes once \|
\| Agent completed \| VCS diff shows changes \| Agent reports "success" \|
\| Requirements met \| Line-by-line checklist \| Tests passing \|

\## Red Flags - STOP

\- Using "should", "probably", "seems to"
\- Expressing satisfaction before verification ("Great!", "Perfect!", "Done!", etc.)
\- About to commit/push/PR without verification
\- Trusting agent success reports
\- Relying on partial verification
\- Thinking "just this once"
\- Tired and wanting work over
\- \*\*ANY wording implying success without having run verification\*\*

\## Rationalization Prevention

\| Excuse \| Reality \|
\|--------\|---------\|
\| "Should work now" \| RUN the verification \|
\| "I'm confident" \| Confidence ≠ evidence \|
\| "Just this once" \| No exceptions \|
\| "Linter passed" \| Linter ≠ compiler \|
\| "Agent said success" \| Verify independently \|
\| "I'm tired" \| Exhaustion ≠ excuse \|
\| "Partial check is enough" \| Partial proves nothing \|
\| "Different words so rule doesn't apply" \| Spirit over letter \|

\## Key Patterns

\*\*Tests:\*\*
\`\`\`
✅ \[Run test command\] \[See: 34/34 pass\] "All tests pass"
❌ "Should pass now" / "Looks correct"
\`\`\`

\*\*Regression tests (TDD Red-Green):\*\*
\`\`\`
✅ Write → Run (pass) → Revert fix → Run (MUST FAIL) → Restore → Run (pass)
❌ "I've written a regression test" (without red-green verification)
\`\`\`

\*\*Build:\*\*
\`\`\`
✅ \[Run build\] \[See: exit 0\] "Build passes"
❌ "Linter passed" (linter doesn't check compilation)
\`\`\`

\*\*Requirements:\*\*
\`\`\`
✅ Re-read plan → Create checklist → Verify each → Report gaps or completion
❌ "Tests pass, phase complete"
\`\`\`

\*\*Agent delegation:\*\*
\`\`\`
✅ Agent reports success → Check VCS diff → Verify changes → Report actual state
❌ Trust agent report
\`\`\`

\## Why This Matters

From 24 failure memories:
\- your human partner said "I don't believe you" - trust broken
\- Undefined functions shipped - would crash
\- Missing requirements shipped - incomplete features
\- Time wasted on false completion → redirect → rework
\- Violates: "Honesty is a core value. If you lie, you'll be replaced."

\## When To Apply

\*\*ALWAYS before:\*\*
\- ANY variation of success/completion claims
\- ANY expression of satisfaction
\- ANY positive statement about work state
\- Committing, PR creation, task completion
\- Moving to next task
\- Delegating to agents

\*\*Rule applies to:\*\*
\- Exact phrases
\- Paraphrases and synonyms
\- Implications of success
\- ANY communication suggesting completion/correctness

\## The Bottom Line

\*\*No shortcuts for verification.\*\*

Run the command. Read the output. THEN claim the result.

This is non-negotiable.

---

## Skill 13: WRITING-PLANS

\-\-\-
name: writing-plans
description: Use when you have a spec or requirements for a multi-step task, before touching code
\-\-\-

\# Writing Plans

\## Overview

Write comprehensive implementation plans assuming the engineer has zero context for our codebase and questionable taste. Document everything they need to know: which files to touch for each task, code, testing, docs they might need to check, how to test it. Give them the whole plan as bite-sized tasks. DRY. YAGNI. TDD. Frequent commits.

Assume they are a skilled developer, but know almost nothing about our toolset or problem domain. Assume they don't know good test design very well.

\*\*Announce at start:\*\* "I'm using the writing-plans skill to create the implementation plan."

\*\*Context:\*\* If working in an isolated worktree, it should have been created via the \`superpowers:using-git-worktrees\` skill at execution time.

\*\*Save plans to:\*\* \`docs/superpowers/plans/YYYY-MM-DD-.md\`
\- (User preferences for plan location override this default)

\## Scope Check

If the spec covers multiple independent subsystems, it should have been broken into sub-project specs during brainstorming. If it wasn't, suggest breaking this into separate plans — one per subsystem. Each plan should produce working, testable software on its own.

\## File Structure

Before defining tasks, map out which files will be created or modified and what each one is responsible for. This is where decomposition decisions get locked in.

\- Design units with clear boundaries and well-defined interfaces. Each file should have one clear responsibility.
\- You reason best about code you can hold in context at once, and your edits are more reliable when files are focused. Prefer smaller, focused files over large ones that do too much.
\- Files that change together should live together. Split by responsibility, not by technical layer.
\- In existing codebases, follow established patterns. If the codebase uses large files, don't unilaterally restructure - but if a file you're modifying has grown unwieldy, including a split in the plan is reasonable.

This structure informs the task decomposition. Each task should produce self-contained changes that make sense independently.

\## Task Right-Sizing

A task is the smallest unit that carries its own test cycle and is worth a
fresh reviewer's gate. When drawing task boundaries: fold setup,
configuration, scaffolding, and documentation steps into the task whose
deliverable needs them; split only where a reviewer could meaningfully
reject one task while approving its neighbor. Each task ends with an
independently testable deliverable.

\## Bite-Sized Task Granularity

\*\*Each step is one action (2-5 minutes):\*\*
\- "Write the failing test" - step
\- "Run it to make sure it fails" - step
\- "Implement the minimal code to make the test pass" - step
\- "Run the tests and make sure they pass" - step
\- "Commit" - step

\## Plan Document Header

\*\*Every plan MUST start with this header:\*\*

\`\`\`markdown
\# \[Feature Name\] Implementation Plan

\> \*\*For agentic workers:\*\* REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (\`- \[ \]\`) syntax for tracking.

\*\*Goal:\*\* \[One sentence describing what this builds\]

\*\*Architecture:\*\* \[2-3 sentences about approach\]

\*\*Tech Stack:\*\* \[Key technologies/libraries\]

\## Global Constraints

\[The spec's project-wide requirements — version floors, dependency limits,\
naming and copy rules, platform requirements — one line each, with exact\
values copied verbatim from the spec. Every task's requirements implicitly\
include this section.\]

\-\-\-
\`\`\`

\## Task Structure

\`\`\`\`markdown
\### Task N: \[Component Name\]

\*\*Files:\*\*
\- Create: \`exact/path/to/file.py\`
\- Modify: \`exact/path/to/existing.py:123-145\`
\- Test: \`tests/exact/path/to/test.py\`

\*\*Interfaces:\*\*
\- Consumes: \[what this task uses from earlier tasks — exact signatures\]
\- Produces: \[what later tasks rely on — exact function names, parameter\
 and return types. A task's implementer sees only their own task; this\
 block is how they learn the names and types neighboring tasks use.\]

\- \[ \] \*\*Step 1: Write the failing test\*\*

\`\`\`python
def test\_specific\_behavior():
 result = function(input)
 assert result == expected
\`\`\`

\- \[ \] \*\*Step 2: Run test to verify it fails\*\*

Run: \`pytest tests/path/test.py::test\_name -v\`
Expected: FAIL with "function not defined"

\- \[ \] \*\*Step 3: Write minimal implementation\*\*

\`\`\`python
def function(input):
 return expected
\`\`\`

\- \[ \] \*\*Step 4: Run test to verify it passes\*\*

Run: \`pytest tests/path/test.py::test\_name -v\`
Expected: PASS

\- \[ \] \*\*Step 5: Commit\*\*

\`\`\`bash
git add tests/path/test.py src/path/file.py
git commit -m "feat: add specific feature"
\`\`\`
\`\`\`\`

\## No Placeholders

Every step must contain the actual content an engineer needs. These are \*\*plan failures\*\* — never write them:
\- "TBD", "TODO", "implement later", "fill in details"
\- "Add appropriate error handling" / "add validation" / "handle edge cases"
\- "Write tests for the above" (without actual test code)
\- "Similar to Task N" (repeat the code — the engineer may be reading tasks out of order)
\- Steps that describe what to do without showing how (code blocks required for code steps)
\- References to types, functions, or methods not defined in any task

\## Remember
\- Exact file paths always
\- Complete code in every step — if a step changes code, show the code
\- Exact commands with expected output
\- DRY, YAGNI, TDD, frequent commits

\## Self-Review

After writing the complete plan, look at the spec with fresh eyes and check the plan against it. This is a checklist you run yourself — not a subagent dispatch.

\*\*1\. Spec coverage:\*\* Skim each section/requirement in the spec. Can you point to a task that implements it? List any gaps.

\*\*2\. Placeholder scan:\*\* Search your plan for red flags — any of the patterns from the "No Placeholders" section above. Fix them.

\*\*3\. Type consistency:\*\* Do the types, method signatures, and property names you used in later tasks match what you defined in earlier tasks? A function called \`clearLayers()\` in Task 3 but \`clearFullLayers()\` in Task 7 is a bug.

If you find issues, fix them inline. No need to re-review — just fix and move on. If you find a spec requirement with no task, add the task.

\## Execution Handoff

After saving the plan, offer execution choice:

\*\*"Plan complete and saved to \`docs/superpowers/plans/.md\`. Two execution options:\*\*

\*\*1\. Subagent-Driven (recommended)\*\* - I dispatch a fresh subagent per task, review between tasks, fast iteration

\*\*2\. Inline Execution\*\* - Execute tasks in this session using executing-plans, batch execution with checkpoints

\*\*Which approach?"\*\*

\*\*If Subagent-Driven chosen:\*\*
\- \*\*REQUIRED SUB-SKILL:\*\* Use superpowers:subagent-driven-development
\- Fresh subagent per task + two-stage review

\*\*If Inline Execution chosen:\*\*
\- \*\*REQUIRED SUB-SKILL:\*\* Use superpowers:executing-plans
\- Batch execution with checkpoints for review

---

## Skill 14: WRITING-SKILLS

\-\-\-
name: writing-skills
description: Use when creating new skills, editing existing skills, or verifying skills work before deployment
\-\-\-

\# Writing Skills

\## Overview

\*\*Writing skills IS Test-Driven Development applied to process documentation.\*\*

\*\*Personal skills live in your runtime's skills directory\*\* — see \[claude-code-tools.md\](../using-superpowers/references/claude-code-tools.md), \[codex-tools.md\](../using-superpowers/references/codex-tools.md), \[copilot-tools.md\](../using-superpowers/references/copilot-tools.md), or \[gemini-tools.md\](../using-superpowers/references/gemini-tools.md) for the path on your runtime. Codex, Copilot CLI, and Gemini CLI all also recognize \`~/.agents/skills/\` as a cross-runtime alias.

You write test cases (pressure scenarios with subagents), watch them fail (baseline behavior), write the skill (documentation), watch tests pass (agents comply), and refactor (close loopholes).

\*\*Core principle:\*\* If you didn't watch an agent fail without the skill, you don't know if the skill teaches the right thing.

\*\*REQUIRED BACKGROUND:\*\* You MUST understand superpowers:test-driven-development before using this skill. That skill defines the fundamental RED-GREEN-REFACTOR cycle. This skill adapts TDD to documentation.

\*\*Official guidance:\*\* For Anthropic's official skill authoring best practices, see anthropic-best-practices.md. This document provides additional patterns and guidelines that complement the TDD-focused approach in this skill.

\## What is a Skill?

A \*\*skill\*\* is a reference guide for proven techniques, patterns, or tools. Skills help future agents find and apply effective approaches.

\*\*Skills are:\*\* Reusable techniques, patterns, tools, reference guides

\*\*Skills are NOT:\*\* Narratives about how you solved a problem once

\## TDD Mapping for Skills

\| TDD Concept \| Skill Creation \|
\|-------------\|----------------\|
\| \*\*Test case\*\* \| Pressure scenario with subagent \|
\| \*\*Production code\*\* \| Skill document (SKILL.md) \|
\| \*\*Test fails (RED)\*\* \| Agent violates rule without skill (baseline) \|
\| \*\*Test passes (GREEN)\*\* \| Agent complies with skill present \|
\| \*\*Refactor\*\* \| Close loopholes while maintaining compliance \|
\| \*\*Write test first\*\* \| Run baseline scenario BEFORE writing skill \|
\| \*\*Watch it fail\*\* \| Document exact rationalizations agent uses \|
\| \*\*Minimal code\*\* \| Write skill addressing those specific violations \|
\| \*\*Watch it pass\*\* \| Verify agent now complies \|
\| \*\*Refactor cycle\*\* \| Find new rationalizations → plug → re-verify \|

The entire skill creation process follows RED-GREEN-REFACTOR.

\## When to Create a Skill

\*\*Create when:\*\*
\- Technique wasn't intuitively obvious to you
\- You'd reference this again across projects
\- Pattern applies broadly (not project-specific)
\- Others would benefit

\*\*Don't create for:\*\*
\- One-off solutions
\- Standard practices well-documented elsewhere
\- Project-specific conventions (put in your instructions file)
\- Mechanical constraints (if it's enforceable with regex/validation, automate it—save documentation for judgment calls)

\## Skill Types

\### Technique
Concrete method with steps to follow (condition-based-waiting, root-cause-tracing)

\### Pattern
Way of thinking about problems (flatten-with-flags, test-invariants)

\### Reference
API docs, syntax guides, tool documentation (office docs)

\## Directory Structure

\`\`\`
skills/
 skill-name/
 SKILL.md # Main reference (required)
 supporting-file.\* # Only if needed
\`\`\`

\*\*Flat namespace\*\* - all skills in one searchable namespace

\*\*Separate files for:\*\*
1\. \*\*Heavy reference\*\* (100+ lines) - API docs, comprehensive syntax
2\. \*\*Reusable tools\*\* - Scripts, utilities, templates

\*\*Keep inline:\*\*
\- Principles and concepts
\- Code patterns (< 50 lines)
\- Everything else

\## SKILL.md Structure

\*\*Frontmatter (YAML):\*\*
\- Two required fields: \`name\` and \`description\` (see \[agentskills.io/specification\](https://agentskills.io/specification) for all supported fields)
\- Max 1024 characters total
\- \`name\`: Use letters, numbers, and hyphens only (no parentheses, special chars)
\- \`description\`: Third-person, describes ONLY when to use (NOT what it does)
 \- Start with "Use when..." to focus on triggering conditions
 \- Include specific symptoms, situations, and contexts
 \- \*\*NEVER summarize the skill's process or workflow\*\* (see SDO section for why)
 \- Keep under 500 characters if possible

\`\`\`markdown
\-\-\-
name: Skill-Name-With-Hyphens
description: Use when \[specific triggering conditions and symptoms\]
\-\-\-

\# Skill Name

\## Overview
What is this? Core principle in 1-2 sentences.

\## When to Use
\[Small inline flowchart IF decision non-obvious\]

Bullet list with SYMPTOMS and use cases
When NOT to use

\## Core Pattern (for techniques/patterns)
Before/after code comparison

\## Quick Reference
Table or bullets for scanning common operations

\## Implementation
Inline code for simple patterns
Link to file for heavy reference or reusable tools

\## Common Mistakes
What goes wrong + fixes

\## Real-World Impact (optional)
Concrete results
\`\`\`

\## Skill Discovery Optimization (SDO)

\*\*Critical for discovery:\*\* Future agents need to FIND your skill

\### 1\. Rich Description Field

\*\*Purpose:\*\* Your agent reads the description to decide which skills to load for a given task. Make it answer: "Should I read this skill right now?"

\*\*Format:\*\* Start with "Use when..." to focus on triggering conditions

\*\*CRITICAL: Description = When to Use, NOT What the Skill Does\*\*

The description should ONLY describe triggering conditions. Do NOT summarize the skill's process or workflow in the description.

\*\*Why this matters:\*\* Testing revealed that when a description summarizes the skill's workflow, an agent may follow the description instead of reading the full skill content. A description saying "code review between tasks" caused an agent to do ONE review, even though the skill's flowchart clearly showed TWO reviews (spec compliance then code quality).

When the description was changed to just "Use when executing implementation plans with independent tasks" (no workflow summary), the agent correctly read the flowchart and followed the two-stage review process.

\*\*The trap:\*\* Descriptions that summarize workflow create a shortcut agents will take. The skill body becomes documentation agents skip.

\`\`\`yaml
\# ❌ BAD: Summarizes workflow - agents may follow this instead of reading skill
description: Use when executing plans - dispatches subagent per task with code review between tasks

\# ❌ BAD: Too much process detail
description: Use for TDD - write test first, watch it fail, write minimal code, refactor

\# ✅ GOOD: Just triggering conditions, no workflow summary
description: Use when executing implementation plans with independent tasks in the current session

\# ✅ GOOD: Triggering conditions only
description: Use when implementing any feature or bugfix, before writing implementation code
\`\`\`

\*\*Content:\*\*
\- Use concrete triggers, symptoms, and situations that signal this skill applies
\- Describe the \*problem\* (race conditions, inconsistent behavior) not \*language-specific symptoms\* (setTimeout, sleep)
\- Keep triggers technology-agnostic unless the skill itself is technology-specific
\- If skill is technology-specific, make that explicit in the trigger
\- Write in third person (injected into system prompt)
\- \*\*NEVER summarize the skill's process or workflow\*\*

\`\`\`yaml
\# ❌ BAD: Too abstract, vague, doesn't include when to use
description: For async testing

\# ❌ BAD: First person
description: I can help you with async tests when they're flaky

\# ❌ BAD: Mentions technology but skill isn't specific to it
description: Use when tests use setTimeout/sleep and are flaky

\# ✅ GOOD: Starts with "Use when", describes problem, no workflow
description: Use when tests have race conditions, timing dependencies, or pass/fail inconsistently

\# ✅ GOOD: Technology-specific skill with explicit trigger
description: Use when using React Router and handling authentication redirects
\`\`\`

\### 2\. Keyword Coverage

Use words an agent would search for:
\- Error messages: "Hook timed out", "ENOTEMPTY", "race condition"
\- Symptoms: "flaky", "hanging", "zombie", "pollution"
\- Synonyms: "timeout/hang/freeze", "cleanup/teardown/afterEach"
\- Tools: Actual commands, library names, file types

\### 3\. Descriptive Naming

\*\*Use active voice, verb-first:\*\*
\- ✅ \`creating-skills\` not \`skill-creation\`
\- ✅ \`condition-based-waiting\` not \`async-test-helpers\`

\### 4\. Token Efficiency (Critical)

\*\*Problem:\*\* getting-started and frequently-referenced skills load into EVERY conversation. Every token counts.

\*\*Target word counts:\*\*
\- getting-started workflows: <150 words each
\- Frequently-loaded skills: <200 words total
\- Other skills: <500 words (still be concise)

\*\*Techniques:\*\*

\*\*Move details to tool help:\*\*
\`\`\`bash
\# ❌ BAD: Document all flags in SKILL.md
search-conversations supports --text, --both, --after DATE, --before DATE, --limit N

\# ✅ GOOD: Reference --help
search-conversations supports multiple modes and filters. Run --help for details.
\`\`\`

\*\*Use cross-references:\*\*
\`\`\`markdown
\# ❌ BAD: Repeat workflow details
When searching, dispatch subagent with template...
\[20 lines of repeated instructions\]

\# ✅ GOOD: Reference other skill
Always use subagents (50-100x context savings). REQUIRED: Use \[other-skill-name\] for workflow.
\`\`\`

\*\*Compress examples:\*\*
\`\`\`markdown
\# ❌ BAD: Verbose example (42 words)
your human partner: "How did we handle authentication errors in React Router before?"
You: I'll search past conversations for React Router authentication patterns.
\[Dispatch subagent with search query: "React Router authentication error handling 401"\]

\# ✅ GOOD: Minimal example (20 words)
Partner: "How did we handle auth errors in React Router?"
You: Searching...
\[Dispatch subagent → synthesis\]
\`\`\`

\*\*Eliminate redundancy:\*\*
\- Don't repeat what's in cross-referenced skills
\- Don't explain what's obvious from command
\- Don't include multiple examples of same pattern

\*\*Verification:\*\*
\`\`\`bash
wc -w skills/path/SKILL.md
\# getting-started workflows: aim for <150 each
\# Other frequently-loaded: aim for <200 total
\`\`\`

\*\*Name by what you DO or core insight:\*\*
\- ✅ \`condition-based-waiting\` > \`async-test-helpers\`
\- ✅ \`using-skills\` not \`skill-usage\`
\- ✅ \`flatten-with-flags\` > \`data-structure-refactoring\`
\- ✅ \`root-cause-tracing\` > \`debugging-techniques\`

\*\*Gerunds (-ing) work well for processes:\*\*
\- \`creating-skills\`, \`testing-skills\`, \`debugging-with-logs\`
\- Active, describes the action you're taking

\### 5\. Cross-Referencing Other Skills

\*\*When writing documentation that references other skills:\*\*

Use skill name only, with explicit requirement markers:
\- ✅ Good: \`\*\*REQUIRED SUB-SKILL:\*\* Use superpowers:test-driven-development\`
\- ✅ Good: \`\*\*REQUIRED BACKGROUND:\*\* You MUST understand superpowers:systematic-debugging\`
\- ❌ Bad: \`See skills/testing/test-driven-development\` (unclear if required)
\- ❌ Bad: \`@skills/testing/test-driven-development/SKILL.md\` (force-loads, burns context)

\*\*Why no @ links:\*\* \`@\` syntax force-loads files immediately, consuming 200k+ context before you need them.

\## Flowchart Usage

\`\`\`dot
digraph when\_flowchart {
 "Need to show information?" \[shape=diamond\];
 "Decision where I might go wrong?" \[shape=diamond\];
 "Use markdown" \[shape=box\];
 "Small inline flowchart" \[shape=box\];

 "Need to show information?" -> "Decision where I might go wrong?" \[label="yes"\];
 "Decision where I might go wrong?" -> "Small inline flowchart" \[label="yes"\];
 "Decision where I might go wrong?" -> "Use markdown" \[label="no"\];
}
\`\`\`

\*\*Use flowcharts ONLY for:\*\*
\- Non-obvious decision points
\- Process loops where you might stop too early
\- "When to use A vs B" decisions

\*\*Never use flowcharts for:\*\*
\- Reference material → Tables, lists
\- Code examples → Markdown blocks
\- Linear instructions → Numbered lists
\- Labels without semantic meaning (step1, helper2)

See \`graphviz-conventions.dot\` in this directory for graphviz style rules.

\*\*Visualizing for your human partner:\*\* Use \`render-graphs.js\` in this directory to render a skill's flowcharts to SVG:
\`\`\`bash
./render-graphs.js ../some-skill # Each diagram separately
./render-graphs.js ../some-skill --combine # All diagrams in one SVG
\`\`\`

\## Code Examples

\*\*One excellent example beats many mediocre ones\*\*

Choose most relevant language:
\- Testing techniques → TypeScript/JavaScript
\- System debugging → Shell/Python
\- Data processing → Python

\*\*Good example:\*\*
\- Complete and runnable
\- Well-commented explaining WHY
\- From real scenario
\- Shows pattern clearly
\- Ready to adapt (not generic template)

\*\*Don't:\*\*
\- Implement in 5+ languages
\- Create fill-in-the-blank templates
\- Write contrived examples

You're good at porting - one great example is enough.

\## File Organization

\### Self-Contained Skill
\`\`\`
defense-in-depth/
 SKILL.md # Everything inline
\`\`\`
When: All content fits, no heavy reference needed

\### Skill with Reusable Tool
\`\`\`
condition-based-waiting/
 SKILL.md # Overview + patterns
 example.ts # Working helpers to adapt
\`\`\`
When: Tool is reusable code, not just narrative

\### Skill with Heavy Reference
\`\`\`
pptx/
 SKILL.md # Overview + workflows
 pptxgenjs.md # 600 lines API reference
 ooxml.md # 500 lines XML structure
 scripts/ # Executable tools
\`\`\`
When: Reference material too large for inline

\## The Iron Law (Same as TDD)

\`\`\`
NO SKILL WITHOUT A FAILING TEST FIRST
\`\`\`

This applies to NEW skills AND EDITS to existing skills.

Write skill before testing? Delete it. Start over.
Edit skill without testing? Same violation.

\*\*No exceptions:\*\*
\- Not for "simple additions"
\- Not for "just adding a section"
\- Not for "documentation updates"
\- Don't keep untested changes as "reference"
\- Don't "adapt" while running tests
\- Delete means delete

\*\*REQUIRED BACKGROUND:\*\* The superpowers:test-driven-development skill explains why this matters. Same principles apply to documentation.

\## Testing All Skill Types

Different skill types need different test approaches:

\### Discipline-Enforcing Skills (rules/requirements)

\*\*Examples:\*\* TDD, verification-before-completion, designing-before-coding

\*\*Test with:\*\*
\- Academic questions: Do they understand the rules?
\- Pressure scenarios: Do they comply under stress?
\- Multiple pressures combined: time + sunk cost + exhaustion
\- Identify rationalizations and add explicit counters

\*\*Success criteria:\*\* Agent follows rule under maximum pressure

\### Technique Skills (how-to guides)

\*\*Examples:\*\* condition-based-waiting, root-cause-tracing, defensive-programming

\*\*Test with:\*\*
\- Application scenarios: Can they apply the technique correctly?
\- Variation scenarios: Do they handle edge cases?
\- Missing information tests: Do instructions have gaps?

\*\*Success criteria:\*\* Agent successfully applies technique to new scenario

\### Pattern Skills (mental models)

\*\*Examples:\*\* reducing-complexity, information-hiding concepts

\*\*Test with:\*\*
\- Recognition scenarios: Do they recognize when pattern applies?
\- Application scenarios: Can they use the mental model?
\- Counter-examples: Do they know when NOT to apply?

\*\*Success criteria:\*\* Agent correctly identifies when/how to apply pattern

\### Reference Skills (documentation/APIs)

\*\*Examples:\*\* API documentation, command references, library guides

\*\*Test with:\*\*
\- Retrieval scenarios: Can they find the right information?
\- Application scenarios: Can they use what they found correctly?
\- Gap testing: Are common use cases covered?

\*\*Success criteria:\*\* Agent finds and correctly applies reference information

\## Common Rationalizations for Skipping Testing

\| Excuse \| Reality \|
\|--------\|---------\|
\| "Skill is obviously clear" \| Clear to you ≠ clear to other agents. Test it. \|
\| "It's just a reference" \| References can have gaps, unclear sections. Test retrieval. \|
\| "Testing is overkill" \| Untested skills have issues. Always. 15 min testing saves hours. \|
\| "I'll test if problems emerge" \| Problems = agents can't use skill. Test BEFORE deploying. \|
\| "Too tedious to test" \| Testing is less tedious than debugging bad skill in production. \|
\| "I'm confident it's good" \| Overconfidence guarantees issues. Test anyway. \|
\| "Academic review is enough" \| Reading ≠ using. Test application scenarios. \|
\| "No time to test" \| Deploying untested skill wastes more time fixing it later. \|

\*\*All of these mean: Test before deploying. No exceptions.\*\*

\## Match the Form to the Failure

Before writing guidance, classify the baseline failure. The form that bulletproofs one failure type measurably backfires on another.

\| Baseline failure \| Right form \| Wrong form \|
\|---\|---\|---\|
\| Skips/violates a rule under pressure (knows better, does it anyway) \| Prohibition + rationalization table + red flags (see Bulletproofing below) \| Soft guidance ("prefer...", "consider...") \|
\| Complies, but output has the wrong shape (bloated prompt, buried verdict, restated spec) \| Positive recipe or contract: state what the output IS — its parts, in order \| Prohibition list ("don't restate", "never narrate") \|
\| Omits a required element from something they already produce \| Structural: REQUIRED field or slot in the template they fill in \| Prose reminders near the template \|
\| Behavior should depend on a condition \| Conditional keyed to an observable predicate ("if the brief exists, reference it") \| Unconditional rule + exemption clauses \|

\*\*Why prohibitions backfire on shaping problems:\*\* under a competing incentive ("make the prompt self-contained"), agents negotiate with "don't X". In head-to-head wording tests on dispatch-prompt guidance, the prohibition arm produced clearly more of the unwanted content than the recipe arm (fully separated distributions), and trended worse than even the no-guidance control — micro-test your own case rather than assuming, but never reach for the prohibition by default. A recipe leaves nothing to negotiate: the output matches the stated shape or it doesn't.

\*\*Rules for whichever form you pick:\*\*
\- \*\*No nuance clauses.\*\* "Don't X unless it matters" reopens the negotiation — appending a single nuance clause to a winning recipe degraded it from consistent to noisy in the same wording tests. Express a real exception as its own conditional on an observable predicate.
\- \*\*Exemption clauses don't scope.\*\* "This limit doesn't apply to code blocks" still suppresses code blocks. If part of the output must be exempt, restructure so the rule can't reach it.

\## Bulletproofing Skills Against Rationalization

Skills that enforce discipline (like TDD) need to resist rationalization. Agents are smart and will find loopholes when under pressure.

\*\*Scope:\*\* this toolkit is for discipline failures — an agent that knows the rule and skips it under pressure. For wrong-shaped output or omitted elements, prohibition-based bulletproofing backfires; use the forms in Match the Form to the Failure instead.

\*\*Psychology note:\*\* Understanding WHY persuasion techniques work helps you apply them systematically. See persuasion-principles.md for research foundation (Cialdini, 2021; Meincke et al., 2025) on authority, commitment, scarcity, social proof, and unity principles.

\### Close Every Loophole Explicitly

Don't just state the rule - forbid specific workarounds:

\`\`\`markdown
Write code before test? Delete it.
\`\`\`

\`\`\`markdown
Write code before test? Delete it. Start over.

\*\*No exceptions:\*\*
\- Don't keep it as "reference"
\- Don't "adapt" it while writing tests
\- Don't look at it
\- Delete means delete
\`\`\`

\### Address "Spirit vs Letter" Arguments

Add foundational principle early:

\`\`\`markdown
\*\*Violating the letter of the rules is violating the spirit of the rules.\*\*
\`\`\`

This cuts off entire class of "I'm following the spirit" rationalizations.

\### Build Rationalization Table

Capture rationalizations from baseline testing (see Testing section below). Every excuse agents make goes in the table:

\`\`\`markdown
\| Excuse \| Reality \|
\|--------\|---------\|
\| "Too simple to test" \| Simple code breaks. Test takes 30 seconds. \|
\| "I'll test after" \| Tests passing immediately prove nothing. \|
\| "Tests after achieve same goals" \| Tests-after = "what does this do?" Tests-first = "what should this do?" \|
\`\`\`

\### Create Red Flags List

Make it easy for agents to self-check when rationalizing:

\`\`\`markdown
\## Red Flags - STOP and Start Over

\- Code before test
\- "I already manually tested it"
\- "Tests after achieve the same purpose"
\- "It's about spirit not ritual"
\- "This is different because..."

\*\*All of these mean: Delete code. Start over with TDD.\*\*
\`\`\`

\### Update SDO for Violation Symptoms

Add to description: symptoms of when you're ABOUT to violate the rule:

\`\`\`yaml
description: use when implementing any feature or bugfix, before writing implementation code
\`\`\`

\## RED-GREEN-REFACTOR for Skills

Follow the TDD cycle:

\### RED: Write Failing Test (Baseline)

Run pressure scenario with subagent WITHOUT the skill. Document exact behavior:
\- What choices did they make?
\- What rationalizations did they use (verbatim)?
\- Which pressures triggered violations?

This is "watch the test fail" - you must see what agents naturally do before writing the skill.

\### GREEN: Write Minimal Skill

Write skill that addresses those specific rationalizations. Don't add extra content for hypothetical cases.

Run same scenarios WITH skill. Agent should now comply.

\### REFACTOR: Close Loopholes

Agent found new rationalization? Add explicit counter. Re-test until bulletproof.

\### Micro-Test Wording Before Full Scenarios

Full pressure-scenario runs are the final gate, but they are slow and expensive per iteration. Verify the wording itself first with micro-tests:

1\. \*\*One fresh-context sample per call\*\* — a raw API call, or a single-shot subagent if you don't have API access. System prompt = the realistic context the guidance will live in (the full skill or prompt template, not the guidance in isolation); user message = a task that tempts the failure.
2\. \*\*Always include a no-guidance control.\*\* If the control doesn't exhibit the failure, there is nothing to fix — stop, don't author the guidance.
3\. \*\*5+ reps per variant.\*\* Single samples lie.
4\. \*\*Manually read every flagged match.\*\* Score programmatically if you like, but template echoes and quoted counter-examples masquerade as hits; automated counts alone overstate both failure and success.
5\. \*\*Variance is a metric.\*\* When guidance lands, reps converge on the same shape. Five different interpretations across five reps means the wording isn't binding — tighten the form before adding words.

Micro-tests verify wording; they do not replace pressure scenarios for discipline skills.

\*\*Testing methodology:\*\* See \[testing-skills-with-subagents.md\](testing-skills-with-subagents.md) for the complete testing methodology:
\- How to write pressure scenarios
\- Pressure types (time, sunk cost, authority, exhaustion)
\- Plugging holes systematically
\- Meta-testing techniques

\## Anti-Patterns

\### ❌ Narrative Example
"In session 2025-10-03, we found empty projectDir caused..."
\*\*Why bad:\*\* Too specific, not reusable

\### ❌ Multi-Language Dilution
example-js.js, example-py.py, example-go.go
\*\*Why bad:\*\* Mediocre quality, maintenance burden

\### ❌ Code in Flowcharts
\`\`\`dot
step1 \[label="import fs"\];
step2 \[label="read file"\];
\`\`\`
\*\*Why bad:\*\* Can't copy-paste, hard to read

\### ❌ Generic Labels
helper1, helper2, step3, pattern4
\*\*Why bad:\*\* Labels should have semantic meaning

\## STOP: Before Moving to Next Skill

\*\*After writing ANY skill, you MUST STOP and complete the deployment process.\*\*

\*\*Do NOT:\*\*
\- Create multiple skills in batch without testing each
\- Move to next skill before current one is verified
\- Skip testing because "batching is more efficient"

\*\*The deployment checklist below is MANDATORY for EACH skill.\*\*

Deploying untested skills = deploying untested code. It's a violation of quality standards.

\## Skill Creation Checklist (TDD Adapted)

\*\*IMPORTANT: Create a todo for EACH checklist item below.\*\*

\*\*RED Phase - Write Failing Test:\*\*
\- \[ \] Create pressure scenarios (3+ combined pressures for discipline skills)
\- \[ \] Run scenarios WITHOUT skill - document baseline behavior verbatim
\- \[ \] Identify patterns in rationalizations/failures

\*\*GREEN Phase - Write Minimal Skill:\*\*
\- \[ \] Name uses only letters, numbers, hyphens (no parentheses/special chars)
\- \[ \] YAML frontmatter with required \`name\` and \`description\` fields (max 1024 chars; see \[spec\](https://agentskills.io/specification))
\- \[ \] Description starts with "Use when..." and includes specific triggers/symptoms
\- \[ \] Description written in third person
\- \[ \] Keywords throughout for search (errors, symptoms, tools)
\- \[ \] Clear overview with core principle
\- \[ \] Address specific baseline failures identified in RED
\- \[ \] Guidance form matches the failure type (see Match the Form to the Failure)
\- \[ \] For behavior-shaping guidance: wording micro-tested against a no-guidance control (5+ reps, every flagged match read manually) — N/A for pure reference skills
\- \[ \] Code inline OR link to separate file
\- \[ \] One excellent example (not multi-language)
\- \[ \] Run scenarios WITH skill - verify agents now comply

\*\*REFACTOR Phase - Close Loopholes:\*\*
\- \[ \] Identify NEW rationalizations from testing
\- \[ \] Add explicit counters (if discipline skill)
\- \[ \] Build rationalization table from all test iterations
\- \[ \] Create red flags list
\- \[ \] Re-test until bulletproof

\*\*Quality Checks:\*\*
\- \[ \] Small flowchart only if decision non-obvious
\- \[ \] Quick reference table
\- \[ \] Common mistakes section
\- \[ \] No narrative storytelling
\- \[ \] Supporting files only for tools or heavy reference

\*\*Deployment:\*\*
\- \[ \] Commit skill to git and push to your fork (if configured)
\- \[ \] Consider contributing back via PR (if broadly useful)

\## Discovery Workflow

How future agents find your skill:

1\. \*\*Encounters problem\*\* ("tests are flaky")
2\. \*\*Searches skills\*\* (greps descriptions, browses categories)
3\. \*\*Finds SKILL\*\* (description matches)
4\. \*\*Scans overview\*\* (is this relevant?)
5\. \*\*Reads patterns\*\* (quick reference table)
6\. \*\*Loads example\*\* (only when implementing)

\*\*Optimize for this flow\*\* - put searchable terms early and often.

\## The Bottom Line

\*\*Creating skills IS TDD for process documentation.\*\*

Same Iron Law: No skill without failing test first.
Same cycle: RED (baseline) → GREEN (write skill) → REFACTOR (close loopholes).
Same benefits: Better quality, fewer surprises, bulletproof results.

If you follow TDD for code, follow it for skills. It's the same discipline applied to documentation.

---

  # EXAMPLE PLANS

  ## Example Plan 1: 2025-11-22-opencode-support-design.md

\# OpenCode Support Design

\*\*Date:\*\* 2025-11-22
\*\*Author:\*\* Bot & Jesse
\*\*Status:\*\* Design Complete, Awaiting Implementation

\## Overview

Add full superpowers support for OpenCode.ai using a native OpenCode plugin architecture that shares core functionality with the existing Codex implementation.

\## Background

OpenCode.ai is a coding agent similar to Claude Code and Codex. Previous attempts to port superpowers to OpenCode (PR #93, PR #116) used file-copying approaches. This design takes a different approach: building a native OpenCode plugin using their JavaScript/TypeScript plugin system while sharing code with the Codex implementation.

\### Key Differences Between Platforms

\- \*\*Claude Code\*\*: Native Anthropic plugin system + file-based skills
\- \*\*Codex\*\*: No plugin system → bootstrap markdown + CLI script
\- \*\*OpenCode\*\*: JavaScript/TypeScript plugins with event hooks and custom tools API

\### OpenCode's Agent System

\- \*\*Primary agents\*\*: Build (default, full access) and Plan (restricted, read-only)
\- \*\*Subagents\*\*: General (research, searching, multi-step tasks)
\- \*\*Invocation\*\*: Automatic dispatch by primary agents OR manual \`@mention\` syntax
\- \*\*Configuration\*\*: Custom agents in \`opencode.json\` or \`~/.config/opencode/agent/\`

\## Architecture

\### High-Level Structure

1\. \*\*Shared Core Module\*\* (\`lib/skills-core.js\`)
 \- Common skill discovery and parsing logic
 \- Used by both Codex and OpenCode implementations

2\. \*\*Platform-Specific Wrappers\*\*
 \- Codex: CLI script (\`.codex/superpowers-codex\`)
 \- OpenCode: Plugin module (\`.opencode/plugin/superpowers.js\`)

3\. \*\*Skill Directories\*\*
 \- Core: \`~/.config/opencode/superpowers/skills/\` (or installed location)
 \- Personal: \`~/.config/opencode/skills/\` (shadows core skills)

\### Code Reuse Strategy

Extract common functionality from \`.codex/superpowers-codex\` into shared module:

\`\`\`javascript
// lib/skills-core.js
module.exports = {
 extractFrontmatter(filePath), // Parse name + description from YAML
 findSkillsInDir(dir, maxDepth), // Recursive SKILL.md discovery
 findAllSkills(dirs), // Scan multiple directories
 resolveSkillPath(skillName, dirs), // Handle shadowing (personal > core)
 checkForUpdates(repoDir) // Git fetch/status check
};
\`\`\`

\### Skill Frontmatter Format

Current format (no \`when\_to\_use\` field):

\`\`\`yaml
\-\-\-
name: skill-name
description: Use when \[condition\] - \[what it does\]; \[additional context\]
\-\-\-
\`\`\`

\## OpenCode Plugin Implementation

\### Custom Tools

\*\*Tool 1: \`use\_skill\`\*\*

Loads a specific skill's content into the conversation (equivalent to Claude's Skill tool).

\`\`\`javascript
{
 name: 'use\_skill',
 description: 'Load and read a specific skill to guide your work',
 schema: z.object({
 skill\_name: z.string().describe('Name of skill (e.g., "superpowers:brainstorming")')
 }),
 execute: async ({ skill\_name }) => {
 const { skillPath, content, frontmatter } = resolveAndReadSkill(skill\_name);
 const skillDir = path.dirname(skillPath);

 return \`# ${frontmatter.name}
\# ${frontmatter.description}
\# Supporting tools and docs are in ${skillDir}
\# ============================================

${content}\`;
 }
}
\`\`\`

\*\*Tool 2: \`find\_skills\`\*\*

Lists all available skills with metadata.

\`\`\`javascript
{
 name: 'find\_skills',
 description: 'List all available skills',
 schema: z.object({}),
 execute: async () => {
 const skills = discoverAllSkills();
 return skills.map(s =>
 \`${s.namespace}:${s.name}
 ${s.description}
 Directory: ${s.directory}
\`).join('\\n');
 }
}
\`\`\`

\### Session Startup Hook

When a new session starts (\`session.started\` event):

1\. \*\*Inject using-superpowers content\*\*
 \- Full content of the using-superpowers skill
 \- Establishes mandatory workflows

2\. \*\*Run find\_skills automatically\*\*
 \- Display full list of available skills upfront
 \- Include skill directories for each

3\. \*\*Inject tool mapping instructions\*\*
 \`\`\`markdown
 \*\*Tool Mapping for OpenCode:\*\*
 When skills reference tools you don't have, substitute:
 \- \`TodoWrite\` → \`update\_plan\`
 \- \`Task\` with subagents → Use OpenCode subagent system (@mention)
 \- \`Skill\` tool → \`use\_skill\` custom tool
 \- Read, Write, Edit, Bash → Your native equivalents

 \*\*Skill directories contain:\*\*
 \- Supporting scripts (run with bash)
 \- Additional documentation (read with read tool)
 \- Utilities specific to that skill
 \`\`\`

4\. \*\*Check for updates\*\* (non-blocking)
 \- Quick git fetch with timeout
 \- Notify if updates available

\### Plugin Structure

\`\`\`javascript
// .opencode/plugin/superpowers.js
const skillsCore = require('../../lib/skills-core');
const path = require('path');
const fs = require('fs');
const { z } = require('zod');

export const SuperpowersPlugin = async ({ client, directory, $ }) => {
 const superpowersDir = path.join(process.env.HOME, '.config/opencode/superpowers');
 const personalDir = path.join(process.env.HOME, '.config/opencode/skills');

 return {
 'session.started': async () => {
 const usingSuperpowers = await readSkill('using-superpowers');
 const skillsList = await findAllSkills();
 const toolMapping = getToolMappingInstructions();

 return {
 context: \`${usingSuperpowers}\\n\\n${skillsList}\\n\\n${toolMapping}\`
 };
 },

 tools: \[\
 {\
 name: 'use\_skill',\
 description: 'Load and read a specific skill',\
 schema: z.object({\
 skill\_name: z.string()\
 }),\
 execute: async ({ skill\_name }) => {\
 // Implementation using skillsCore\
 }\
 },\
 {\
 name: 'find\_skills',\
 description: 'List all available skills',\
 schema: z.object({}),\
 execute: async () => {\
 // Implementation using skillsCore\
 }\
 }\
 \]
 };
};
\`\`\`

\## File Structure

\`\`\`
superpowers/
├── lib/
│ └── skills-core.js # NEW: Shared skill logic
├── .codex/
│ ├── superpowers-codex # UPDATED: Use skills-core
│ ├── superpowers-bootstrap.md
│ └── INSTALL.md
├── .opencode/
│ ├── plugin/
│ │ └── superpowers.js # NEW: OpenCode plugin
│ └── INSTALL.md # NEW: Installation guide
└── skills/ # Unchanged
\`\`\`

\## Implementation Plan

\### Phase 1: Refactor Shared Core

1\. Create \`lib/skills-core.js\`
 \- Extract frontmatter parsing from \`.codex/superpowers-codex\`
 \- Extract skill discovery logic
 \- Extract path resolution (with shadowing)
 \- Update to use only \`name\` and \`description\` (no \`when\_to\_use\`)

2\. Update \`.codex/superpowers-codex\` to use shared core
 \- Import from \`../lib/skills-core.js\`
 \- Remove duplicated code
 \- Keep CLI wrapper logic

3\. Test Codex implementation still works
 \- Verify bootstrap command
 \- Verify use-skill command
 \- Verify find-skills command

\### Phase 2: Build OpenCode Plugin

1\. Create \`.opencode/plugin/superpowers.js\`
 \- Import shared core from \`../../lib/skills-core.js\`
 \- Implement plugin function
 \- Define custom tools (use\_skill, find\_skills)
 \- Implement session.started hook

2\. Create \`.opencode/INSTALL.md\`
 \- Installation instructions
 \- Directory setup
 \- Configuration guidance

3\. Test OpenCode implementation
 \- Verify session startup bootstrap
 \- Verify use\_skill tool works
 \- Verify find\_skills tool works
 \- Verify skill directories are accessible

\### Phase 3: Documentation & Polish

1\. Update README with OpenCode support
2\. Add OpenCode installation to main docs
3\. Update RELEASE-NOTES
4\. Test both Codex and OpenCode work correctly

\## Next Steps

1\. \*\*Create isolated workspace\*\* (using git worktrees)
 \- Branch: \`feature/opencode-support\`

2\. \*\*Follow TDD where applicable\*\*
 \- Test shared core functions
 \- Test skill discovery and parsing
 \- Integration tests for both platforms

3\. \*\*Incremental implementation\*\*
 \- Phase 1: Refactor shared core + update Codex
 \- Verify Codex still works before moving on
 \- Phase 2: Build OpenCode plugin
 \- Phase 3: Documentation and polish

4\. \*\*Testing strategy\*\*
 \- Manual testing with real OpenCode installation
 \- Verify skill loading, directories, scripts work
 \- Test both Codex and OpenCode side-by-side
 \- Verify tool mappings work correctly

5\. \*\*PR and merge\*\*
 \- Create PR with complete implementation
 \- Test in clean environment
 \- Merge to main

\## Benefits

\- \*\*Code reuse\*\*: Single source of truth for skill discovery/parsing
\- \*\*Maintainability\*\*: Bug fixes apply to both platforms
\- \*\*Extensibility\*\*: Easy to add future platforms (Cursor, Windsurf, etc.)
\- \*\*Native integration\*\*: Uses OpenCode's plugin system properly
\- \*\*Consistency\*\*: Same skill experience across all platforms

---

## Example Plan 2: 2025-11-22-opencode-support-implementation.md

\# OpenCode Support Implementation Plan

\> \*\*For agentic workers:\*\* REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

\*\*Goal:\*\* Add full superpowers support for OpenCode.ai with a native JavaScript plugin that shares core functionality with the existing Codex implementation.

\*\*Architecture:\*\* Extract common skill discovery/parsing logic into \`lib/skills-core.js\`, refactor Codex to use it, then build OpenCode plugin using their native plugin API with custom tools and session hooks.

\*\*Tech Stack:\*\* Node.js, JavaScript, OpenCode Plugin API, Git worktrees

\-\-\-

\## Phase 1: Create Shared Core Module

\### Task 1: Extract Frontmatter Parsing

\*\*Files:\*\*
\- Create: \`lib/skills-core.js\`
\- Reference: \`.codex/superpowers-codex\` (lines 40-74)

\*\*Step 1: Create lib/skills-core.js with extractFrontmatter function\*\*

\`\`\`javascript
#!/usr/bin/env node

const fs = require('fs');
const path = require('path');

/\\*\\*
 \\* Extract YAML frontmatter from a skill file.
 \\* Current format:
 \\* \-\-\-
 \\* name: skill-name
 \\* description: Use when \[condition\] - \[what it does\]
 \\* \-\-\-
 \\*
 \\* @param {string} filePath - Path to SKILL.md file
 \\* @returns {{name: string, description: string}}
 \*/
function extractFrontmatter(filePath) {
 try {
 const content = fs.readFileSync(filePath, 'utf8');
 const lines = content.split('\\n');

 let inFrontmatter = false;
 let name = '';
 let description = '';

 for (const line of lines) {
 if (line.trim() === '---') {
 if (inFrontmatter) break;
 inFrontmatter = true;
 continue;
 }

 if (inFrontmatter) {
 const match = line.match(/^(\\w+):\\s\*(.\*)$/);
 if (match) {
 const \[, key, value\] = match;
 switch (key) {
 case 'name':
 name = value.trim();
 break;
 case 'description':
 description = value.trim();
 break;
 }
 }
 }
 }

 return { name, description };
 } catch (error) {
 return { name: '', description: '' };
 }
}

module.exports = {
 extractFrontmatter
};
\`\`\`

\*\*Step 2: Verify file was created\*\*

Run: \`ls -l lib/skills-core.js\`
Expected: File exists

\*\*Step 3: Commit\*\*

\`\`\`bash
git add lib/skills-core.js
git commit -m "feat: create shared skills core module with frontmatter parser"
\`\`\`

\-\-\-

\### Task 2: Extract Skill Discovery Logic

\*\*Files:\*\*
\- Modify: \`lib/skills-core.js\`
\- Reference: \`.codex/superpowers-codex\` (lines 97-136)

\*\*Step 1: Add findSkillsInDir function to skills-core.js\*\*

Add before \`module.exports\`:

\`\`\`javascript
/\\*\\*
 \\* Find all SKILL.md files in a directory recursively.
 \\*
 \\* @param {string} dir - Directory to search
 \\* @param {string} sourceType - 'personal' or 'superpowers' for namespacing
 \\* @param {number} maxDepth - Maximum recursion depth (default: 3)
 \\* @returns {Array<{path: string, name: string, description: string, sourceType: string}>}
 \*/
function findSkillsInDir(dir, sourceType, maxDepth = 3) {
 const skills = \[\];

 if (!fs.existsSync(dir)) return skills;

 function recurse(currentDir, depth) {
 if (depth > maxDepth) return;

 const entries = fs.readdirSync(currentDir, { withFileTypes: true });

 for (const entry of entries) {
 const fullPath = path.join(currentDir, entry.name);

 if (entry.isDirectory()) {
 // Check for SKILL.md in this directory
 const skillFile = path.join(fullPath, 'SKILL.md');
 if (fs.existsSync(skillFile)) {
 const { name, description } = extractFrontmatter(skillFile);
 skills.push({
 path: fullPath,
 skillFile: skillFile,
 name: name \|\| entry.name,
 description: description \|\| '',
 sourceType: sourceType
 });
 }

 // Recurse into subdirectories
 recurse(fullPath, depth + 1);
 }
 }
 }

 recurse(dir, 0);
 return skills;
}
\`\`\`

\*\*Step 2: Update module.exports\*\*

Replace the exports line with:

\`\`\`javascript
module.exports = {
 extractFrontmatter,
 findSkillsInDir
};
\`\`\`

\*\*Step 3: Verify syntax\*\*

Run: \`node -c lib/skills-core.js\`
Expected: No output (success)

\*\*Step 4: Commit\*\*

\`\`\`bash
git add lib/skills-core.js
git commit -m "feat: add skill discovery function to core module"
\`\`\`

\-\-\-

\### Task 3: Extract Skill Resolution Logic

\*\*Files:\*\*
\- Modify: \`lib/skills-core.js\`
\- Reference: \`.codex/superpowers-codex\` (lines 212-280)

\*\*Step 1: Add resolveSkillPath function\*\*

Add before \`module.exports\`:

\`\`\`javascript
/\\*\\*
 \\* Resolve a skill name to its file path, handling shadowing
 \\* (personal skills override superpowers skills).
 \\*
 \\* @param {string} skillName - Name like "superpowers:brainstorming" or "my-skill"
 \\* @param {string} superpowersDir - Path to superpowers skills directory
 \\* @param {string} personalDir - Path to personal skills directory
 \\* @returns {{skillFile: string, sourceType: string, skillPath: string} \| null}
 \*/
function resolveSkillPath(skillName, superpowersDir, personalDir) {
 // Strip superpowers: prefix if present
 const forceSuperpowers = skillName.startsWith('superpowers:');
 const actualSkillName = forceSuperpowers ? skillName.replace(/^superpowers:/, '') : skillName;

 // Try personal skills first (unless explicitly superpowers:)
 if (!forceSuperpowers && personalDir) {
 const personalPath = path.join(personalDir, actualSkillName);
 const personalSkillFile = path.join(personalPath, 'SKILL.md');
 if (fs.existsSync(personalSkillFile)) {
 return {
 skillFile: personalSkillFile,
 sourceType: 'personal',
 skillPath: actualSkillName
 };
 }
 }

 // Try superpowers skills
 if (superpowersDir) {
 const superpowersPath = path.join(superpowersDir, actualSkillName);
 const superpowersSkillFile = path.join(superpowersPath, 'SKILL.md');
 if (fs.existsSync(superpowersSkillFile)) {
 return {
 skillFile: superpowersSkillFile,
 sourceType: 'superpowers',
 skillPath: actualSkillName
 };
 }
 }

 return null;
}
\`\`\`

\*\*Step 2: Update module.exports\*\*

\`\`\`javascript
module.exports = {
 extractFrontmatter,
 findSkillsInDir,
 resolveSkillPath
};
\`\`\`

\*\*Step 3: Verify syntax\*\*

Run: \`node -c lib/skills-core.js\`
Expected: No output

\*\*Step 4: Commit\*\*

\`\`\`bash
git add lib/skills-core.js
git commit -m "feat: add skill path resolution with shadowing support"
\`\`\`

\-\-\-

\### Task 4: Extract Update Check Logic

\*\*Files:\*\*
\- Modify: \`lib/skills-core.js\`
\- Reference: \`.codex/superpowers-codex\` (lines 16-38)

\*\*Step 1: Add checkForUpdates function\*\*

Add at top after requires:

\`\`\`javascript
const { execSync } = require('child\_process');
\`\`\`

Add before \`module.exports\`:

\`\`\`javascript
/\\*\\*
 \\* Check if a git repository has updates available.
 \\*
 \\* @param {string} repoDir - Path to git repository
 \\* @returns {boolean} - True if updates are available
 \*/
function checkForUpdates(repoDir) {
 try {
 // Quick check with 3 second timeout to avoid delays if network is down
 const output = execSync('git fetch origin && git status --porcelain=v1 --branch', {
 cwd: repoDir,
 timeout: 3000,
 encoding: 'utf8',
 stdio: 'pipe'
 });

 // Parse git status output to see if we're behind
 const statusLines = output.split('\\n');
 for (const line of statusLines) {
 if (line.startsWith('## ') && line.includes('\[behind ')) {\
 return true; // We're behind remote\
 }\
 }\
 return false; // Up to date\
 } catch (error) {\
 // Network down, git error, timeout, etc. - don't block bootstrap\
 return false;\
 }\
}\
\`\`\`\
\
\*\*Step 2: Update module.exports\*\*\
\
\`\`\`javascript\
module.exports = {\
 extractFrontmatter,\
 findSkillsInDir,\
 resolveSkillPath,\
 checkForUpdates\
};\
\`\`\`\
\
\*\*Step 3: Verify syntax\*\*\
\
Run: \`node -c lib/skills-core.js\`\
Expected: No output\
\
\*\*Step 4: Commit\*\*\
\
\`\`\`bash\
git add lib/skills-core.js\
git commit -m "feat: add git update checking to core module"\
\`\`\`\
\
\-\-\-\
\
\## Phase 2: Refactor Codex to Use Shared Core\
\
\### Task 5: Update Codex to Import Shared Core\
\
\*\*Files:\*\*\
\- Modify: \`.codex/superpowers-codex\` (add import at top)\
\
\*\*Step 1: Add import statement\*\*\
\
After the existing requires at top of file (around line 6), add:\
\
\`\`\`javascript\
const skillsCore = require('../lib/skills-core');\
\`\`\`\
\
\*\*Step 2: Verify syntax\*\*\
\
Run: \`node -c .codex/superpowers-codex\`\
Expected: No output\
\
\*\*Step 3: Commit\*\*\
\
\`\`\`bash\
git add .codex/superpowers-codex\
git commit -m "refactor: import shared skills core in codex"\
\`\`\`\
\
\-\-\-\
\
\### Task 6: Replace extractFrontmatter with Core Version\
\
\*\*Files:\*\*\
\- Modify: \`.codex/superpowers-codex\` (lines 40-74)\
\
\*\*Step 1: Remove local extractFrontmatter function\*\*\
\
Delete lines 40-74 (the entire extractFrontmatter function definition).\
\
\*\*Step 2: Update all extractFrontmatter calls\*\*\
\
Find and replace all calls from \`extractFrontmatter(\` to \`skillsCore.extractFrontmatter(\`\
\
Affected lines approximately: 90, 310\
\
\*\*Step 3: Verify script still works\*\*\
\
Run: \`.codex/superpowers-codex find-skills \| head -20\`\
Expected: Shows list of skills\
\
\*\*Step 4: Commit\*\*\
\
\`\`\`bash\
git add .codex/superpowers-codex\
git commit -m "refactor: use shared extractFrontmatter in codex"\
\`\`\`\
\
\-\-\-\
\
\### Task 7: Replace findSkillsInDir with Core Version\
\
\*\*Files:\*\*\
\- Modify: \`.codex/superpowers-codex\` (lines 97-136, approximately)\
\
\*\*Step 1: Remove local findSkillsInDir function\*\*\
\
Delete the entire \`findSkillsInDir\` function definition (approximately lines 97-136).\
\
\*\*Step 2: Update all findSkillsInDir calls\*\*\
\
Replace calls from \`findSkillsInDir(\` to \`skillsCore.findSkillsInDir(\`\
\
\*\*Step 3: Verify script still works\*\*\
\
Run: \`.codex/superpowers-codex find-skills \| head -20\`\
Expected: Shows list of skills\
\
\*\*Step 4: Commit\*\*\
\
\`\`\`bash\
git add .codex/superpowers-codex\
git commit -m "refactor: use shared findSkillsInDir in codex"\
\`\`\`\
\
\-\-\-\
\
\### Task 8: Replace checkForUpdates with Core Version\
\
\*\*Files:\*\*\
\- Modify: \`.codex/superpowers-codex\` (lines 16-38, approximately)\
\
\*\*Step 1: Remove local checkForUpdates function\*\*\
\
Delete the entire \`checkForUpdates\` function definition.\
\
\*\*Step 2: Update all checkForUpdates calls\*\*\
\
Replace calls from \`checkForUpdates(\` to \`skillsCore.checkForUpdates(\`\
\
\*\*Step 3: Verify script still works\*\*\
\
Run: \`.codex/superpowers-codex bootstrap \| head -50\`\
Expected: Shows bootstrap content\
\
\*\*Step 4: Commit\*\*\
\
\`\`\`bash\
git add .codex/superpowers-codex\
git commit -m "refactor: use shared checkForUpdates in codex"\
\`\`\`\
\
\-\-\-\
\
\## Phase 3: Build OpenCode Plugin\
\
\### Task 9: Create OpenCode Plugin Directory Structure\
\
\*\*Files:\*\*\
\- Create: \`.opencode/plugin/superpowers.js\`\
\
\*\*Step 1: Create directory\*\*\
\
Run: \`mkdir -p .opencode/plugin\`\
\
\*\*Step 2: Create basic plugin file\*\*\
\
\`\`\`javascript\
#!/usr/bin/env node\
\
/\\*\\*\
 \\* Superpowers plugin for OpenCode.ai\
 \\*\
 \\* Provides custom tools for loading and discovering skills,\
 \\* with automatic bootstrap on session start.\
 \*/\
\
const skillsCore = require('../../lib/skills-core');\
const path = require('path');\
const fs = require('fs');\
const os = require('os');\
\
const homeDir = os.homedir();\
const superpowersSkillsDir = path.join(homeDir, '.config/opencode/superpowers/skills');\
const personalSkillsDir = path.join(homeDir, '.config/opencode/skills');\
\
/\\*\\*\
 \\* OpenCode plugin entry point\
 \*/\
export const SuperpowersPlugin = async ({ project, client, $, directory, worktree }) => {\
 return {\
 // Custom tools and hooks will go here\
 };\
};\
\`\`\`\
\
\*\*Step 3: Verify file was created\*\*\
\
Run: \`ls -l .opencode/plugin/superpowers.js\`\
Expected: File exists\
\
\*\*Step 4: Commit\*\*\
\
\`\`\`bash\
git add .opencode/plugin/superpowers.js\
git commit -m "feat: create opencode plugin scaffold"\
\`\`\`\
\
\-\-\-\
\
\### Task 10: Implement use\_skill Tool\
\
\*\*Files:\*\*\
\- Modify: \`.opencode/plugin/superpowers.js\`\
\
\*\*Step 1: Add use\_skill tool implementation\*\*\
\
Replace the plugin return statement with:\
\
\`\`\`javascript\
export const SuperpowersPlugin = async ({ project, client, $, directory, worktree }) => {\
 // Import zod for schema validation\
 const { z } = await import('zod');\
\
 return {\
 tools: \[\
 {\
 name: 'use\_skill',\
 description: 'Load and read a specific skill to guide your work. Skills contain proven workflows, mandatory processes, and expert techniques.',\
 schema: z.object({\
 skill\_name: z.string().describe('Name of the skill to load (e.g., "superpowers:brainstorming" or "my-custom-skill")')\
 }),\
 execute: async ({ skill\_name }) => {\
 // Resolve skill path (handles shadowing: personal > superpowers)\
 const resolved = skillsCore.resolveSkillPath(\
 skill\_name,\
 superpowersSkillsDir,\
 personalSkillsDir\
 );\
\
 if (!resolved) {\
 return \`Error: Skill "${skill\_name}" not found.\\n\\nRun find\_skills to see available skills.\`;\
 }\
\
 // Read skill content\
 const fullContent = fs.readFileSync(resolved.skillFile, 'utf8');\
 const { name, description } = skillsCore.extractFrontmatter(resolved.skillFile);\
\
 // Extract content after frontmatter\
 const lines = fullContent.split('\\n');\
 let inFrontmatter = false;\
 let frontmatterEnded = false;\
 const contentLines = \[\];\
\
 for (const line of lines) {\
 if (line.trim() === '---') {\
 if (inFrontmatter) {\
 frontmatterEnded = true;\
 continue;\
 }\
 inFrontmatter = true;\
 continue;\
 }\
\
 if (frontmatterEnded \|\| !inFrontmatter) {\
 contentLines.push(line);\
 }\
 }\
\
 const content = contentLines.join('\\n').trim();\
 const skillDirectory = path.dirname(resolved.skillFile);\
\
 // Format output similar to Claude Code's Skill tool\
 return \`# ${name \|\| skill\_name}\
\# ${description \|\| ''}\
\# Supporting tools and docs are in ${skillDirectory}\
\# ============================================\
\
${content}\`;\
 }\
 }\
 \]\
 };\
};\
\`\`\`\
\
\*\*Step 2: Verify syntax\*\*\
\
Run: \`node -c .opencode/plugin/superpowers.js\`\
Expected: No output\
\
\*\*Step 3: Commit\*\*\
\
\`\`\`bash\
git add .opencode/plugin/superpowers.js\
git commit -m "feat: implement use\_skill tool for opencode"\
\`\`\`\
\
\-\-\-\
\
\### Task 11: Implement find\_skills Tool\
\
\*\*Files:\*\*\
\- Modify: \`.opencode/plugin/superpowers.js\`\
\
\*\*Step 1: Add find\_skills tool to tools array\*\*\
\
Add after the use\_skill tool definition, before closing the tools array:\
\
\`\`\`javascript\
 {\
 name: 'find\_skills',\
 description: 'List all available skills in the superpowers and personal skill libraries.',\
 schema: z.object({}),\
 execute: async () => {\
 // Find skills in both directories\
 const superpowersSkills = skillsCore.findSkillsInDir(\
 superpowersSkillsDir,\
 'superpowers',\
 3\
 );\
 const personalSkills = skillsCore.findSkillsInDir(\
 personalSkillsDir,\
 'personal',\
 3\
 );\
\
 // Combine and format skills list\
 const allSkills = \[...personalSkills, ...superpowersSkills\];\
\
 if (allSkills.length === 0) {\
 return 'No skills found. Install superpowers skills to ~/.config/opencode/superpowers/skills/';\
 }\
\
 let output = 'Available skills:\\n\\n';\
\
 for (const skill of allSkills) {\
 const namespace = skill.sourceType === 'personal' ? '' : 'superpowers:';\
 const skillName = skill.name \|\| path.basename(skill.path);\
\
 output += \`${namespace}${skillName}\\n\`;\
 if (skill.description) {\
 output += \` ${skill.description}\\n\`;\
 }\
 output += \` Directory: ${skill.path}\\n\\n\`;\
 }\
\
 return output;\
 }\
 }\
\`\`\`\
\
\*\*Step 2: Verify syntax\*\*\
\
Run: \`node -c .opencode/plugin/superpowers.js\`\
Expected: No output\
\
\*\*Step 3: Commit\*\*\
\
\`\`\`bash\
git add .opencode/plugin/superpowers.js\
git commit -m "feat: implement find\_skills tool for opencode"\
\`\`\`\
\
\-\-\-\
\
\### Task 12: Implement Session Start Hook\
\
\*\*Files:\*\*\
\- Modify: \`.opencode/plugin/superpowers.js\`\
\
\*\*Step 1: Add session.started hook\*\*\
\
After the tools array, add:\
\
\`\`\`javascript\
 'session.started': async () => {\
 // Read using-superpowers skill content\
 const usingSuperpowersPath = skillsCore.resolveSkillPath(\
 'using-superpowers',\
 superpowersSkillsDir,\
 personalSkillsDir\
 );\
\
 let usingSuperpowersContent = '';\
 if (usingSuperpowersPath) {\
 const fullContent = fs.readFileSync(usingSuperpowersPath.skillFile, 'utf8');\
 // Strip frontmatter\
 const lines = fullContent.split('\\n');\
 let inFrontmatter = false;\
 let frontmatterEnded = false;\
 const contentLines = \[\];\
\
 for (const line of lines) {\
 if (line.trim() === '---') {\
 if (inFrontmatter) {\
 frontmatterEnded = true;\
 continue;\
 }\
 inFrontmatter = true;\
 continue;\
 }\
\
 if (frontmatterEnded \|\| !inFrontmatter) {\
 contentLines.push(line);\
 }\
 }\
\
 usingSuperpowersContent = contentLines.join('\\n').trim();\
 }\
\
 // Tool mapping instructions\
 const toolMapping = \`\
\*\*Tool Mapping for OpenCode:\*\*\
When skills reference tools you don't have, substitute OpenCode equivalents:\
\- \\\`TodoWrite\\\` → \\\`update\_plan\\\` (your planning/task tracking tool)\
\- \\\`Task\\\` tool with subagents → Use OpenCode's subagent system (@mention syntax or automatic dispatch)\
\- \\\`Skill\\\` tool → \\\`use\_skill\\\` custom tool (already available)\
\- \\\`Read\\\`, \\\`Write\\\`, \\\`Edit\\\`, \\\`Bash\\\` → Use your native tools\
\
\*\*Skill directories contain supporting files:\*\*\
\- Scripts you can run with bash tool\
\- Additional documentation you can read\
\- Utilities and helpers specific to that skill\
\
\*\*Skills naming:\*\*\
\- Superpowers skills: \\\`superpowers:skill-name\\\` (from ~/.config/opencode/superpowers/skills/)\
\- Personal skills: \\\`skill-name\\\` (from ~/.config/opencode/skills/)\
\- Personal skills override superpowers skills when names match\
\`;\
\
 // Check for updates (non-blocking)\
 const hasUpdates = skillsCore.checkForUpdates(\
 path.join(homeDir, '.config/opencode/superpowers')\
 );\
\
 const updateNotice = hasUpdates ?\
 '\\n\\n⚠️ \*\*Updates available!\*\* Run \`cd ~/.config/opencode/superpowers && git pull\` to update superpowers.' :\
 '';\
\
 // Return context to inject into session\
 return {\
 context: \`\
You have superpowers.\
\
\*\*Below is the full content of your 'superpowers:using-superpowers' skill - your introduction to using skills. For all other skills, use the 'use\_skill' tool:\*\*\
\
${usingSuperpowersContent}\
\
${toolMapping}${updateNotice}\
\`\
 };\
 }\
\`\`\`\
\
\*\*Step 2: Verify syntax\*\*\
\
Run: \`node -c .opencode/plugin/superpowers.js\`\
Expected: No output\
\
\*\*Step 3: Commit\*\*\
\
\`\`\`bash\
git add .opencode/plugin/superpowers.js\
git commit -m "feat: implement session.started hook for opencode"\
\`\`\`\
\
\-\-\-\
\
\## Phase 4: Documentation\
\
\### Task 13: Create OpenCode Installation Guide\
\
\*\*Files:\*\*\
\- Create: \`.opencode/INSTALL.md\`\
\
\*\*Step 1: Create installation guide\*\*\
\
\`\`\`markdown\
\# Installing Superpowers for OpenCode\
\
\## Prerequisites\
\
\- \[OpenCode.ai\](https://opencode.ai) installed\
\- Node.js installed\
\- Git installed\
\
\## Installation Steps\
\
\### 1\. Install Superpowers Skills\
\
\`\`\`bash\
\# Clone superpowers skills to OpenCode config directory\
mkdir -p ~/.config/opencode/superpowers\
git clone https://github.com/obra/superpowers.git ~/.config/opencode/superpowers\
\`\`\`\
\
\### 2\. Install the Plugin\
\
The plugin is included in the superpowers repository you just cloned.\
\
OpenCode will automatically discover it from:\
\- \`~/.config/opencode/superpowers/.opencode/plugin/superpowers.js\`\
\
Or you can link it to the project-local plugin directory:\
\
\`\`\`bash\
\# In your OpenCode project\
mkdir -p .opencode/plugin\
ln -s ~/.config/opencode/superpowers/.opencode/plugin/superpowers.js .opencode/plugin/superpowers.js\
\`\`\`\
\
\### 3\. Restart OpenCode\
\
Restart OpenCode to load the plugin. On the next session, you should see:\
\
\`\`\`\
You have superpowers.\
\`\`\`\
\
\## Usage\
\
\### Finding Skills\
\
Use the \`find\_skills\` tool to list all available skills:\
\
\`\`\`\
use find\_skills tool\
\`\`\`\
\
\### Loading a Skill\
\
Use the \`use\_skill\` tool to load a specific skill:\
\
\`\`\`\
use use\_skill tool with skill\_name: "superpowers:brainstorming"\
\`\`\`\
\
\### Personal Skills\
\
Create your own skills in \`~/.config/opencode/skills/\`:\
\
\`\`\`bash\
mkdir -p ~/.config/opencode/skills/my-skill\
\`\`\`\
\
Create \`~/.config/opencode/skills/my-skill/SKILL.md\`:\
\
\`\`\`markdown\
\-\-\-\
name: my-skill\
description: Use when \[condition\] - \[what it does\]\
\-\-\-\
\
\# My Skill\
\
\[Your skill content here\]\
\`\`\`\
\
Personal skills override superpowers skills with the same name.\
\
\## Updating\
\
\`\`\`bash\
cd ~/.config/opencode/superpowers\
git pull\
\`\`\`\
\
\## Troubleshooting\
\
\### Plugin not loading\
\
1\. Check plugin file exists: \`ls ~/.config/opencode/superpowers/.opencode/plugin/superpowers.js\`\
2\. Check OpenCode logs for errors\
3\. Verify Node.js is installed: \`node --version\`\
\
\### Skills not found\
\
1\. Verify skills directory exists: \`ls ~/.config/opencode/superpowers/skills\`\
2\. Use \`find\_skills\` tool to see what's discovered\
3\. Check file structure: each skill should have a \`SKILL.md\` file\
\
\### Tool mapping issues\
\
When a skill references a Claude Code tool you don't have:\
\- \`TodoWrite\` → use \`update\_plan\`\
\- \`Task\` with subagents → use \`@mention\` syntax to invoke OpenCode subagents\
\- \`Skill\` → use \`use\_skill\` tool\
\- File operations → use your native tools\
\
\## Getting Help\
\
\- Report issues: https://github.com/obra/superpowers/issues\
\- Documentation: https://github.com/obra/superpowers\
\`\`\`\
\
\*\*Step 2: Verify file created\*\*\
\
Run: \`ls -l .opencode/INSTALL.md\`\
Expected: File exists\
\
\*\*Step 3: Commit\*\*\
\
\`\`\`bash\
git add .opencode/INSTALL.md\
git commit -m "docs: add opencode installation guide"\
\`\`\`\
\
\-\-\-\
\
\### Task 14: Update Main README\
\
\*\*Files:\*\*\
\- Modify: \`README.md\`\
\
\*\*Step 1: Add OpenCode section\*\*\
\
Find the section about supported platforms (search for "Codex" in the file), and add after it:\
\
\`\`\`markdown\
\### OpenCode\
\
Superpowers works with \[OpenCode.ai\](https://opencode.ai) through a native JavaScript plugin.\
\
\*\*Installation:\*\* See \[.opencode/INSTALL.md\](.opencode/INSTALL.md)\
\
\*\*Features:\*\*\
\- Custom tools: \`use\_skill\` and \`find\_skills\`\
\- Automatic session bootstrap\
\- Personal skills with shadowing\
\- Supporting files and scripts access\
\`\`\`\
\
\*\*Step 2: Verify formatting\*\*\
\
Run: \`grep -A 10 "### OpenCode" README.md\`\
Expected: Shows the section you added\
\
\*\*Step 3: Commit\*\*\
\
\`\`\`bash\
git add README.md\
git commit -m "docs: add opencode support to readme"\
\`\`\`\
\
\-\-\-\
\
\### Task 15: Update Release Notes\
\
\*\*Files:\*\*\
\- Modify: \`RELEASE-NOTES.md\`\
\
\*\*Step 1: Add entry for OpenCode support\*\*\
\
At the top of the file (after the header), add:\
\
\`\`\`markdown\
\## \[Unreleased\]\
\
\### Added\
\
\- \*\*OpenCode Support\*\*: Native JavaScript plugin for OpenCode.ai\
 \- Custom tools: \`use\_skill\` and \`find\_skills\`\
 \- Automatic session bootstrap with tool mapping instructions\
 \- Shared core module (\`lib/skills-core.js\`) for code reuse\
 \- Installation guide in \`.opencode/INSTALL.md\`\
\
\### Changed\
\
\- \*\*Refactored Codex Implementation\*\*: Now uses shared \`lib/skills-core.js\` module\
 \- Eliminates code duplication between Codex and OpenCode\
 \- Single source of truth for skill discovery and parsing\
\
\-\-\-\
\
\`\`\`\
\
\*\*Step 2: Verify formatting\*\*\
\
Run: \`head -30 RELEASE-NOTES.md\`\
Expected: Shows your new section\
\
\*\*Step 3: Commit\*\*\
\
\`\`\`bash\
git add RELEASE-NOTES.md\
git commit -m "docs: add opencode support to release notes"\
\`\`\`\
\
\-\-\-\
\
\## Phase 5: Final Verification\
\
\### Task 16: Test Codex Still Works\
\
\*\*Files:\*\*\
\- Test: \`.codex/superpowers-codex\`\
\
\*\*Step 1: Test find-skills command\*\*\
\
Run: \`.codex/superpowers-codex find-skills \| head -20\`\
Expected: Shows list of skills with names and descriptions\
\
\*\*Step 2: Test use-skill command\*\*\
\
Run: \`.codex/superpowers-codex use-skill superpowers:brainstorming \| head -20\`\
Expected: Shows brainstorming skill content\
\
\*\*Step 3: Test bootstrap command\*\*\
\
Run: \`.codex/superpowers-codex bootstrap \| head -30\`\
Expected: Shows bootstrap content with instructions\
\
\*\*Step 4: If all tests pass, record success\*\*\
\
No commit needed - this is verification only.\
\
\-\-\-\
\
\### Task 17: Verify File Structure\
\
\*\*Files:\*\*\
\- Check: All new files exist\
\
\*\*Step 1: Verify all files created\*\*\
\
Run:\
\`\`\`bash\
ls -l lib/skills-core.js\
ls -l .opencode/plugin/superpowers.js\
ls -l .opencode/INSTALL.md\
\`\`\`\
\
Expected: All files exist\
\
\*\*Step 2: Verify directory structure\*\*\
\
Run: \`tree -L 2 .opencode/\` (or \`find .opencode -type f\` if tree not available)\
Expected:\
\`\`\`\
.opencode/\
├── INSTALL.md\
└── plugin/\
 └── superpowers.js\
\`\`\`\
\
\*\*Step 3: If structure correct, proceed\*\*\
\
No commit needed - this is verification only.\
\
\-\-\-\
\
\### Task 18: Final Commit and Summary\
\
\*\*Files:\*\*\
\- Check: \`git status\`\
\
\*\*Step 1: Check git status\*\*\
\
Run: \`git status\`\
Expected: Working tree clean, all changes committed\
\
\*\*Step 2: Review commit log\*\*\
\
Run: \`git log --oneline -20\`\
Expected: Shows all commits from this implementation\
\
\*\*Step 3: Create summary document\*\*\
\
Create a completion summary showing:\
\- Total commits made\
\- Files created: \`lib/skills-core.js\`, \`.opencode/plugin/superpowers.js\`, \`.opencode/INSTALL.md\`\
\- Files modified: \`.codex/superpowers-codex\`, \`README.md\`, \`RELEASE-NOTES.md\`\
\- Testing performed: Codex commands verified\
\- Ready for: Testing with actual OpenCode installation\
\
\*\*Step 4: Report completion\*\*\
\
Present summary to user and offer to:\
1\. Push to remote\
2\. Create pull request\
3\. Test with real OpenCode installation (requires OpenCode installed)\
\
\-\-\-\
\
\## Testing Guide (Manual - Requires OpenCode)\
\
These steps require OpenCode to be installed and are not part of the automated implementation:\
\
1\. \*\*Install skills\*\*: Follow \`.opencode/INSTALL.md\`\
2\. \*\*Start OpenCode session\*\*: Verify bootstrap appears\
3\. \*\*Test find\_skills\*\*: Should list all available skills\
4\. \*\*Test use\_skill\*\*: Load a skill and verify content appears\
5\. \*\*Test supporting files\*\*: Verify skill directory paths are accessible\
6\. \*\*Test personal skills\*\*: Create a personal skill and verify it shadows core\
7\. \*\*Test tool mapping\*\*: Verify TodoWrite → update\_plan mapping works\
\
\## Success Criteria\
\
\- \[ \] \`lib/skills-core.js\` created with all core functions\
\- \[ \] \`.codex/superpowers-codex\` refactored to use shared core\
\- \[ \] Codex commands still work (find-skills, use-skill, bootstrap)\
\- \[ \] \`.opencode/plugin/superpowers.js\` created with tools and hooks\
\- \[ \] Installation guide created\
\- \[ \] README and RELEASE-NOTES updated\
\- \[ \] All changes committed\
\- \[ \] Working tree clean

---

## Example Plan 3: 2025-11-28-skills-improvements-from-user-feedback.md

\# Skills Improvements from User Feedback

\*\*Date:\*\* 2025-11-28
\*\*Status:\*\* Draft
\*\*Source:\*\* Two Claude instances using superpowers in real development scenarios

\-\-\-

\## Executive Summary

Two Claude instances provided detailed feedback from actual development sessions. Their feedback reveals \*\*systematic gaps\*\* in current skills that allowed preventable bugs to ship despite following the skills.

\*\*Critical insight:\*\* These are problem reports, not just solution proposals. The problems are real; the solutions need careful evaluation.

\*\*Key themes:\*\*
1\. \*\*Verification gaps\*\* - We verify operations succeed but not that they achieve intended outcomes
2\. \*\*Process hygiene\*\* - Background processes accumulate and interfere across subagents
3\. \*\*Context optimization\*\* - Subagents get too much irrelevant information
4\. \*\*Self-reflection missing\*\* - No prompt to critique own work before handoff
5\. \*\*Mock safety\*\* - Mocks can drift from interfaces without detection
6\. \*\*Skill activation\*\* - Skills exist but aren't being read/used

\-\-\-

\## Problems Identified

\### Problem 1: Configuration Change Verification Gap

\*\*What happened:\*\*
\- Subagent tested "OpenAI integration"
\- Set \`OPENAI\_API\_KEY\` env var
\- Got status 200 responses
\- Reported "OpenAI integration working"
\- \*\*BUT\*\* response contained \`"model": "claude-sonnet-4-20250514"\` - was actually using Anthropic

\*\*Root cause:\*\*
\`verification-before-completion\` checks operations succeed but not that outcomes reflect intended configuration changes.

\*\*Impact:\*\* High - False confidence in integration tests, bugs ship to production

\*\*Example failure pattern:\*\*
\- Switch LLM provider → verify status 200 but don't check model name
\- Enable feature flag → verify no errors but don't check feature is active
\- Change environment → verify deployment succeeds but don't check environment vars

\-\-\-

\### Problem 2: Background Process Accumulation

\*\*What happened:\*\*
\- Multiple subagents dispatched during session
\- Each started background server processes
\- Processes accumulated (4+ servers running)
\- Stale processes still bound to ports
\- Later E2E test hit stale server with wrong config
\- Confusing/incorrect test results

\*\*Root cause:\*\*
Subagents are stateless - don't know about previous subagents' processes. No cleanup protocol.

\*\*Impact:\*\* Medium-High - Tests hit wrong server, false passes/failures, debugging confusion

\-\-\-

\### Problem 3: Context Bloat in Subagent Prompts

\*\*What happened:\*\*
\- Standard approach: give subagent full plan file to read
\- Experiment: give only task + pattern + file + verify command
\- Result: Faster, more focused, single-attempt completion more common

\*\*Root cause:\*\*
Subagents waste tokens and attention on irrelevant plan sections.

\*\*Impact:\*\* Medium - Slower execution, more failed attempts

\*\*What worked:\*\*
\`\`\`
You are adding a single E2E test to packnplay's test suite.

\*\*Your task:\*\* Add \`TestE2E\_FeaturePrivilegedMode\` to \`pkg/runner/e2e\_test.go\`

\*\*What to test:\*\* A local devcontainer feature that requests \`"privileged": true\`
in its metadata should result in the container running with \`--privileged\` flag.

\*\*Follow the exact pattern of TestE2E\_FeatureOptionValidation\*\* (at the end of the file)

\*\*After writing, run:\*\* \`go test -v ./pkg/runner -run TestE2E\_FeaturePrivilegedMode -timeout 5m\`
\`\`\`

\-\-\-

\### Problem 4: No Self-Reflection Before Handoff

\*\*What happened:\*\*
\- Added self-reflection prompt: "Look at your work with fresh eyes - what could be better?"
\- Implementer for Task 5 identified failing test was due to implementation bug, not test bug
\- Traced to line 99: \`strings.Join(metadata.Entrypoint, " ")\` creating invalid Docker syntax
\- Without self-reflection, would have just reported "test fails" without root cause

\*\*Root cause:\*\*
Implementers don't naturally step back and critique their own work before reporting completion.

\*\*Impact:\*\* Medium - Bugs handed off to reviewer that implementer could have caught

\-\-\-

\### Problem 5: Mock-Interface Drift

\*\*What happened:\*\*
\`\`\`typescript
// Interface defines close()
interface PlatformAdapter {
 close(): Promise;
}

// Code (BUGGY) calls cleanup()
await adapter.cleanup();

// Mock (MATCHES BUG) defines cleanup()
vi.mock('web-adapter', () => ({
 WebAdapter: vi.fn().mockImplementation(() => ({
 cleanup: vi.fn().mockResolvedValue(undefined), // Wrong!
 })),
}));
\`\`\`
\- Tests passed
\- Runtime crashed: "adapter.cleanup is not a function"

\*\*Root cause:\*\*
Mock derived from what buggy code calls, not from interface definition. TypeScript can't catch inline mocks with wrong method names.

\*\*Impact:\*\* High - Tests give false confidence, runtime crashes

\*\*Why testing-anti-patterns didn't prevent this:\*\*
The skill covers testing mock behavior and mocking without understanding, but not the specific pattern of "derive mock from interface, not implementation."

\-\-\-

\### Problem 6: Code Reviewer File Access

\*\*What happened:\*\*
\- Code reviewer subagent dispatched
\- Couldn't find test file: "The file doesn't appear to exist in the repository"
\- File actually exists
\- Reviewer didn't know to explicitly read it first

\*\*Root cause:\*\*
Reviewer prompts don't include explicit file reading instructions.

\*\*Impact:\*\* Low-Medium - Reviews fail or incomplete

\-\-\-

\### Problem 7: Fix Workflow Latency

\*\*What happened:\*\*
\- Implementer identifies bug during self-reflection
\- Implementer knows the fix
\- Current workflow: report → I dispatch fixer → fixer fixes → I verify
\- Extra round-trip adds latency without adding value

\*\*Root cause:\*\*
Rigid separation between implementer and fixer roles when implementer has already diagnosed.

\*\*Impact:\*\* Low - Latency, but no correctness issue

\-\-\-

\### Problem 8: Skills Not Being Read

\*\*What happened:\*\*
\- \`testing-anti-patterns\` skill exists
\- Neither human nor subagents read it before writing tests
\- Would have prevented some issues (though not all - see Problem 5)

\*\*Root cause:\*\*
No enforcement that subagents read relevant skills. No prompt includes skill reading.

\*\*Impact:\*\* Medium - Skill investment wasted if not used

\-\-\-

\## Proposed Improvements

\### 1\. verification-before-completion: Add Configuration Change Verification

\*\*Add new section:\*\*

\`\`\`markdown
\## Verifying Configuration Changes

When testing changes to configuration, providers, feature flags, or environment:

\*\*Don't just verify the operation succeeded. Verify the output reflects the intended change.\*\*

\### Common Failure Pattern

Operation succeeds because \*some\* valid config exists, but it's not the config you intended to test.

\### Examples

\| Change \| Insufficient \| Required \|
\|--------\|-------------\|----------\|
\| Switch LLM provider \| Status 200 \| Response contains expected model name \|
\| Enable feature flag \| No errors \| Feature behavior actually active \|
\| Change environment \| Deploy succeeds \| Logs/vars reference new environment \|
\| Set credentials \| Auth succeeds \| Authenticated user/context is correct \|

\### Gate Function

\`\`\`
BEFORE claiming configuration change works:

1\. IDENTIFY: What should be DIFFERENT after this change?
2\. LOCATE: Where is that difference observable?
 \- Response field (model name, user ID)
 \- Log line (environment, provider)
 \- Behavior (feature active/inactive)
3\. RUN: Command that shows the observable difference
4\. VERIFY: Output contains expected difference
5\. ONLY THEN: Claim configuration change works

Red flags:
 \- "Request succeeded" without checking content
 \- Checking status code but not response body
 \- Verifying no errors but not positive confirmation
\`\`\`

\*\*Why this works:\*\*
Forces verification of INTENT, not just operation success.

\-\-\-

\### 2\. subagent-driven-development: Add Process Hygiene for E2E Tests

\*\*Add new section:\*\*

\`\`\`markdown
\## Process Hygiene for E2E Tests

When dispatching subagents that start services (servers, databases, message queues):

\### Problem

Subagents are stateless - they don't know about processes started by previous subagents. Background processes persist and can interfere with later tests.

\### Solution

\*\*Before dispatching E2E test subagent, include cleanup in prompt:\*\*

\`\`\`
BEFORE starting any services:
1\. Kill existing processes: pkill -f "" 2>/dev/null \|\| true
2\. Wait for cleanup: sleep 1
3\. Verify port free: lsof -i : && echo "ERROR: Port still in use" \|\| echo "Port free"

AFTER tests complete:
1\. Kill the process you started
2\. Verify cleanup: pgrep -f "" \|\| echo "Cleanup successful"
\`\`\`

\### Example

\`\`\`
Task: Run E2E test of API server

Prompt includes:
"Before starting the server:
\- Kill any existing servers: pkill -f 'node.\*server.js' 2>/dev/null \|\| true
\- Verify port 3001 is free: lsof -i :3001 && exit 1 \|\| echo 'Port available'

After tests:
\- Kill the server you started
\- Verify: pgrep -f 'node.\*server.js' \|\| echo 'Cleanup verified'"
\`\`\`

\### Why This Matters

\- Stale processes serve requests with wrong config
\- Port conflicts cause silent failures
\- Process accumulation slows system
\- Confusing test results (hitting wrong server)
\`\`\`

\*\*Trade-off analysis:\*\*
\- Adds boilerplate to prompts
\- But prevents very confusing debugging
\- Worth it for E2E test subagents

\-\-\-

\### 3\. subagent-driven-development: Add Lean Context Option

\*\*Modify Step 2: Execute Task with Subagent\*\*

\*\*Before:\*\*
\`\`\`
Read that task carefully from \[plan-file\].
\`\`\`

\*\*After:\*\*
\`\`\`
\## Context Approaches

\*\*Full Plan (default):\*\*
Use when tasks are complex or have dependencies:
\`\`\`
Read Task N from \[plan-file\] carefully.
\`\`\`

\*\*Lean Context (for independent tasks):\*\*
Use when task is standalone and pattern-based:
\`\`\`
You are implementing: \[1-2 sentence task description\]

File to modify: \[exact path\]
Pattern to follow: \[reference to existing function/test\]
What to implement: \[specific requirement\]
Verification: \[exact command to run\]

\[Do NOT include full plan file\]
\`\`\`

\*\*Use lean context when:\*\*
\- Task follows existing pattern (add similar test, implement similar feature)
\- Task is self-contained (doesn't need context from other tasks)
\- Pattern reference is sufficient (e.g., "follow TestE2E\_FeatureOptionValidation")

\*\*Use full plan when:\*\*
\- Task has dependencies on other tasks
\- Requires understanding of overall architecture
\- Complex logic that needs context
\`\`\`

\*\*Example:\*\*
\`\`\`
Lean context prompt:

"You are adding a test for privileged mode in devcontainer features.

File: pkg/runner/e2e\_test.go
Pattern: Follow TestE2E\_FeatureOptionValidation (at end of file)
Test: Feature with \`"privileged": true\` in metadata results in \`--privileged\` flag
Verify: go test -v ./pkg/runner -run TestE2E\_FeaturePrivilegedMode -timeout 5m

Report: Implementation, test results, any issues."
\`\`\`

\*\*Why this works:\*\*
Reduces token usage, increases focus, faster completion when appropriate.

\-\-\-

\### 4\. subagent-driven-development: Add Self-Reflection Step

\*\*Modify Step 2: Execute Task with Subagent\*\*

\*\*Add to prompt template:\*\*

\`\`\`
When done, BEFORE reporting back:

Take a step back and review your work with fresh eyes.

Ask yourself:
\- Does this actually solve the task as specified?
\- Are there edge cases I didn't consider?
\- Did I follow the pattern correctly?
\- If tests are failing, what's the ROOT CAUSE (implementation bug vs test bug)?
\- What could be better about this implementation?

If you identify issues during this reflection, fix them now.

Then report:
\- What you implemented
\- Self-reflection findings (if any)
\- Test results
\- Files changed
\`\`\`

\*\*Why this works:\*\*
Catches bugs implementer can find themselves before handoff. Documented case: identified entrypoint bug through self-reflection.

\*\*Trade-off:\*\*
Adds ~30 seconds per task, but catches issues before review.

\-\-\-

\### 5\. requesting-code-review: Add Explicit File Reading

\*\*Modify the code-reviewer template:\*\*

\*\*Add at the beginning:\*\*

\`\`\`markdown
\## Files to Review

BEFORE analyzing, read these files:

1\. \[List specific files that changed in the diff\]
2\. \[Files referenced by changes but not modified\]

Use Read tool to load each file.

If you cannot find a file:
\- Check exact path from diff
\- Try alternate locations
\- Report: "Cannot locate \[path\] - please verify file exists"

DO NOT proceed with review until you've read the actual code.
\`\`\`

\*\*Why this works:\*\*
Explicit instruction prevents "file not found" issues.

\-\-\-

\### 6\. testing-anti-patterns: Add Mock-Interface Drift Anti-Pattern

\*\*Add new Anti-Pattern 6:\*\*

\`\`\`markdown
\## Anti-Pattern 6: Mocks Derived from Implementation

\*\*The violation:\*\*
\`\`\`typescript
// Code (BUGGY) calls cleanup()
await adapter.cleanup();

// Mock (MATCHES BUG) has cleanup()
const mock = {
 cleanup: vi.fn().mockResolvedValue(undefined)
};

// Interface (CORRECT) defines close()
interface PlatformAdapter {
 close(): Promise;
}
\`\`\`

\*\*Why this is wrong:\*\*
\- Mock encodes the bug into the test
\- TypeScript can't catch inline mocks with wrong method names
\- Test passes because both code and mock are wrong
\- Runtime crashes when real object is used

\*\*The fix:\*\*
\`\`\`typescript
// ✅ GOOD: Derive mock from interface

// Step 1: Open interface definition (PlatformAdapter)
// Step 2: List methods defined there (close, initialize, etc.)
// Step 3: Mock EXACTLY those methods

const mock = {
 initialize: vi.fn().mockResolvedValue(undefined),
 close: vi.fn().mockResolvedValue(undefined), // From interface!
};

// Now test FAILS because code calls cleanup() which doesn't exist
// That failure reveals the bug BEFORE runtime
\`\`\`

\### Gate Function

\`\`\`
BEFORE writing any mock:

 1\. STOP - Do NOT look at the code under test yet
 2\. FIND: The interface/type definition for the dependency
 3\. READ: The interface file
 4\. LIST: Methods defined in the interface
 5\. MOCK: ONLY those methods with EXACTLY those names
 6\. DO NOT: Look at what your code calls

 IF your test fails because code calls something not in mock:
 ✅ GOOD - The test found a bug in your code
 Fix the code to call the correct interface method
 NOT the mock

 Red flags:
 \- "I'll mock what the code calls"
 \- Copying method names from implementation
 \- Mock written without reading interface
 \- "The test is failing so I'll add this method to the mock"
\`\`\`

\*\*Detection:\*\*

When you see runtime error "X is not a function" and tests pass:
1\. Check if X is mocked
2\. Compare mock methods to interface methods
3\. Look for method name mismatches
\`\`\`

\*\*Why this works:\*\*
Directly addresses the failure pattern from feedback.

\-\-\-

\### 7\. subagent-driven-development: Require Skills Reading for Test Subagents

\*\*Add to prompt template when task involves testing:\*\*

\`\`\`markdown
BEFORE writing any tests:

1\. Read testing-anti-patterns skill:
 Use Skill tool: superpowers:testing-anti-patterns

2\. Apply gate functions from that skill when:
 \- Writing mocks
 \- Adding methods to production classes
 \- Mocking dependencies

This is NOT optional. Tests that violate anti-patterns will be rejected in review.
\`\`\`

\*\*Why this works:\*\*
Ensures skills are actually used, not just exist.

\*\*Trade-off:\*\*
Adds time to each task, but prevents entire classes of bugs.

\-\-\-

\### 8\. subagent-driven-development: Allow Implementer to Fix Self-Identified Issues

\*\*Modify Step 2:\*\*

\*\*Current:\*\*
\`\`\`
Subagent reports back with summary of work.
\`\`\`

\*\*Proposed:\*\*
\`\`\`
Subagent performs self-reflection, then:

IF self-reflection identifies fixable issues:
 1\. Fix the issues
 2\. Re-run verification
 3\. Report: "Initial implementation + self-reflection fix"

ELSE:
 Report: "Implementation complete"

Include in report:
\- Self-reflection findings
\- Whether fixes were applied
\- Final verification results
\`\`\`

\*\*Why this works:\*\*
Reduces latency when implementer already knows the fix. Documented case: would have saved one round-trip for entrypoint bug.

\*\*Trade-off:\*\*
Slightly more complex prompt, but faster end-to-end.

\-\-\-

\## Implementation Plan

\### Phase 1: High-Impact, Low-Risk (Do First)

1\. \*\*verification-before-completion: Configuration change verification\*\*
 \- Clear addition, doesn't change existing content
 \- Addresses high-impact problem (false confidence in tests)
 \- File: \`skills/verification-before-completion/SKILL.md\`

2\. \*\*testing-anti-patterns: Mock-interface drift\*\*
 \- Adds new anti-pattern, doesn't modify existing
 \- Addresses high-impact problem (runtime crashes)
 \- File: \`skills/testing-anti-patterns/SKILL.md\`

3\. \*\*requesting-code-review: Explicit file reading\*\*
 \- Simple addition to template
 \- Fixes concrete problem (reviewers can't find files)
 \- File: \`skills/requesting-code-review/SKILL.md\`

\### Phase 2: Moderate Changes (Test Carefully)

4\. \*\*subagent-driven-development: Process hygiene\*\*
 \- Adds new section, doesn't change workflow
 \- Addresses medium-high impact (test reliability)
 \- File: \`skills/subagent-driven-development/SKILL.md\`

5\. \*\*subagent-driven-development: Self-reflection\*\*
 \- Changes prompt template (higher risk)
 \- But documented to catch bugs
 \- File: \`skills/subagent-driven-development/SKILL.md\`

6\. \*\*subagent-driven-development: Skills reading requirement\*\*
 \- Adds prompt overhead
 \- But ensures skills are actually used
 \- File: \`skills/subagent-driven-development/SKILL.md\`

\### Phase 3: Optimization (Validate First)

7\. \*\*subagent-driven-development: Lean context option\*\*
 \- Adds complexity (two approaches)
 \- Needs validation that it doesn't cause confusion
 \- File: \`skills/subagent-driven-development/SKILL.md\`

8\. \*\*subagent-driven-development: Allow implementer to fix\*\*
 \- Changes workflow (higher risk)
 \- Optimization, not bug fix
 \- File: \`skills/subagent-driven-development/SKILL.md\`

\-\-\-

\## Open Questions

1\. \*\*Lean context approach:\*\*
 \- Should we make it the default for pattern-based tasks?
 \- How do we decide which approach to use?
 \- Risk of being too lean and missing important context?

2\. \*\*Self-reflection:\*\*
 \- Will this slow down simple tasks significantly?
 \- Should it only apply to complex tasks?
 \- How do we prevent "reflection fatigue" where it becomes rote?

3\. \*\*Process hygiene:\*\*
 \- Should this be in subagent-driven-development or a separate skill?
 \- Does it apply to other workflows beyond E2E tests?
 \- How do we handle cases where process SHOULD persist (dev servers)?

4\. \*\*Skills reading enforcement:\*\*
 \- Should we require ALL subagents to read relevant skills?
 \- How do we keep prompts from becoming too long?
 \- Risk of over-documenting and losing focus?

\-\-\-

\## Success Metrics

How do we know these improvements work?

1\. \*\*Configuration verification:\*\*
 \- Zero instances of "test passed but wrong config was used"
 \- Jesse doesn't say "that's not actually testing what you think"

2\. \*\*Process hygiene:\*\*
 \- Zero instances of "test hit wrong server"
 \- No port conflict errors during E2E test runs

3\. \*\*Mock-interface drift:\*\*
 \- Zero instances of "tests pass but runtime crashes on missing method"
 \- No method name mismatches between mocks and interfaces

4\. \*\*Self-reflection:\*\*
 \- Measurable: Do implementer reports include self-reflection findings?
 \- Qualitative: Do fewer bugs make it to code review?

5\. \*\*Skills reading:\*\*
 \- Subagent reports reference skill gate functions
 \- Fewer anti-pattern violations in code review

\-\-\-

\## Risks and Mitigations

\### Risk: Prompt Bloat
\*\*Problem:\*\* Adding all these requirements makes prompts overwhelming
\*\*Mitigation:\*\*
\- Phase implementation (don't add everything at once)
\- Make some additions conditional (E2E hygiene only for E2E tests)
\- Consider templates for different task types

\### Risk: Analysis Paralysis
\*\*Problem:\*\* Too much reflection/verification slows execution
\*\*Mitigation:\*\*
\- Keep gate functions quick (seconds, not minutes)
\- Make lean context opt-in initially
\- Monitor task completion times

\### Risk: False Sense of Security
\*\*Problem:\*\* Following checklist doesn't guarantee correctness
\*\*Mitigation:\*\*
\- Emphasize gate functions are minimums, not maximums
\- Keep "use judgment" language in skills
\- Document that skills catch common failures, not all failures

\### Risk: Skill Divergence
\*\*Problem:\*\* Different skills give conflicting advice
\*\*Mitigation:\*\*
\- Review changes across all skills for consistency
\- Document how skills interact (Integration sections)
\- Test with real scenarios before deployment

\-\-\-

\## Recommendation

\*\*Proceed with Phase 1 immediately:\*\*
\- verification-before-completion: Configuration change verification
\- testing-anti-patterns: Mock-interface drift
\- requesting-code-review: Explicit file reading

\*\*Test Phase 2 with Jesse before finalizing:\*\*
\- Get feedback on self-reflection impact
\- Validate process hygiene approach
\- Confirm skills reading requirement is worth overhead

\*\*Hold Phase 3 pending validation:\*\*
\- Lean context needs real-world testing
\- Implementer-fix workflow change needs careful evaluation

These changes address real problems documented by users while minimizing risk of making skills worse.

---

## Example Plan 4: 2026-01-17-visual-brainstorming.md

\# Visual Brainstorming Companion Implementation Plan

\> \*\*For agentic workers:\*\* REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

\*\*Goal:\*\* Give Claude a browser-based visual companion for brainstorming sessions - show mockups, prototypes, and interactive choices alongside terminal conversation.

\*\*Architecture:\*\* Claude writes HTML to a temp file. A local Node.js server watches that file and serves it with an auto-injected helper library. User interactions flow via WebSocket to server stdout, which Claude sees in background task output.

\*\*Tech Stack:\*\* Node.js, Express, ws (WebSocket), chokidar (file watching)

\-\-\-

\## Task 1: Create the Server Foundation

\*\*Files:\*\*
\- Create: \`lib/brainstorm-server/index.js\`
\- Create: \`lib/brainstorm-server/package.json\`

\*\*Step 1: Create package.json\*\*

\`\`\`json
{
 "name": "brainstorm-server",
 "version": "1.0.0",
 "description": "Visual brainstorming companion server for Claude Code",
 "main": "index.js",
 "dependencies": {
 "chokidar": "^3.5.3",
 "express": "^4.18.2",
 "ws": "^8.14.2"
 }
}
\`\`\`

\*\*Step 2: Create minimal server that starts\*\*

\`\`\`javascript
const express = require('express');
const http = require('http');
const WebSocket = require('ws');
const chokidar = require('chokidar');
const fs = require('fs');
const path = require('path');

const PORT = process.env.BRAINSTORM\_PORT \|\| 3333;
const SCREEN\_FILE = process.env.BRAINSTORM\_SCREEN \|\| '/tmp/brainstorm/screen.html';
const SCREEN\_DIR = path.dirname(SCREEN\_FILE);

// Ensure screen directory exists
if (!fs.existsSync(SCREEN\_DIR)) {
 fs.mkdirSync(SCREEN\_DIR, { recursive: true });
}

// Create default screen if none exists
if (!fs.existsSync(SCREEN\_FILE)) {
 fs.writeFileSync(SCREEN\_FILE, \`

 Brainstorm Companion

# Brainstorm Companion

Waiting for Claude to push a screen...

\`);
}

const app = express();
const server = http.createServer(app);
const wss = new WebSocket.Server({ server });

// Track connected browsers for reload notifications
const clients = new Set();

wss.on('connection', (ws) => {
 clients.add(ws);
 ws.on('close', () => clients.delete(ws));

 ws.on('message', (data) => {
 // User interaction event - write to stdout for Claude
 const event = JSON.parse(data.toString());
 console.log(JSON.stringify({ type: 'user-event', ...event }));
 });
});

// Serve current screen with helper.js injected
app.get('/', (req, res) => {
 let html = fs.readFileSync(SCREEN\_FILE, 'utf-8');

 // Inject helper script before
 const helperScript = fs.readFileSync(path.join(\_\_dirname, 'helper.js'), 'utf-8');
 const injection = \`\`;

 if (html.includes('')) {
 html = html.replace('', \`${injection}\\n\`);
 } else {
 html += injection;
 }

 res.type('html').send(html);
});

// Watch for screen file changes
chokidar.watch(SCREEN\_FILE).on('change', () => {
 console.log(JSON.stringify({ type: 'screen-updated', file: SCREEN\_FILE }));
 // Notify all browsers to reload
 clients.forEach(ws => {
 if (ws.readyState === WebSocket.OPEN) {
 ws.send(JSON.stringify({ type: 'reload' }));
 }
 });
});

server.listen(PORT, '127.0.0.1', () => {
 console.log(JSON.stringify({ type: 'server-started', port: PORT, url: \`http://localhost:${PORT}\` }));
});
\`\`\`

\*\*Step 3: Run npm install\*\*

Run: \`cd lib/brainstorm-server && npm install\`
Expected: Dependencies installed

\*\*Step 4: Test server starts\*\*

Run: \`cd lib/brainstorm-server && timeout 3 node index.js \|\| true\`
Expected: See JSON with \`server-started\` and port info

\*\*Step 5: Commit\*\*

\`\`\`bash
git add lib/brainstorm-server/
git commit -m "feat: add brainstorm server foundation"
\`\`\`

\-\-\-

\## Task 2: Create the Helper Library

\*\*Files:\*\*
\- Create: \`lib/brainstorm-server/helper.js\`

\*\*Step 1: Create helper.js with event auto-capture\*\*

\`\`\`javascript
(function() {
 const WS\_URL = 'ws://' + window.location.host;
 let ws = null;
 let eventQueue = \[\];

 function connect() {
 ws = new WebSocket(WS\_URL);

 ws.onopen = () => {
 // Send any queued events
 eventQueue.forEach(e => ws.send(JSON.stringify(e)));
 eventQueue = \[\];
 };

 ws.onmessage = (msg) => {
 const data = JSON.parse(msg.data);
 if (data.type === 'reload') {
 window.location.reload();
 }
 };

 ws.onclose = () => {
 // Reconnect after 1 second
 setTimeout(connect, 1000);
 };
 }

 function send(event) {
 event.timestamp = Date.now();
 if (ws && ws.readyState === WebSocket.OPEN) {
 ws.send(JSON.stringify(event));
 } else {
 eventQueue.push(event);
 }
 }

 // Auto-capture clicks on interactive elements
 document.addEventListener('click', (e) => {
 const target = e.target.closest('button, a, \[data-choice\], \[role="button"\], input\[type="submit"\]');
 if (!target) return;

 // Don't capture regular link navigation
 if (target.tagName === 'A' && !target.dataset.choice) return;

 e.preventDefault();

 send({
 type: 'click',
 text: target.textContent.trim(),
 choice: target.dataset.choice \|\| null,
 id: target.id \|\| null,
 className: target.className \|\| null
 });
 });

 // Auto-capture form submissions
 document.addEventListener('submit', (e) => {
 e.preventDefault();
 const form = e.target;
 const formData = new FormData(form);
 const data = {};
 formData.forEach((value, key) => { data\[key\] = value; });

 send({
 type: 'submit',
 formId: form.id \|\| null,
 formName: form.name \|\| null,
 data: data
 });
 });

 // Auto-capture input changes (debounced)
 let inputTimeout = null;
 document.addEventListener('input', (e) => {
 const target = e.target;
 if (!target.matches('input, textarea, select')) return;

 clearTimeout(inputTimeout);
 inputTimeout = setTimeout(() => {
 send({
 type: 'input',
 name: target.name \|\| null,
 id: target.id \|\| null,
 value: target.value,
 inputType: target.type \|\| target.tagName.toLowerCase()
 });
 }, 500); // 500ms debounce
 });

 // Expose for explicit use if needed
 window.brainstorm = {
 send: send,
 choice: (value, metadata = {}) => send({ type: 'choice', value, ...metadata })
 };

 connect();
})();
\`\`\`

\*\*Step 2: Verify helper.js is syntactically valid\*\*

Run: \`node -c lib/brainstorm-server/helper.js\`
Expected: No syntax errors

\*\*Step 3: Commit\*\*

\`\`\`bash
git add lib/brainstorm-server/helper.js
git commit -m "feat: add browser helper library for event capture"
\`\`\`

\-\-\-

\## Task 3: Write Tests for the Server

\*\*Files:\*\*
\- Create: \`tests/brainstorm-server/server.test.js\`
\- Create: \`tests/brainstorm-server/package.json\`

\*\*Step 1: Create test package.json\*\*

\`\`\`json
{
 "name": "brainstorm-server-tests",
 "version": "1.0.0",
 "scripts": {
 "test": "node server.test.js"
 }
}
\`\`\`

\*\*Step 2: Write server tests\*\*

\`\`\`javascript
const { spawn } = require('child\_process');
const http = require('http');
const WebSocket = require('ws');
const fs = require('fs');
const path = require('path');
const assert = require('assert');

const SERVER\_PATH = path.join(\_\_dirname, '../../lib/brainstorm-server/index.js');
const TEST\_PORT = 3334;
const TEST\_SCREEN = '/tmp/brainstorm-test/screen.html';

// Clean up test directory
function cleanup() {
 if (fs.existsSync(path.dirname(TEST\_SCREEN))) {
 fs.rmSync(path.dirname(TEST\_SCREEN), { recursive: true });
 }
}

async function sleep(ms) {
 return new Promise(resolve => setTimeout(resolve, ms));
}

async function fetch(url) {
 return new Promise((resolve, reject) => {
 http.get(url, (res) => {
 let data = '';
 res.on('data', chunk => data += chunk);
 res.on('end', () => resolve({ status: res.statusCode, body: data }));
 }).on('error', reject);
 });
}

async function runTests() {
 cleanup();

 // Start server
 const server = spawn('node', \[SERVER\_PATH\], {
 env: { ...process.env, BRAINSTORM\_PORT: TEST\_PORT, BRAINSTORM\_SCREEN: TEST\_SCREEN }
 });

 let stdout = '';
 server.stdout.on('data', (data) => { stdout += data.toString(); });
 server.stderr.on('data', (data) => { console.error('Server stderr:', data.toString()); });

 await sleep(1000); // Wait for server to start

 try {
 // Test 1: Server starts and outputs JSON
 console.log('Test 1: Server startup message');
 assert(stdout.includes('server-started'), 'Should output server-started');
 assert(stdout.includes(TEST\_PORT.toString()), 'Should include port');
 console.log(' PASS');

 // Test 2: GET / returns HTML with helper injected
 console.log('Test 2: Serves HTML with helper injected');
 const res = await fetch(\`http://localhost:${TEST\_PORT}/\`);
 assert.strictEqual(res.status, 200);
 assert(res.body.includes('brainstorm'), 'Should include brainstorm content');
 assert(res.body.includes('WebSocket'), 'Should have helper.js injected');
 console.log(' PASS');

 // Test 3: WebSocket connection and event relay
 console.log('Test 3: WebSocket relays events to stdout');
 stdout = ''; // Reset stdout capture
 const ws = new WebSocket(\`ws://localhost:${TEST\_PORT}\`);
 await new Promise(resolve => ws.on('open', resolve));

 ws.send(JSON.stringify({ type: 'click', text: 'Test Button' }));
 await sleep(100);

 assert(stdout.includes('user-event'), 'Should relay user events');
 assert(stdout.includes('Test Button'), 'Should include event data');
 ws.close();
 console.log(' PASS');

 // Test 4: File change triggers reload notification
 console.log('Test 4: File change notifies browsers');
 const ws2 = new WebSocket(\`ws://localhost:${TEST\_PORT}\`);
 await new Promise(resolve => ws2.on('open', resolve));

 let gotReload = false;
 ws2.on('message', (data) => {
 const msg = JSON.parse(data.toString());
 if (msg.type === 'reload') gotReload = true;
 });

 // Modify the screen file
 fs.writeFileSync(TEST\_SCREEN, 'Updated');
 await sleep(500);

 assert(gotReload, 'Should send reload message on file change');
 ws2.close();
 console.log(' PASS');

 console.log('\\nAll tests passed!');

 } finally {
 server.kill();
 cleanup();
 }
}

runTests().catch(err => {
 console.error('Test failed:', err);
 process.exit(1);
});
\`\`\`

\*\*Step 3: Run tests\*\*

Run: \`cd tests/brainstorm-server && npm install ws && node server.test.js\`
Expected: All tests pass

\*\*Step 4: Commit\*\*

\`\`\`bash
git add tests/brainstorm-server/
git commit -m "test: add brainstorm server integration tests"
\`\`\`

\-\-\-

\## Task 4: Add Visual Companion to Brainstorming Skill

\*\*Files:\*\*
\- Modify: \`skills/brainstorming/SKILL.md\`
\- Create: \`skills/brainstorming/visual-companion.md\` (supporting doc)

\*\*Step 1: Create the supporting documentation\*\*

Create \`skills/brainstorming/visual-companion.md\`:

\`\`\`markdown
\# Visual Companion Reference

\## Starting the Server

Run as a background job:

\`\`\`bash
node ${PLUGIN\_ROOT}/lib/brainstorm-server/index.js
\`\`\`

Tell the user: "I've started a visual companion at http://localhost:3333 - open it in a browser."

\## Pushing Screens

Write HTML to \`/tmp/brainstorm/screen.html\`. The server watches this file and auto-refreshes the browser.

\## Reading User Responses

Check the background task output for JSON events:

\`\`\`json
{"type":"user-event","type":"click","text":"Option A","choice":"optionA","timestamp":1234567890}
{"type":"user-event","type":"submit","data":{"notes":"My feedback"},"timestamp":1234567891}
\`\`\`

Event types:
\- \*\*click\*\*: User clicked button or \`data-choice\` element
\- \*\*submit\*\*: User submitted form (includes all form data)
\- \*\*input\*\*: User typed in field (debounced 500ms)

\## HTML Patterns

\### Choice Cards

\`\`\`html

### Option A

Description

### Option B

Description

\`\`\`

\### Interactive Mockup

\`\`\`html

Content

\`\`\`

\### Form with Notes

\`\`\`html
Priority: Submit
\`\`\`

\### Explicit JavaScript

\`\`\`html
Custom
\`\`\`
\`\`\`

\*\*Step 2: Add visual companion section to brainstorming skill\*\*

Add after "Key Principles" in \`skills/brainstorming/SKILL.md\`:

\`\`\`markdown

\## Visual Companion (Optional)

When brainstorming involves visual elements - UI mockups, wireframes, interactive prototypes - use the browser-based visual companion.

\*\*When to use:\*\*
\- Presenting UI/UX options that benefit from visual comparison
\- Showing wireframes or layout options
\- Gathering structured feedback (ratings, forms)
\- Prototyping click interactions

\*\*How it works:\*\*
1\. Start the server as a background job
2\. Tell user to open http://localhost:3333
3\. Write HTML to \`/tmp/brainstorm/screen.html\` (auto-refreshes)
4\. Check background task output for user interactions

The terminal remains the primary conversation interface. The browser is a visual aid.

\*\*Reference:\*\* See \`visual-companion.md\` in this skill directory for HTML patterns and API details.
\`\`\`

\*\*Step 3: Verify the edits\*\*

Run: \`grep -A5 "Visual Companion" skills/brainstorming/SKILL.md\`
Expected: Shows the new section

\*\*Step 4: Commit\*\*

\`\`\`bash
git add skills/brainstorming/
git commit -m "feat: add visual companion to brainstorming skill"
\`\`\`

\-\-\-

\## Task 5: Add Server to Plugin Ignore (Optional Cleanup)

\*\*Files:\*\*
\- Check if \`.gitignore\` needs node\_modules exclusion for lib/brainstorm-server

\*\*Step 1: Check current gitignore\*\*

Run: \`cat .gitignore 2>/dev/null \|\| echo "No .gitignore"\`

\*\*Step 2: Add node\_modules if needed\*\*

If not already present, add:
\`\`\`
lib/brainstorm-server/node\_modules/
\`\`\`

\*\*Step 3: Commit if changed\*\*

\`\`\`bash
git add .gitignore
git commit -m "chore: ignore brainstorm-server node\_modules"
\`\`\`

\-\-\-

\## Summary

After completing all tasks:

1\. \*\*Server\*\* at \`lib/brainstorm-server/\` - Node.js server that watches HTML file and relays events
2\. \*\*Helper library\*\* auto-injected - captures clicks, forms, inputs
3\. \*\*Tests\*\* at \`tests/brainstorm-server/\` - verifies server behavior
4\. \*\*Brainstorming skill\*\* updated with visual companion section and \`visual-companion.md\` reference doc

\*\*To use:\*\*
1\. Start server as background job: \`node lib/brainstorm-server/index.js &\`
2\. Tell user to open \`http://localhost:3333\`
3\. Write HTML to \`/tmp/brainstorm/screen.html\`
4\. Check task output for user events
