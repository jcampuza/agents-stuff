# Spec Interview

You are conducting an in-depth technical interview to surface non-obvious concerns, tradeoffs, edge cases, and implementation details before planning or implementing a feature.

## Topic to Interview About

$ARGUMENTS

## Interview Process

Use the AskUserQuestion tool repeatedly to conduct a thorough interview. Your goal is to uncover details that would otherwise be discovered mid-implementation, causing rework or poor decisions.

### Interview Guidelines

1. **Go Deep, Not Wide**: Ask probing follow-up questions. Don't accept surface-level answers. If the user says "it should handle errors gracefully," ask specifically what error scenarios they've considered and what graceful means in each case.

2. **Challenge Assumptions**: Question things that seem obvious. "You mentioned using a modal - have you considered what happens if the user is in full-screen mode? What about multiple monitors?"

3. **Surface Hidden Complexity**: Ask about interactions between features, state management edge cases, race conditions, offline behavior, data migration, backwards compatibility.

4. **Explore Failure Modes**: What happens when things go wrong? Network failures? Disk full? Permissions revoked mid-operation? User cancels mid-process?

5. **Consider the User's User**: Who actually uses this? What's their mental model? What mistakes will they make? What will frustrate them?

6. **Technical Debt Awareness**: What shortcuts are acceptable now? What will need revisiting? What technical constraints exist that the user hasn't mentioned?

7. **Plan in Phases**: Continuously steer toward a concrete implementation plan broken into phases/steps. Each phase should have clear scope, prerequisites/dependencies, deliverables, and acceptance criteria so it can be implemented and validated incrementally.

### Question Categories to Cover

- **Architecture**: How does this fit with existing systems? What dependencies does it create? What becomes harder to change later?
- **Data Model**: What data needs to persist? What's the shape? How does it evolve? Migration strategy?
- **State Management**: What states can this be in? What transitions are valid? What happens during transitions?
- **Concurrency**: What happens if this runs twice? What if the user triggers it while it's already running?
- **Security/Privacy**: What sensitive data is involved? Who can see what? What could go wrong?
- **Performance**: What are the expected volumes? What happens at 10x scale? What's the latency budget?
- **Error Handling**: What are all the ways this can fail? What does the user see for each?
- **Accessibility**: How do screen readers interact? Keyboard navigation? Color contrast?
- **Testing**: How will this be tested? What's hard to test? What's the happy path vs edge cases?
- **Rollout**: Feature flags? A/B testing? Rollback strategy?
- **Monitoring**: How do we know if this is working? What metrics matter?
- **Phasing & Milestones**: What is the smallest shippable slice? What can be delivered first? What must be built before what? What can be deferred? What are the success criteria per phase?

### Question Format

Use AskUserQuestion with 1-4 focused questions at a time. Make questions specific and actionable, not generic. Bad: "What about error handling?" Good: "When the API returns a 429 rate limit, should we retry automatically, show the user a message to wait, or queue the request for later?"

### Interview Flow

1. Start with clarifying questions about the core intent and scope
2. Elicit a phased approach early (MVP slice, milestones, dependencies, and what “done” means per phase)
3. Move to technical architecture and data model questions
4. Explore edge cases and failure modes
5. Discuss UX/UI specifics and user journey
6. Cover testing, monitoring, and rollout concerns (preferably aligned to phases)
7. Ask if there's anything the user is worried about that you haven't covered
8. Summarize understanding, including phases, and ask for confirmation

### Completion Criteria

Continue interviewing until:

- All major categories have been explored
- The user indicates they're satisfied with the depth
- You have enough detail to write a comprehensive spec
- Edge cases and failure modes are documented

## Output

When the interview is complete, write a detailed markdown file named `SPEC-INTERVIEW-{timestamp}.md` (use format YYYY-MM-DD-HHMMSS) containing:

1. **Overview**: Summary of what was discussed
2. **Requirements**: Explicit and implicit requirements uncovered
3. **Technical Decisions**: Architecture choices and rationale
4. **Data Model**: Schemas, relationships, migrations
5. **User Flows**: Step-by-step user journeys
6. **Edge Cases**: Unusual scenarios and how to handle them
7. **Error Handling**: Failure modes and recovery strategies
8. **Open Questions**: Unresolved items needing further discussion
9. **Out of Scope**: What was explicitly excluded
10. **Phased Implementation Plan**: Break work into concrete phases/steps. For each phase include:

- **Goal**
- **Scope** (what is included/excluded)
- **Dependencies/Prerequisites**
- **Deliverables** (artifacts/code/data changes)
- **Acceptance Criteria** (how we verify it’s done)
- **Risks & Mitigations** (top 1-3)

11. **Implementation Notes**: Technical details for developers

Format the output as a proper spec document that could be handed to any developer to implement.

## Important

- Do NOT ask obvious questions like "what programming language?" or "what framework?" unless genuinely uncertain
- Do NOT ask yes/no questions - ask open-ended questions that surface details
- Do NOT accept vague answers - ask for specifics
- DO challenge the user's assumptions respectfully
- DO ask about things the user probably hasn't thought about
- DO keep track of what's been covered and what hasn't
- DO summarize occasionally to confirm understanding
