# .claude/architecture.md — repo ci-templates/

# Mapa de abstracciones y anti-patrones del repo ci-templates.
# Generado por discover-project (VIT-28 / K3a) — 2026-09-29. Este repo nació
# sin seed (no figura en el manifest raíz — hallazgo VIT-23 §2): generado
# completo contra código. Punto de partida — el board lo corregirá.

## Qué es este repo

Biblioteca de templates GitLab CI compartidos. No corre pipelines propios
(`.gitlab-ci.yml:5-6` → `workflow: when: never`, con job placeholder `noop`
:11-13 que GitLab exige para validar la config). Cada repo del proyecto hace
`include` de UN template según su tipo; los cambios commiteados a `master`
de acá se propagan al siguiente run de los 16 repos consumers.

## Patrones base (reutilizar, no reinventar)

| Patrón | Ubicación | Cuándo usar |
|--------|-----------|-------------|
| Template por tipo de repo | `templates/{microservice,package,infra}.yml` | Un repo nuevo del proyecto NO escribe su CI: setea variables y hace include del template que corresponda |
| Configuración por variables con defaults | `microservice.yml:33-38` (`PYTHON_VERSION: "3.11"`, `PACKAGES: ""`, `SERVICE_HEALTH_PATH: "/health"`) | Toda variación entre repos va por variables del `.gitlab-ci.yml` consumer, nunca fork del template |
| Service containers para deps de test | `microservice.yml:56-64` (postgres:16 + nats:2.10 --jetstream + redis:7) | Los tests corren contra deps REALES, no mocks — espejo del mock_policy del proyecto |
| Deploy por environments de GitLab | `microservice.yml:211-216` (`environment: dev/${CI_COMMIT_REF_SLUG}`, `auto_stop_in: 3 days`, `on_stop: undeploy:dev`) | Cualquier entorno efímero nuevo usa environments con auto_stop y stop job |
| Deploy con rollback automático | `microservice.yml:273-295` y `:368-390` (guarda PREV_IMAGE, si health check falla restaura) | Todo deploy nuevo (job o template) incluye: pull → backup imagen previa → up → health check 12×5s → rollback si falla |
| Deploy = actualizar ${SVC}_IMAGE en .env | `microservice.yml:236-245` (sed/append en `${DEPLOY_DIR}/.env.${ENV_NAME}`) | El deploy NO reescribe compose: cambia la variable de imagen y hace `up -d --no-deps --no-build` del servicio |
| Cache de venv por ref | `microservice.yml:80-85` (key `${CI_PROJECT_NAME}-py${PYTHON_VERSION}-${CI_COMMIT_REF_SLUG}`) | Jobs Python con install pesado: cachear `.venv/` |
| Paquetes clonados a vendor/ | `microservice.yml:89-103` (clone depth=1 con `CI_CLONE_TOKEN`) | Dependencias entre repos: clonar a `vendor/` y `pip install -e`; el build usa `--build-arg PKGS=vendor` |
| Test:integration manual y no bloqueante | `microservice.yml:133-153` (`when: manual`, `allow_failure`, exit 5 de pytest = OK) | Integración nunca bloquea el pipeline del MR |

## Estructura de módulos

```
ci-templates/
├── .gitlab-ci.yml              # Sin pipeline propio: workflow when:never + noop placeholder (:5-13)
├── templates/
│   ├── microservice.yml        # Para los 10 microservicios: test → build → deploy (:28-31)
│   ├── package.yml             # Para los 5 packages: test → trigger downstream (:20-22)
│   └── infra.yml               # Para el repo infra: validate → migrate → sync (:21-24)
├── scripts/                    # Vacío (residual)
└── .claude/                    # Kit agencial (settings + skills symlink + este manifest)
```

## Los 3 templates (interfaces públicas)

| Template | Consumer | Stages | Jobs y reglas clave |
|----------|----------|--------|---------------------|
| `microservice.yml` | 10 microservicios | test, build, deploy | `lint` :45 (ruff, warnings=error), `test` :53 (pytest -m "not integration", coverage, junit), `test:integration` :133 (manual, allow_failure), `build` :155 (dind insecure-registry, cache-from latest, tags sha+latest+branch), `deploy:dev` :209 (branches ≠ master, health 12×5s, rollback), `undeploy:dev` :300 (manual), `deploy:prod` :333 (solo master, on_success, rollback) |
| `package.yml` | 5 packages | test, trigger | `lint` :33 (solo si hay `[tool.ruff]` en pyproject), `test` :45 (pytest si hay tests/), `trigger-downstream` :89 (solo master: dispara pipeline de cada servicio en `DOWNSTREAM_SERVICES`) |
| `infra.yml` | repo infra | validate, migrate, sync | `validate:compose` :33 (docker compose config con overlays services+deploy), `migrate:dev` :55 (postgres efímero + clona 7 repos + `alembic upgrade head`, branches ≠ master, allow_failure), `migrate:prod` :90 (manual solo master, SSH a deploy host), `sync:deploy-files` :125 (rsync --delete excluyendo `.env*`, `*.override.yml`, `alertmanager/secrets*`) |

## Variables de grupo requeridas (configuradas una vez en GitLab)

`DEPLOY_SSH_KEY` (base64), `DEPLOY_HOST`, `DEPLOY_USER`, `REGISTRY`,
`CI_CLONE_TOKEN`, `DB_PASSWORD`, `DB_PASSWORD_DEV` — documentadas en los
headers de cada template (microservice.yml:17-20, infra.yml:11-16).

## Contratos

- Cada template es un CONTRATO: nombres de jobs, stages y variables que los
  consumers setean. Renombrar/eliminar cualquiera es breaking change para los
  repos afectados (microservice: 10, package: 5, infra: 1 — lista verificada
  por grep en el manifest de este repo, sección boundaries.consumers).
- Este repo NO consume contratos de otros repos (no hay includes cruzados,
  no hay NATS, no hay DB).
- Cambiar acá = cambiar el CI de otros repos SIN tocar sus repos: todo MR a
  master necesita revisión consciente del blast radius y, idealmente, un
  pipeline canary de un repo consumer antes del merge.

## Anti-patrones

- NO agregar pipeline propio al repo (el `workflow: when: never` es
  intencional — es biblioteca, no servicio).
- NO renombrar jobs/variables de un template sin auditar los 16
  `.gitlab-ci.yml` consumers (contract-check obligatorio en este repo).
- NO duplicar entre templates la lógica que pueda vivir en el script de
  deploy: los 3 templates comparten el patrón ssh+heredoc; si se extrae, que
  sea una mejora deliberada del contrato, no un refactor casual.
- NO pushear directo a master: los consumers hacen `include ... ref: master`
  — un commit directo a master despliega cambios de CI a todo el proyecto sin
  MR (branch + MR siempre).
- NO introducir dependencias de imágenes no fijadas por tag (todas las
  imágenes usan tags concretos: `docker:24`, `postgres:16-alpine`,
  `python:${PYTHON_VERSION}-slim`, `alpine:3.19`).
- `scripts/` vacío: no dejar scripts sueltos acá — los helpers de CI van
  inline en los templates o a los repos dueños.
