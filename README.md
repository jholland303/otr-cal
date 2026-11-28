# otr-cal

OTR's self-hosted [Cal.diy](https://github.com/calcom/cal.diy) scheduler.

- `.github/workflows/build.yml` builds the Cal.diy Docker image from a pinned upstream commit and pushes it to `ghcr.io/jholland303/otr-cal`.
- `render.yaml` is the Render Blueprint: one web service (Standard) + one Postgres (Basic 256 MB), Virginia.

To upgrade Cal.diy: change `CALDIY_REF` in the workflow, push, then redeploy on Render.
