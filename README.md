# django-secux - All-in-One Django Security & Optimization

![django-secux](https://raw.githubusercontent.com/xo-aria/django-secux/refs/heads/main/django-secux.png)

[![Downloads](https://pepy.tech/badge/django-secux)](https://pepy.tech/project/django-secux)
[![PyPI version](https://img.shields.io/pypi/v/django-secux.svg)](https://pypi.org/project/django-secux/)
![Django](https://img.shields.io/badge/Django-4.2%2B-green?logo=django)
[![License](https://img.shields.io/github/license/xo-aria/django-secux)](https://github.com/xo-aria/django-secux/blob/main/LICENSE)
![Status](https://img.shields.io/badge/status-active-brightgreen)

- [Document](https://xo-aria.github.io/django-secux/doc/) 
- [Telegram](https://t.me/xo_community_dev)
- [Author](https://t.me/ghanon_dar)

### 💎Donate💎
Donate me if you like my work and want me to support and add more features.(USE COINEX ONLY TETHER **TRC20**).
```
TTSQbNX13iQZzYDPoNM3kmJtncMZNFhWRY
```

### For install
```
pip install django-secux
```

### For update package
```
pip install django-secux -U
```

## Overview

**django-secux** is a self-hosted Django toolkit for application security, bot mitigation, session management and performance optimization.

The next major direction is **Secux Shield**: an adaptive anti-bot engine that builds on the existing CAPTCHA, JavaScript challenge, honeypot, rate limiting and attack notification features. It aims to make legitimate users' experience as frictionless as possible while increasing the cost of automated abuse.

## Existing features

The following feature history reflects the existing project documentation.

| Version | Features |
| --- | --- |
| v1.0.0 | Adaptive rate limiting; Fake CDN (compression and caching) |
| v2.0.0 | HTML minification |
| v3.0.0 | User session management; security utilities (IP, User-Agent, etc.) |
| v4.0.0 | Attack notifications; image compression for model image fields |
| v5.0.0 | Image CAPTCHA; JavaScript challenge; honeypot for URLs and decoy pages |

The current package metadata identifies version `6.0.0`. Features previously listed as planned for v6 are retained below; their implementation status must be verified against the source before marking them complete.

## Development roadmap

All unchecked items below are **planned**, not claims of implemented features, measured performance or security guarantees. Release numbers are proposed milestones and may change after the source audit.

### v6.x — Foundation and compatibility

**Priority: P0 · Source audit and stabilization**

- [ ] Audit the existing rate limiter, CAPTCHA, JavaScript challenge, honeypot, session management, cache integration and security utilities.
- [ ] Fix authentication, token lifecycle, cache isolation, concurrency and configuration issues found by the audit.
- [ ] Reconcile packaging metadata, supported Python/Django versions and documented APIs.
- [ ] Complete or verify Content Security Policy (CSP) rules, including compatibility with challenge scripts without requiring unsafe-inline.
- [ ] Complete or verify automatic SEO metadata generation.
- [ ] Complete or verify native synchronous and asynchronous Django support; avoid blocking the async event loop.
- [ ] Add regression tests, CI and a documented baseline for security and performance benchmarks.

### v7.0 — Secux Shield: Adaptive Anti-Bot Engine

**Priority: P0 · Secure-by-design core**

- [ ] Introduce a shared, modular risk engine that coordinates existing security components rather than duplicating them.
- [ ] Implement explainable weighted risk scoring with configurable weights, confidence, signal expiry and per-action thresholds.
- [ ] Combine request, traffic, browser, behavioral and session signals. Treat browser-supplied signals as untrusted hints, never authentication.
- [ ] Implement invisible CAPTCHA as the default low-friction verification option and adaptive challenge selection.
- [ ] Support progressive responses: allow, silently verify, request a challenge, throttle or temporarily reject.
- [ ] Harden the existing JavaScript challenge, image CAPTCHA and honeypot integrations; keep image CAPTCHA optional and accessible as a fallback.
- [ ] Introduce a single-use verification token engine with cryptographically secure randomness, HMAC-SHA256 signing, explicit expiration and key rotation.
- [ ] Bind tokens to the intended site, session and action; isolate application and tenant namespaces where applicable.
- [ ] Atomically consume valid verification tokens and enforce attempt limits to resist replay and concurrent reuse.
- [ ] Use shared, atomic storage semantics in multi-worker production deployments. Support an appropriate Redis adapter; warn about or reject unsafe local-memory configurations when strict protection is required.
- [ ] Add multi-dimensional rate limiting by account, session, action, trusted client IP and global traffic budget; prevent attacker-controlled keys from exhausting storage.
- [ ] Support trusted proxy configuration and safe IP normalization; do not trust arbitrary forwarded IP headers.
- [ ] Expose opt-in policies through Django middleware, decorators, forms, template tags, class-based views and Django REST Framework integration. Preserve CSRF and authentication checks.
- [ ] Integrate structured security events with existing attack notifications, while bounding notification volume and protecting sensitive information.
- [ ] Provide per-action failure policies: fail closed for sensitive verification by default, with explicitly configured availability trade-offs for lower-risk operations.
- [ ] Provide security configuration checks, stable reason codes, migration guidance and backward-compatible legacy interfaces where safe.

#### Planned verification flow

```mermaid
flowchart TD
    A[Incoming request] --> B[Rate limits and server-side signals]
    B --> C[Adaptive risk engine]
    C --> D{Risk and action policy}
    D -->|Low risk| E[Allow or invisible verification]
    D -->|Moderate risk| F[Automatic challenge]
    D -->|Elevated risk| G[Accessible interactive fallback]
    D -->|Sustained abuse| H[Throttle or temporarily reject]
    F --> I[Server-side verification]
    G --> I
    E --> J[Apply action policy]
    I -->|Valid| K[Atomic token consumption]
    K --> J
    I -->|Invalid| H
    J --> L[Protected Django view]
```

An allow decision never bypasses the protected view's authentication, authorization, CSRF or other application-level security requirements. Actions requiring verification must consume valid action-bound proof before executing.

### v7.1 — Intelligent verification and abuse prevention

**Priority: P1 · Low-friction challenge and session intelligence**

- [ ] Smart Checkbox: a single-click interaction backed by real server-side verification, not a standalone bot detector.
- [ ] Adaptive Proof of Work: bounded, optional browser-side computation with cheap server verification, replay protection and device-friendly difficulty limits.
- [ ] Use cancellable, non-blocking browser computation (e.g. Web Workers where available); provide a fallback for unsupported or low-powered devices.
- [ ] Behavioral analysis: coarse interaction timing, focus and input events without collecting keystroke contents, precise mouse trajectories or form values.
- [ ] Bot detection: consistency checks and automation indicators, with explicit tolerance for privacy tools and assistive technology.
- [ ] Session reputation and adaptive trust: short-lived positive and negative signals, confidence decay, bounded trust and invalidation after suspicious activity.
- [ ] Dynamic challenge difficulty and selection based on risk, protected action and challenge budget.
- [ ] Credential stuffing, brute-force login, account enumeration and password-reset abuse mitigation using account/action limits and generic responses.
- [ ] Protect registration, contact forms, comments, OTP requests and other sensitive operations through reusable policy presets.
- [ ] Session signature and integrity hardening, with rotation and revocation support; avoid treating IP or User-Agent changes as proof of theft.
- [ ] Provide a small self-hosted JavaScript widget, localization, RTL, keyboard navigation, screen-reader support and practical no-JavaScript alternatives.
- [ ] Harden challenge issuance and verification endpoints against resource exhaustion; cap payload sizes, attempts, TTLs and retained state.

### v7.2 — Observability, analytics and safe adaptation

**Priority: P2 · Explainable intelligence**

- [ ] Admin dashboard for risk distribution, challenge outcomes, rate limits, session abuse, replay attempts and decision reasons.
- [ ] Shadow mode to collect decisions without enforcement before rolling out new policies.
- [ ] Online statistical anomaly detection using bounded traffic baselines (EWMA, Welford variance, robust median/MAD) and configurable sensitivity.
- [ ] Evaluate token bucket and sliding-window strategies; use exponential decay for reputation and optional bounded approximate structures only where justified.
- [ ] Self-tuning thresholds within administrator-defined limits; protect baselines against poisoning and provide rollback to a known-good policy.
- [ ] Correlate security events across protected actions and workers; maintain local, time-limited reputation signals.
- [ ] Emergency mode for sustained attacks, with explicit activation, expiry, operator override and protection against accidental global lockout.
- [ ] Expose performance counters, bounded event retention, opt-in telemetry export and privacy controls.
- [ ] Build labeled test scenarios, measure false positives and false negatives, and recalibrate by action and traffic type.
- [ ] Evaluate lightweight anomaly models only if they outperform the rule-based/statistical baseline; no mandatory ML framework, LLM or remote AI service.

### v8.0 — Upload and asset security

**Priority: P1/P2 · Existing roadmap, retained**

- [ ] Detect suspicious uploads, double extensions, mismatched content types and unsafe file signatures.
- [ ] Add configurable validation of file size, image dimensions, archive expansion and resource limits; isolate expensive inspection.
- [ ] Protect uploaded files with explicit access policies and signed, time-limited delivery where appropriate.
- [ ] Detect unused media/static files using a dry-run report, allowlists and explicit deletion approval; never delete files based only on uncertain references.
- [ ] Add regression tests for upload validation, authorization, path traversal and cleanup safety.

### v9.0 — Sensitive-path protection and optimization

**Priority: P2 · Existing roadmap, retained**

- [ ] Sensitive path locking with optional administrator-controlled access gates, secure secret handling and rate-limited verification. Never replace Django authentication and authorization.
- [ ] Connect automatic protection of sensitive paths (login, contact forms, etc.) to Secux Shield policies and emergency mode, avoiding indiscriminate permanent lockouts.
- [ ] Implement Creating Automatic Preloading Meta Tags (CAPMT), with configurable budgets and performance measurements.
- [ ] Expand optimization benchmarks for caching, compression, minification and asset delivery.

## Secux Shield design principles

- **Invisible first:** avoid interrupting legitimate users whenever possible.
- **No puzzle CAPTCHA:** no drag-and-drop puzzles, sliders, object-selection grids or repetitive human challenges. A checkbox or optional existing image CAPTCHA is a fallback, not a mandatory step.
- **Defense in depth:** no single signal, checkbox, JavaScript result or challenge proves that a user is human. CAPTCHA supplements authentication, authorization, CSRF, rate limits and infrastructure-level protections; it cannot guarantee prevention of every bot or denial-of-service attack.
- **Server-side authority:** all enforcement and token verification happen on the server. Never embed secrets or answers in client code.
- **Privacy and accessibility:** collect only necessary coarse signals, limit retention, and avoid blocking users solely for VPN use, lack of mouse movement, JavaScript restrictions or assistive technology.
- **Lightweight and self-hosted:** no mandatory third-party CAPTCHA, external API, heavy ML runtime or new database dependency. Production replay prevention and distributed limits require compatible shared atomic state; local-memory caches are suitable only for limited development/single-process scenarios.
- **Resource safety:** no artificial blocking sleeps in workers, unbounded cache growth or expensive verification paths; reject malformed requests cheaply.
- **Compatibility:** preserve existing functionality where safe and provide upgrade guidance for incompatible security fixes.

## Proposed developer experience

The following illustrates the intended API; these interfaces are **not yet implemented**.

```python
from django_secux.decorators import shield

@shield(action="login", sensitivity="high")
def login_view(request):
    ...
```

```django
{% load secux %}
{% secux_captcha action="login" %}
```

The goal is a small configuration surface with safe defaults, optional policy overrides, and integration with existing Django authentication, forms and APIs.

## Quality gates and benchmarks

These are proposed acceptance targets, not current benchmark results. Publish the test environment, worker count, cache backend, request rate, workload and measurement method alongside results.

| Metric | Initial target |
| --- | --- |
| Server-side decision overhead (p95, warm shared cache, normal traffic) | < 5 ms |
| Compressed verification widget JavaScript | < 10 KB |
| Mandatory new external service/API dependencies | 0 |
| Additional database queries for standard verification | 0 |
| Legitimate browser requests without an interactive challenge | >= 95% on representative labeled traffic |
| False-positive blocking rate | < 1% on representative labeled traffic |
| Core security branch coverage | >= 95% |
| Successful reuse of a consumed verification token | 0 in replay and concurrency tests |

Required tests before release:

- Token forgery, expiry, replay, session/action/site mismatch, key rotation and concurrent verification across workers.
- Direct HTTP requests, scripted browsers, malformed payloads, distributed abuse, storage exhaustion and proxy-header spoofing.
- Redis/cache outages, eviction, clock drift, missing state and per-action failure policy behavior.
- CSRF, authentication, authorization, tenant isolation and account enumeration regressions.
- Mobile, keyboard-only, assistive technology, no-JavaScript, shared-IP and VPN scenarios.
- Sync/async execution, supported Django/Python combinations, legacy API compatibility and sustained load.
- Security review of the threat model, documentation and default settings before enabling enforcement by default.

## Contributing

Contributions, reproducible benchmarks, security reviews and regression tests are welcome. See the [issue tracker](https://github.com/xo-aria/django-secux/issues) for development discussions. Please report potentially exploitable vulnerabilities privately to the maintainer rather than publishing exploit details in a public issue.
