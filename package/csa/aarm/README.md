# Autonomous Action Runtime Management (AARM)

Suite package for **Autonomous Action Runtime Management (AARM)** in the ZeroBias catalog. Autonomous Action Runtime Management (AARM) is an open specification for securing actions taken by AI agents at runtime. It is developed as a Cloud Security Alliance project, and defines what a system must do to intercept, evaluate, authorize and record agent actions before they execute.

## What it includes

| Component | What it is |
|---|---|
| AARM Core | Required (MUST) capabilities, from pre-execution interception to identity binding. |
| AARM Extended | Additional (SHOULD) capabilities such as semantic drift tracking, telemetry export and least-privilege enforcement. |
| Conformance | Requirements and a testing protocol for claiming conformance. |
| Threat coverage | Threat classes such as prompt injection, data exfiltration and memory poisoning. |

## Official resources

| Resource | Link |
|---|---|
| Website | https://aarm.dev/ |
| Specification | https://aarm.dev/spec |
| Source | https://github.com/aarm-dev/aarm |
| Working group | https://cloudsecurityalliance.org/research/working-groups/autonomous-action-runtime-management-aarm |

## Package

| | |
|---|---|
| npm | `@zerobias-org/suite-csa-aarm` |
| Package code | `csa.aarm` |
| Files | `index.yml` (suite metadata), `logo.svg` |
