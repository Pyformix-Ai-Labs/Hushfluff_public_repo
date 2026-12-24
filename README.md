# Hushfluff Tales

**Personalised AI bedtime stories where your child is the hero: written, illustrated and read aloud in 11 languages.**

[How it works](docs/architecture.md) · [Status](#status) · [Request code access](#source-code-access)

![Hushfluff Tales home page](screenshots/web-home.png)

> This repository is a project showcase. The full source code is in a private repository, and **reviewers can see it on request**. See [Source code access](#source-code-access).

## The idea

Bedtime stories matter, but at the end of a long day many parents run out of energy or ideas. Families who speak more than one language can also struggle to find good stories in the language they use at home.

Hushfluff creates a new, calm story around a child's name, age and interests. A parent can read it aloud, or tap Listen and follow along together.

## What it does

- **Makes the child the hero.** Stories are shaped by the child's profile and the world, theme and length the parent picks, for ages 2 to 12.
- **Works in 11 languages:** English, Spanish, German, Russian, Indonesian, Filipino, Hindi, Tamil, Telugu, Malayalam and Kannada.
- **Illustrates each story** with its own cover.
- **Reads aloud** with four AI narrators: Mama, Papa, Grandma and Grandpa. These are AI voices, not recordings of family members.
- **Highlights each sentence** as it is read, so children can follow the words.
- **Keeps a library** of stories for each child, alongside a set of featured stories.

![The four AI narrators](screenshots/web-narrators.png)

## Engineering highlights

**Stories that don't repeat themselves.** Asking a language model to "avoid repeating" ideas was not reliable: similar names, animals and openings kept coming back. Now code picks those ingredients first, checking them against the child's earlier stories, and the model concentrates on the writing.

**Narration that starts before it is finished.** Audio is generated in short pieces, in parallel, and playback begins while later pieces are still being made. Finished audio is saved, so replaying a story does not generate it again.

**Checks for multilingual text.** Models sometimes switch alphabet partway through a story. Each story is checked for the correct script and retried if it fails. A child's name is converted into each script once and saved, so its spelling stays the same.

**Fair usage limits.** Each request reserves its allowance in a database transaction, so simultaneous requests cannot overspend it. If generation fails, the allowance is returned, exactly once.

The story-writing logic is covered by more than 100 automated checks, with separate tests for the database access rules.

## Designed for children and parents

- Story instructions require gentle, age-appropriate writing with no violence and a calm ending.
- Families can only read their own profiles and stories, enforced by database rules.
- The app does not ask for a child's photo, voice recording or biometric data.

## Built with

| Area | Technology |
|---|---|
| Web | Next.js, React, TypeScript, Tailwind CSS |
| Mobile | Expo, React Native |
| Backend | Firebase Cloud Functions, Firestore, Google Cloud Run |
| Sign-in | Clerk |
| AI | Gemini models on Google Cloud for text, illustration and speech |
| Media storage | Cloudflare R2 |

## Status

| | |
|---|---|
| Web app | Built and launched; the public site is temporarily offline while hosting is paused |
| Android and iOS apps | Built, preparing for public release |
| Next | Automated safety checks on every story, and a parent review step |

## About the builder

Hushfluff Tales is designed and built by **Jenith Mani**, founder of Pyformix AI Labs, covering product, design direction, web, mobile, backend and AI.

## Source code access

The full application lives in a private repository. Reviewers can ask for:

- **read-only access** to the private repository, or
- **a live walkthrough** of the code and the app running locally.

To request either, please use the contact details in the application that linked you here.

---

© 2026 Jenith Mani, Pyformix AI Labs. All rights reserved. See [LICENSE](LICENSE).
