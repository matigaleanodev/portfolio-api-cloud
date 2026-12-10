# Operations and recovery

[Español](operations.es.md)

CDK accepts `stage=production` in `us-east-1`. Physical names `portfolio-api-cloud-test` and `PortfolioApiCloudTest*` identify the single installation and are retained to avoid recreation. Templates and policies live in [packages/infrastructure/](../packages/infrastructure).

## Non-sensitive configuration

It arrives as environment variables of each function from CloudFormation parameters; the runtime does not load `.env`. The application plan takes the values from variables of the `production` GitHub environment:

| Variable                                 | Use                                                                             |
| ---------------------------------------- | ------------------------------------------------------------------------------- |
| `CONTACT_FROM_EMAIL`, `CONTACT_TO_EMAIL` | Verified contact sender and recipient.                                          |
| `AI_DAILY_BUDGET_MICROUSD`               | Global daily AI budget.                                                         |
| `AI_PRICING_VALID_UNTIL`                 | Pricing review validity (31 days at most); renewing it requires a deployment.   |
| `R2_ENDPOINT`, `R2_BUCKET`               | R2 endpoint and media bucket (knowledge, editorial state and OG images).        |
| `R2_SUBSCRIBERS_BUCKET`                  | Private subscriber bucket; CloudFormation and the runtime require it to differ. |
| `MEDIA_BASE_URL`, `BLOG_FROM_EMAIL`      | Public media URL and blog sender.                                               |
| `CERTIFICATE_ARN`, `ALARM_TOPIC_ARN`     | Domain ACM certificate and alarm SNS topic (empty disables them).               |

Repository variables enable each workflow (`PRODUCTION_PLAN_ENABLED`, `PRODUCTION_FOUNDATION_ENABLED`, `PRODUCTION_EXECUTE_ENABLED`, `PARAMETERS_SYNC_ENABLED`) and name the delivery roles (`PRODUCTION_AWS_ROLE_ARN`, `PRODUCTION_CDK_DEPLOY_ROLE_ARN`, `PRODUCTION_EXECUTION_ROLE_ARN`). Environment key names are in [configuration.ts](../packages/contracts/src/configuration.ts) and [editorial.ts](../packages/contracts/src/editorial.ts).

## Sensitive configuration

Each function reads one standard SSM `SecureString` parameter holding a JSON with sensitive keys only. The name arrives through `RUNTIME_PARAMETER_NAME`, and the runtime rejects names outside [configuration.ts](../packages/contracts/src/configuration.ts) without querying SSM.

| Parameter                          | Keys                                                                                     | Functions                                                  |
| ---------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------- |
| `/portfolio/prod/api`              | `QUOTA_KEY_SECRET`, `ORIGIN_VERIFY_SECRET`, `RESEND_CONTACT_API_KEY`, `R2_SUBSCRIBERS_*` | `api`                                                      |
| `/portfolio/prod/chat`             | `QUOTA_KEY_SECRET`, `ORIGIN_VERIFY_SECRET`, `OPENAI_API_KEY`, `R2_KNOWLEDGE_*`           | `chat`; `api` for chat variants                            |
| `/portfolio/prod/editorial`        | `R2_MEDIA_ACCESS_KEY_ID`, `R2_MEDIA_SECRET_ACCESS_KEY`                                   | `process-release`, `generate-og`, `publish-chat-knowledge` |
| `/portfolio/prod/notifications`    | `R2_SUBSCRIBERS_*`, `RESEND_BLOG_API_KEY`, `NOTIFY_LEDGER_KEY`                           | `notify-post`                                              |
| `/portfolio/validation/{api,chat}` | Synthetic values for fictitious providers                                                | Validation variant                                         |

`api` also receives `CHAT_PARAMETER_NAME` and loads the chat parameter only when serving a chat variant, which is why its role can read it too. `QUOTA_KEY_SECRET` and `ORIGIN_VERIFY_SECRET` are published to api and chat from the same value. Each function requires only its required keys from the [catalog](../packages/contracts/src/functions.ts); `OPENAI_API_KEY`, `ORIGIN_VERIFY_SECRET` and knowledge credentials are optional and degrade to FAQ/fallback. `QUOTA_KEY_SECRET` needs at least 32 characters and must stay stable while windows are active. `NOTIFY_LEDGER_KEY` needs at least 32 characters and **is never rotated**: changing it forgets recorded sends and allows resending them. Non-sensitive keys inside the parameter are ignored.

