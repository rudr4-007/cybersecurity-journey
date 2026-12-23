# Compilers, Software Engineering, Git and Secure Development Workflow

## Compiler pipeline

A typical compiler pipeline includes preprocessing, lexical analysis, parsing, semantic analysis, intermediate representation, optimisation, code generation and linking. An interpreter may execute source or intermediate instructions directly or through a virtual machine. JIT compilers compile at runtime. Understand source code, bytecode, machine code, static/dynamic linking and ABI compatibility.

Compiler security matters: compiler flags, linker options, dependency provenance, reproducible builds and toolchain compromise can affect deployed binaries. Build systems should pin tool versions and avoid downloading executable dependencies without verification.

## Software engineering fundamentals

Requirements define desired behaviour and constraints. Architecture separates components and trust boundaries. Interfaces define contracts. Version control tracks history. Testing validates behaviour. Code review finds defects and design problems. CI automates repeatable checks. Release management and monitoring handle production lifecycle.

Common design principles include cohesion, low coupling, separation of concerns, least privilege, fail-safe defaults, defence in depth, secure defaults, complete mediation and minimised attack surface.

## Git model

Git stores snapshots/objects and references. Working tree contains current files; index/staging area selects the next commit; repository stores commits and refs. A branch is a movable name pointing to a commit.

```bash
git status
git add path/to/file
git diff --staged
git commit -m "Add packet parser tests"
git log --oneline --graph --decorate -10
git switch -c feature/parser
git fetch origin
git pull --rebase
git push -u origin feature/parser
```

Use small commits with meaningful messages. Review staged changes before committing. Avoid committing `.env`, keys, tokens, credentials, virtual environments, huge captures or private evidence. `.gitignore` prevents ordinary untracked files from being added but does not remove already-tracked secrets; rotate leaked credentials and remove from history as appropriate.

## Branches and collaboration

Branches isolate work; pull requests support review and checks. Resolve merge conflicts by understanding both changes, not blindly accepting one side. Protect main branches, require review, use status checks and limit token/CI permissions. Signed commits can provide provenance but do not prove code quality.

## Secure SDLC

Integrate security into requirements, design, implementation, testing, release and operations. Use threat modelling, secure coding standards, SAST, DAST, software composition analysis, secret detection, container/IaC scans, dependency update policy and vulnerability response. Tool output needs triage; scanner alerts are not automatically confirmed vulnerabilities.

## Testing quality

Unit, integration, end-to-end, contract, performance, fuzz and security tests cover different failure modes. Test error paths, access-control boundaries, malformed input, race conditions, resource limits and migration/rollback. Keep test data synthetic and non-sensitive.

## Documentation and maintenance

A good repository has a clear README, architecture diagram, setup instructions, configuration examples, tests, known limitations, threat model, security contact and licence. Use semantic versioning where appropriate, changelog, dependency pinning and reproducible build instructions.
