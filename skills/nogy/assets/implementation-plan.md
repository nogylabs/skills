# <Plan name>

**Activity** <activity link> · **Architecture** <page link> · **Repository** <name and base branch> · **Updated** <date>

## Result

<One or two sentences on what this plan delivers.>

## Read first

- <page or file, and what to learn from it>

## Files

### Before

```text
<repository>/
└── src/
    └── login/
        └── session.ts
```

### After

```text
<repository>/
└── src/
    └── login/
        ├── session.ts        (M) return the customer ID
        ├── sign-in.ts        (A) new handler
        └── sign-in.test.ts   (A)
```

`(A)` added · `(M)` modified · `(D)` deleted

## Steps

Do these in order. Do not start a step until the previous check passes.

### 1. <File path>

- **Change** <exactly what to add, replace or remove>
- **Names and signatures** `<signature>`
- **Follow the pattern in** `<existing file>`
- **Check** `<command>` → <expected result>

## Data changes

<Migration name, change and rollback, or "None".>

## Tests

| Test | Command | Expected result |
| --- | --- | --- |
| <case> | `<command>` | <result> |

## If something fails

| Problem | Do this |
| --- | --- |
| <likely failure> | <action> |
| The code does not match this plan | Stop. Record the difference on the activity and ask. |

## Do not

- <change that is out of scope>

## Open decisions

<"None", or the question and its owner. Any open decision blocks the work.>

## Confidence

| Evidence | Points | Score | Proof or deduction |
| --- | --- | --- | --- |
| Scope and acceptance criteria understood | 20 | | |
| Relevant code and architecture inspected | 15 | | |
| Approach and failure handling defined | 20 | | |
| Dependencies resolved | 15 | | |
| Tests and verification identified | 15 | | |
| Security, data and compatibility risks addressed | 10 | | |
| Business decisions resolved | 5 | | |
| **Total** | **100** | | |

## Next action

<What the next person or assistant should do.>
