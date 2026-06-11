<a href="https://livekit.io/">
  <img src="./.github/assets/livekit-mark.png" alt="LiveKit logo" width="100" height="100">
</a>

# LiveKit Agent Quickstart (Python)

A minimal, working example of how to **set up, run, and deploy** a voice AI agent on [LiveKit Cloud](https://cloud.livekit.io/) using [LiveKit Agents for Python](https://github.com/livekit/agents).

This repo is meant as a reference for getting from zero to a deployed agent with the fewest steps. The agent itself is a simple voice assistant in [src/agent.py](src/agent.py) — extend it as you like.

What's included out of the box:

- A voice AI pipeline built on [LiveKit Inference](https://docs.livekit.io/agents/models/inference) (LLM + STT + TTS, no separate provider keys needed)
- [Turn detection](https://docs.livekit.io/agents/logic/turns/turn-detector/) and [background voice cancellation](https://docs.livekit.io/transport/media/noise-cancellation/)
- A production-ready `Dockerfile` for [deployment to LiveKit Cloud](https://docs.livekit.io/deploy/agents/)

## Prerequisites

- **Python 3.10–3.14**
- **[uv](https://docs.astral.sh/uv/)** for dependency management
- **[LiveKit CLI](https://docs.livekit.io/intro/basics/cli/) (`lk`)** v2.15.0+ — used for auth, env, and deployment
- A free [LiveKit Cloud](https://cloud.livekit.io/) account
- **PortAudio** — only needed for `console` mode (talking to the agent through your local mic/speakers):
  - Linux: `sudo apt install libportaudio2`
  - macOS: `brew install portaudio`
  - Windows: bundled with `sounddevice`, no action needed

Install the LiveKit CLI:

```bash
# macOS
brew install livekit-cli
# Linux
curl -sSL https://get.livekit.io/cli | bash
# Windows
winget install LiveKit.LiveKitCLI
```

## Setup

Clone the repo and install dependencies:

```bash
git clone https://github.com/Aznair25/lk-agent-quickstart.git
cd lk-agent-quickstart
uv sync
```

Authenticate with LiveKit Cloud and write your project credentials to `.env.local`:

```bash
lk cloud auth
lk app env --write --destination .env.local
```

This populates `LIVEKIT_URL`, `LIVEKIT_API_KEY`, and `LIVEKIT_API_SECRET`. (See [.env.example](.env.example) for the expected variables.)

Finally, download the local models the agent needs (Silero VAD + turn detector) before the first run:

```bash
uv run python src/agent.py download-files
```

## Run locally

**Talk to the agent in your terminal** (requires PortAudio, see Prerequisites):

```bash
uv run python src/agent.py console
```

**Run as a worker** for use with a web/mobile frontend or telephony:

```bash
uv run python src/agent.py dev
```

To connect a UI, pair it with a [frontend starter app](https://docs.livekit.io/frontends/) (e.g. [agent-starter-react](https://github.com/livekit-examples/agent-starter-react)) or add [telephony](https://docs.livekit.io/telephony/).

## Deploy to LiveKit Cloud

This repo includes a working `Dockerfile`, so deployment is two commands.

First deploy — creates the agent on LiveKit Cloud and writes its ID to `livekit.toml`:

```bash
lk agent create
```

Subsequent deploys — pushes your latest code:

```bash
lk agent deploy
```

Check status and stream logs:

```bash
lk agent status
lk agent logs
```

See the [deploying to production](https://docs.livekit.io/deploy/agents/) guide for rollbacks, scaling, and CI-based deploys.

## Tests and evals

```bash
uv run pytest
```

Built on the LiveKit Agents [testing & evaluation framework](https://docs.livekit.io/agents/start/testing/).

## Self-hosting

You can run against a self-hosted LiveKit server instead of LiveKit Cloud. In that case you'll need to swap LiveKit Inference for [model plugins](https://docs.livekit.io/agents/models/#plugins) and remove the LiveKit Cloud noise cancellation plugin. See the [self-hosting guide](https://docs.livekit.io/transport/self-hosting/local/).

## License

MIT — see [LICENSE](LICENSE).
