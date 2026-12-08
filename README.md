# AI Car Repair Assistant with Verified Outcomes

CS3151 Software Engineering, Effat University, Fall 2026 (Dr. Passent Elkafrawy)

**Team:** Anosha Kanwal (leader), Amira Atiah, Busra Suleymanoglu

## What this project is

When a car develops a fault, a driver in Saudi Arabia has to answer two questions before anything is repaired: which kind of workshop handles this problem, and will the workshop keep to the price it quoted. Existing apps stop at matching a driver to a shop. This system closes the loop with **verified outcomes**:

AI triage with a safety level → verified shops ranked by their record → a fixed price, an estimate or "inspect first" → extra work approved in the app → the price the driver paid → a 7-day "is it fixed?" check → shop scores and AI accuracy.

Shops are ranked by recorded outcomes, not star ratings, and the AI is held to account: when its accuracy for a specialty drops below 60%, the system raises its own threshold.

## Final submission

| Deliverable | File |
|---|---|
| Software Requirements Specification | [docs/CS3151_SRS_AI_Car_Repair_Assistant_Final.pdf](docs/CS3151_SRS_AI_Car_Repair_Assistant_Final.pdf) (editable: [.docx](docs/CS3151_SRS_AI_Car_Repair_Assistant_Final.docx)) |
| Code prototype | [prototype/index.html](prototype/index.html): see [prototype/README.md](prototype/README.md) for how to run it and a code map |
| Prototype video (narrated) | [media/CS3151_Prototype_Demo.mp4](media/CS3151_Prototype_Demo.mp4) |
| Pitching poster | [media/CS3151_Pitching_Poster_Final.pdf](media/CS3151_Pitching_Poster_Final.pdf) |

**Live prototype (real AI):** https://claude.ai/artifact/UXZm6xEDcv1iMqdiQcRmeV

## Running the prototype

- **With the real AI:** open the live link above while signed in to Claude.
- **Offline:** download [prototype/index.html](prototype/index.html) and open it in a browser. The AI is not available offline, so the app uses its degraded mode (the driver chooses the specialty); everything after that works.

The prototype covers the full loop for three roles (driver, workshop, admin). Section 11.3 of the SRS lists what it covers and what is simulated.

## Repository layout

```
docs/        SRS (PDF and Word)
prototype/   single-file web prototype (HTML, CSS, JavaScript) and its README
media/       demo video and pitching poster
archive/     earlier submissions from the project's first direction
```

The project's first direction (an AI-assisted service-request workflow) is kept in [archive/first-direction/](archive/first-direction/).
