# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a collection of interactive educational web games and study materials in Swedish. The project contains self-contained HTML files with inline CSS and JavaScript - no build tools, package manager, or external dependencies.

## Running the Project

Open any HTML file directly in a browser. No server required. Start with `index.html` in each module folder.

## Structure

Each folder represents a separate study test/subject. Folders are independent and can have completely different game types, styles, and implementations.

Current folders:
- **svensk-historia-1700/**: Swedish 18th century history (Frihetstiden & Gustavianska tiden)
- **biologi-ak-8/**: Biology for 8th grade (digestion and respiration)

## Architecture Notes

- Each folder must use its own unique localStorage key (e.g., `svenskHistoria1700` for that folder)
- Game HTML files are self-contained (styles, scripts, and content inline)
- No shared code between folders - each test module is fully independent
- Content is in Swedish and targets school-age students
