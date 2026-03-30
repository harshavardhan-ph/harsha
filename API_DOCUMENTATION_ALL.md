# Time4Kids Backend API - All Endpoints (Mobile App Reference)

## Base URLs
- API base: `http://<HOST>:8000/api`
- Media base: `http://<HOST>:8000/media`

## Auth
- Access token header (protected endpoints):
  - `Authorization: Bearer <ACCESS_TOKEN>`
- Login returns `access` and `refresh` tokens.

## Conventions
- Most list/create/update endpoints are from DRF routers and follow standard patterns:
  - List/Create: `GET/POST <resource>/`
  - Detail: `GET/PATCH/PUT/DELETE <resource>/{id}/`
- File uploads must use `multipart/form-data` and use the field name `file` (or `resume` for job applications).

## 1) Auth & Password Reset
### Login / Session
| Method | Endpoint | Notes | Auth |
|---|---|---|---|
| `POST` | `/api/auth/login/` | Franchise login uses `CustomTokenObtainPairView` | No |
| `POST` | `/api/auth/parent/login/` | Parent login | No |
| `POST` | `/api/auth/refresh/` | Refresh access token | No |
| `GET` | `/api/auth/me/` | Current logged-in user | Yes |

### Forgot Password (mandatory for production live-ready)
| Method | Endpoint | Notes | Auth |
|---|---|---|---|
| `POST` | `/api/auth/password-reset/` | Body supports `email` (or `identifier`); returns generic message | No |
| `POST` | `/api/auth/password-reset-confirm/` | Body: `uid`, `token`, `new_password` | No |

**Request body keys**
`POST /api/auth/login/`
- `email`
- `password`

`POST /api/auth/parent/login/`
- `email`
- `password`

`POST /api/auth/password-reset/`
- `email` (or `identifier`)

`POST /api/auth/password-reset-confirm/`
- `uid`
- `token`
- `new_password`

## 2) Admin Stats (accounts)
| Method | Endpoint | Auth |
|---|---|---|
| `GET` | `/api/accounts/admin/stats/` | Admin |

## 3) Franchises (public discovery + franchise/admin dashboards)
### Public discovery & lookup
| Method | Endpoint | Auth |
|---|---|---|
| `GET` | `/api/franchises/state-choices/` | No |
| `GET` | `/api/franchises/public/` | No |
| `GET` | `/api/franchises/public/{slug}/` | No |
| `GET` | `/api/franchises/public/locations/` | No |
| `GET` | `/api/franchises/public/stats/` | No |
| `GET` | `/api/franchises/public/franchise-hero-slides/?franchise_slug=<slug>` | No |

### Public API notes
- `GET /api/franchises/public/` supports optional query params:
  - `state`
  - `city`
  - `search`

### Franchise login user endpoints (dashboard)
| Method | Endpoint | Auth |
|---|---|---|
| `GET` | `/api/franchises/franchise/profile/` | Franchise |
| `PATCH` | `/api/franchises/franchise/profile/` | Franchise |

### Admin franchise management (CRUD)
| Method | Endpoint | Auth |
|---|---|---|
| `GET` | `/api/franchises/admin/franchises/` | Admin |
| `POST` | `/api/franchises/admin/franchises/` | Admin |
| `GET` | `/api/franchises/admin/franchises/{id}/` | Admin |
| `PATCH/PUT` | `/api/franchises/admin/franchises/{id}/` | Admin |
| `DELETE` | `/api/franchises/admin/franchises/{id}/` | Admin |

### Admin franchise locations (CRUD)
| Method | Endpoint | Auth |
|---|---|---|
| `GET` | `/api/franchises/admin/franchise-locations/` | Admin |
| `POST` | `/api/franchises/admin/franchise-locations/` | Admin |
| `GET` | `/api/franchises/admin/franchise-locations/{id}/` | Admin |
| `PATCH/PUT` | `/api/franchises/admin/franchise-locations/{id}/` | Admin |
| `DELETE` | `/api/franchises/admin/franchise-locations/{id}/` | Admin |

