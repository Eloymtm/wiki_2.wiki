# Getting Started

The project lives in [h.i](https://github.com/FEUP-MEIC-DS-2026-27/h.i). Work from `federation-value-areas` for both the Docker stack and the frontend workspace. The [repository quick start](https://github.com/FEUP-MEIC-DS-2026-27/h.i#run-the-integrated-application-locally) is the reference for commands and environment settings.

## Run the integrated platform

Use Docker with Compose v2. Copy the repository’s `.env.example` to `.env` in `federation-value-areas`, configure the image tags and local settings, and follow the quick start for GitHub Container Registry access. Compose builds some components from `h.i` and pulls others as published images. The shell is the default browser entry point at [http://localhost](http://localhost), on host port 80. Service addresses inside Docker use the Compose service names.

Use the [authentication guide](https://github.com/FEUP-MEIC-DS-2026-27/h.i/blob/main/federation-value-areas/docs/authentication.md) to enable local sign-in. For deployment, see the [HTTP VM script](https://github.com/FEUP-MEIC-DS-2026-27/h.i/blob/main/federation-value-areas/scripts/deploy.sh) or the [HTTPS authentication overlay instructions](https://github.com/FEUP-MEIC-DS-2026-27/h.i/blob/main/federation-value-areas/docs/authentication.md#https-deployment-option).

## Work on the frontends

Use Node.js 24 and pnpm 11.25.0. From `federation-value-areas`, run `pnpm install --frozen-lockfile` and `pnpm dev`. The shell’s development server uses [http://localhost:3000](http://localhost:3000), and the standalone value area dev servers use ports 3001–3004. The in-repository VA4 frontend is a contract stub. Use the [Strategic Alignment repository](https://github.com/FEUP-MEIC-DS-2026-27/Strategic_alignment) for the real VA4 app, dependencies, and local builds.

- [Feature team integration guide](https://github.com/FEUP-MEIC-DS-2026-27/h.i/blob/main/federation-value-areas/docs/integration.md) covers remote contracts, publishing, and gateway routes.
- [CI and runner guide](https://github.com/FEUP-MEIC-DS-2026-27/h.i/blob/main/federation-value-areas/docs/ci.md) covers automated checks and troubleshooting.
- [Value Areas](Value%E2%80%90Areas) links the service contracts and area-specific instructions.
