# lima-engine-ci

Builds Lima's browser engine: Firefox plus Lima's commits from
[hosfeldli/lima-gecko](https://github.com/hosfeldli/lima-gecko), compiled for
Apple silicon Macs.

This repository holds only `.github/workflows/engine.yml`. Each run:

1. starts a single-use Google Cloud VM with no service account, no inbound
   network access and an 8-hour limit;
2. registers a GitHub runner that can take this one job and nothing else;
3. compiles the requested lima-gecko commit;
4. writes the engine once to a private bucket, where it can't be replaced;
5. deletes the VM, whatever happened.

Runs start only from Lima's upkeep workflow or by hand. Pull requests never
run on these machines. The VM holds no secrets: Lima's release workflow adds
API keys to the packaged app, never to the engine.

The reviewed copy of the workflow lives in hosfeldli/lima at
`browser/engine-ci/engine.yml`; see `docs/architecture/source-pipeline.md` there.
