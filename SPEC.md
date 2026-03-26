## 1. Overview

`redactignore` is a declarative, gitignore-style policy engine that ensures only safe, redacted data leaves the local machine.

It enforces redaction across multiple outbound surfaces including:

* Git commits and pushes
* LLM and agent context
* CLI output and pipes
* file export and sharing workflows

The system operates by generating a **safe outbound projection** of local data based on rules defined in `.redactignore`.

---

## 2. Core Principles

### 2.1 Policy, Not Storage

`redactignore` defines **what is allowed to leave**, not how secrets are stored.

It does NOT:

* store secrets
* provide a vault
* support reversible transformations
* manage credentials

---

### 2.2 Safe Outbound Projection

All enforcement is based on transforming local data into a **safe representation** before it reaches an external sink.

```text
LOCAL FILE → SAFE PROJECTION → OUTBOUND SINK
```

Original files are never modified by default.

---

### 2.3 Always-On Enforcement

Once configured, `redactignore` operates automatically at all configured boundaries.

Default behavior:

* silently redact known patterns
* block unknown sensitive data

---

### 2.4 Deny-by-Default for Sensitive Data

If probable secrets are detected and not covered by policy:

* outbound operation is blocked (for critical sinks)
* user is shown actionable remediation

---

## 3. Supported Enforcement Surfaces (Sinks)

Each outbound interaction is treated as a **sink**.

### 3.1 Git

* pre-commit (primary enforcement)
* pre-push (secondary enforcement)
* staged diff inspection

---

### 3.2 LLM / Agent Systems

* CLI agent wrappers
* context export commands
* file read interception (where possible)

---

### 3.3 CLI / Shell

* stdout piping
* file printing
* script outputs

---

### 3.4 Export / Sharing

* directory export
* archive creation
* manual share workflows

---

### 3.5 Clipboard (optional)

* safe copy operations

---

## 4. System Model

### 4.1 Three Layers

```text
(1) Local Files (source of truth)
(2) Policy (.redactignore)
(3) Safe Projection (generated per sink)
```

---

### 4.2 Redaction Flow

For each outbound operation:

1. Identify target files/content
2. Load applicable rules
3. Detect sensitive matches
4. Apply transformations
5. Run fallback detectors
6. Evaluate sink policy
7. Output safe projection or block

---

## 5. `.redactignore` Grammar

The `.redactignore` file defines redaction rules using a structured, line-oriented DSL.

---

### 5.1 Global Settings

```text
set default_mode = template
set placeholder_style = env
set preserve_format = true
set on_unknown = block
```

---

### 5.2 Pattern Definitions

Reusable regex patterns:

```text
pattern openai_key = /sk-[A-Za-z0-9_\-]+/
pattern aws_key = /AKIA[0-9A-Z]{16}/
pattern bearer = /(?i)bearer\s+[A-Za-z0-9\.\-_]+/
```

---

### 5.3 File Blocks

Define rules for matching files:

```text
[file ".env"]
key OPENAI_API_KEY
key DATABASE_URL
regex @openai_key
```

```text
[file "config/*.yaml"]
path database.password
path services.*.token
path aws.secret_access_key
```

```text
[file "**/*.json"]
path credentials.apiKey
regex @bearer mode=mask
```

---

### 5.4 Rule Types

#### key

For key-value formats:

```text
key SECRET_KEY
key PASSWORD mode=replace
```

---

#### path

For structured formats (JSON, YAML, TOML):

```text
path database.password
path services.*.api_key
```

---

#### regex

```text
regex /password\s*=.*/
regex @openai_key
```

---

#### line

```text
line /^API_KEY=/
```

---

#### contains

```text
contains "password"
```

---

#### between

```text
between "BEGIN PRIVATE KEY" and "END PRIVATE KEY"
```

---

#### entire_file

```text
entire_file mode=remove
```

---

### 5.5 Redaction Modes

#### template (default)

```text
API_KEY=${API_KEY}
```

#### replace

```text
API_KEY=[REDACTED]
```

#### mask

```text
sk-****LAST4
```

