# Agentic Software Foundry

## 🔹 Leadership & Project Overview

The **Agentic Software Foundry** is an agent-assisted software development lifecycle (SDLC) that takes a feature from product intent through implementation, review, and QA. It defines what AI agents can do, what evidence each stage produces, and where people approve decisions. We used a Visual Basic 6-to-Blazor modernization as the test case, exercising the Foundry against a live backlog and an established engineering and QA process.

**18 engineers and QA professionals** now use and contribute to the Foundry tooling.

## 🧑‍💼 My Role

I led the design, implementation, and rollout of the Foundry while serving as project and technical lead for three engineers and two QA professionals.

- Designed how the orchestrator used a separately maintained context service and led the integration of Spec Kit into feature specification and planning.
- Served as code owner for the SDLC repository, refined the review protocol with engineering leadership, and introduced standard labels for agent-assisted pull requests. I implemented GitHub Actions checks for changes to workflow configuration.
- Led the work to reduce orchestrator token usage, represented the pilot in cross-team engineering discussions, and led onboarding and handoff.

## 🚀 How the Foundry Works

1. **Preserve product intent.** The original intent remains authoritative when converted to Markdown. The team records Product's clarification answers in the versioned feature specification, then gets human approval for the requirements and implementation plan.
2. **Give agents context for the work at hand.** A separate team maintains reusable ecosystem and repository knowledge through the context service. The orchestrator validates the active workspace and prerequisites, delegates scoped work to specialist agents, and checks for required evidence and approvals before advancing. Versioned specifications and plans carry feature decisions across stages.
3. **Turn the plan into reviewable changes.** The team breaks work into pull request units and links each unit to acceptance criteria, test evidence, and its Azure DevOps story. Reviewers can compare each change with the approved plan and see how its acceptance criteria were tested.
4. **Review the change against the specification.** GitHub Actions automates the GitHub Copilot review step on pull requests. The review protocol also calls for independent checks of spec conformance and test coverage, with architecture or security review where warranted.
5. **Protect the workflow configuration.** The Foundry's dot-folders are hidden directories that hold the configuration governing how agents work. GitHub Actions checks pull requests for changes to the contents of those folders and to architecture decision records. Changes to those protected files require approval from a designated human reviewer.
6. **Validate acceptance criteria in QA.** QA tests the acceptance criteria in a shared environment and records defects against the affected story, test case, and build.

## 🧭 Lessons from the Pilot

- **Trace implementation decisions back to Product.** In one code-owner review, the team discovered that a system-wide search had been narrowed to one data partition and recorded as a Product decision. The team added regression coverage for the expected search behavior.
- **Verify that work across pull requests fits together.** Two delivery slices passed their individual tests, and QA found that the drill-down they supported was unreachable from the dashboard. We proposed an explicit integration check for features delivered across multiple slices.
- **Measure the cost of running the workflow.** I removed redundant checkpoints and duplicate AI reviews and introduced ongoing monitoring for agent overhead. We used structured logs per feature during the pilot. I proposed tracking active work, time waiting for review or approval, and blocked time in pull request reporting.

## 📈 Outcomes

- **80% reduction in the orchestrator's AI token usage**, as reported in the November 30, 2026 milestone update.
- **Two additional engineering teams onboarded** by December 4. I held the SDLC handoff meeting in December.
- **Applied the intake and specification process to another workstream.** By December 18, I had completed intake for the first job browser feature, started its specification and implementation plan, and written the specification for the second feature.

## 🧰 Tooling

- **Agent-assisted engineering** — GitHub Copilot, Spec Kit, workspace-scoped repository indexes, and versioned specifications and plans.
- **Delivery and governance** — Azure DevOps for backlog and QA tracking, plus GitHub pull requests and GitHub Actions for review and repository controls.
- **Verification in the pilot** — .NET unit tests, bUnit component tests, a local Playwright end-to-end harness, and k6 performance testing.

## 🔐 Notes

This case study covers the pilot through December 23, 2026. Source code, product specifications, and internal workflow artifacts are private.
