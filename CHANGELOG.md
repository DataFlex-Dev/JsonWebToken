# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.1] - 2026-12-28
- Fixed cWebJWTSessionManager accepting session tokens with an invalid signature, which allowed an attacker who knew a username to log in as that user. Upgrade from 1.0.0. Applications using cWebSessionManagerStandard are not affected. [DF-7076]
- DecodeString and FromUCharArray now return the new C_JWT_VERIFICATION_FAILED (-10) when signature verification fails, instead of a positive l8w8jwt code. Code that checks for those positive codes must be updated. [DF-7076]
