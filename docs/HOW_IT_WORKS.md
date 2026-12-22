# How Scalify works

A high-level look at how Scalify turns a topic into a lab, a lesson and an interview.

## The learning loop

```mermaid
flowchart LR
    A[Your notes or a topic] --> B[Playable lab]
    B --> C[Mentors explain<br/>what changed and why]
    C --> D[Coding practice<br/>with a live judge]
    D --> E[Failure lab<br/>break it, defend it]
    E --> F[Voice interview<br/>with Siwi]
    F -->|mastery score| B
```

## Who does what

```mermaid
flowchart TB
    U([Student in the browser]) --> W[Web app<br/>WebGL labs, code editor, Siwi]
    W --> S[Scalify server]
    S --> G1[gemini-4-carbon<br/>notes to simulation]
    S --> G2[gemini-4-neon<br/>coach and professor]
    S --> G3[gemini-helium<br/>Siwi's questions, custom mentors]
    S --> G4[gemini-decision-2<br/>mastery judge]
    S --> J[Code judge<br/>Python and JavaScript]
    S --> V[ElevenLabs<br/>voices]
    S -.->|if Gemini is unavailable| F[Built-in engine]
```

## The pieces

**Concept labs.** Four simulations (physics, operating systems, economics, chemistry). Each lab measures what the student did, so feedback uses their own numbers rather than a generic answer.

**Notes to lab.** A PDF or a typed topic goes to gemini-4-carbon, which extracts the equations and returns three missions, two mentors and a simulation that opens next to the built-in labs.

**Mentors.** gemini-4-neon answers as a coach (what to change) and a professor (why it works). Students can also describe a mentor in one sentence and gemini-helium creates it.

**Coding practice.** Ten problems inspired by real systems, with hints, submission history and a judge that runs Python and JavaScript and reports tests passed.

**Failure lab.** Four large-scale systems that students overload, then defend with rate limits, queues and sandboxing, and test again.

**Siwi.** A voice interviewer that reads the student's code and test results. gemini-helium writes the questions, so they follow what the student actually did.

**Reliability.** If a Gemini call fails, a built-in engine answers instead, so a lesson never stops in the middle.

## Stack

Python and FastAPI on the server, SQLite for progress, plain JavaScript and WebGL (Three.js) in the browser, ElevenLabs for voices, packaged as one Docker container.

---

The source code is private. This page describes the design only.