### Admin parents list (read-only)
| Method | Endpoint | Auth |
|---|---|---|
| `GET` | `/api/franchises/admin/parents/` | Admin |

### Franchise parents management (CRUD)
| Method | Endpoint | Auth |
|---|---|---|
| `GET` | `/api/franchises/franchise/parents/` | Franchise |
| `POST` | `/api/franchises/franchise/parents/` | Franchise |
| `GET` | `/api/franchises/franchise/parents/{pk}/` | Franchise |
| `PATCH/PUT` | `/api/franchises/franchise/parents/{pk}/` | Franchise |
| `DELETE` | `/api/franchises/franchise/parents/{pk}/` | Franchise |

### Franchise locations (public read-only)
| Method | Endpoint | Auth |
|---|---|---|
| `GET` | `/api/franchises/franchise-locations/` | No |
| `GET` | `/api/franchises/franchise-locations/{pk}/` | No |

### Franchise hero slides (dashboard)
| Method | Endpoint | Auth |
|---|---|---|
| `GET` | `/api/franchises/franchise/hero-slides/` | Franchise |
| `POST` | `/api/franchises/franchise/hero-slides/` | Franchise |
| `GET` | `/api/franchises/franchise/hero-slides/{pk}/` | Franchise |
| `PATCH/PUT` | `/api/franchises/franchise/hero-slides/{pk}/` | Franchise |
| `DELETE` | `/api/franchises/franchise/hero-slides/{pk}/` | Franchise |

### Franchise gallery items (center photos/videos) (dashboard)
| Method | Endpoint | Auth |
|---|---|---|
| `GET` | `/api/franchises/franchise/gallery/` | Franchise |
| `POST` | `/api/franchises/franchise/gallery/` | Franchise |
| `GET` | `/api/franchises/franchise/gallery/{pk}/` | Franchise |
| `PATCH/PUT` | `/api/franchises/franchise/gallery/{pk}/` | Franchise |
| `DELETE` | `/api/franchises/franchise/gallery/{pk}/` | Franchise |

## 4) Events
### Public events by franchise slug
| Method | Endpoint | Auth |
|---|---|---|
| `GET` | `/api/events/public/{slug}/` | No |

### Admin events (CRUD)
| Method | Endpoint | Auth |
|---|---|---|
| `GET` | `/api/events/admin/` | Admin |
| `POST` | `/api/events/admin/` | Admin |
| `GET` | `/api/events/admin/{id}/` | Admin |
| `PATCH/PUT` | `/api/events/admin/{id}/` | Admin |
| `DELETE` | `/api/events/admin/{id}/` | Admin |

### Parent events (read-only)
| Method | Endpoint | Auth |
|---|---|---|
| `GET` | `/api/events/parent/` | Parent |

### Franchise events (CRUD)
| Method | Endpoint | Auth |
|---|---|---|
| `GET` | `/api/events/franchise/` | Franchise |
| `POST` | `/api/events/franchise/` | Franchise |
| `GET` | `/api/events/franchise/{event_id}/` | Franchise |
| `PATCH/PUT` | `/api/events/franchise/{event_id}/` | Franchise |
| `DELETE` | `/api/events/franchise/{event_id}/` | Franchise |

### Event media (upload/list for a specific event)
| Method | Endpoint | Auth |
|---|---|---|
| `GET/POST` | `/api/events/franchise/{event_id}/media/` | Franchise |
| `GET/PATCH/PUT/DELETE` | `/api/events/franchise/{event_id}/media/{pk}/` | Franchise |

**Event media upload payload**
`POST /api/events/franchise/{event_id}/media/` (multipart)
- `file` (image/video)
- `media_type` (values in backend: `IMAGE` or `VIDEO` or whatever UI sends)
- `caption` (optional)

## 5) Students (Parent app)
| Method | Endpoint | Auth |
|---|---|---|
| `GET` | `/api/students/parent/dashboard/` | Parent |
| `GET` | `/api/students/parent/students/` | Parent |
| `GET` | `/api/students/parent/students/{pk}/` | Parent |
| `GET` | `/api/students/parent/students/{student_id}/grades/` | Parent |

