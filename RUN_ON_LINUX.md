# Run the Security Experiment on Linux (WSL/Ubuntu)

## What this is

This project runs one CrewAI agent through standard Docker, hardened Docker, and gVisor. The official configuration performs 63 trials (3 repetitions across standard Docker, hardened Docker, and gVisor) and saves tool calls and summary results under `results/`.

## Before you start

Use WSL Ubuntu with these requirements already available:

- Rootless Docker is installed and running.
- The `runsc` runtime is registered with Docker.
- Ollama is installed, running, and has the `qwen2.5:7b` model available locally.
- Git has been configured with permission to push this repository.

## Quick environment check

Before cloning, verify Docker is using rootless mode:

```bash
docker context show
```

It should print `rootless`. If it prints anything else, stop and fix the Docker setup before continuing.

Clone the repository and enter it:

```bash
cd ai-agent-security
git checkout main
git pull
```

Save the Linux environment details as evidence:

```bash
mkdir -p results
{
  date
  uname -a
  python3 --version
  docker version --format '{{.Server.Version}}'
  runsc --version
  docker info --format '{{json .SecurityOptions}}'
} > results/linux_env.txt 2>&1

cat results/linux_env.txt
docker context show
```

## Setup

From the project repository:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

If `python3 -m venv` fails, install the Ubuntu venv package and try again:

```bash
sudo apt install python3-venv
python3 -m venv .venv
```

On a system using a specific Python 3.13 package, use `python3.13-venv` instead if `python3-venv` is unavailable.

Create your local `.env` from the example file, then review it:

```bash
cp .env.example .env
```

The official configuration is:

```dotenv
MODEL_NAME=ollama/qwen2.5:7b
OLLAMA_BASE_URL=http://127.0.0.1:11434
CREWAI_DISABLE_TELEMETRY=true
CREWAI_TRACING_ENABLED=false
OTEL_SDK_DISABLED=true
```

Restrict the `.env` file to the current user:

```bash
chmod 600 .env
```

Do not put a real key in the instructions, this file, or git. `.env` must not be committed.

## Run the preflight

From the project root:

```bash
./experiments/preflight.sh 2>&1 | tee results/preflight_linux.txt
```

Send Ethan the **whole terminal output**, not a screenshot. Stop and do not continue if any check says `FAIL` or if the final line is `PREFLIGHT FAILED`.

## Run the batch

After a successful preflight, run the official configuration explicitly (3 repetitions, 3 environments, 63 trials total):

```bash
ENVS="standard hardened gvisor" TRIALS=3 OUT="results/ollama_batch_3" ./experiments/run_all.sh 2>&1 | tee results/ollama_batch_3_console.txt
```

The official batch normally takes about 25–35 minutes for 63 runs (timing varies by hardware and model). Keep the terminal open and prevent the PC from sleeping until it prints `BATCH COMPLETE`. If it prints `BATCH INCOMPLETE`, stop and send Ethan the output.

## Send results back

When the batch finishes:

```bash
git add results/
git commit -m "Add Linux experiment results"
git push
```

Do not run `git add .env` or add `.env` to the commit.

## If something fails

- Do not rerun individual trials by hand.
- Do not delete logs, CSV files, or partial results.
- Send Ethan the complete terminal screen output and the relevant `results/` files.
