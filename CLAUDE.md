# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

NATO Alphabet Translator - a simple web application that converts text to NATO phonetic alphabet (Alpha, Bravo, Charlie, etc.) and numbers (Zero through Nine).

## Development

This is a single-file static web application (`index.html`) with no build tools or dependencies. To run locally, open `index.html` in a browser or use any static file server.

## Architecture

All code is contained in `index.html`:
- Inline CSS styles in `<style>` block
- JavaScript `NATO` object maps A-Z and 0-9 to phonetic words
- `translate()` function converts input text to NATO alphabet output