## 6) Documents / Resource Hub
### Parent documents (includes global + franchise-specific + holiday lists)
| Method | Endpoint | Auth |
|---|---|---|
| `GET` | `/api/documents/parent/documents/` | Parent |
| `GET` | `/api/documents/parent/documents/category/{category}/` | Parent |

### Franchise documents (Resource Hub)
| Method | Endpoint | Auth |
|---|---|---|
| `GET` | `/api/documents/franchise/documents/category/{category}/` | Franchise |

### Franchise indents placing (franchise creates requests)
| Method | Endpoint | Auth |
|---|---|---|
| `GET/POST` | `/api/documents/franchise/indents/` | Franchise |

**Indent request payload**
`POST /api/documents/franchise/indents/`
- `region` (`INSIDE_AP` or `OUTSIDE_AP`)
- `academic_year` (string, optional)
- `notes` (string, optional)

### Admin indents approval (admin reviews requests)
| Method | Endpoint | Auth |
|---|---|---|
| `GET` | `/api/documents/admin/indents/` | Admin |
| `PATCH/PUT` | `/api/documents/admin/indents/{pk}/` | Admin |

**Indent status update**
- `status`: `pending` | `approved` | `rejected`
- `notes` (optional, if you allow updates in serializer)

## 7) Updates / Announcements + Social Media Uploads
### Updates CRUD (franchise dashboard)
| Method | Endpoint | Auth |
|---|---|---|
| `GET` | `/api/updates/` | Franchise (read is filtered in backend) |
| `POST` | `/api/updates/` | Franchise |
| `GET` | `/api/updates/{id}/` | Franchise |
| `PATCH/PUT` | `/api/updates/{id}/` | Franchise |
| `DELETE` | `/api/updates/{id}/` | Franchise |

Query param:
- `franchise_slug` (used by backend to filter for public school page)

### Social Media Uploads & Approval (franchise dashboard)
| Method | Endpoint | Auth |
|---|---|---|
| `GET/POST` | `/api/updates/social-media/` | Franchise |
| `GET` | `/api/updates/social-media/admin/` | Admin |
| `PATCH/PUT` | `/api/updates/social-media/admin/{id}/` | Admin |

**Social media upload payload**
`POST /api/updates/social-media/` (multipart)
- `media_type` (`image` or `video`)
- `title` (optional)
- `caption` (optional)
- `file` (image/video)

**Admin approval payload**
`PATCH /api/updates/social-media/admin/{id}/`
- `status`: `pending` | `approved` | `rejected`
- `admin_notes` (optional)

## 8) Enquiries / Contact Submissions
### Public enquiry submission
| Method | Endpoint | Auth |
|---|---|---|
| `POST` | `/api/enquiries/submit/` | No |

**Enquiry payload (from serializer)**
- `enquiry_type` (field name: `enquiry_type`)
- `name`
- `email`
- `phone`
- `message`
- `city` (optional)
- `child_age` (optional)
- `franchise_slug` (optional; backend uses it to attach enquiry to a specific franchise)

### Admin enquiries (read-only list + update)
| Method | Endpoint | Auth |
|---|---|---|
| `GET` | `/api/enquiries/admin/` | Admin |
| `GET` | `/api/enquiries/admin/all/` | Admin |
| `PATCH/PUT` | `/api/enquiries/admin/{pk}/` | Admin |

Admin list filter:
- `GET /api/enquiries/admin/all/?type=<type>`

### Franchise enquiries list
| Method | Endpoint | Auth |
|---|---|---|
| `GET` | `/api/enquiries/franchise/` | Franchise |

## 9) Careers (Public listings + Job applications)
### Public careers
| Method | Endpoint | Auth |
|---|---|---|
| `GET` | `/api/careers/public/` | No |

### Public job application submission
| Method | Endpoint | Auth |
|---|---|---|
| `POST` | `/api/careers/applications/` | No |

**Job application payload**
`POST /api/careers/applications/` (multipart)
- `career` (career id)
- `full_name`
- `email`
- `phone`
- `linkedin_url` (optional)
- `resume` (file; allowed types: `.pdf`, `.doc`, `.docx`, max 5MB)
- `cover_letter` (optional)

