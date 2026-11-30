# Axiom Bee AI Inspection

> How can AI accelerate industrial inspection without hiding uncertainty or removing human accountability?

**Status:** Academic capstone prototype and publication-safe portfolio case study  
**Product area:** AI-assisted industrial inspection  
**Evidence type:** Implemented prototype behavior, prepared demo evidence, and proposed product metrics  
**My role:** Product lead and primary builder — I owned the product vision, workflow design, implementation, and demo delivery for my final-year project  
**Original project:** Final-year project; the implementation repository remains private while assets, model licensing, and Git history are reviewed

## Follow a completed inspection

A phone camera captured a printed crack photograph. The detector drew three overlapping boxes on one visible feature. Follow the selected frame through the overlay and evidence crops to see what the four-page report recorded and what a reviewer still needs to judge.

[View the inspection walkthrough](https://16arsal.github.io/axiom-bee-product-case-study/) · [Read the report](docs/inspection-report.pdf)

## Executive summary

- **Problem:** Industrial surface inspections create evidence across images, videos, operator observations, and reports. A detection model alone does not give a reviewer enough context to understand what happened, judge uncertainty, or trace a conclusion back to its source.
- **Decision:** Organize the product around an inspection **mission**, not around a model upload. Each completed mission preserves its input context, generated evidence, metadata, findings, and report for human review.
- **Current outcome:** The prototype connects product discovery, authentication, inspection execution, mission review, PDF reporting, and aggregate analytics. It supports uploaded media and a phone-browser live capture path while documenting the limits of the model, storage, authentication, and live workflow.

## 1. User and decision context

The primary user is an inspection operator or reviewer who needs to answer three questions:

1. What was inspected?
2. What evidence supports the result?
3. Is the result reliable enough to act on, or does it need further review?

The costly failure is not merely a missed detection. It is an apparently confident result with weak provenance, incomplete evidence, or no practical path for a human to challenge it.

## 2. Problem framing

| Dimension | Working definition |
| --- | --- |
| User job | Capture an inspection, review evidence, and produce a traceable record |
| Root problem | A model output alone is not an operational inspection workflow |
| Key constraint | Image quality, lighting, motion, overlap, and surface texture affect result quality |
| Riskiest assumption | Operators can capture evidence consistently enough for useful review |
| Non-goal | Autonomous safety certification or replacement of a qualified inspector |
| Trust requirement | Every result must remain connected to reviewable source evidence |

## 3. Evidence and assumptions

### Verified in the prototype

- A public product-discovery surface, signup/login flow, and authenticated portal.
- Three distinct inspection workflows for a focused image, deeper video evidence, and panorama review.
- Uploaded-media and phone-browser live capture paths.
- A mission ledger, mission details, saved evidence artifacts, generated PDF reports, and aggregate analytics.
- Explicit fallback behavior for demos when phone networking, HTTPS, camera access, or stitching quality is unreliable.

### Assumptions that still require field validation

- The target operator workflow reflects how inspections are performed in a real industrial setting.
- Confidence values and evidence presentation help reviewers make better decisions.
- The three modes match distinct user needs rather than adding avoidable complexity.
- A phone-browser capture path is a useful proxy for future industrial camera or drone integrations.

No production usage, customer adoption, safety improvement, or commercial outcome is claimed.

## 4. Alternatives considered

| Option | Benefit | Risk | Decision |
| --- | --- | --- | --- |
| Single upload-and-detect screen | Fastest to build and explain | Weak operational context and no durable review record | Rejected as the product model |
| AI-generated pass/fail decision | Simple output | Hides uncertainty and can encourage overreliance | Rejected; preserve human review |
| One generic workflow for all media | Lower interface complexity | Conceals meaningful differences between quick checks, frame evidence, and panorama capture | Rejected; use three explicit modes |
| Direct drone/industrial-camera integration | Stronger field realism | High integration cost before validating the core evidence workflow | Deferred |
| Browser-camera live capture | Low-cost way to test capture and finalization | Sensitive to network, lighting, motion, and device permissions | Selected as a prototype path |

## 5. Product decision and smallest useful release

The smallest useful release was not “run a crack detector.” It was a closed evidence loop:

```mermaid
flowchart LR
    A[Explain the product] --> B[Sign in]
    B --> C[Choose an inspection mode]
    C --> D[Upload media or start live capture]
    D --> E[Generate findings and evidence]
    E --> F[Save a mission record]
    F --> G[Human review]
    G --> H[Open or download report]
    F --> I[Aggregate analytics]
```

The mission is the product's organizing object. It connects execution, evidence, history, reporting, and analytics so the result does not disappear after a single model run.

## 6. Workflow and edge cases

### Mode 1 — focused image check

Best for a quick inspection of one image or one selected live frame. The product saves the selected source frame, detection output, evidence cards, metadata, and report.

### Mode 2 — video evidence review

Best when frame provenance matters. It prioritizes accepted frames and key evidence; a stitched context map is supporting material rather than the primary source of truth.

### Mode 3 — panorama inspection

Best for a broad visual summary. It requires stable, overlapping capture and is explicitly sensitive to motion, blur, lighting, and scene texture.

### Recovery and fallback

- If live phone capture fails, the operator can use uploaded media.
- If panorama stitching is unstable, the reviewer can fall back to preserved frames.
- If model evidence is weak, the result remains a review item rather than an automatic final decision.
- Prepared samples are appropriate for a demo, but must be labeled as prepared evidence.

## 7. Measurement framework

These are **proposed metrics**, not measured production outcomes.

| Metric type | Proposed measure | Why it matters |
| --- | --- | --- |
| Outcome | Time from capture start to reviewable mission | Measures whether the workflow reduces operational friction |
| Activation | Percentage of started inspections that create a complete mission | Reveals workflow and technical failure points |
| Trust | Percentage of missions with traceable source, metadata, evidence, and report | Measures evidence completeness |
| Quality | Reviewer confirmation, correction, or escalation rate | Shows whether output supports sound human judgment |
| Guardrail | Unsupported capture, failed stitch, or low-quality evidence rate | Prevents a fast but unreliable experience from looking successful |
| Learning | Mode usage and completion by inspection context | Tests whether three modes match real user needs |

Before any field pilot, the team would need a labeled evaluation dataset, reviewer agreement criteria, baseline inspection time, false-negative tolerance, and a clear escalation policy.

## 8. Product and technical execution

The implemented prototype uses a public site and authenticated portal as the management layer, with a dedicated execution workspace for the heavier inspection task. This separation kept the operational shell understandable while allowing faster iteration on the computer-vision workflow.

The implementation combines FastAPI, Jinja templates, a Gradio workspace, OpenCV, an Ultralytics YOLO model, SQLite-based authentication, filesystem mission storage, generated PDF reports, and optional cloud preparation. Those choices made the capstone demo feasible, but they are not presented as a production architecture.

## 9. Risks and responsible-product decisions

- **Human accountability:** The prototype assists review; it does not certify structural safety.
- **Model uncertainty:** Confidence should never substitute for evidence quality or domain review.
- **Capture bias:** Lighting, angle, blur, overlap, and surface texture may affect performance.
- **Privacy and access:** Per-user mission isolation and enterprise authentication are not complete.
- **Traceability:** The chosen source frame and derived artifacts must remain connected.
- **Deployment risk:** Live phone capture depends on HTTPS, network access, camera permission, and WebSocket forwarding.
- **Integration claims:** The current implementation is a browser-camera prototype, not a direct DJI or autonomous-drone integration.

## 10. Current limitations

- Mission storage is filesystem-based, and analytics scan saved mission folders.
- Mission ownership is not strictly partitioned per authenticated user.
- Authentication is suitable for a prototype, not an enterprise deployment.
- The portal and inspection workspace have different visual shells.
- Some core computer-vision and interface modules are large and would need decomposition.
- Panorama quality is capture-sensitive.
- Real-world performance, reviewer usefulness, and safety impact have not been validated.

## 11. What I would test next

1. Observe inspectors completing the current workflow and document their existing evidence and report process.
2. Test whether mission-based evidence reduces review time or missing-context questions.
3. Compare a single guided workflow with the current three-mode model.
4. Define capture-quality checks before invoking the detector.
5. Establish a reviewer correction and escalation loop.
6. Validate the workflow on representative, permission-cleared data before considering deeper hardware integration.

## Decision log

| Decision | Evidence or constraint | Tradeoff |
| --- | --- | --- |
| Make the mission the core object | Results must survive beyond a model run and remain reviewable | More storage and information architecture work |
| Preserve human review | Safety-sensitive results cannot rely on confidence alone | Less automation and a longer review flow |
| Separate portal and execution workspace | Faster prototype iteration and clearer task focus | Visual and navigation discontinuity |
| Use browser-camera live capture | Tests the live workflow without premature hardware integration | Less field realism and more browser/network variability |
| Treat stitched maps as supporting evidence | Stitch quality can vary significantly | Reviewers must inspect multiple artifacts |

## Publication and attribution note

This repository includes a case study and one approved demonstration from my final-year project. I was the product lead and primary builder, owning the product vision, workflow design, implementation, and demo delivery. The private implementation repository and its historical contents are intentionally not exposed; any third-party assets, model weights, datasets, or collaborator-owned material remain excluded unless their publication rights are separately verified.
