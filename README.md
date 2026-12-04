# Campus Administration Portal (CA Portal)

A web-based portal concept for managing campus services, with a library module for discovering and managing books.

## Project goals

- Provide secure sign-in and role-aware access for students, staff, and administrators.
- Give users a dashboard with relevant account and service information.
- Make the library catalogue searchable and easy to browse.
- Support book catalogue management, issue/return tracking, fines, and reports.

## Core requirements

1. **Authentication:** users can sign in and access features permitted by their role.
2. **Dashboard:** show a concise overview of user activity and important updates.
3. **Book search:** search the catalogue by title, author, ISBN, or category.
4. **Book management:** authorized staff can add, edit, and remove catalogue records.
5. **Issue and return:** track borrowed books, due dates, and returns.
6. **Fines:** calculate and display overdue fines with payment/status tracking.
7. **Reports:** provide summaries of catalogue, circulation, and overdue activity.

## Book search feature

The `book-search-feature` branch introduces a reusable search helper for filtering catalogue records. Search should be case-insensitive, tolerate missing optional fields, and match title, author, ISBN, and category.

## Development workflow

- Create focused feature branches from `main`.
- Keep changes small and explain them in pull requests.
- Add or update tests when application code is introduced.
- Use GitHub Issues to track requirements and defects.

## Current status

This repository currently contains the project brief and the initial book-search feature helper. The application framework and persistence layer can be selected as implementation work begins.