### Admin careers management
| Method | Endpoint | Auth |
|---|---|---|
| `GET/POST` | `/api/careers/admin/` | Admin |
| `GET/PATCH/PUT/DELETE` | `/api/careers/admin/{pk}/` | Admin |

### Admin job applications management
| Method | Endpoint | Auth |
|---|---|---|
| `GET/POST` | `/api/careers/admin/applications/` | Admin |
| `GET/PATCH/PUT/DELETE` | `/api/careers/admin/applications/{pk}/` | Admin |

## 10) Media (gallery/media library)
| Method | Endpoint | Auth |
|---|---|---|
| `GET` | `/api/media/` | Optional auth (read is allowed) |
| `POST` | `/api/media/` | Auth (permission: IsAuthenticatedOrReadOnly) |
| `GET/PATCH/PUT/DELETE` | `/api/media/{id}/` | Optional auth (permission: IsAuthenticatedOrReadOnly) |

Query param:
- `GET /api/media/?category=<category>` filters by `category`

Pagination:
- standard DRF pagination with `page` and `page_size` (default `page_size=20`, max `100`)

## 11) Common Hero Slides (global/public)
| Method | Endpoint | Auth |
|---|---|---|
| `GET` | `/api/common/hero-slides/` | Not configured as protected |
| `POST` | `/api/common/hero-slides/` | Not configured as protected |
| `GET/PATCH/PUT/DELETE` | `/api/common/hero-slides/{pk}/` | Not configured as protected |

## Request Payloads (What to Send)
### Auth / Password Reset
| Endpoint | Method | Body (JSON) |
|---|---|---|
| `/api/auth/login/` | `POST` | `{ "email": string, "password": string }` |
| `/api/auth/parent/login/` | `POST` | `{ "email": string, "password": string }` |
| `/api/auth/refresh/` | `POST` | `{ "refresh": string }` |
| `/api/auth/password-reset/` | `POST` | `{ "email": string }` (or `{ "identifier": string }`) |
| `/api/auth/password-reset-confirm/` | `POST` | `{ "uid": string, "token": string, "new_password": string }` |

### Enquiries (Contact / Admission)
| Endpoint | Method | Body (JSON) |
|---|---|---|
| `/api/enquiries/submit/` | `POST` | `{ "enquiry_type": string, "name": string, "email": string, "phone": string, "message": string, "city": string (optional), "child_age": string/number (optional), "franchise_slug": string (optional) }` |

### Careers / Job Applications
| Endpoint | Method | Body (multipart/form-data) |
|---|---|---|
| `/api/careers/applications/` | `POST` | `career` (career id), `full_name`, `email`, `phone`, `linkedin_url` (optional), `resume` (file; .pdf/.doc/.docx; <=5MB), `cover_letter` (optional text) |

### Events (Franchise)
| Endpoint | Method | Body (JSON) |
|---|---|---|
| `/api/events/franchise/` | `POST` | `{ "title": string, "description": string (optional), "start_date": "YYYY-MM-DD", "end_date": "YYYY-MM-DD" (optional), "location": string (optional) }` |
| `/api/events/franchise/{event_id}/` | `PATCH/PUT` | Same fields as create (franchise is read-only on backend) |

### Event Media Upload
| Endpoint | Method | Body (multipart/form-data) |
|---|---|---|
| `/api/events/franchise/{event_id}/media/` | `POST` | `file` (file), `media_type` (`IMAGE` or `VIDEO`), `caption` (optional) |

### Franchise Profile
| Endpoint | Method | Body (JSON / multipart if hero_image is file) |
|---|---|---|
| `/api/franchises/franchise/profile/` | `PATCH` | Update allowed fields from `FranchiseSerializer` (commonly: `name`(required), `city`(required), `contact_email`(required), `contact_phone`(required), plus optional: `about`, `address`, `state`, `country`, `postal_code`, `programs`, `facilities`, `google_map_link`, social URLs, `hero_image` (file)) |