Reading uses `GetParameter` with decryption, no retries and a 3-second deadline. The validated value is cached for up to five minutes; a failed refresh does not reuse the expired snapshot and returns 503 without exposing details.

Parameters use the AWS managed key `aws/ssm`, with no monthly cost. Implication: any principal in the account with `ssm:GetParameter` on the parameter can decrypt it, including broad read-only roles; runtime roles restrict `kms:Decrypt` to SSM and the exact ARN of their parameters.

Current limitation: R2 keys are separated by purpose (knowledge, media, subscribers), but they may point to the same Cloudflare token. While a single token is used, parameter segmentation does not isolate R2 access; scoping tokens per bucket (for example, read-only media for chat) is a possible improvement.

### Source of truth and updates

GitHub Actions Secrets in the `production-parameters` environment are the only source: `RESEND_CONTACT_API_KEY`, `RESEND_BLOG_API_KEY`, `OPENAI_API_KEY`, `QUOTA_KEY_SECRET`, `NOTIFY_LEDGER_KEY`, `ORIGIN_VERIFY_SECRET`, `R2_KNOWLEDGE_ACCESS_KEY_ID`, `R2_KNOWLEDGE_SECRET_ACCESS_KEY`, `R2_MEDIA_ACCESS_KEY_ID`, `R2_MEDIA_SECRET_ACCESS_KEY`, `R2_SUBSCRIBERS_ACCESS_KEY_ID` and `R2_SUBSCRIBERS_SECRET_ACCESS_KEY`. Parameters are not edited in the console.

[sync-parameters.yml](../.github/workflows/sync-parameters.yml) runs only through `workflow_dispatch` from `main`, with `target` `production` or `validation`. It validates every secret and payload before authenticating and writing, and always publishes complete payloads with `--overwrite`; its OIDC role can neither read nor decrypt. An empty key stops the run without writes, so a key cannot be omitted to disable a capability: to turn off paid AI, let `AI_PRICING_VALID_UNTIL` expire or lower the budget. Functions pick up the new value within five minutes, without a deployment.

To load or rotate a secret from VS Code:

1. With the GitHub Actions extension, open the **Settings** panel, the `production-parameters` environment and its **Secrets** section to create or replace the value. Alternative from the integrated terminal: `gh secret set NAME --env production-parameters`, which reads the value from standard input and keeps it out of shell history.
2. Run the **Sync runtime parameters** workflow on `main` from the extension's Workflows view, or with `gh workflow run sync-parameters.yml --ref main -f target=production`, and approve the environment.
3. Check the published version of each parameter in the run summary.

Do not store values in checkout files or in non-secret environment variables.

## Delivery

Merging `release/X.Y.Z` into `main` runs [build-and-deploy.yml](../.github/workflows/build-and-deploy.yml):

1. `Validate` checks the merged commit and builds `api-assembly-<sha>-<run>-<attempt>` (kept 30 days).
2. [plan-production.yml](../.github/workflows/plan-production.yml) takes that assembly without recompiling, reads the `production` environment variables, verifies without decrypting that the four parameters exist as `SecureString` and prepares the changeset. Public access, CORS and the default endpoint keep their current values.
3. [execute-changeset.yml](../.github/workflows/execute-changeset.yml) executes only that StackId/ChangeSetId, checking the receipt digest again.
4. `/api/health` is checked on the public domain, and then [release.yml](../.github/workflows/release.yml) publishes the tag and the release.

`PRODUCTION_PLAN_ENABLED` and `PRODUCTION_EXECUTE_ENABLED` are the switch: unless both are `true` there is no deployment and no release. The automatic path stops when CloudFormation reports a removal or a certain replacement; conditional replacements pass, except for the table and the retained identities.

Manual operations, always from `main`:

- [plan-foundation-production.yml](../.github/workflows/plan-foundation-production.yml): foundation, roles and boundaries (`PRODUCTION_FOUNDATION_ENABLED`). It requires `previous_runtime_secret_arn`: the ARN of the secret a previous runtime still reads, or `none`. For a release that needs foundation: set `PRODUCTION_PLAN_ENABLED` to `false`, merge into `main`, apply foundation, set it back to `true` and run `build and deploy`.
- `plan-production.yml` with an `api-assembly-*` artifact (run, ID, revision and digest): recovery, destructive changes or exposure changes. Its public access, CORS and endpoint inputs are sent as given: repeat the current values. Review the receipt and run `execute-changeset.yml`; then run `build and deploy` to verify and publish.

