# cf-toolsuite home

The starting point for cf-toolsuite: documents, plus scripts that install and run `cf-butler`, `cf-archivist`,
`cf-hoover` and `cf-hoover-ui`. The services' own code is in their own repos.

## Where things are

| Path | What it is |
|---|---|
| `README.md` | How to use everything here |
| `docs/` | Guides and talks, as PDFs |
| `scripts/` | Install, remove and publish on a Cloud Foundry foundation |
| `footprints/local/` | Run the whole suite with Docker Compose |
| `footprints/local/support/` | Three small Spring Boot apps the local setup needs (Java 21, Maven) |
| `footprints/tas/config/` | Sample settings for a real foundation |

## Ask before running these

- `scripts/e2e-install.sh`, `scripts/e2e-uninstall.sh`, `scripts/switch-backend-to-mysql.sh`,
  `scripts/update-config-service-mirrors.sh` and `scripts/expose-actuator-endpoints.sh` change a real foundation.
- `scripts/publish-container-images.sh` publishes images to the public.
- `footprints/local/shutdown.sh` also removes unused Docker images, volumes and networks for the **whole computer**,
  not just this project.

## Rules

- This repo is public. Never commit a real foundation address, password, token or client secret. Real settings go in
  `/tmp/config` or in `footprints/local/docker/config/*.env`. Only the `.sample` files are committed.
- Git does not ignore those `.env` files, so stage files by name and check `git status` before you commit.
- Don't print passwords, or put them in examples.
- When a script changes, update its line in `README.md`.

## Check before a pull request

There is no CI build. Run what fits your change:

```bash
bash -n scripts/*.sh footprints/local/*.sh
(cd footprints/local/support && ./mvnw -q -B verify)
```

Work on a branch and open a pull request against `main`.
