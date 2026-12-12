# circumscope.org

Independent GitHub Pages publisher for Circumscope’s participate website.

Application source, shared brand assets, components, and the reusable workflows live in [circumscope-sites](https://github.com/circumscope/circumscope-sites). This repository contains no duplicated site implementation.

CI checks for verified source every 15 minutes; GitHub may delay schedules. Run **Publish website** manually for immediate deployment. Its optional source_sha input accepts a complete commit from a successful source release. A manual rollback holds until a newer source release is verified.

The workflow and resolver are pinned to automation commit 10e937dd0f660bd3c70d9dd3cdc1c2d1f87898f1. Review both pins together when updating automation.

See the [deployment and recovery runbook](https://github.com/circumscope/circumscope-sites/blob/main/docs/deployment.md).
