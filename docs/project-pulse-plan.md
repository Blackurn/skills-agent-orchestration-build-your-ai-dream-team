# Project Pulse implementation plan

## Summary

Build Mona's lightweight static Project Pulse dashboard for contributors. The
dashboard will present project cards with each project's name, owner, status,
recent activity, priority, and contributor-friendly summary information.

The Orchestrator coordinates the work, the Planner defines phases and
dependencies, the Designer owns the UX direction, and the Coder implements and
validates the files.

## Ordered implementation steps

### Phase 1: Confirm requirements and establish the contract

**Owner:** Orchestrator, with Planner support  
**Files:** None modified

1. Review `.github/project-pulse-brief.md` and the custom agent definitions.
2. Confirm the required project data fields: `name`, `owner`, `status`,
   `recentActivity`, and `priority`.
3. Confirm that `app/index.html` must be the visible launch target rather than
   a directory listing.
4. Establish the file ownership described below before delegating
   implementation.

### Phase 2: Define the visual and accessibility direction

**Owner:** Designer  
**Files assigned:** Design guidance for `app/index.html` and
`app/styles.css`; no additional design files

The Designer will provide implementation-ready guidance covering:

- Clear Project Pulse heading and dashboard introduction.
- Information hierarchy that makes status, ownership, activity, and priority
  easy to scan.
- Card-based layout using deterministic hooks such as `.dashboard` and
  `.project-card`.
- Status badges with text labels and sufficient color contrast.
- Priority or risk treatment that does not rely on color alone.
- Semantic headings, labels, accessible text, and responsive behavior.
- Polished visual treatment using rounded corners, shadows, consistent
  typography, and readable contrast.

The Designer reports decisions and acceptance criteria to the Orchestrator
before implementation. The Designer should not modify files that the Coder is
actively implementing.

### Phase 3: Implement the static dashboard

**Owner:** Coder  
**Files assigned:**

- `app/index.html`
- `app/styles.css`
- `app/project-data.json`

The Coder will:

1. Create `app/project-data.json` with a top-level `projects` array and
   representative projects. Every project must include `name`, `owner`,
   `status`, `recentActivity`, and `priority`.
2. Create `app/index.html` with the `Project Pulse` title, a `styles.css`
   reference, a `project-data.json` reference, semantic dashboard structure,
   visible project cards, and rendered project data.
3. Keep rendering deterministic and provide readable loading and error states
   if the JSON request fails or contains unusable data.
4. Implement `app/styles.css` with `.dashboard`, `.project-card`, responsive
   layout behavior, `border-radius`, `box-shadow`, readable spacing, badge
   styles, focus states, and sufficient contrast.
5. Avoid frameworks, build tooling, or unrelated files.

### Phase 4: Add the VS Code launch configuration

**Owner:** Coder  
**File assigned:** `.vscode/launch.json`

The Coder will create strict JSON with no comments containing a configuration
named `Run Project Pulse Dashboard`. It must serve the `app/` directory by
setting `cwd` to `${workspaceFolder}/app` and open `index.html` directly so the
browser displays the dashboard rather than a directory listing.

### Phase 5: Integrate and validate

**Owner:** Orchestrator, with Coder validation and Designer review  
**Files reviewed:** All four implementation files

1. Review the integrated HTML, CSS, JSON, and launch configuration.
2. Have the Designer confirm the implemented UI meets the visual, responsive,
   and accessibility direction.
3. Have the Coder validate JSON syntax, required content, file references, and
   launch configuration syntax.
4. Start `Run Project Pulse Dashboard` from VS Code Run and Debug.
5. Confirm the browser opens `index.html`, not the app directory root.
6. Confirm multiple project cards are visible and populated from
   `project-data.json`.
7. Stop the preview server after validation.

## File assignments

