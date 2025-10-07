# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.0] - 2025-10-07

### Changed

- **BREAKING (TypeScript only)**: `get()` method now properly returns `T | null` instead of `T`. This was always the runtime behavior, but TypeScript types now correctly reflect it.
- Improved build system: Migrated from manual `tsc` to `tsup` for proper dual ESM/CJS builds
- Updated package.json exports to correctly reference generated files

### Fixed

- Removed unsafe `null as any` type casts that bypassed TypeScript's type safety
- Removed `@ts-ignore` comments by using Zod's public API (`ZodDefault` type) instead of accessing internal properties
- Build output now properly generates both ESM (`index.js`) and CJS (`index.cjs`) formats

### Added

- Type guard for checking default values using `instanceof ZodDefault`
- Proper TypeScript declaration files for both ESM and CJS formats

## [0.0.3] - Previous Release

### Added

- Default values support for storage schemas
- Enhanced error handling in non-strict mode

## [0.0.2] - Initial Releases

### Added

- Type-safe localStorage wrapper with Zod validation
- Support for key prefixing
- Strict and non-strict validation modes
- Core methods: get, set, remove, clear, has, getRegisteredKeys
