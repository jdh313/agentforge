## [2.0.1](https://github.com/jdh313/agentforge/compare/v2.0.0...v2.0.1) (2026-12-05)

### Bug Fixes

* **release:** disable release success comments ([2f5b051](https://github.com/jdh313/agentforge/commit/2f5b051e7b1aedbf3228295f7fbb4ef54f0fb363))

# [2.0.0](https://github.com/jdh313/agentforge/compare/v1.3.0...v2.0.0) (2026-12-05)

* feat(cli)!: group commands by artifact, marketplace, and Codex bundle ([31df7bf](https://github.com/jdh313/agentforge/commit/31df7bf623f9778d5f24db4705f82cc5de2ed3e4))
* feat(cli)!: rename codex-bundle commands to codex agents ([897dec1](https://github.com/jdh313/agentforge/commit/897dec1c8bf0d4530360815f1c438c0925b29788))

### Bug Fixes

* **codex:** close short-description review gaps ([59f11bc](https://github.com/jdh313/agentforge/commit/59f11bcfd0052744e52fd8d65bb48b131f9dc102))
* **codex:** narrow hook matcher tool check to tool events ([1efccfb](https://github.com/jdh313/agentforge/commit/1efccfbbd032501a8631ed0b3977f17e8ce6f175))
* **pi:** close [#139](https://github.com/jdh313/agentforge/issues/139) review findings ([08fef4f](https://github.com/jdh313/agentforge/commit/08fef4f0465c594f03a4dc8fa86a54c37adfce18))
* **pi:** close [#140](https://github.com/jdh313/agentforge/issues/140) review findings ([5532381](https://github.com/jdh313/agentforge/commit/5532381af0c52715f66aa21fea66bed312d06f87))
* **pi:** match getAgentDir for empty and tilde PI_CODING_AGENT_DIR ([54848d2](https://github.com/jdh313/agentforge/commit/54848d2568916faf37942a5a96ebb5c5f8737ee3))
* **pi:** report that max_turns is a default the caller can replace ([492f1e5](https://github.com/jdh313/agentforge/commit/492f1e58ed68417f3087bfa0b43589a6b6d8dae2)), closes [#141](https://github.com/jdh313/agentforge/issues/141)
* **pi:** tighten acceptance verdicts and cleanup ([64af60a](https://github.com/jdh313/agentforge/commit/64af60ac40426071a64e2c30a4d7af31ef610e6b))

### Features

* **claude:** compile package agents through the leaf agent projection ([5c9ce1c](https://github.com/jdh313/agentforge/commit/5c9ce1ce48396e33f0f8786294af61b34483ccae))
* **codex:** author sandbox-mode and approval-policy on Codex agent roles ([ff66b68](https://github.com/jdh313/agentforge/commit/ff66b688c1d65722ab07a177f832306fb3ce37f9))
* **codex:** report hook matchers naming tools Codex does not expose ([9c27c63](https://github.com/jdh313/agentforge/commit/9c27c63dc0dc7668b09e793aeedfee749423e7a1))
* **codex:** translate agent reasoning-summary and verbosity to role TOML ([4a3f341](https://github.com/jdh313/agentforge/commit/4a3f3410ba963c2b69c4d795cd48230a452c94e0)), closes [#137](https://github.com/jdh313/agentforge/issues/137)
* **codex:** translate short-description to openai.yaml interface.short_description ([6525d36](https://github.com/jdh313/agentforge/commit/6525d36ab46222e5010770e975d9c710c97db190))
* **codex:** warn when role sandbox or approval policy is set ([5fbc266](https://github.com/jdh313/agentforge/commit/5fbc2667dbdf7f868b19e390bbba57645b4301ca))
* **pi:** compile and check native extension packages ([8f41a88](https://github.com/jdh313/agentforge/commit/8f41a8814863a3d1250ef2618eb98496fffe7aab))
* **pi:** install and check-install leaf agents at user and project scope ([102145c](https://github.com/jdh313/agentforge/commit/102145c79995bfdaf0948cff0be36ec5d6607634))
* **pi:** render leaf agents to pi-subagents Markdown ([aec50d5](https://github.com/jdh313/agentforge/commit/aec50d5a19bd1220bceebd84bb79ef4a7c85dca1)), closes [#140](https://github.com/jdh313/agentforge/issues/140)
* **pi:** support adjacent package definitions and drop unenforced tool metadata ([2de24c9](https://github.com/jdh313/agentforge/commit/2de24c918e337c5218af4d757c0b125186bddc65))

### BREAKING CHANGES

* All former top-level commands are removed without aliases.
  Update CLI invocations and regenerate compiled marketplace wrappers and hooks.
* codex-bundle is removed without an alias. Use codex agents
  and regenerate compiled marketplace wrappers and check hooks.

# 2.1.0 — local version bump (2026-10-12)

Version bumped locally at the user's request. No release tag or publication has
been created; public releases remain managed by semantic-release.

### Features

* Allow explicitly selected `PACKAGE.<target>.yaml` definitions for standalone
  package compilation/checking, with suffix/target matching and unchanged
  canonical-only marketplace loading.

### Bug Fixes

* Strip skill `allowed-tools` from Pi output with a compatibility warning instead
  of retaining unenforced metadata or rejecting array declarations. Preserve
  Claude output and report unsupported override-only fields.

### Verification

* 691 tests passed, one optional native-validator skip; 127 snapshots passed.
* Typecheck, lint, compiled-binary smoke, and isolated Pi 1.1.0 extension acceptance
  passed; the actual mixed commit package compiled and checked successfully.

# 2.0.0 — local version bump (2026-10-12)

Version bumped locally at the user's request. No release tag or publication has
been created; public releases remain managed by semantic-release.

### BREAKING CHANGES

* Group standalone commands under `artifact` and marketplace commands under
  `marketplace`; no compatibility aliases remain.
* Move Codex bundle lifecycle commands under `codex agents`.
* Consolidate bundle previews into lifecycle commands with `--dry-run`.

### Features

* Compile and check standalone native Pi extension packages, optionally including
  canonical skills, with explicit resources and non-executing static validation.
* Render and install Pi leaf agents for pinned `@gotgenes/pi-subagents`, with
  projection refusal for unsupported permission/tool policies.
* Compile Claude package agents through the leaf agent projection.
* Translate Codex reasoning-summary, verbosity, and skill short-description;
  expose role sandbox/approval settings with runtime-policy warnings.

### Verification

* 649 tests passed, one optional native-validator skip; 127 snapshots unchanged.
* Isolated native Pi 1.1.0 extension acceptance passed.

# [1.3.0](https://github.com/jdh313/agentforge/compare/v1.2.0...v1.3.0) (2026-10-04)


### Bug Fixes

* **codex:** harden symlink anchor lifecycle locks and journals ([40d9a84](https://github.com/jdh313/agentforge/commit/40d9a8435f2e3e6fae8e7abaf6c6cd378b232d00))
* **codex:** harden sync-codex-agents discovery and the agent role check hook ([34dd33f](https://github.com/jdh313/agentforge/commit/34dd33f799f0fbf9e9f34048039e06f7fc6cf575))


### Features

* **codex:** add sync-codex-agents for installed plugin bundles ([d6162f5](https://github.com/jdh313/agentforge/commit/d6162f56a2c18ebc5240f9a9e0c2ce831d3012ff))
* **codex:** follow symlinked config and agents anchors in bundle lifecycle ([1d8745b](https://github.com/jdh313/agentforge/commit/1d8745bce27a9dfb21b9638e048fef803097eff0))
* **codex:** ship a session-start agent role check with bundle packages ([08974ce](https://github.com/jdh313/agentforge/commit/08974ce3eb4f4894ad430dccd8948d6bb1ba9063))
* **marketplace:** ship Claude function-hook mods from Codex-enrolled packages ([da3b67b](https://github.com/jdh313/agentforge/commit/da3b67bd8996cc3117dd879fb342b51d83de9a57))

# [1.2.0](https://github.com/jdh313/agentforge/compare/v1.1.0...v1.2.0) (2026-09-30)


### Bug Fixes

* **check:** expect normalized copied file modes ([31cd8df](https://github.com/jdh313/agentforge/commit/31cd8df4c2126b83fc09a68691595bfdaad403d0))
* **codex:** complete installed bundle acceptance ([a79a200](https://github.com/jdh313/agentforge/commit/a79a20057e008548ce9a6ae0c1a48f0c5818611e))
* **codex:** harden agent bundle lifecycle ownership ([1026593](https://github.com/jdh313/agentforge/commit/10265934edf3c94b334f710fd8e52e4f2a795175))
* **materializer:** normalize copied output modes ([cef06a8](https://github.com/jdh313/agentforge/commit/cef06a8e49d25cfac440315dba0aa797f1cc246c))


### Features

* **codex:** add deterministic package agent bundles ([7c39be2](https://github.com/jdh313/agentforge/commit/7c39be201f0db927c8bfeba7417bb6ea44523122))
* **codex:** add durable agent bundle updates and removal ([e5c47c9](https://github.com/jdh313/agentforge/commit/e5c47c959b887f8d73ee0c6440cde8817557f370))
* **codex:** add explicit agent bundle setup skill ([57aa408](https://github.com/jdh313/agentforge/commit/57aa40888d11adfa9df8943a047d3fe1e0522cc6))
* **codex:** add owned agent bundle installation checks ([12df478](https://github.com/jdh313/agentforge/commit/12df4783decbada7e025fd726e89f4476d4d2786))
* **codex:** install compiled agent bundles ([af325e0](https://github.com/jdh313/agentforge/commit/af325e0bdf272e2afda72d77f8f82a4755a3e8e0))

# [1.1.0](https://github.com/jdh313/agentforge/compare/v1.0.0...v1.1.0) (2026-09-23)


### Bug Fixes

* **codex:** restore project agent roles ([0e603b6](https://github.com/jdh313/agentforge/commit/0e603b6a1531d7fcc5cea4f257214b8140c16ff6))


### Features

* **claude:** support plugin-scoped agent installs ([2085f0b](https://github.com/jdh313/agentforge/commit/2085f0b392061872cfb2e60b69d58be813e2d8d8))
* **codex:** project artifact-scoped hooks ([59f88b1](https://github.com/jdh313/agentforge/commit/59f88b15ce85f5f494d0f90f0d20d2af1e755779))
* **compatibility:** model gated support explicitly ([5cb1b1b](https://github.com/jdh313/agentforge/commit/5cb1b1b5e2d2ef5b1ed8158742a24b103c287eda))

# [1.0.0](https://github.com/jdh313/agentforge/compare/v0.5.0...v1.0.0) (2026-09-18)


* feat(install)!: drop the inert Codex agent project scope ([c725c45](https://github.com/jdh313/agentforge/commit/c725c45b637b6aaefb17d2f9ab01be979ca3a5dd))


### Bug Fixes

* **capabilities:** correct the hook parity record and cite its source ([d9da868](https://github.com/jdh313/agentforge/commit/d9da868f3af505ecb73183099417227d80518525))
* **capabilities:** move Codex plugin-root translation to the hook surface ([ca5692c](https://github.com/jdh313/agentforge/commit/ca5692c246c82dc5901422e0fb4c91b7a4386bf0))
* **capabilities:** review followups for ndr:61cmc9 ([2e42a03](https://github.com/jdh313/agentforge/commit/2e42a0305f09f3a44be7fad7d085f86073a7bb08))


### Features

* **agent:** admit the Claude fields its loader enforces ([4c0c2df](https://github.com/jdh313/agentforge/commit/4c0c2dfbfbcbadc097b59c07ce513bebdf5192c2))
* **capabilities:** classify agent constructs on Codex and at leaf scope ([b16eabf](https://github.com/jdh313/agentforge/commit/b16eabfbb178cd15c2835f0ab382fe68e8d0c65c))
* **codex-hooks:** locate hook diagnostics at the event's key line ([5b22346](https://github.com/jdh313/agentforge/commit/5b2234619ce2d0a2c5addd93ef8819754cfd2b69))
* **compatibility:** detect an unregistrable collaborator reference ([32da2de](https://github.com/jdh313/agentforge/commit/32da2de799f00b73f1467fa5eea9b0a642e480ba)), closes [#23](https://github.com/jdh313/agentforge/issues/23)
* **install:** refuse cross-target collisions at a shared install destination ([88bc543](https://github.com/jdh313/agentforge/commit/88bc54342f44ba1a4815b2b0d4388ce04db7bfd1))
* **render:** give leaf body warnings per-occurrence source locations ([f9a2f3a](https://github.com/jdh313/agentforge/commit/f9a2f3a4abf0798804dd3c5690732d08aecc1e9f))
* **report:** carry source locations on compiler diagnostics ([a709f88](https://github.com/jdh313/agentforge/commit/a709f882275eb44ee91cb0dd5609d41e23f47fbd))


### BREAKING CHANGES

* `install --target codex --scope project` for an agent
now exits 1 instead of writing an unread file.

Co-Authored-By: Claude Opus 5 (1M context) <noreply@anthropic.com>

# [0.5.0](https://github.com/jdh313/agentforge/compare/v0.4.0...v0.5.0) (2026-09-17)


### Features

* add first-class Claude agent rendering ([224dd63](https://github.com/jdh313/agentforge/commit/224dd6392a5b8181bfb433789de3ce5661c6c7ee))
* add scoped skill installation ([b95596f](https://github.com/jdh313/agentforge/commit/b95596fb90bb525bcf83605a50c7cb5cc5bb2ee9))
* **codex:** render canonical agents as native Codex TOML ([048c5a1](https://github.com/jdh313/agentforge/commit/048c5a1b34305282389a0b003a8c411eb3894c25))
* install file-layout agents without pruning siblings ([4052a7b](https://github.com/jdh313/agentforge/commit/4052a7bd21ceb8db0c9c21870632a3f8d2262b66))

# [0.4.0](https://github.com/jdh313/agentforge/compare/v0.3.0...v0.4.0) (2026-08-29)


### Features

* **check:** emit the check result as a machine-readable document ([ea562dc](https://github.com/jdh313/agentforge/commit/ea562dc1d799186f6ff51c86936c3363145513d9))

# [0.3.0](https://github.com/jdh313/agentforge/compare/v0.2.0...v0.3.0) (2026-08-29)


### Features

* **check:** gate managed output content on declared redactions ([993d262](https://github.com/jdh313/agentforge/commit/993d262b80af96ca606ee7395fdce7beca21505f))
* **check:** report a managed .json output that does not parse ([ea00271](https://github.com/jdh313/agentforge/commit/ea002718b91917525387eb7394a5a6afe29e49c3))

# [0.2.0](https://github.com/jdh313/agentforge/compare/v0.1.0...v0.2.0) (2026-08-20)


### Features

* **release:** automate tagged releases with per-platform binaries ([84e54b0](https://github.com/jdh313/agentforge/commit/84e54b04d0f7249aa37b6241b8bfcbf21328b1fd))
* **release:** switch from release-please to semantic-release ([56f6feb](https://github.com/jdh313/agentforge/commit/56f6febdd9882d26b43c4b6def02473766a3c40a))
