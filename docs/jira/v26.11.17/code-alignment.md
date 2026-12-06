# code-alignment — jotp v26.11.17

Standing: PASS

## Identity
- Path: `/Users/sac/jotp`
- Branch at generation: validate-fault-tolerance
- HEAD: ec9dde32f597362bdd625c9470acf3e1d6c92356
- Tracked files: 2353
- Tracked docs markdown: 584

## Build manifests (tracked at the commit above)
- `pom.xml`
- `Makefile`
- `Justfile`
- `Dockerfile`
- `ggen.toml`
- `CLAUDE.md`
- `README.md`

## Top-level layout (tracked file counts)
- `.`: 98
- `.claude`: 3
- `.github`: 28
- `.idea`: 1
- `.mvn`: 6
- `act-universal-template`: 14
- `benchmark-results`: 93
- `benchmark-site`: 227
- `bin`: 4
- `books`: 62
- `docker`: 16
- `docs`: 920
- `examples`: 4
- `guard-system`: 2
- `helm`: 33
- `k8s`: 22
- `otel`: 2
- `queries`: 11
- `schema`: 9
- `scripts`: 42
- `spring-boot-integration`: 3
- `src`: 639
- `templates`: 112
- `tools`: 2

## Prior doc waves
- `docs/jira/v26.9.19`
- `docs/jira/v26.11.16`

## Falsifiers
- Any tracked path above absent at HEAD, or a count differing from `git ls-files`.
- HEAD sha not equal to or an ancestor of the live HEAD.

## Acceptance
```bash
python3 ~/zcode-cli/scripts/docs_v261117.py validate /Users/sac/jotp
```
Expected: exit 0 and `PASS`.

## See Also
- `~/zcode-cli/scripts/docs_v261117.py`
