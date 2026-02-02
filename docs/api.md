# API Overview

This page summarizes key routes based on the repository's `urls.py` files and templates. Replace placeholders with the exact paths from your code.

## Job App
- Module urls: `Software_lab/job/urls.py` includes `Software_lab/job/app/urls.py`
- Likely endpoints (verify in `Software_lab/job/app/urls.py` and views):
  - GET /jobs/ — list jobs
  - GET /jobs/<id or slug>/ — job details
  - GET/POST /jobs/create/ or /jobs/publish/ — create/publish job
  - GET/POST /jobs/<id>/quiz/ — take job quiz
  - GET/POST /jobs/<id>/quiz/build/ — quiz builder for a job

## Courses and Quizzes
- Expected endpoints (based on templates in `static/templates/courses` and `static/templates/quizzes`):
  - GET /courses/ — course list
  - GET /courses/<id>/ — course detail
  - GET/POST /courses/create/ — create course
  - GET /quizzes/ — list quizzes
  - GET /quizzes/<id>/ — quiz detail
  - GET/POST /quizzes/<id>/take/ — take quiz
  - GET /quizzes/<id>/result/ — view results

## Accounts & Profiles
- Authentication (templates in `static/templates/auth`):
  - GET/POST /auth/login/
  - GET/POST /auth/signup/
  - GET/POST /auth/two_factor/
- Profiles (templates in `static/templates/profile`):
  - GET /profile/
  - GET/POST /profile/edit/
  - GET/POST /profile/account_settings/

## Admin
- Django Admin: /admin/
- Custom admin routes (see `Software_lab/admin/urls.py`):
  - /admin/items/ — admin items
  - /admin/manage-users/ — manage users

## Notes
- Use `Software_lab/job/urls.py`, `Software_lab/job/app/urls.py`, and `Software_lab/job/app/views.py` to finalize exact route names, parameters, and HTTP methods.
- If you expose any JSON APIs, document request/response payloads here with examples.
