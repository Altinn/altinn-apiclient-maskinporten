# Agents

An agent for developing this library, run with `agentctl` from
[digdir/digdir-agents](https://github.com/digdir/digdir-agents). Its README says how to install `agentctl` and how it
works.

`altinn-apiclient-maskinporten-dev`, in [`minimal/`](minimal), has the .NET SDK CI uses. It builds, tests and packs the
library as [CI](../.github/workflows/ci-nuget.yml) does, runs SampleWebApp against Maskinporten's test environment, and
opens pull requests. It has no browser or desktop, which the library does not need.

| Variant    | Image and checkout                                                    |
| ---------- | --------------------------------------------------------------------- |
| default    | The published image and a fresh clone                                 |
| `worktree` | The published image with this checkout mounted read-write             |
| `build`    | The image built from this checkout, to try a change to the Dockerfile |

[`.github/workflows/agents-images.yaml`](../.github/workflows/agents-images.yaml) builds the image from
[`Dockerfile`](Dockerfile) on amd64 and arm64, runs [`smoke.sh`](smoke.sh) in it, and publishes
`ghcr.io/altinn/altinn-apiclient-maskinporten/agent-minimal:latest` from `main`.

## Setting it up

1. Install `agentctl` and run `agentctl claude login`.
2. Give the agent a GitHub account with `agentctl github login default`, unless `agentctl github list` already shows
   a `default` login. Sign in as a GitHub user made for agents, or create a fine-grained token for
   Altinn/altinn-apiclient-maskinporten with Contents and Pull requests read and write. The token stays on your
   machine: the agent sees a placeholder, which the host replaces only in requests to GitHub, and Git commits as the
   account. The agent clones the repository with it at boot.
3. Run `agentctl setup` from this checkout and choose `altinn-apiclient-maskinporten-dev`.

An environment file from before, `minimal/.env`, is no longer read: run `agentctl update` in this checkout to store
what it holds and delete it.

## A Maskinporten test client

To let the agent run SampleWebApp against Maskinporten, give it a client in Maskinporten's **test** environment. Never
give it a production key. The library signs with the key in its own process, so the key cannot stay on the host as
the GitHub token does: it is stored in the agent, readable by everything that runs there. Set it over SSH, so it never
passes through a session:

```sh
agentctl ssh altinn-apiclient-maskinporten-dev
cd ~/code/altinn-apiclient-maskinporten
dotnet user-secrets set --project samples/SampleWebApp MaskinportenSettingsForSomeExternalApi:ClientId <client id>
dotnet user-secrets set --project samples/SampleWebApp MaskinportenSettingsForSomeExternalApi:Scope <scope>
dotnet user-secrets set --project samples/SampleWebApp MaskinportenSettingsForSomeExternalApi:EncodedJwk <base64 JWK>
```

For the system user example, set the same under `MaskinportenSettingsForSystemUserExample:`, and its `Kid`.
[`samples/SampleWebApp/README.md`](../samples/SampleWebApp/README.md) describes the settings. Without them, the agent
runs every other check and says it skipped the live run.
