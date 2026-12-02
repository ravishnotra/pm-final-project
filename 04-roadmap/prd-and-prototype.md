# PRD & Prototype Sprint (Module 4)

## Pick & scope with MoSCoW
- **The “Now” feature I’m scoping (name + one-line core description):** | B1 One-Click Compliance Checklist | 5 | 2 | Quick Win | Now | Directly removes the largest measured compliance bottleneck (14.6 min) and best supports the pilot goal of reducing exception-resolution time. |
- **My finalized Must-Haves (after overriding the AI):** Pre-fill all available compliance fields using existing route, driver, vehicle, and order data to eliminate manual entry and reduce the largest source of compliance friction.
Provide a single-screen compliance checklist so Coordinators can complete compliance without navigating between multiple workflows.
Clearly highlight missing or invalid compliance information so issues can be resolved immediately during exception handling.
Validate all mandatory compliance requirements before submission to prevent incomplete records and downstream operational delays.
Enable one-click submission once required items are verified to minimize completion time for mandatory compliance activities.
Save compliance status directly to the route/order record so all stakeholders can immediately see completion status without additional follow-up.
Ensure the workflow works on mobile devices to support field-based operational use cases.
- **What I demoted from Must → Should/Won’t, and why:** I deliberately removed anything focused on reporting, AI, training, analytics, or platform redesign. The pilot succeeds only if it proves that compliance can be completed significantly faster with fewer manual steps. Everything else is optimization or scope creep.

## Generate your Simplified PRD
- **One thing my PRD makes explicit that a vague brief would have missed:** The system must never generate or guess missing compliance information. Any unknown field must be clearly flagged and require user confirmation before submission.

## Prompt-to-prototype sprint
- **Where did the prototype reveal a gap in my PRD logic? (what I had to update):** The prototype exposed that "one-click submission" is impossible unless the system clearly handles missing required data before the user reaches the final step.

In the prototype walkthrough, the Insurance Policy field was intentionally missing. Although the PRD specified pre-filled fields and one-click submission, it did not explicitly define how missing compliance information should be surfaced, validated, and resolved within the workflow.
- **My prototype, as a link or a screenshot (publish or share from your tool; in Lovable that is Share → Share Preview, in Bolt Publish → Web. No share URL? Screenshot the working flow):** My prototype: Screenshot of the working One-Click Compliance Checklist prototype showing:

Compliance Entry Point (route summary + Review Compliance CTA)
Compliance Checklist (pre-filled fields, missing-data validation, one-click submit)
Success Confirmation (Compliance Completed state and return-to-exception workflow)

If your instructor requires a link instead of a screenshot, use the share URL from your design tool and replace the text above with that URL.

For the GitHub submission, the prototype is associated with prd-and-prototype.md in pm-final-project/04-roadmap/prd-and-prototype.md.

Suggested screenshot filename: one-click-compliance-checklist-prototype.png

Caption:

High-fidelity prototype demonstrating a streamlined compliance workflow that reduces manual data entry, highlights missing information, and enables one-click compliance submission for faster operational exception resolution.
