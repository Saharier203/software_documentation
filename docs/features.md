# Features

This document outlines key capabilities discovered from the repository structure and templates. Update the details as you confirm exact behaviors from views and models.

## Jobs
- Browse job listings (templates in `static/templates/jobs/job_list.html`)
- View job detail pages (`job_detail.html`)
- Publish and manage jobs (`job_publish.html`, `job_form.html`)
- Job-specific quizzes: build and take quizzes (`job_quiz_form.html`, `quiz_builder.html`, `quiz.html`)

## Courses and Quizzes
- Course list, details, creation, and admin (`course_list.html`, `course_detail.html`, `create_course.html`, `course_admin.html`, `my_courses.html`)
- Quiz lifecycle:
  - List quizzes (`quiz_list.html`)
  - Quiz details (`quiz_detail.html`)
  - Take quizzes (`take_quiz.html` or `quiz.html`)
  - View results (`quiz_result.html`)
  - Course-linked quizzes (`course_quiz.html`)
- Data model (from migrations): Question, Choice, Quiz, QuizCategory, Enrollment, Lesson, LessonCompletion, Certificate, Education, Experience, Language, Project, JobQuiz, etc.

## Accounts and Profiles
- Authentication: login, signup, optional two-factor (`static/templates/auth/`)
- Profiles: view/edit profile and account settings (`static/templates/profile/` and `Software_lab/static/templates/profile/`)
- Custom user model in `Software_lab/accounts/models.py`

## Administration
- Django admin and custom admin views (`Software_lab/admin/`)
- Templates for admin items and user management (`static/templates/admin_item/`)
- Admin dashboard (`static/templates/admin_dashboard.html`)

## Theming
- Shared base layouts: `theme/templates/base.html`, `theme/templates/base-admin.html`
- Stylesheets in `theme/static/css/`

## Media & Static
- Static assets under `/static/` and `/Software_lab/static/`
- Media uploads under `/media/`

## Load Testing
- Locust configuration available (e.g., `locustfile.py`)
- Typical pattern: an HttpUser with `on_start` for login and tasks hitting key endpoints

## Project Structure Highlights
- Django project roots under `job/` and `Software_lab/job/`
- Core app duplicated at root `app/` and `Software_lab/app/` (ensure you use the intended one)

Tip: Align the templates and urls with the active Django settings module (likely `Software_lab.job.settings`).
