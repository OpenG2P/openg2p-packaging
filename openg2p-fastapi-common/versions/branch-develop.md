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
