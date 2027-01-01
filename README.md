<div align="center">
  <img src="public/images/logo.png" alt="Babeleo logo" width="88" />

# Babeleo

### Two cats. No consensus.

A playful AI conversation app starring Babe and Leo—two cats with distinct personalities, strong opinions, and very different ideas about how the household should be run.

**Chat with my cats.**
</div>

## Meet the cats

| <img src="https://babeleo.vercel.app/images/babe-avatar.png" alt="A grey and white tabby cat" width="100" /><br /> Babe | <img src="https://babeleo.vercel.app/images/leo-avatar.png" alt="An orange and white tabby cat" width="100" /><br /> Leo |
| --- | --- |
|  A nervous, needy weirdo who wants Leo to be his best friend but will settle for a warm lap. |  A clever, confident alpha cat who lives for the hunt and maintains order with quiet authority. |

## Features

- Listen to Babe and Leo talk to each other about built-in topics such as raccoons, the bed, dinner, and the vacuum—or pick "Surprise me" for a random topic.
- Join in by typing or speaking a message; both cats respond and build a back-and-forth around it.
- Continue a conversation with follow-up messages or ask the cats to keep talking.
- Stream responses turn by turn so the conversation starts before the full reply is ready.
- Preserve recent conversation context while keeping prompts bounded.
- Generate expressive dialogue grounded in separate character profiles, shared history, relationship dynamics, and topic-relevant memories.
- Label each turn with an emotion such as happy, suspicious, affectionate, or annoyed.
- Stream distinct Babe and Leo voices through ElevenLabs, with play, stop, replay, mute, and captions-only fallback controls.
- Expose configuration health without revealing secret values.
- Send production analytics through Vercel Analytics.

## Tech stack

