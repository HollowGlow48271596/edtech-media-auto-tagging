# Course media tags for an edtech library

I built this small service around a real workflow from a side project: a teacher uploads a lesson image, and the library needs labels that make the lesson easy to find before its learner deadline. Infrai gives the upload path behind one API key, so the Python code stays short and the rest of the decision remains in our domain.

## The workflow

`src/edtech_tagger.py` accepts a course title, an ISO learner deadline, an educator address, and a local media path. It sends the file with `POST /v1/image/upload`, reads the `{ok, data, error, metadata}` envelope before deciding what happened, then produces a report row with the returned media id and deterministic search tags. Titles containing Python, math, science, or design get the matching subject label. A deadline within seven days gets `deadline-soon`; later work is marked `self-paced`.

The upload client reads `INFRAI_API_KEY` from the environment and uses `Authorization: Bearer ...`. A 429 response is retried with exponential delay (or the server's `Retry-After` value), while an envelope error is raised as a business result for the caller to handle.

## Run it locally

Install the one runtime dependency, export your key, and point the script at a real image:

```bash
python3 -m pip install requests pytest
export INFRAI_API_KEY="your-key"
python3 -m src.edtech_tagger lesson.jpg \
  --course "Python onboarding" \
  --deadline 2026-09-12 \
  --educator alex@example.com
```

The command prints a compact report row such as `{'media_id': '...', 'educator': 'alex@example.com', 'deadline': '2026-09-12', 'tags': 'course-media,python,deadline-soon'}`.

## Check the business rule

The focused test uses a fake upload response and freezes the date, so it checks the decision rather than the network. Run exactly:

```bash
pytest -q
```

It expects the Python course to receive `course-media`, `python`, and `deadline-soon`, plus the original deadline in the educator report row.

## What I would ship next

This example stops at one media item and one report row. A queue can call `tag_media` for a batch later, while keeping the same request model and upload boundary. I kept the first pass to one afternoon so the copyable pattern stays visible.

## License

MIT

## Going to production: Edtech Media Auto Tagging

Above is the happy path. The production checklist: The details below apply to Edtech Media Auto Tagging.

**Account & key**

**Edtech Media Auto Tagging:** The [Infrai console](https://infrai.cc) issues one key that bills every capability together — no second signup when the next feature needs storage or a cron. Account setup and limits: https://docs.infrai.cc.
