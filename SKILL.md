---
name: airflow
description: Trigger, monitor and debug Apache Airflow DAG runs (Airflow 2.x and 3.x) from the command line with `airflow-cli`. Use when asked to run or re-run a DAG, check whether a DAG run or task succeeded, read task logs, wait for a run, clear failed tasks, or pause/unpause a DAG.
---

# airflow-cli: Airflow from the command line

`airflow-cli` talks to the Airflow REST API. Credentials for each instance live in `$XDG_DATA_HOME/airflow-cli/auth.json`, and `airflow-cli` re-logs in by itself when a session expires. If a command says it isn't authenticated or a login failed, ask the user to run `airflow-cli auth <url>` (add `--insecure` for a self-signed certificate). It prompts for a username and password. Never ask for credentials in the chat.

`airflow-cli instances` lists the saved instances. With more than one, every command needs `-i <host or unique substring>`, for example `airflow-cli -i prod dags`. Pick the instance that owns the DAG. If you aren't sure which one that is, run `airflow-cli -i <name> dags <pattern>` against each.

## Running a DAG

Triggering, clearing, pausing and unpausing affect production pipelines. Confirm with the user before doing any of them unless they explicitly asked for it.

```bash
airflow-cli dags [pattern]                         # find the DAG id; shows paused state and schedule
airflow-cli trigger <dag> --wait                   # start a run, print task state changes, exit 0 on success, 1 on failure
airflow-cli trigger <dag> -c key=value -c '{"json": "conf"}' -m "why this run exists"
```

Without `--wait`, `trigger` prints only the run id. `trigger` warns when the DAG is paused, because a paused DAG's runs stay queued.

## Watching and debugging

```bash
airflow-cli runs <dag> [-n 20] [-s failed]          # recent runs, newest first
airflow-cli status <dag> <run>                      # run state plus every task's state, try number and duration
airflow-cli wait <dag> <run>                        # block until finished; exit 0 on success, 1 on failure
airflow-cli logs <dag> <run> <task>                 # log of the latest try
airflow-cli logs <dag> <run> <task> --try 1         # an earlier try; --map-index N for mapped tasks
airflow-cli logs <dag> <run> <task> -f              # stream until the task finishes
```

Run ids look like `manual__2026-12-04T10:00:00+00:00` or `scheduled__...`. Pass them as-is. When a run fails, `airflow-cli wait` and `airflow-cli trigger --wait` name the failed tasks. Read `airflow-cli logs` for each of them, starting from the end of the log.

Run states: `queued`, `running`, then `success` or `failed`. Task states also include `up_for_retry`, `upstream_failed` and `skipped`. An `upstream_failed` task didn't run itself, so look at the task that failed upstream.

## Re-running

```bash
airflow-cli clear <dag> <run> --dry-run             # preview: failed tasks of the run
airflow-cli clear <dag> <run>                       # clear them so the scheduler re-runs them
airflow-cli clear <dag> <run> -t <task> --all --downstream   # re-run one task and everything after it, whatever its state
airflow-cli pause <dag> / airflow-cli unpause <dag>
```

Add `--json` to `dags`, `runs`, `status` and `trigger` for machine-readable output. For anything else, `airflow-cli api <METHOD> <path> [json-body]` makes a raw authenticated request under the instance's API root (`/api/v1` on Airflow 2, `/api/v2` on Airflow 3). For example, `airflow-cli api GET /pools`.
