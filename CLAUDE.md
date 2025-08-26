# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

NeoWeb is a next-generation web platform that aims to provide better User Experiences (UX) and Developer Experiences (DX). It is fundamentally different from the current web and is not compatible with existing web standards and technologies.

## Repository Structure

This repository contains:
- `rfcs/` - Request for Comments documents that define the project specifications and design decisions
- `README.md` - Main project documentation

## Development Workflow

### RFCs (Request for Comments)
- New features and major changes should be documented as RFCs in the `rfcs/` directory
- Follow the naming convention: `NNNN-descriptive-name.md` (e.g., `0001-glossary.md`)
- RFCs should include: Start Date, Status, Author(s), Tags, and Abstract sections
- Current status options: Draft (in development)

### Branch Strategy
- Main development branch: `develop`
- Create feature branches from `develop`
- Submit pull requests back to `develop`

## Key Concepts

This project is establishing new web paradigms, so terminology and concepts may differ significantly from traditional web development. Refer to `rfcs/0001-glossary.md` for project-specific terminology and definitions.

## Important Notes

- This is a research and specification project, not a traditional codebase with build/test commands
- Focus on documentation quality and RFC standards when contributing
- The project is in early stages with foundational concepts being established