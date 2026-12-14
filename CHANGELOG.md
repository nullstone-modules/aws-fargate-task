# 0.10.0 (Dec 14, 2026)
* Added `cpu_architecture` (`X86_64` or `ARM64`) to run tasks on Graviton. The default is blank, which emits no `runtime_platform` block, so existing task definitions are unchanged until it is set. Event-triggered tasks already run on platform version `LATEST`, which satisfies the 1.4.0 minimum for ARM64.

# 0.9.0 (Nov 28, 2026)
* App CPU, memory, running-task and compute-time charts are omitted when the cluster has Container Insights off (`container_insights_enabled` output of `aws-fargate` 0.10.0+ / `aws-existing-fargate` 0.6.0+): tasks started with RunTask have no free `AWS/ECS` equivalent. Event and capability metrics are unaffected. Clusters without the output behave as before.

# 0.8.0 (Oct 28, 2026)
* `log_reader` and `metrics_reader` outputs are no longer sensitive (upgraded `nullstone-modules/logs/aws` to `~> 0.3.0`), so stack members below Architect can view logs and metrics.

# 0.7.0 (Oct 2, 2026)
* Upgraded `nullstone-io/ns` provider to `~> 0.13.0`.
* Replaced `ns_env_variables` and `ns_secret_keys` with the layered `ns_env_layout`, `ns_env_values`, and `ns_env_platform_data` data sources to aggregate environment variables and secrets.
* Emitted the `env` platform data record, including the source of each variable and the Secrets Manager ARN of each managed secret.
* Reported the variables ECS injects into Fargate tasks (`AWS_REGION`, `AWS_DEFAULT_REGION`, `AWS_EXECUTION_ENV`) in the `cloud` layer of the `env` platform data record.
* Upgraded capability scaffolding to emit `capability` on capability outputs and `cap_prefixes`.

# 0.6.1 (Aug 28, 2026)
* Added base metrics to module outputs (`invocations` per event rule, `app/running_tasks`, `app/compute_time`, `app/cpu`, `app/memory`).

# 0.6.0 (Jul 27, 2026)
* Switched to OpenTofu.
* Upgraded providers.

# 0.5.1 (Jul 15, 2026)
* Added `image_repo_name` to capability `app_metadata`.

# 0.5.0 (Jun 19, 2026)
* Upgraded `nullstone-io/ns` provider to `~> 0.11.0`.
* Used `aws_tags` from `data.ns_workspace` to tag all resources via provider `default_tags`.
* Upgraded capability scaffolding to reduce conflicts.

# 0.4.5 (Jul 10, 2026)
* Fixed ns tf provider.

# 0.4.4 (Jun 10, 2026)
* Upgraded terraform providers.

# 0.4.3 (May 26, 2026)
* Use "latest" revision for trigger task via events.

# 0.4.2 (May 26, 2026)
* Added `role_arn` and `execution_role_arn` to capability variables.
* Propagated tags from task definition to task.

# 0.4.1 (May 23, 2026)
* Fixed README instructions for running tasks.

# 0.4.0 (Mar 22, 2026)
* Migrated from AWS access keys to IAM roles for automation roles (push, deploy, log reader).

# 0.3.2 (Mar 05, 2026)
* Upgrade to latest ns terraform provider to improve env var interpolation

# 0.3.1 (Sep 29, 2025)
* Configure log retention via cluster configuration.

# 0.3.0 (Sep 22, 2025)
* Upgraded terraform providers.

# 0.2.9 (Aug 28, 2025)
* Fixed `var.memory` description.

# 0.2.8 (Aug 18, 2025)
* Added support for `linuxParameters` in capabilities.

# 0.2.7 (Jul 21, 2025)
* Upgraded all terraform providers to latest.

# 0.2.6 (Jul 09, 2025)
* Added `nullstone.io/version` tag to task definition.

# 0.2.5 (Mar 10, 2025)
* Emitting `subnet_ids` in `app_metadata` as comma-delimited string.

# 0.2.4 (Mar 10, 2025)
* Added `subnet_ids` and `execution_role_name` to capabilities variables `app_metadata`.

# 0.2.3 (Jan 22, 2025)
* When an app secret is removed, it is immediately deleted from AWS secrets manager.

# 0.2.2 (Feb 20, 2024)
* Added support for variable and secret interpolation.

# 0.2.1 (Feb 10, 2024)
* Added permissions to list image tags in image repository.

# 0.2.0 (Aug 08, 2023)
* Added compliance scanning.
* Updated `README.md` with application management info.
* Fixed compliance issues.

# 0.1.4 (Jul 25, 2023)
* Switched to using the cluster from the namespace to ensure proper isolation.

# 0.1.2 (Jun 23, 2023)
* Added optional `var.command` to override image `CMD`.

# 0.1.1 (Jun 21, 2023)
* Fixed "known after apply" for event capabilities.

# 0.1.0 (Jun 21, 2023)
* Initial release
