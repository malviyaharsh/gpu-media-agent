# GPU Media Agent

An AI agent that runs its own GPUs for image generation, and a judge that checks every image before anything expensive happens.

- The agent **starts a GPU Endpoint, generates, and stops it** by itself, so nothing is left billing.
- For several options it runs **one Serverless Job** instead: one startup and one model load for all the images, and it stops on its own.
- **Limits live in code, not in the agent's instructions.** Asked for 6 options, the tool refuses and the agent sends 4.
- A separate **judge agent** compares each image with a brief ("must show", "must not show") and returns `PASS` or `RETRY` with a fix.
- A **gate in plain code** refuses to make a video from any keyframe that didn't get `PASS`.

Built on Nebius Serverless AI (spot H100, Sana) and Nebius Token Factory, with PydanticAI. Made during DataTalks.Club's [Production AI Agents for Generative Media](https://github.com/DataTalksClub/production-ai-agents-for-media-generation) course (Module 2).

## Notebooks

Each notebook was run end to end, and its outputs are saved.

| Notebook | What it shows |
| --- | --- |
| [`01-endpoint-agent.ipynb`](01-endpoint-agent.ipynb) | The agent starts a Sana Endpoint on a spot H100, draws a birthday card keyframe and stops the Endpoint |
| [`02-job-agent.ipynb`](02-job-agent.ipynb) | Keyframe options in one Serverless Job: the 4-option limit, run time and cost per image |
| [`03-judge-loop.ipynb`](03-judge-loop.ipynb) | The image judge: a shorter brief, 15 repeated verdicts, and the review loop with the no-video-without-PASS gate |

## Results

| | Result |
| --- | --- |
| Endpoint agent | 3 tool calls: `start_endpoint` → `generate_image` → `stop_endpoint` |
| Job agent | The 6-prompt call was refused (`ModelRetry`); the agent sent 4 prompts; 1 Job made 4 images |
| Cost | The Job ran 207 s: $0.119 at $2.07/h, about **$0.03 per image** |
| Shorter brief | 2 of 3 images passed: without "no text or logos" in the brief, an image with a corner signature passed too |
| Judge consistency | 15 of 15 verdicts matched the reference labels |
| One-batch limit | 2 reviews, both `RETRY`; the second batch and the video were refused, so no clip |

## What I learned

- **The judge only checks what the brief says.** In the Job's options, the image model dropped the bow from three bicycles and turned the bow into the handlebars on the fourth. A brief that asks only for "a bicycle with a bow" would pass that. Structure has to be in the checklist: "a complete bicycle with handlebars, and a bow tied around them".
- **Most of a Job's time is getting ready, not drawing.** 207 s in total, about 8 s of it generating, so batching options into one Job is what makes them cheap.
- **Spot GPUs get taken back.** The first Endpoint was preempted while it started; the run was stopped, the Endpoint deleted and a new one created. Every Endpoint and Job was deleted at the end.

## Run it

```bash
uv sync
cp .env.example .env   # NEBIUS_API_KEY (Token Factory) and BUCKET
```

You need the `nebius` CLI with a profile on a project that has H100s (eu-north1), and the AWS CLI with an access key for the bucket. Download the judge fixtures from [lesson 2.4](https://github.com/DataTalksClub/production-ai-agents-for-media-generation/blob/main/02-multi-agent-media-workflows/04-judge-loop.md) into `judge-fixtures/`.

`gen.py`, `agent_utils.py`, `gpu_utils.py` and `job_gen.py` are the course's lesson files, unchanged (MIT, © 2026 Nebius and DataTalks.Club).