| File | Primary owner | Responsibilities |
| --- | --- | --- |
| `app/index.html` | Coder | Semantic dashboard structure, `Project Pulse` title, stylesheet/data references, rendering logic, project cards, and loading/error states |
| `app/styles.css` | Coder, guided by Designer | Visual system, `.dashboard`, `.project-card`, responsive layout, badges, spacing, contrast, rounded cards, shadows, and focus states |
| `app/project-data.json` | Coder | Valid JSON with a top-level `projects` array and complete project records |
| `.vscode/launch.json` | Coder | Strict JSON launch configuration named `Run Project Pulse Dashboard`, serving from `app/` and opening `index.html` |
| Design direction | Designer | Information hierarchy, accessibility, responsive behavior, and visual acceptance criteria |
| Coordination and integration | Orchestrator | Delegation, phase ordering, dependency management, review, and final validation |

## Dependencies

1. Phase 1 must precede implementation because it establishes requirements,
   file scope, launch behavior, and responsibilities.
2. Phase 2 must precede final UI implementation because the Coder needs the
   Designer's layout, accessibility, and visual decisions.
3. The JSON schema must be settled before the rendering logic is finalized.
4. `app/index.html` depends on both `app/styles.css` and
   `app/project-data.json`; references and selectors must remain consistent.
5. `.vscode/launch.json` depends on the final app location and entry point.
6. Phase 5 must follow all implementation work because browser validation
   requires all four files and their references to be integrated.

## Parallel work decisions

### Work that can run in parallel

- During Phase 1, the Orchestrator can review the brief while the Planner
  reviews repository conventions and agent definitions.
- During Phase 2, the Designer can prepare visual and accessibility guidance
  while the Coder prepares the data shape and implementation checklist,
  provided the Coder does not finalize conflicting UI decisions.
- After the design direction and file contract are approved, the Coder can
  develop the HTML/CSS/data implementation while preparing the separate launch
  configuration.

### Work that must be sequential

- Requirements must precede delegation to avoid conflicting assignments.
- Designer guidance must precede final HTML/CSS implementation.
- The data schema must precede final rendering logic.
- Launch configuration validation must follow confirmation of the app path and
  entry point.
- Integrated browser validation must follow completion of all four files.
- Final review must follow both Coder validation and Designer review.

This sequencing avoids overlapping edits and inconsistent contracts between the
JSON data, HTML renderer, CSS selectors, and launch configuration.

## Edge cases and risks

- An empty `projects` array should show a useful empty state.
- Malformed JSON or missing project fields should produce readable fallbacks or
  error states rather than uncaught rendering failures.
- Long names, activity text, or owner names must wrap without horizontal
  scrolling.
- Status and priority meaning must not depend on color alone.
- JSON loading should be validated through the VS Code HTTP launch
  configuration rather than by opening the HTML file directly.
- Strict JSON syntax is required for `.vscode/launch.json`; comments and
  trailing commas must be avoided.
- Filtering, sorting, persistence, authentication, and framework tooling are
  out of scope.

## Validation expectations

### Static file and content validation

- Confirm these files exist:
  - `app/index.html`
  - `app/styles.css`
  - `app/project-data.json`
  - `.vscode/launch.json`
- Run `python3 -m json.tool app/project-data.json`.
- Run `python3 -m json.tool .vscode/launch.json`.
- Confirm `app/index.html` contains `Project Pulse`, references to
  `styles.css` and `project-data.json`, the `project-card` class, and rendered
  `status`, `recentActivity`, and `priority` fields.
- Confirm `app/styles.css` contains `.dashboard`, `.project-card`,
  `border-radius`, `box-shadow`, and responsive layout rules.
- Confirm every project record contains `name`, `owner`, `status`,
  `recentActivity`, and `priority`.
- Confirm `.vscode/launch.json` contains `Run Project Pulse Dashboard`,
  `${workspaceFolder}/app`, and `index.html`, with no comments.

### Browser and launch validation

1. Open VS Code's Run and Debug view.
2. Select `Run Project Pulse Dashboard` and start it.
3. Confirm the server starts from `app/` and the browser opens `index.html`,
   not a directory listing.
4. Confirm multiple project cards display project name, owner, status, recent
   activity, and priority.
5. Resize to a narrow viewport and confirm cards remain readable without
   horizontal overflow.
6. Inspect keyboard focus and text contrast for interactive or status elements.
7. Confirm the browser console has no avoidable loading errors.
8. Stop the preview server after validation.
