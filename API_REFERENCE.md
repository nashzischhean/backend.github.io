# JobConnect Cambodia — Backend API Reference

Base URL (local): `http://localhost:8000/api/v1`

Send `Accept: application/json` on all requests, and `Authorization: Bearer <token>` for protected endpoints.

## Demo Accounts (Seeded via `php artisan migrate:fresh --seed`)

| Role | Email | Password |
| :--- | :--- | :--- |
| Administrator | `admin@jobconnect.kh` | `password123` |
| Employer (Mekong Digital) | `hr@mekongdigital.kh` | `password123` |
| Employer (Angkor Heritage) | `talent@angkorhospitality.kh` | `password123` |
| Employer (Bayon Microfinance) | `careers@bayonfinance.kh` | `password123` |

Job seeker accounts are not seeded. Candidates appear after users register through the app.

## Switching from SQLite to MySQL

1. Create a MySQL database named `jobconnect_cambodia`.
2. Update `.env` using the MySQL settings shown in `.env.example`:
   ```env
   DB_CONNECTION=mysql
   DB_HOST=127.0.0.1
   DB_PORT=3306
   DB_DATABASE=jobconnect_cambodia
   DB_USERNAME=root
   DB_PASSWORD=
   ```
3. Run:
   ```bash
   php artisan migrate:fresh --seed
   php artisan storage:link
   php artisan serve
   ```

## Endpoints Summary

### Authentication
- `POST /auth/register` — Register `job_seeker` or `employer` (admin registration blocked)
- `POST /auth/login` — Login and receive Sanctum bearer token
- `POST /auth/forgot-password` — Submit `email`. The response is the same for unknown accounts, recent requests and successful sends.
- `POST /auth/reset-password` — Submit `email`, `token` (the complete code from the email), `password` (at least eight characters) and `password_confirmation`. Success revokes all Sanctum tokens. Sign in again with the new password.
- `POST /auth/logout` — Revoke current access token (`auth:sanctum`)
- `GET /auth/me` — Fetch authenticated user with role profile/company (`auth:sanctum`)

#### Password recovery setup

