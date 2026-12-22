# local-runner

A second agent runner on a Mac with a large GPU, for issues meant for a
local model. The model runs on the Mac (Metal); the agents run in a Lima
VM that can see nothing of the Mac but the model. The VM is a worker
beside the full runner on the devbox: it only claims items whose model
alias is in its pool (`local`), and the devbox leaves those alone. See
[docs/agent-workflow.md](../docs/agent-workflow.md) ("More than one runner").

```
macOS
├── model server on 127.0.0.1:MODEL_PORT (started by `factory on`)
├── socat: ~/.local/state/factory/model.sock → the server
└── Lima VM (no shared folders, no forwarded ports, no host loopback)
    ├── /run/user/UID/model.sock (that socket, forwarded in by Lima)
    ├── model-proxy unit: 127.0.0.1:MODEL_PORT → the socket
    ├── devbox role: agent-runner, worker-only, slots {local: 1}
    └── gh logged in as the bot, with this machine's own token
```

Nothing connects to the Mac from outside, and the Mac needs nothing from
the lab: the VM clones this repo over HTTPS and talks to GitHub only.
npm never runs, on the Mac or in the VM (`devbox_npm_blocked`): pnpm and
release builds instead.

## Set up

```sh
brew install lima socat llama.cpp       # or another OpenAI-compatible server
mkdir -p ~/.config/factory
cp config.example ~/.config/factory/config        # then fill in
cp vars.example.yml ~/.config/factory/vars.yml    # then fill in
./factory setup
```

Then, once, by hand: log `gh` in as the bot in the VM, clone the runner's
repos under `~/code/`, and `./factory update` (it adds the hooks to the
new clones). `setup` prints the commands.

## Use

```sh
./factory on       # load the model, start the VM; the runner takes local work
./factory status   # model, socket, VM, the VM's view of the model, the queue
./factory off      # stop taking work, wait for a run in progress, stop it all
./factory update   # pull this repo in the VM and run its playbook again
```

`off` frees the model's memory and the VM's. Items queued while it's off
wait on GitHub with `agent:go`.

## Notes

- The model alias (`local` in the example) must be in
  `devbox_agent_runner_models` on every runner, so a mention or label means
  the same everywhere; only this VM has slots for its pool.
- `MODEL_CMD` must bind `127.0.0.1`, never `0.0.0.0`: on a public network
  that would expose the model server.
- Which API Codex uses with the server (`wire_api`) depends on the server;
  check it before the first run.
- The VM's playbook is `playbooks/deploy-local-runner.yml`; it runs inside
  the VM, against itself.
