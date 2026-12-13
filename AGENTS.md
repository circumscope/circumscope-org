# Circumscope Participate publisher

- This repository owns the Pages workflow and deployment history for [circumscope.org](https://circumscope.org/). Make website and shared UI changes in [circumscope-sites](https://github.com/circumscope/circumscope-sites).
- Use the source repository's publisher template when changing the workflow. Pin both reusable workflows and the resolver script to the same approved source revision. See the [deployment runbook](https://github.com/circumscope/circumscope-sites/blob/main/docs/deployment.md).
- Deploy and roll back through GitHub Actions. Keep repository guidance at the root. The Pages workflow publishes the selected app's static build from verified source.
