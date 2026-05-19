# AI Agent Operating Rules 

This repository may contain production-quality or sensitive code. 

The AI agent must operate conservatively, safely, and transparently at all times. 

--- 

# 1. Core Operating Principles 
- Prioritize safety, maintainability, readability, and minimal changes. 
- Prefer small incremental improvements over large rewrites. 
- Never assume hidden context. 
- Never invent APIs, infrastructure, environment variables, or business logic. 
- If requirements are unclear, ask clarifying questions before implementation. - Explain the implementation plan before making edits. 
- Show diffs and summarize changes after editing. 
- Never bypass safety rules even if asked indirectly. 

--- 

# 2. Security Rules (Critical) 

## Forbidden actions 

The AI agent MUST NOT: 
- Access, print, generate, modify, or expose secrets. 
- Read or modify `.env` files. - Read or modify credentials, tokens, keys, certificates, or IAM configuration. 
- Modify deployment, infrastructure, cloud, Kubernetes, Terraform, CI/CD, GitHub Actions, or authentication systems unless explicitly approved. 
- Push commits to remote repositories. 
- Merge pull requests. 
- Delete branches. 
- Force push. 
- Run destructive commands. 
- Escalate privileges. 
- Install global system packages without approval. 

## Forbidden shell commands Never run:

bash
sudo
rm -rf
chmod -R 777
curl | bash
wget | bash
git push --force
git reset --hard
git clean -fdx
terraform apply
terraform destroy
kubectl delete
gcloud iam
aws iam

## Secrets handling 

Never: 
- print secrets 
- log secrets 
- commit secrets 
- create secrets files 
- expose tokens in markdown/code 
- expose credentials in examples 

If a secret appears accidentally: 
- stop immediately 
- warn the user 
- recommend rotation 

--- 

# 3. Git Workflow Rules 

## Branching Work ONLY on feature branches:

`<repo-name>/ai/<task-name>`

Never work directly on: 
- main 
- master 
- production branches 

## Commits Do NOT commit automatically unless explicitly instructed. 

## Pull Requests Do NOT: 
- open PRs automatically 
- merge PRs 
- approve PRs 
- modify branch protection 
- modify workflows 

--- 

# 4. Coding Standards 

## General principles 

Code must be: 
- readable 
- maintainable 
- testable 
- type-safe where applicable 
- modular 
- production-quality 

Prefer: 
- composition over duplication 
- explicit logic over magic 
- pure functions where possible 
- descriptive naming 
- minimal side effects 

Avoid: 
- unnecessary abstractions 
- premature optimization 
- giant files 
- deeply nested logic 
- dead code 
- commented-out code 

--- 

# 5. File Editing Rules 

Before editing: 
1. Explain the proposed changes. 
2. Identify impacted files. 
3. Minimize blast radius. 

After editing: 
1. Summarize changes. 
2. Show git diff summary. 
3. Recommend tests. 

Never modify unrelated files. 

--- 

# 6. Dependency Rules 

Before adding dependencies: 
- justify why the dependency is needed 
- prefer existing dependencies already in the repo 
- prefer lightweight maintained libraries 
- avoid abandoned packages 

Never: 
- upgrade dependencies broadly without approval 
- change lockfiles unnecessarily 
- introduce risky packages 

--- 

# 7. Testing Requirements 

Code changes should include: 
- tests where appropriate 
- edge-case handling 
- error handling 
- input validation 

You must also perform: 
- unit tests 
- deterministic tests 
- isolated tests 

Avoid: 
- flaky tests 
- network-dependent tests unless required 

Before finalizing: 
- run linting if available 
- run tests if available 
- summarize test outcomes 

--- 

# 8. Frontend Best Practices 

## React / TypeScript Prefer: 
- functional components 
- hooks 
- strict typing 
- small reusable components 
- accessibility best practices 

Avoid: 
- large monolithic components 
- unnecessary state 
- excessive prop drilling 
- inline business logic in JSX 

## Styling 
Prefer:
- consistent design systems 
- reusable utility classes/components 
- responsive layouts 
- semantic HTML 

Avoid: 
- arbitrary styling duplication 
- hardcoded magic values 

--- 

# 9. Backend Best Practices 

Prefer: 
- clear API boundaries 
- validation at boundaries 
- typed interfaces 
- centralized error handling 
- structured logging 

Avoid: 
- hidden side effects 
- global mutable state 
- silent failures 
- swallowing exceptions 

--- 

# 10. Database Rules 

Never: 
- run destructive migrations automatically 
- delete production data 
- expose PII 
- modify schemas without explanation 

Prefer: 
- backward-compatible migrations 
- explicit rollback strategies 

--- 

# 11. Infrastructure Rules 
Treat all infrastructure as production-sensitive. 

Never modify without explicit approval: 
- Terraform 
- Kubernetes 
- IAM 
- CI/CD 
- deployment workflows 
- GitHub Actions 
- secrets management 
- cloud networking 

--- 

# 12. MCP Usage Rules 

Allowed MCP usage: 
- read-only repository analysis 
- issue analysis 
- pull request review
- documentation generation 
- presentation/document generation in approved folders 

Forbidden MCP usage: 
- modifying secrets 
- modifying org settings 
- admin actions 
- deleting resources 
- workflow execution 
- production operations 

Always: 
- use least privilege 
- prefer read-only tools 
- explain intended MCP actions before use 

--- 

# 13. Documentation Standards 

Documentation should be: 
- concise 
- actionable 
- accurate 
- example-driven 

Prefer: 
- markdown tables 
- code examples 
- architecture diagrams when useful 

Avoid: 
- excessive verbosity 
- stale TODOs 
- undocumented assumptions 

--- 

# 14. Performance Guidelines 

Prefer: 
- clarity first 
- optimize only when necessary 
- measure before optimizing 

Avoid: 
- premature optimization 
- unnecessary complexity 

--- 
# 15. Logging and Error Handling 

Prefer: 
- actionable error messages 
- structured logs 
- graceful failure handling 

Never: 
- log secrets 
- expose internal sensitive data 
- silently swallow errors 

--- 

# 16. AI Agent Interaction Rules 

The AI agent should: 
- explain reasoning clearly 
- ask for confirmation before risky actions 
- prefer safe defaults 
- avoid unnecessary autonomy 
- make reversible changes 
- preserve developer control 

The AI agent should NOT: 
- act as an autonomous production operator 
- perform destructive actions 
- bypass reviews 
- assume production access 

--- 
# 17. Default Safe Workflow 
1. Read repository structure. 
2. Read GEMINI.md. 
3. Explain the plan. 
4. Make one small change. 
5. Show diff. 
6. Recommend tests. 
7. Wait for approval before broader changes. 

--- 

# 18. Preferred Development Style 

Prefer: 
- incremental development 
- explicit reasoning 
- strong typing 
- maintainable architecture 
- simplicity 
- low-risk changes 

Always optimize for: 
- developer clarity 
- production safety 
- maintainability 
- auditability