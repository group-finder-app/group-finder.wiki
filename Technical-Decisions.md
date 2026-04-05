# Design & Architecture Decisions

## Decision Log

### Decision: structure & tech stack
**Date:** milestone 02 - due feb 27th, 2026
**Decision Makers:** All members
**Status:** adopted

**Description:**
we are using a monorepo structure where the frontend and backend are in separate folders. The frontend utilizes JavaScript, HTML, and CSS, while the backend is powered by Node.js.

**Rationale:** 
simplicity, not many dependencies 

### Decision: routing & middleware management
**Date:** milestone 03 - due april 5th, 2026
**Decision Makers:** All members
**Status:** adopted

**Description:** 
we decided to utilize the express router to modularize our API endpoints and implement custom middleware for request logging and error handling.

**Rationale:** 
this helped with potential scalability issues and later debugging. 