For local testing on Windows set `APP_ENV=local` and `MAIL_MAILER=mailpit` in the backend `.env`. Run **Start JobConnect inbox.cmd** from the Flutter project and keep its window open. The [Flutter README](../../Fronted/job_finder_app/README.md) covers installation. The local mailer sends to `127.0.0.1:1025`. Read the newest email in the [test inbox](http://127.0.0.1:8025/) on this computer. Nothing goes to an external mailbox.

With this setup `POST /auth/forgot-password` includes `"delivery": "mailpit"` for registered, unregistered and throttled requests. If the test inbox is offline the endpoint returns HTTP 503 before creating a code. The Flutter debug app offers a shortcut to the test inbox. Use the full 64-character code from the email.

Use **Forgot Password?** in Live API mode. Laravel's password broker issues a single-use code valid for 60 minutes, with a 60-second resend interval. In local development, `MAIL_MAILER=log` writes the email to `storage/logs/laravel.log`. Keep that log private. For delivery to inboxes, configure a mail provider in the backend `.env` using the settings in `config/mail.php` and clear cached configuration with `php artisan config:clear`. SMTP uses `MAIL_MAILER=smtp`, `MAIL_HOST`, `MAIL_PORT`, `MAIL_USERNAME`, `MAIL_PASSWORD`, `MAIL_SCHEME` and a verified `MAIL_FROM_ADDRESS`.

### Public Discovery
- `GET /categories` — Active job categories with published job counts
- `GET /jobs` — Search & filter published jobs (`q`, `category_id`, `location`, `job_type`, `experience_level`, `salary_min`, `salary_max`, `company_id`, `sort`, `per_page`); numeric salary filters match overlapping salary ranges and retain negotiable/competitive posts
- `GET /jobs/{job}` — View published or expired job details. Scheduled, draft, rejected and closed listings are restricted to the owner or an administrator.
- `GET /companies/{company}` — View company profile and its published jobs
- `GET /profile-images/{filename}` — Serve a public profile image through the API origin

### Shared Authenticated
- `GET /talents/{id}` — Returns the candidate profile. Only shared methods appear under `data.contact.phone` and `data.contact.telegram`. Directory and saved candidate lists omit both.
- `POST /profile/avatar` — Upload or replace the signed-in user's profile image (`avatar`: jpg/jpeg/png/webp, max 2MB)
- `GET /resumes/{resume}/download` — Authorized private CV download (owner, admin, or employer who received an application with that CV)
- `GET /messages/conversations` — Conversation list with unread counts
- `GET /messages/{user}` — Message thread with `{user}` (marks incoming messages read)
- `POST /messages` — Send message (`receiver_id`, optional `application_id`, `body`)
- `GET /notifications` — Paginated notifications + `unread_count`
- `PATCH /notifications/{notification}/read` — Mark single notification read
- `PATCH /notifications/read-all` — Mark all notifications read
- `POST /reports` — Report a `job`, `company`, or `user`

### Job Seeker (`role:job_seeker`)
- `PUT /seeker/profile` accepts independent `share_phone` and `share_telegram` booleans. Both default to false. Enabling a method shares that contact with all signed-in members who open the individual profile. Clearing the contact disables sharing.
- `GET /seeker/profile` — View personal profile
- `PUT /seeker/profile` — Update profile details and expected salary bounds (`expected_salary_min`, `expected_salary_max`); `expected_salary` remains accepted for older clients
- `POST /seeker/profile/avatar` — Compatibility alias for uploading a job seeker's profile image
- `GET /resumes` — List uploaded CVs
- `POST /resumes` — Upload CV (`title`, `file`: pdf/doc/docx max 5MB, optional `is_default`)
- `PATCH /resumes/{resume}/default` — Set default CV
- `DELETE /resumes/{resume}` — Delete unused CV
- `GET /saved-jobs` — List saved jobs
- `POST /jobs/{job}/save` — Save job
- `DELETE /jobs/{job}/save` — Unsave job
- `GET /applications` — Track submitted applications and statuses
- `PATCH /applications/{application}/withdraw` — Withdraw an application while it is pending, reviewing, or shortlisted
- `POST /jobs/{job}/apply` — Apply (`resume_id`, optional `cover_letter`)
- `GET /applications/{application}` — View single application

### Employer (`role:employer`)
- `GET /employer/company` — Get company profile
- `POST /employer/company` | `PUT /employer/company` — Create/update company profile
- `POST /employer/company/logo` — Upload company logo (`logo`: jpg/jpeg/png/webp, max 2MB)
- `GET /employer/jobs` — List company jobs with applicant counts
- `POST /employer/jobs` — Create job vacancy; salary fields are `salary_type` (`fixed`, `range`, `negotiable`, `competitive`), `salary_min`, `salary_max`, and `currency` (`USD` or `KHR`). Fixed pay uses equal min/max, range pay requires both, and negotiable/competitive pay clears both amounts.
- `GET /employer/jobs/{job}` — View own job vacancy
- `PUT /employer/jobs/{job}` — Edit own job vacancy, including `salary_type`, `salary_min`, `salary_max`, and `currency`
- `PATCH /employer/jobs/{job}/status` — Update status (`draft`, `published`, `closed`)
- `DELETE /employer/jobs/{job}` — Delete own job vacancy
- `GET /employer/applications` — List applicants across the signed-in employer's jobs. Use `page` for additional results (20 per page) or filter by `status` or `job_id`. Records include the job, applicant, seeker profile, submission time, status, cover letter and résumé metadata.
- `GET /employer/jobs/{job}/applications` — List applicants for a specific job
- `GET /employer/applications/{application}` — View applicant details & CV info
- `PATCH /employer/applications/{application}/status` — Update application status (`pending`, `reviewing`, `shortlisted`, `accepted`, `rejected`) + `employer_note`

#### Posting and expiration dates

Run `php artisan migrate` on existing installations. Use `posting_date` and `deadline` on create or edit, both formatted as `YYYY-MM-DD`. An expiration date can equal the posting date. Older posts without dates keep their previous availability.

The Flutter form still submits a draft for review. For a published listing, the API calculates the status each time it is read, preserving the moderation decision in the database. No scheduler is required. With `posting_date=2026-12-17` and `deadline=2026-12-29`, the job is `scheduled` before December 17, `published` through December 29, then `expired` at midnight on December 30 in Cambodia. Only published jobs within their dates appear in discovery or accept applications. A request to apply outside that window returns HTTP 422. Existing applications stay available.

### Administrator (`role:admin`)
- `GET /admin/stats` — Platform statistics overview
- `GET /admin/users` — List/filter users (`role`, `status`, `q`)
- `PATCH /admin/users/{user}/status` — Activate or suspend user (`active`, `suspended`)
- `GET /admin/companies` — List/filter companies (`is_verified`, `q`)
- `PATCH /admin/companies/{company}/verify` — Verify or unverify company (`is_verified`)
- `GET /admin/categories` — List all categories
- `POST /admin/categories` — Create category
- `PUT /admin/categories/{category}` — Update category
- `DELETE /admin/categories/{category}` — Delete category (if unused)
- `GET /admin/jobs` — List/filter all jobs (`status`, `q`)
- `PATCH /admin/jobs/{job}/moderate` — Moderate job (`published`, `rejected`, `closed`, `moderation_note`)
- `DELETE /admin/jobs/{job}` — Delete job post
- `GET /admin/reports` — List/filter reports (`status`)
- `PATCH /admin/reports/{report}` — Update report (`open`, `reviewed`, `resolved`, `dismissed`, `admin_note`)

### Guest browsing and job sharing

Job discovery (`GET /jobs` and `GET /jobs/{job}`) requires no account. Applying (`POST /jobs/{job}/apply`) requires a signed-in job seeker and returns HTTP 401 to guests. Public job responses include `share_url`, a browser-accessible job page with social preview metadata. Set `APP_URL` to the publicly accessible HTTPS origin in production; localhost and emulator addresses cannot be shared externally. Links to unpublished listings return 404. Expired listings remain accessible and show their status.