Production environments admit `main`. OIDC restricts owner, repository and environment. Planning, publishing, CloudFormation execution, parameter sync and runtime use separate roles.

`recover_bundle.py` validates current artifacts and historical `test-assembly-*` without relaxing hashes or safe extraction.

## Pull request integration

To merge a pull request: review it, check that GitHub enables **Merge pull request** and press it. No commands or workflow runs are needed.

Rules for `dev` and `main`, with no bypass for anyone:

- Pull requests only: no direct pushes, force pushes or deletion.
- `verify`, `branch-policy` (GitHub Actions) and `CodeRabbit` passing on a branch that is up to date with the target.
- Review conversations resolved. No approval from another person is required.
- Single merge method: merge commit.

Auto-merge is GitHub's native feature and is optional: enable it on each pull request with **Enable auto-merge** and GitHub merges once every rule is met. Into `main` it is only enabled with the owner's explicit authorization; GitHub does not enforce that restriction. It merges whatever head exists at that point, including commits added after enabling it.

Cases that need an extra action:

- Branch behind: **Update branch**. Auto-merge does not update the branch; if the target moves while it waits, the button has to be pressed.
- `CodeRabbit` check missing or cancelled: comment `@coderabbitai full review` on the pull request.

The `CodeRabbit` check means its review finished, not that it approved. It also passes when the review is skipped, paused or rate limited and, with the default configuration, when it fails. Findings opened as conversations block until resolved; those listed only in the review body do not block, and auto-merge does not wait for them to be read, including those on commits added after enabling it. To review them before merging, merge manually.

