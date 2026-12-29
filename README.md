# i03-stage1-probe (research fixture; safe to delete)

Throw-away public repository used by the Stage-1 measurement of the research project `big4_security_overnight`
(candidate I03 "Laundered Provenance"). It contains two GitHub Actions workflows:

* `gha-scope.yml` — measures GitHub Actions cache scoping for BuildKit `type=gha` caches: which refs (default branch,
  feature branch, tag, pull request) can write a cache that a tag/"release" build reads. Nothing here is an attack:
  it builds two toy Dockerfiles and reports whether `RUN` was `CACHED`.
* `gh-attest.yml` — uploads SLSA provenance predicates generated on a lab machine to the GitHub attestation service
  via `gh attestation prove` (workflow OIDC identity) and runs `gh attestation verify` on them.

No secrets, no third-party code, no production images. Created 2026-12-29; delete when done.
