# Expedition 001: BattleTech Character Creator

| Field | Value |
|-------|-------|
| **Expedition** | 001 |
| **Subject** | BattleTech Character Creator |
| **Status** | Investigation |
| **Language** | C++ |
| **Framework** | Qt 4 |
| **Build System** | qmake |
| **Objective** | Recover design knowledge before modernization |

---

## Purpose

This expedition investigates an abandoned BattleTech Character Creator written
in C++ using Qt 4.

Although the source code remains available, much of the knowledge required to
understand the application's architecture has been lost. Documentation is
limited, the original design rationale is largely unknown, and many
implementation decisions can only be recovered through careful investigation.

Rather than treating the project as software to be rewritten, this expedition
approaches it as a software archaeology project.

The objective is to recover the knowledge that once surrounded the code before
attempting to modernize it.

---

## Why This Project?

The BattleTech Character Creator was selected because it represents a typical
example of Lostware: software that still exists but can no longer be fully
understood without investigation.

The application continues to function, but understanding how it works requires
reading source code, examining historical development practices, and
reconstructing relationships that are no longer documented.

Recovering that knowledge is the primary objective of this expedition.

---

## Expedition Objectives

The purpose of this investigation is to answer questions such as:

- How is the application structured?
- How does the startup process work?
- How are resources loaded and managed?
- How do the major components interact?
- Which assumptions exist throughout the codebase?
- Which behaviors must be preserved?
- Which areas can be modernized safely?

Every answer contributes to rebuilding the application's institutional
knowledge.

---

## Guiding Principle

> **Understand before changing. Preserve before replacing.**

---

## Scope

The current investigation includes:

- repository organization;
- build configuration;
- application startup;
- resource loading;
- user interface architecture;
- object ownership and lifetime;
- dependencies;
- modernization constraints.

Additional areas will be documented as the expedition progresses.

---

## Current Status

**Phase:** Investigation

Initial exploration has identified:

- a legacy Qt 4 application using qmake;
- an undocumented startup sequence;
- tightly coupled resource loading;
- several opportunities for documentation before modernization.

These observations represent the starting point of the investigation and will
be expanded as evidence is collected.

---

## Success Criteria

This expedition will be considered successful when:

- the application's architecture has been documented;
- its build process is reproducible;
- major subsystems have dedicated field reports;
- modernization opportunities have been identified;
- future contributors can understand the application without repeating the
  initial investigation.

Success is measured not by how much code is rewritten, but by how much
understanding is recovered.

___