Merging into `main` publishes: see [delivery](#delivery).

### Synchronizing `main` into `dev`

After each push to `main`, `sync-dev.yml` opens a pull request from `fix/sync-main-<sha>` into `dev`, enables auto-merge with a merge commit and waits for it. It needs the `DEV_SYNC_PAT` secret (contents and pull request write); without it the run fails and prints how to open the pull request by hand.

## Ingress, observability and capacity

The domain uses regional ACM and Cloudflare with strict TLS. A hostname-specific rule overwrites `x-portfolio-origin`; the runtime validates the secret and Cloudflare ranges before accepting `CF-Connecting-IP`. `DisableDefaultEndpoint` allows execute-api to be closed after checking the domain; `PublicAccess` controls IAM or anonymous access to business routes.

JSON logs retain 14 days and omit bodies, prompts, emails, IPs, sessions and secrets. Three alarms, within the CloudWatch free tier:

| Alarm               | Metric                                                                       | Trigger                          |
| ------------------- | ---------------------------------------------------------------------------- | -------------------------------- |
| `http-errors`       | Single custom metric of 5xx responses from `api` and `chat`                  | ≥1 in 2 of 3 five-minute periods |
| `account-throttles` | `AWS/Lambda Throttles` without dimension: the whole account                  | ≥1 in 2 of 3 five-minute periods |
| `account-errors`    | `AWS/Lambda Errors` without dimension: crash, timeout or OOM of any function | ≥1 in 1 five-minute period       |

The two account alarms are shared: other projects in the same account should not duplicate them. The HTTP handler does not rethrow, so `Errors` reflects platform failures. There are no stage access logs: to tell API Gateway 429s from application 429s, compare the `AWS/ApiGateway 4xx` metric with the 429s logged by the functions. `AlarmTopicArn` connects SNS; also verify subscription confirmation and delivery.

API Gateway limits stage rate/burst and DynamoDB maintains quotas and reservations. Functions have no reserved concurrency and share the account's regional concurrency quota with other projects; splitting functions adds no capacity. Reserving concurrency only makes sense with a quota that leaves unreserved headroom.

## Migration, deployment and recovery

Generic procedure to move from a previous runtime (secret in Secrets Manager and editorial publication in another stack) to this architecture, or to repeat a deployment. Every step with effects requires explicit authorization.

1. Apply `delivery-access.template.json` with an administrator role: it includes the parameter sync role, trusted only by the `production-parameters` environment and limited to writing the declared parameters.
2. Configure the twelve secrets in the `production-parameters` environment (`main` only, required reviewer), the non-sensitive variables in `production` and the repository variables.
3. Integrate the revision into `main`: sync only runs from there.
4. Run `sync-parameters.yml` with `target=production` (and `validation` if that variant will be used).
5. Plan and apply foundation with `previous_runtime_secret_arn` set to the previous secret's ARN while the deployed runtime reads it; `none` if there is no previous runtime. Foundation updates the boundaries: parameter reads for the runtime and decrypt-free verification for the plan role.
6. Plan the application (the guard requires the parameters) and execute the reviewed changeset. Editorial functions have no invoker until the cutover.
7. Validate: health and OPTIONS through the custom domain (they verify origin by reading SSM), chat FAQ without the model, starters with GET and HEAD, disposable contact and subscribe/unsubscribe, an empty event to each editorial function (400 without effects) and logs without `AccessDenied`.
8. Editorial cutover between publications: confirm no publication is running and change the workflow function-name variables in `portfolio` (`PORTFOLIO_CLOUD_PROCESS_RELEASE_FUNCTION_NAME` and `PORTFOLIO_CLOUD_PUBLISH_CHAT_KNOWLEDGE_FUNCTION_NAME`) to `portfolio-api-cloud-test-process-release` and `portfolio-api-cloud-test-publish-chat-knowledge`. With the same media bucket, `state/posts.json` and R2 keys are preserved and state continues.

Rollback:

- Editorial: point the workflow variables back to the previous functions.
- Application: execute the previous artifact's changeset through the same process. It only works while the previous secret remains readable and foundation grants access to it (step 5).
- Traffic: restore the proxied CNAME to the retained previous destination, verifying destination and availability. Reverting DNS does not revert data, subscriptions or sends.
- Incomplete notify: `notify-post` logs show totals and, for each pending send, `reference` (item key), post, status and code. Reinvoking does not repeat accepted messages (see [guarantees](api.md#per-recipient-delivery)) and within 23 h resolves doubtful sends.
- `review` item: change only `status`, keeping `version` and the rest. Use `sent` if Resend shows the message or it cannot be determined (never resends). Use `rejected` with `uncertain=false` only with evidence that it never existed; the item stores no address.
- First deployment of the send ledger: publish the parameters with `NOTIFY_LEDGER_KEY` first (the plan does not validate their content) and check that every published post has `notifiedAt` in `state/posts.json`, with or without `lastFailure`. A post without that mark has no history and would be sent to everyone: compare with Resend and mark it first.
- Changing the notification template: deploy with no publication in progress and no doubtful sends (`sending` or `uncertain`) within the 23 h window. Retrying them with a different message moves them to `review`.
- Unsubscribe links with `#email=`: publish the frontend that reads them first and verify it; only then deploy this template. While it is active, do not roll the frontend back to an earlier version: it would not prefill the form and would load analytics with the address in the URL.
- Permanently rejected address (`rejected`, 4xx): the post stays incomplete. Confirm in the [Resend API logs](https://resend.com/docs/dashboard/logs/introduction) that the cause is the address and not the domain, key or template; the item and function logs only keep `reference`. If it is the address, unsubscribe it on the unsubscribe page and rerun the publication.

Do not recompile an old revision or treat CloudFormation rollback as data restoration. Preserve the table, reservations and parameters; do not reset the budget to recover service.

Later retirement, manual and as separate decisions: apply foundation with `previous_runtime_secret_arn=none` and delete the previous Secrets Manager secret once it is no longer needed for rollback; retire the previous editorial stack and its role once no workflow invokes it. The NestJS API and EC2 are independent alternatives; retiring them requires migrating the other applications that depend on them.

## Maintenance

- Before `AI_PRICING_VALID_UNTIL`, review [official pricing](https://developers.openai.com/api/docs/pricing) and the only model's limits. If they change, update the conservative reservation in `shared-control.ts`, tests and artifact; then renew validity in the `production` environment variable (up to 31 days) and deploy. Do not extend the date without reviewing prices.
- Renew the fallback from the knowledge artifact generated by `portfolio`, validating schema, checksum and maximum age of 30 days. Replace it through PR/CI without stamping old content with a new date.
- Rotate credentials by updating the GitHub Secret and running the sync; keep `QUOTA_KEY_SECRET` stable unless resetting active windows is acceptable.
- Review [Cloudflare ranges](https://www.cloudflare.com/ips/), permissions and dependencies. Manifests, lock and code are the version reference.

[Architecture](architecture.md) · [Decisions](decisions.md)
