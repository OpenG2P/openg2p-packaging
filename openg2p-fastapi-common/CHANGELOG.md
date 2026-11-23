# openg2p-fastapi-common

_Published automatically._

**Repository:** [github.com/OpenG2P/openg2p-fastapi-common](https://github.com/OpenG2P/openg2p-fastapi-common)

| Version | Date | Type | Notes |
| --- | --- | --- | --- |
| [`develop`](#v-branch-develop) | 2026-11-23 | branch |  |
| [`1.3.0`](#v-1-3-0) | 2026-11-17 | release |  |
| [`1.2.2`](#v-1-2-2) | 2026-10-01 | release |  |
| [`1.2.1`](#v-1-2-1) | 2026-09-04 | release |  |
| [`1.2.0`](#v-1-2-0) | 2026-09-01 | release |  |

# Releases

<a id="v-1-3-0"></a>

## openg2p-fastapi-common 1.3.0 — 2026-11-17

<!-- build:1.3.0 revision:e63557ebc9a42f806945a0c27d7bc4ebb003c5bd ts:1794900833 -->

_commit `e63557e` · changes since release 1.2.2_

### Release notes

## What's Changed
* Enhance database connection settings for asyncpg with PgBouncer support by @vin0dkhichar in https://github.com/OpenG2P/openg2p-fastapi-common/pull/71
* [G2P-5811](https://openg2p.atlassian.net/browse/G2P-5811) Refactor key management in crypto helpers to share a process-wide key cache by @vin0dkhichar in https://github.com/OpenG2P/openg2p-fastapi-common/pull/73
* Merge branch '1.2' into develop by @vin0dkhichar in https://github.com/OpenG2P/openg2p-fastapi-common/pull/74
* Bump version to 1.3.0 by @vin0dkhichar in https://github.com/OpenG2P/openg2p-fastapi-common/pull/75


**Full Changelog**: https://github.com/OpenG2P/openg2p-fastapi-common/compare/1.2.2...1.3.0

### Summary

- **Major:** Version bump to 1.3.0, reflecting significant updates and changes.
- Notification system removal: eliminated Novu notification implementation and all related configurations, streamlining the codebase.
- Key management enhancement: introduced a process-wide key cache for Partner Management in CryptoHelpers, improving efficiency and refactoring existing key management.
- Database improvements: enhanced connection settings for asyncpg with PgBouncer support and updated init_db tests to verify additional PostgreSQL connection arguments.
- Dependency update: upgraded pyupgrade to version 3.21.2 in the pre-commit configuration.

### Changes

- Update pyupgrade version to v3.21.2 in pre-commit configuration ([`3cdae79`](https://github.com/OpenG2P/openg2p-fastapi-common/commit/3cdae7936e434d3e65d18bdc9bf7ee7fd39d6ab3))
- Bump version to 1.3.0 ([`fdbbe2c`](https://github.com/OpenG2P/openg2p-fastapi-common/commit/fdbbe2c7fcf315fd3d873740f843604479261849))
- Remove Novu notification implementation and related configurations ([`a947250`](https://github.com/OpenG2P/openg2p-fastapi-common/commit/a9472505057dd275bc541f67277b105b64419034))
- Implement process-wide key cache for Partner Management in CryptoHelpers ([`6ca9e5c`](https://github.com/OpenG2P/openg2p-fastapi-common/commit/6ca9e5cd6875a4bdf584e3570eec8108df6164eb))
- [G2P-5811](https://openg2p.atlassian.net/browse/G2P-5811) Refactor key management in crypto helpers to share a process-wide key cache ([`ab0ea5d`](https://github.com/OpenG2P/openg2p-fastapi-common/commit/ab0ea5dc334e7eb3d3c240c47b8ebbc16f937ddf))
- Enhance init_db test to verify additional connection arguments for PostgreSQL ([`9859382`](https://github.com/OpenG2P/openg2p-fastapi-common/commit/98593820b17b63220c08bfd071e5171e8c60e63b))
- Enhance database connection settings for asyncpg with PgBouncer support ([`6753b84`](https://github.com/OpenG2P/openg2p-fastapi-common/commit/6753b846e9c9f853b8526700453a20c492ee6507))

<a id="v-1-2-2"></a>

## openg2p-fastapi-common 1.2.2 — 2026-10-01

<!-- build:1.2.2 revision:044315b60846e2be90d8bf36069201c04c3a9294 ts:1790829749 -->

_commit `044315b` · changes since release 1.2.1_

### Release notes

## What's Changed
* Pin sqlalchemy version to 2.0.20 by @mkumar-02 in https://github.com/OpenG2P/openg2p-fastapi-common/pull/72


**Full Changelog**: https://github.com/OpenG2P/openg2p-fastapi-common/compare/1.2.1...1.2.2

### Summary

- Dependency management: pinned SQLAlchemy version to 2.0.20 to ensure compatibility and stability.

### Changes

- Pin sqlalchemy version to 2.0.20 ([`e306fe9`](https://github.com/OpenG2P/openg2p-fastapi-common/commit/e306fe98cb07ff7b2f0f0f1f6f9c35d3e14bdf5d))

<a id="v-1-2-1"></a>

## openg2p-fastapi-common 1.2.1 — 2026-09-04

<!-- build:1.2.1 revision:4a05bf1b5ead891d37cbdabded4c668721d5f1be ts:1788511318 -->

_commit `4a05bf1` · changes since release 1.2.0_

### Release notes

## What's Changed
* [G2P-5620](https://openg2p.atlassian.net/browse/G2P-5620) Enhance database connection management with async sessionmak… by @vin0dkhichar in https://github.com/OpenG2P/openg2p-fastapi-common/pull/68
* Fix session management integration in crypto modules for 1.2 branch by @vin0dkhichar in https://github.com/OpenG2P/openg2p-fastapi-common/pull/69
* Bump version to 1.2.1 by @vin0dkhichar in https://github.com/OpenG2P/openg2p-fastapi-common/pull/70


**Full Changelog**: https://github.com/OpenG2P/openg2p-fastapi-common/compare/1.2.0...1.2.1

### Summary

- **Major:** Version bump to 1.2.1, indicating a new release.
- Security enhancement: fixed session management integration in crypto modules for improved reliability.
- Database improvements: enhanced connection management with async sessionmaker and optimized pool settings for better performance.
- Documentation updates: revised README to reflect migration to GitLab, including formatting fixes and updated repository links. 
- New test coverage: added a test file for database pool and sessionmaker functionality.

### Changes

- Bump version to 1.2.1 ([`3eda2e4`](https://github.com/OpenG2P/openg2p-fastapi-common/commit/3eda2e43f91b0c02e05f599c56935d5e2088d963))
- Fix session management integration in crypto modules for 1.2 branch ([`e65568f`](https://github.com/OpenG2P/openg2p-fastapi-common/commit/e65568f0e8e1812aba4ecef1666d48f4e789d586))
- [G2P-5620](https://openg2p.atlassian.net/browse/G2P-5620) Enhance database connection management with async sessionmaker and pool settings ([`17057b7`](https://github.com/OpenG2P/openg2p-fastapi-common/commit/17057b7ec69f02bc982813886749d61a4f94d620))
- Update README to reflect repository migration to GitLab ([`6a5ed6d`](https://github.com/OpenG2P/openg2p-fastapi-common/commit/6a5ed6dea154808836ba540d1fa46d401e2fac77))
- Update README to reflect repository migration to GitLab ([`491b36b`](https://github.com/OpenG2P/openg2p-fastapi-common/commit/491b36b0e9fed5065ae20455f8dc27ffbd76a7f7))
- Revise README to indicate GitLab migration ([`406933a`](https://github.com/OpenG2P/openg2p-fastapi-common/commit/406933a4913430d9096c0aa4a59dc5f171b89b79))
- Fix README formatting and update repository link ([`ef554af`](https://github.com/OpenG2P/openg2p-fastapi-common/commit/ef554afb6616d7764d65605e71eb069c1075f7c9))
- Format project name and update repository location ([`8df6fe7`](https://github.com/OpenG2P/openg2p-fastapi-common/commit/8df6fe726af4eef7ec281d9890e45dc31ef10509))
- Update README.md ([`1dd3991`](https://github.com/OpenG2P/openg2p-fastapi-common/commit/1dd39910c6f1c8b7dcbeba46aa3d2a186e75b480))

<a id="v-1-2-0"></a>

## openg2p-fastapi-common 1.2.0 — 2026-09-01

<!-- build:1.2.0 revision:2926e24b19fb04dba31b40d326d6ad59b2ad30b7 ts:1788254820 -->

_commit `2926e24` · changes since release v1.1.5_

### Release notes

## What's Changed
* 1.1 into develop by @PSNAppz in https://github.com/OpenG2P/openg2p-fastapi-common/pull/58
* 1.1 by @venky-ganapathy in https://github.com/OpenG2P/openg2p-fastapi-common/pull/64
* [G2P-5581](https://openg2p.atlassian.net/browse/G2P-5581) remove obsolete openg2p-fastapi-partner-auth module and introduce centralized crypto/key management by @pjoshi751 in https://github.com/OpenG2P/openg2p-fastapi-common/pull/67

## New Contributors
* @venky-ganapathy made their first contribution in https://github.com/OpenG2P/openg2p-fastapi-common/pull/64
* @pjoshi751 made their first contribution in https://github.com/OpenG2P/openg2p-fastapi-common/pull/67

**Full Changelog**: https://github.com/OpenG2P/openg2p-fastapi-common/compare/v1.1.7...1.2.0

### Summary

- **Major:** Removed deprecated authentication components and the obsolete openg2p-fastapi-partner-auth module, introducing centralized crypto/key management in openg2p-fastapi-common.
- Notification system enhancement: Added Novu notification implementation and related configurations.
- Database connection stability: Enabled connection-pool pre-ping and recycle to prevent stale pooled connections, addressing intermittent HTTP 500 errors.
- Security improvements: Introduced middleware for security headers in API responses and added tests for these headers.
- Dependency updates: Updated FastAPI dependency and made changes to various dependency manifests.
- Changelog management: Implemented automated library changelog tracking and removed the obsolete manual tag.yml.
- Local crypto management added to bypass Keymanager, along with caching of keys for partner management service.

### Changes

- [G2P-5605](https://openg2p.atlassian.net/browse/G2P-5605) Point the package metadata at GitHub ([`ad1b0b1`](https://github.com/OpenG2P/openg2p-fastapi-common/commit/ad1b0b1573b4982d9304ad4531f5a4763ada3cf1))
- [G2P-5602](https://openg2p.atlassian.net/browse/G2P-5602) Add Novu notification implementation and related configurations ([`0a2bc12`](https://github.com/OpenG2P/openg2p-fastapi-common/commit/0a2bc128c25b0bd33036a3e395eff49f69c9ea1e))
- G2p-5581 Remove deprecated authentication components and update FastAPI dependency ([`7103451`](https://github.com/OpenG2P/openg2p-fastapi-common/commit/710345129fea2f554a2276b08af60a5251a607b1))
- [G2P-5581](https://openg2p.atlassian.net/browse/G2P-5581) remove obsolete openg2p-fastapi-partner-auth module and introduce centralized crypto/key management in openg2p-fastapi-common ([`3d0442a`](https://github.com/OpenG2P/openg2p-fastapi-common/commit/3d0442af074881302ec56abd203b12fb2464a7c9))
- [G2P-5383](https://openg2p.atlassian.net/browse/G2P-5383) fastapi-common: enable connection-pool pre-ping and recycle — SQLAlchemy defaults (pre_ping=False, recycle=-1) let every service hand out stale pooled connections, surfacing as intermittent HTTP 500s (asyncpg ConnectionDoesNotExistError) on long-running pods such as the Consent Manager ([`b11fac3`](https://github.com/OpenG2P/openg2p-fastapi-common/commit/b11fac39f8db6dc12581bf14d179c67ed5bce672))
- [G2P-5335](https://openg2p.atlassian.net/browse/G2P-5335) Grant packages: write in library changelog caller (reusable images/chart jobs require it at startup) ([`dd7de09`](https://github.com/OpenG2P/openg2p-fastapi-common/commit/dd7de091b14b9080791d131ecd8151cd35b31fd7))
- [G2P-5261](https://openg2p.atlassian.net/browse/G2P-5261) Fix ruff C408 (dict() -&gt; literal) in test_partner_mgmt_key_store.py ([`9ddccc0`](https://github.com/OpenG2P/openg2p-fastapi-common/commit/9ddccc00f502c49415c0220e72d17a4a8edc3c5a))
- Just to trigger workflows, no change in code ([`17cda3d`](https://github.com/OpenG2P/openg2p-fastapi-common/commit/17cda3d3341420b50b50d2950b97db3c7a9885d3))
- [G2P-5335](https://openg2p.atlassian.net/browse/G2P-5335) Add library changelog tracking; drop obsolete manual tag.yml ([`c129243`](https://github.com/OpenG2P/openg2p-fastapi-common/commit/c129243dd26f802a8861563fe38d4c8d37544254))
- [G2P-5261](https://openg2p.atlassian.net/browse/G2P-5261) Caching of keys added as we are using partner management service going forward. ([`8869814`](https://github.com/OpenG2P/openg2p-fastapi-common/commit/886981402893b9011dc6a68ffdf2448fba1c85df))
- [G2P-5209](https://openg2p.atlassian.net/browse/G2P-5209) Local crypto management added (to bypass Keymanager) ([`f77ff90`](https://github.com/OpenG2P/openg2p-fastapi-common/commit/f77ff9008e5cc84af13e3be5e675a4e444e142c6))
- [G2P-4490](https://openg2p.atlassian.net/browse/G2P-4490) style: pre-commit fix ([`9ed50ea`](https://github.com/OpenG2P/openg2p-fastapi-common/commit/9ed50eac614055ec339908135ca0e87c8703bb95))
- [G2P-4490](https://openg2p.atlassian.net/browse/G2P-4490) test(api): add tests for security headers in api responses ([`50799bb`](https://github.com/OpenG2P/openg2p-fastapi-common/commit/50799bb55fe993b7d2e3893f96e5cec0d6a31a2b))
- [G2P-4490](https://openg2p.atlassian.net/browse/G2P-4490) feat(api): add security headers middleware ([`ae620d0`](https://github.com/OpenG2P/openg2p-fastapi-common/commit/ae620d08a6a3ef57f812c06939299ccd51239c31))

# Branches (moving)

<a id="v-branch-develop"></a>

## openg2p-fastapi-common — `develop` branch (2026-11-23)

_moving branch · latest commit `8279414` · baseline: 1.2.2_
<!-- build:develop revision:82794142d1e8702225e5201fa47e6d55a74f589c ts:1795410024 -->

### Summary

_Changes on `develop` since 1.2.2:_

- **Major:** Refactored key management in crypto helpers to implement a process-wide key cache for Partner Management, enhancing performance and efficiency.
- Removed Novu notification implementation and related configurations, streamlining the codebase by eliminating unused components.
- Introduced JWTValidationHelper and JWTSignatureValidator for improved JWT handling, now utilized by iam-core following the migration of partner_auth.
- Enhanced database connection settings to support asyncpg with PgBouncer, improving database performance and connection management.
- Updated init_db tests to verify additional connection arguments for PostgreSQL, ensuring better test coverage and reliability.
- CI improvements include cache warm-up and general cleanup, optimizing the build process and reducing overhead.

### Recent commits (latest 5)

- [G2P-5956](https://openg2p.atlassian.net/browse/G2P-5956) JWTValidationHelper and JWTSignatureValidator in openg2p_fastapi_common.crypto (from 1.3): iam-core develop imports them since partner_auth moved here ([`8279414`](https://github.com/OpenG2P/openg2p-fastapi-common/commit/82794142d1e8702225e5201fa47e6d55a74f589c))
- ci: cleanup ([`9445ac6`](https://github.com/OpenG2P/openg2p-fastapi-common/commit/9445ac64f82e0e26716d7fefc6fd0703c7de2be2))
- ci: warm cache ([`dda1be2`](https://github.com/OpenG2P/openg2p-fastapi-common/commit/dda1be2f39bea87be74c4ba79f8d0aeabb948c5f))
- Remove Novu notification implementation and related configurations ([`a947250`](https://github.com/OpenG2P/openg2p-fastapi-common/commit/a9472505057dd275bc541f67277b105b64419034))
- Implement process-wide key cache for Partner Management in CryptoHelpers ([`6ca9e5c`](https://github.com/OpenG2P/openg2p-fastapi-common/commit/6ca9e5cd6875a4bdf584e3570eec8108df6164eb))

---

> **What's shown here.** This is a **library**, consumed directly by git
> reference (a branch, tag, or commit) — there is no image or chart. Each
> **tagged version** is listed in full; each tracked **branch** shows its
> current state and its **last 5 commits**. Pin a **tag** (or a commit)
> for a fixed version, or a **branch** to track the latest. This page is
> generated automatically from commit history; do not edit it by hand.