#### hash

```text
sha256:abcd1234
```

#### remove

Deletes value or block

#### synthetic

Replaces with safe example data

---

### 5.6 Sink-Specific Policies

```text
[sink git]
auto_apply = true
on_unknown = block
```

```text
[sink llm]
auto_apply = true
on_unknown = block
```

```text
[sink clipboard]
auto_apply = true
on_unknown = warn
```

---

### 5.7 Detection Settings

```text
[detect]
enable builtin_entropy = true
enable builtin_keys = true
enable builtin_private_keys = true
entropy_threshold = 4.2
```

---

## 6. CLI Specification

Binary:

```bash
redactignore
```

Alias:

```bash
redact
```

---

### 6.1 init

```bash
redactignore init
redactignore init --template node
```

Creates:

* `.redactignore`

---

### 6.2 check

```bash
redactignore check
redactignore check --staged
redactignore check --sink git
```

Outputs:

* violations
* unknown secrets
* rule coverage gaps

Exit codes:

* 0 safe
* 1 violations
* 2 config error

---

### 6.3 preview

```bash
redactignore preview file.yaml
```

Print safe projection without writing.

---

### 6.4 apply

```bash
redactignore apply . --out-dir .redacted/
```

Generate safe copy of files.

---

### 6.5 diff

```bash
redactignore diff file.yaml
```

Show real vs redacted output.

---

### 6.6 hook

```bash
redactignore hook install
```

Installs Git hooks.

---

### 6.7 agent

```bash
redactignore agent wrap claude
redactignore agent export-context .
```

Ensures agent receives safe projection.

---

### 6.8 doctor

```bash
redactignore doctor
```

Validates:

* config correctness
* integration status
* rule coverage

---

### 6.9 report

```bash
redactignore report
```

Shows redaction activity.

---

## 7. Unknown Secret Handling

If a probable secret is detected and no rule matches:

Behavior depends on sink:

| Sink      | Default |
| --------- | ------- |
| git       | block   |
| llm       | block   |
| clipboard | warn    |

---

## 8. Safe Transformation Rules

### 8.1 Preserve Structure

* keep keys and schema
* maintain formatting
* avoid breaking syntax

---

### 8.2 Prefer Semantic Placeholders

Good:

```env
DATABASE_URL=${DATABASE_URL}
```

Bad:

```env
DATABASE_URL=[REDACTED]
```

---

### 8.3 Never Corrupt Files

Structured formats must remain valid.

---

## 9. File Support (v1)

* plaintext
* `.env`
* JSON
* YAML
* TOML
* INI

---

## 10. Configuration Files

### Required

* `.redactignore`

### Optional

* `.redactignore.local` (not committed)

---

## 11. Example

```text
set default_mode = template
set on_unknown = block

pattern openai_key = /sk-[A-Za-z0-9_\-]+/

[file ".env"]
key OPENAI_API_KEY
key DATABASE_URL
regex @openai_key

[file "config/*.yaml"]
path database.password
path services.*.token

[sink git]
on_unknown = block

[sink llm]
on_unknown = block
```

---

## 12. Non-Goals

The following are explicitly out of scope:

* secret storage or vaults
* reversible redaction
* credential lifecycle management
* encryption or key management
* full DLP systems

---

## 13. Success Criteria

A correctly functioning system should:

1. Prevent secrets from being committed
2. Prevent secrets from entering LLM context
3. Require minimal developer effort after setup
4. Preserve usability of configs and code
5. Provide clear feedback when policy is incomplete

---

## 14. Positioning

`redactignore` is:

> a gitignore-style policy engine for enforcing safe outbound data from local environments.

It is NOT:

* a secret manager
* a vault system
* a reversible masking tool

---

## 15. Implementation Constraints

* Do not modify source files by default
* All transformations must be deterministic
* CLI must be fast enough for pre-commit usage
* Fail safely (block instead of leaking)

---

## 16. Future Extensions (Non-MVP)

* editor integrations
* FUSE safe filesystem mirror
* advanced AST-aware transformations
* third-party detector plugins

