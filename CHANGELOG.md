# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.1.0] - 2026-11-26
### Added
- feat(): collectors for orchestra audition opportunities: Muvac, Musical Chairs, a
  manually maintained list of Czech orchestras, and Czech violin-teaching
  sources.
- feat(): AI evaluator (Gemini Flash / Groq) that extracts position, orchestra, city,
  country, and deadline, and assigns a relevance score from 0 to 100.
- feat(): SQLite storage with URL-based deduplication.
- feat(): slack and email notifications for opportunities scoring at or above
  `MIN_SCORE`.
- feat(): weekly report agent summarizing collected opportunities.
- feat(): read-only GraphQL API at `/graphql` with bearer-token authentication and a
  `/health` endpoint.
- feat(): local MCP server (stdio) with tools to search opportunities, fetch a single
  opportunity, and generate a weekly report.
- feat(): Unit and integration test suites covering collectors, evaluator, storage,
  notifications, API, and the full pipeline.
### Changed
- chore(): updated packages