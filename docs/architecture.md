# How Hushfluff Tales works

A simplified view of how a parent's request becomes an illustrated, narrated story.

```mermaid
flowchart TD
    A[Parent chooses a world, theme, language and narrator] --> B[API checks sign-in and reserves allowance]
    B --> C[Story job is created]
    C --> D[Code picks fresh story ingredients]
    D --> E[Gemini writes the story]
    E --> F{Usable text in the correct script?}
    F -- No --> G[Retry once]
    G --> F
    F -- Still failing --> H[Return the allowance]
    F -- Yes --> I[Story is ready to read]
    I --> J[Cover illustration is added]
    I --> K[Parent taps Listen]
    K --> L[Narration is generated in short pieces]
    L --> M[Playback starts while the rest is made]
```

## Design choices

**Text comes first.** The story can be read as soon as the text is ready. If the illustration fails, the story still works.

**Background jobs do the slow work.** The API responds quickly, then event-driven functions generate the text, picture and audio. The apps update live as each part arrives.

**Audio is made only when requested.** This avoids paying for narration nobody plays. Finished audio is stored and reused.

**Web and mobile share one backend.** Both use the same accounts, stories and rules, so a family sees the same library on either.

**The server controls what matters.** The apps cannot write stories or usage counts directly. Only the backend can.
