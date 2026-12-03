# BacII Finder

BacII Finder helps students find their Grade 12 baccalaureate result without scrolling through hundreds of pages.

Each province publishes its results as a long PDF. An operator loads that PDF into BacII Finder once. A student then picks their province and searches by name or exam desk number, and the bot replies with their result — including a picture of the exact row from the official document.

**Status:** early design.

## The problem

Results are published as long PDFs, and sometimes as social-media photos. Finding one name among 180+ pages on a phone is slow and frustrating.

## How it works

1. An operator adds a province's official results PDF.
2. BacII Finder reads the document and builds a searchable list of students for that province.
3. A student chooses their province and types their name or desk number.
4. The bot returns the matching result and a cropped image of the row.

Names are read from the document with Khmer text recognition, so small spelling differences are tolerated. The desk number is an exact fallback.
