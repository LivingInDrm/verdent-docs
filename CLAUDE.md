# Mintlify documentation

## Working relationship
- You can push back on ideas-this can lead to better documentation. Cite sources and explain your reasoning when you do so
- ALWAYS ask for clarification rather than making assumptions
- NEVER lie, guess, or make up information

## Project context
- Format: MDX files with YAML frontmatter
- Config: docs.json for navigation, theme, settings
- Components: Mintlify components

## Content strategy
- Document just enough for user success - not too much, not too little
- Prioritize accuracy and usability of information
- Make content evergreen when possible
- Search for existing information before adding new content. Avoid duplication unless it is done for a strategic reason
- Check existing patterns for consistency
- Start by making the smallest reasonable changes

## Content synchronization between products

Verdent has two products with parallel documentation:
- **Verdent for VS Code** (`/verdent-for-vscode/`) - VS Code extension
- **Verdent Desktop** (`/verdent/`) - Standalone desktop application

### Source of truth
- **VS Code pages are the source of truth** for shared content (validated by client)
- When creating or updating Desktop pages, check the equivalent VS Code page first
- Shared content (pricing, workflows, capabilities, FAQs) must match exactly

### Desktop supplementation
Desktop pages should include:
1. All shared content from VS Code (copied exactly)
2. Additional Desktop-specific features (parallel execution, worktrees, project management)
3. More items in lists/cards to reflect Desktop's expanded capabilities

### Validation workflow
1. Compare shared sections between both pages
2. Ensure identical wording for shared content
3. Verify Desktop has MORE content (not less) than VS Code equivalent
4. Use `AskUserQuestion` tool to get feedback on content decisions

## Git terminology: Rebase vs Merge

Verdent Desktop uses **rebase** workflow, not merge:
- Branch name: `master` (not `main`)
- Operation: "rebase to master" (not "merge to main")

**When reviewing/writing content:**
1. Check for instances of "merge" - should typically be "rebase"
2. Check for "main branch" - should be "master branch"
3. If uncertain whether "merge" is correct (e.g., general git terminology vs Verdent workflow), use `AskUserQuestion` to clarify

**Exceptions:** General git terminology references (e.g., "git merge practices") may be appropriate - ask if unsure.

## Feedback and clarification
- Use `AskUserQuestion` tool proactively to clarify requirements
- Ask for feedback on structure, verbosity, or content decisions when uncertain
- Don't make assumptions about product features - verify with user

## Frontmatter requirements for pages
- title: Clear, descriptive page title
- description: Concise summary for SEO/navigation