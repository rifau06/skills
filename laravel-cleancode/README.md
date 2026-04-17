# skills-laravel-cleancode

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Laravel Version](https://img.shields.io/badge/Laravel-12%2B-red.svg)](https://laravel.com)

A comprehensive Agent Skill for Laravel 12+ that enforces Clean Code architecture, including Layered Architecture (Service/Repository), strict Type Safety, Security best practices, and automated API response patterns.

This skill is designed to be used by AI coding assistants (like Antigravity, Claude Code, or Cursor) to ensure all generated or refactored code follows a strict, professional standard.

## 🚀 Features

- **Layered Architecture**: Standardized Flow (Request → Controller → Service → Repository → Model).
- **Security First**: Policy-based authorization, Mass Assignment protection, and strict Rate Limiting.
- **Testing Standards**: Unit Testing for Services (Mocking) and Feature Testing for API/Web Controllers.
- **Performance Optimized**: Automated Eager Loading, Caching patterns, and Query optimization guides.
- **Standardized API Responses**: Centralized `ApiResponse` and `ResponseCode` structure for consistent client consumption.

## 📦 Installation

This skill follows the [Agent Skills](https://agentskills.io) standard. You can install it in your compatible AI agent environment:

```bash
npx skills add https://github.com/rifau06/skills --skill laravel-cleancode
```

Or clone it manually into your skills directory:

```bash
git clone https://github.com/rifau06/skills.git
cd laravel-cleancode
```

## 📖 Usage

Once installed, the agent will automatically trigger this skill when you:
- Create new Laravel modules or endpoints.
- Request code reviews for Laravel projects.
- Refactor existing controllers into Service/Repository layers.
- Implement security policies or testing suites.

## 🗂️ Documentation References

Detailed guides are available in the `references/` directory:
- [Security Standards](references/security.md)
- [Testing Standards](references/testing.md)
- [Performance & Caching](references/performance.md)
- [Full Code Examples](references/examples.md)

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---
Created by **rifau06**