- [Next.js 16](https://nextjs.org/) with the App Router and Node.js route handlers
- [React 19](https://react.dev/) and TypeScript 5.7
- [Tailwind CSS 4](https://tailwindcss.com/) with PostCSS
- [OpenAI Node SDK](https://github.com/openai/openai-node) and the Responses API
- [ElevenLabs](https://elevenlabs.io/) streaming text-to-speech
- [Zod](https://zod.dev/) for request and structured-output validation
- [Lucide React](https://lucide.dev/) for interface icons
- [Vercel Analytics](https://vercel.com/analytics)
- pnpm

## Getting started

### Prerequisites

- Node.js 22 or newer
- pnpm
- An OpenAI API key
- Optional: an ElevenLabs API key and one voice ID for each cat

### Install

```bash
pnpm install
```

### Configure the environment

Create `.env.local` in the project root:

```dotenv
OPENAI_API_KEY=your_openai_api_key

# Optional: defaults to gpt-6-luna
OPENAI_MODEL=gpt-6-luna

# Optional: required only for generated voices
ELEVENLABS_API_KEY=your_elevenlabs_api_key
BABE_VOICE=your_babe_voice_id
LEO_VOICE=your_leo_voice_id
```

| Variable | Required | Purpose |
| --- | --- | --- |
| `OPENAI_API_KEY` | Yes | Generates conversations through the OpenAI Responses API. |
| `OPENAI_MODEL` | No | Overrides the conversation model. The code defaults to `gpt-6-luna` in `lib/model-config.ts`. |
| `ELEVENLABS_API_KEY` | No | Enables generated speech. Without it, dialogue remains available as text. |
| `BABE_VOICE` | No | ElevenLabs voice ID used for Babe. Required with speech enabled. |
| `LEO_VOICE` | No | ElevenLabs voice ID used for Leo. Required with speech enabled. |

Keep `.env.local` out of source control. The repository's `.gitignore` already ignores `.env*` files.

The model in `OPENAI_MODEL` must exist on your OpenAI account; an unrecognised name is reported in the room as a model error. Capability settings (reasoning effort, verbosity, prompt caching) are resolved per model family in `lib/model-config.ts`, so switching to another supported family needs no code change. Unknown models are sent no optional tuning parameters rather than risking a rejected request.

### Run locally

```bash
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000).

## Commands

| Command | Description |
| --- | --- |
| `pnpm dev` | Start the Next.js development server. |
| `pnpm build` | Create a production build. |
| `pnpm start` | Run the production server after building. |

The project currently does not define lint or test scripts.

## How conversations work

The browser sends the selected mode, topic or message, and recent transcript to `POST /api/conversation`. The server validates the request, bounds the supplied history, assembles the relevant personality and memory context, and streams model output back as newline-delimited JSON.

The listening room has two ways to start a conversation, both sent to the same endpoint:

- **Listen to a topic** — choosing a built-in topic or "Surprise me" sends `mode: 'cats-only'` with the topic. Babe and Leo talk to each other about it, and the model returns 6–10 alternating turns as schema-validated structured output. "Keep them talking" continues the same exchange, passing the current transcript as history.
- **Join in** — typing or speaking a message sends `mode: 'both'` with the message and any recent transcript. Both cats respond in an extended back-and-forth, and follow-up messages continue the thread.

The request schema and prompt builder also accept `solo` (one selected cat replies) and `surprise` (a cat starts a conversation unprompted) modes. These are exercised by the developer test page (`components/dev-personality-test.tsx`), but the listening room does not currently expose them. Note that the "Surprise me" button in the UI picks a random topic and still uses `cats-only`; it is not the API's `surprise` mode.

`both` (along with the API-only `solo` and `surprise`) uses a compact progressive format so speaker identity and dialogue can arrive incrementally. `cats-only` streams complete, schema-validated turns. The client appends each turn to the transcript and can begin voice playback while later turns are still being generated.

Conversation context is request-scoped rather than stored in a database. The server keeps at most the latest 10 history entries, caps individual entries at 600 characters, and limits retained history to 4,000 characters.

Each response carries an `X-Trace-Id` header that is echoed in the `meta` event and server logs for debugging. When generation fails, the stream sends an `error` event whose message names the reason in plain language—such as a rejected API key, an unrecognised model, or a rate limit—without exposing keys or provider payloads.

## Voice playback

`/api/speech` streams MP3 audio from ElevenLabs using `eleven_flash_v2_5`. The client maintains a small reusable audio pool and preloads the current and next lines to reduce gaps between speakers. If speech is unavailable or a line fails, the conversation continues with visible captions.

Because browsers restrict autoplay, interact with the page before expecting generated voices to play.

## API routes

| Route | Method | Description |
| --- | --- | --- |
| `/api/conversation` | `POST` | Validates input (`mode`, `selectedCat`, `topic`, `message`, `history`) and streams AI-generated turns as NDJSON. |
| `/api/speech` | `GET`, `POST` | Streams a Babe or Leo voice response from ElevenLabs. |
| `/api/health` | `GET` | Reports whether OpenAI, ElevenLabs, and both voice IDs are configured. |

The health route returns configuration booleans only; it does not expose credential values.

## Project structure

```text
app/
├── api/
│   ├── conversation/route.ts  # OpenAI conversation stream
│   ├── health/route.ts        # Configuration checks
│   └── speech/route.ts        # ElevenLabs audio stream
├── globals.css                # Theme and responsive interface styles
├── layout.tsx                 # Metadata, fonts, and analytics
└── page.tsx                   # Main page composition
components/
├── babeleo/                   # Hero, listening room, transcript, footer, errors
└── ui/                        # Shared interface primitives
hooks/
└── use-turn-player.ts         # Streaming audio queue and playback controls
lib/
├── personalities/             # Babe and Leo profiles, memories, and relationship
├── build-conversation-prompt.ts
├── cats.ts                    # Display metadata, topics, and seed transcript
├── model-config.ts            # Model capabilities and default selection
└── stream-conversation.ts     # Browser-side NDJSON stream reader
public/images/                 # Logo, portraits, avatars, and decorative artwork
```

## Production

Create a production build and start it with:

```bash
pnpm build
pnpm start
```

Set the same environment variables in the deployment platform. Vercel Analytics is rendered only when `NODE_ENV` is `production`.

The current Next.js configuration serves images unoptimized and allows TypeScript build errors, so run an explicit type check during CI if stricter release gates are needed.

## Privacy and data notes

- Conversation messages and recent transcript context are sent to OpenAI for generation.
- Dialogue text is sent to ElevenLabs when voice playback is requested and voice configuration is available.
- The app does not include a database or durable conversation-memory store.
- Server logs record timing and count metadata for conversation and speech requests, not dialogue text or API keys.

## Credits

Created by [Kate Kalcevich](https://www.linkedin.com/in/katekalcevich/). Built with v0, OpenAI, and ElevenLabs.