### Franchise Parents
| Endpoint | Method | Body (JSON) |
|---|---|---|
| `/api/franchises/franchise/parents/` | `POST` | `{ "email": string, "password": string (min 8), "full_name": string, "child_name": string (optional), "notes": string (optional) }` |
| `/api/franchises/franchise/parents/{pk}/` | `PATCH/PUT` | Same writable fields (implementation may not require `password` on update, but backend serializer keeps it write-only) |

### Franchise Locations
| Endpoint | Method | Body (JSON) |
|---|---|---|
| `/api/franchises/franchise-locations/` | `POST` | `{ "city_name": string, "state": string (code like "AP" / etc), "is_active": boolean (optional), "display_order": number (optional) }` |
| `/api/franchises/franchise-locations/{pk}/` | `PATCH/PUT` | Same fields as create |

### Hero Slides
| Endpoint | Method | Body (multipart/form-data) |
|---|---|---|
| `/api/franchises/franchise/hero-slides/` | `POST` | `image` (file), `alt_text` (string, optional), `link` (string, optional), `order` (number), `is_active` (boolean optional) |

### Center Gallery (Center Photos / Videos)
| Endpoint | Method | Body (multipart/form-data) |
|---|---|---|
| `/api/franchises/franchise/gallery/` | `POST` | `media_type` (`image` or `video`), `title` (optional), `image` (file; required for `media_type=image`), `video_link` (required for `media_type=video`), `academic_year` (optional), `event_category` (optional), `is_active` (optional) |

### Franchise Resource Hub Documents
| Endpoint | Method | Body |
|---|---|---|
| `/api/documents/franchise/documents/category/{category}/` | `GET` | No body (use path param `category`) |
| `/api/documents/parent/documents/category/{category}/` | `GET` | No body (use path param `category`) |

### Indents Placing (Franchise)
| Endpoint | Method | Body (JSON) |
|---|---|---|
| `/api/documents/franchise/indents/` | `POST` | `{ "region": "INSIDE_AP"|"OUTSIDE_AP", "academic_year": string (optional), "notes": string (optional) }` |
| `/api/documents/franchise/indents/` | `GET` | No body |

### Indents Approval (Admin)
| Endpoint | Method | Body (JSON) |
|---|---|---|
| `/api/documents/admin/indents/{pk}/` | `PATCH/PUT` | `{ "status": "pending"|"approved"|"rejected", "notes": string (optional) }` |

### Updates / Announcements (Franchise CRUD)
| Endpoint | Method | Body (JSON) |
|---|---|---|
| `/api/updates/` | `POST` | `{ "text": string, "start_date": "YYYY-MM-DD" (optional), "end_date": "YYYY-MM-DD" (optional), "is_active": boolean (optional) }` |
| `/api/updates/{id}/` | `PATCH/PUT` | Same fields as create |

### Social Media Uploads (Franchise)
| Endpoint | Method | Body (multipart/form-data) |
|---|---|---|
| `/api/updates/social-media/` | `POST` | `media_type` (`image` or `video`), `title` (optional), `caption` (optional), `file` (image/video file) |

### Social Media Approval (Admin)
| Endpoint | Method | Body (JSON) |
|---|---|---|
| `/api/updates/social-media/admin/{id}/` | `PATCH/PUT` | `{ "status": "pending"|"approved"|"rejected", "admin_notes": string (optional) }` |

### Media Library (Global)
| Endpoint | Method | Body / Params |
|---|---|---|
| `/api/media/` | `GET` | Query param: `category=<category>` (optional) |
| `/api/media/` | `POST` | depends on `MediaItemSerializer` (commonly: `title`, `author`, `location`, `media_type`, `category`, `file`) |

## Endpoints completeness note
This file documents API routes exposed by your Django `urls.py` includes and the routers/viewsets shown in the codebase:
- `accounts` (stats)
- `auth` (login, parent login, reset, refresh, me)
- `franchises`
- `events`
- `careers`
- `enquiries`
- `common` (hero slides)
- `updates`
- `gallery` (media)
- `students`
- `documents`
