# tf-starter

A minimal scaffold for Terraform projects on AWS. Five configuration files that
every project needs, already written, so a new repository starts with correct
ignore rules, correct line endings, and working linters instead of a blank folder.

## What's inside

| File | Why it exists |
|---|---|
| `.gitignore` | Keeps state files, plan output and `*.tfvars` out of the repository. State is plaintext and routinely contains secrets. The provider lock file is deliberately kept. |
| `.gitattributes` | Forces LF line endings on `.tf`, `.sh`, `.yaml` and friends. CRLF inside a `user_data` script breaks it silently on a Linux instance. |
| `.tflint.hcl` | Loads the AWS ruleset and descends into local modules. The leading dot matters: without it tflint runs only its built-in rules and reports nothing. |
| `.checkov.yaml` | Static security scan restricted to Terraform, quiet output, no external module downloads. |

## Use it

Click **Use this template** on GitHub, or:

```bash
gh repo create my-infra --template romano-pavan/tf-starter --private --clone
cd my-infra
tflint --init
```

Then start writing Terraform.

## Notes on two choices

**The lock file is committed.** `.terraform.lock.hcl` pins provider versions and
their checksums. Committing it is what makes a plan reproducible across machines
and across CI. Note the pattern in `.gitignore` is `.terraform/` with a trailing
slash - a bare `.terraform*` would swallow the lock file without warning.

**No skip list in the checkov config.** Exceptions declared in the config file
are suppressed entirely and vanish from the report. Inline
`#checkov:skip=CKV_AWS_XXX: reason` comments are counted as skipped and carry the
justification next to the resource they apply to. An exception without a reason
is just a hidden finding.

## License

MIT