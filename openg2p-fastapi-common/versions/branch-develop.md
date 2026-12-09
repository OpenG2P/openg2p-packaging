## openg2p-fastapi-common — `develop` branch (2026-12-09)

_moving branch · latest commit `f39b9bf` · baseline: 1.3.0_
<!-- build:develop revision:f39b9bf9254cd41b4feff3a77c12c864e06daee7 ts:1796806051 -->

### Summary

_Changes on `develop` since 1.3.0:_

- JWT validation enhancements: introduced `JWTValidationHelper` and `JWTSignatureValidator` classes in `openg2p_fastapi_common.crypto`, with updated imports for `iam-core` following the relocation of `partner_auth`.
- CI improvements: performed cache warming and general cleanup to optimize build processes.

### Recent commits (latest 5)

- [G2P-5956](https://openg2p.atlassian.net/browse/G2P-5956) JWTValidationHelper and JWTSignatureValidator in openg2p_fastapi_common.crypto (from 1.3): iam-core develop imports them since partner_auth moved here ([`8279414`](https://github.com/OpenG2P/openg2p-fastapi-common/commit/82794142d1e8702225e5201fa47e6d55a74f589c))
- Add JWT signature validation classes and update imports ([`e50c3d9`](https://github.com/OpenG2P/openg2p-fastapi-common/commit/e50c3d9928b62f26c0ef1eadc57e4789c6e84d16))
- ci: cleanup ([`9445ac6`](https://github.com/OpenG2P/openg2p-fastapi-common/commit/9445ac64f82e0e26716d7fefc6fd0703c7de2be2))
- ci: warm cache ([`dda1be2`](https://github.com/OpenG2P/openg2p-fastapi-common/commit/dda1be2f39bea87be74c4ba79f8d0aeabb948c5f))
- Update pyupgrade version to v3.21.2 in pre-commit configuration ([`3cdae79`](https://github.com/OpenG2P/openg2p-fastapi-common/commit/3cdae7936e434d3e65d18bdc9bf7ee7fd39d6ab3))
