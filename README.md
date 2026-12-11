# Resources and PYQs Sharing Application (RPSA)

A centralized, web-based academic resource hub designed to help college students discover, preview, download, and share Previous Year Question Papers (PYQs) and study materials in one organized place.

---

## About the Project

**Resources and PYQs Sharing Application (RPSA)** (`v2.0`) is a lightweight, responsive web application built for a college community to streamline access to semester-wise academic materials. Instead of digging through fragmented chat groups or scattered cloud links before exams, students can browse a clean, structured repository organized by department and semester/subject, preview documents directly in the browser, and download materials for offline study.

In addition to hosting downloadable documents and archives, RPSA unifies external learning links—such as YouTube video lectures, GitHub project repositories, and Google Workspace files—alongside traditional study notes and PYQs.

---

## Problem Identified

College students frequently waste valuable study time trying to locate reliable academic materials. Common challenges include:

- **Scattered Resources:** Notes, slides, lab files, and past question papers are spread across WhatsApp/Telegram groups, personal drives, and word-of-mouth links.
- **Poor Organization:** Files are often shared without consistent naming, making it difficult to distinguish between exam types (`ISE1`, `ISE2`, `ESE`), semesters, or academic years.
- **No Quick Preview:** Students must download unknown files to their devices just to check whether the content is relevant.
- **Lost Contributions:** Helpful materials shared by seniors or peers get buried in chat history over time instead of remaining accessible to future batches.

---

## Solution

RPSA solves this by turning a structured Google Drive repository into a fast, intuitive web portal powered by a serverless Google Apps Script backend:

- **Centralized Hierarchy:** All materials are structured cleanly into **Departments** and **Semesters / Subjects**, eliminating guesswork during exam preparation.
- **Standardized Metadata:** Each resource card surfaces key details upfront—contributor name, exam/resource category, academic year, file size, format, and upload timestamp.
- **Unified Discovery:** Both downloadable files (PDFs, slides, notes, ZIP archives) and external links (YouTube tutorials, GitHub repositories, Google Docs/Slides/Sheets) live side by side in a single interface.
- **Collaborative Ecosystem:** Integrated **Platform Switching** connects students across academic years (1st Year and 2nd–4th Year portals) directly to companion upload portals so anyone can contribute resources back to the community.

---

## Key Features

### 1. Organized Department & Semester Navigation
- Browse all academic **Departments** from the left navigation pane (or slide-up drawer on mobile).
- Selecting a department reveals its **Semester / Subject** folders, complete with interactive breadcrumb navigation (`Department > Subject`) and shareable hash-based URLs (`#/course/.../subject/...`) so students can bookmark or send direct links to classmates.

### 2. Smart Search & Multi-Category Filtering
RPSA provides instant, client-side filtering across every level of navigation:
- **Department Search:** Quickly narrow down the department list.
- **Semester / Subject Search:** Filter subject or semester folders within a department.
- **Resource Category Filter:** Once inside a subject folder, filter resources in real time by:
  - **File Name / Exam Type** (e.g., `ISE1`, `ISE2`, `ESE`, `Combined`, `Resources_*`)
  - **Contributor Name** (who uploaded the file)
  - **Academic Year** (e.g., `2024-25`)
  - **Date / Time**
  - **File Size**

### 3. Support for Multiple Formats & External Links
Students learn from more than just PDFs. RPSA recognizes and displays distinct icons and handling for:
- **Documents & Presentations:** PDF (`.pdf`), Word (`.doc`, `.docx`), PowerPoint (`.ppt`, `.pptx`), Excel (`.xls`, `.xlsx`), Google Docs/Slides/Sheets, and plain text (`.txt`).
- **Archives & Images:** Compressed bundles (`.zip`, `.rar`, `.7z`, `.tar`, `.gz`, `.bz2`, `.xz`) and images (`.png`, `.jpg`, `.jpeg`, `.gif`, `.webp`, `.bmp`, `.svg`).
- **External Learning Links:** `.url` / `.url.txt` link entries with automatic provider detection for **YouTube**, **GitHub**, **Google Drive**, **Google Docs/Slides/Sheets**, and general web URLs.

### 4. In-Browser Preview & One-Click Download
- **Built-in Preview Modal:** Click any resource card to inspect PDFs, Word documents, presentations, spreadsheets, images, or embedded YouTube lectures without leaving the app—complete with an animated circular loading progress indicator.
- **External Link Actions:** GitHub repositories and other web links open cleanly via an external-link card and header action button, while still letting users download the `.url.txt` reference.
- **Offline Downloads:** Download individual files directly from the resource card hover button or from inside the preview modal with standardized, readable filenames (`<Course>_<ExamType>_<Semester>(<Year>).<ext>`).

### 5. Community Contributions & Platform Switching
- Every resource card highlights the student contributor (`Uploaded By`) with a deterministically generated gradient avatar, fostering recognition and trust within the college community.
- Via the **Switch** modal in the footer, students can jump directly between:
  - **1st Year PYQs**
  - **1st Year PYQs Upload**
  - **2nd–4th Year PYQs & Resources Upload**
- Uploaded files automatically sync into the main portal and are ordered with the most recent academic year and standard exam progression (`ISE1` → `ISE2` → `ESE` → `Combined` → `Resources`) first.

### 6. Responsive, Mobile-First Experience & Live Sync
- **Adaptive Layout:** Split-pane layout on desktops and a touch-friendly, draggable bottom drawer with a floating menu button on mobile devices.
- **Auto-Sync & Caching:** Folder contents are cached in memory for instant navigation and automatically polled every 5 seconds so newly contributed files appear without manual refreshes.

---

## How It Works

1. **Select a Department:** Open the application and choose your department from the sidebar (or mobile bottom drawer), using the search bar if needed.
2. **Choose a Semester / Subject:** Pick the relevant semester or subject folder from the list.
3. **Discover Resources:** Browse the chronological feed of PYQs, notes, slides, archives, and curated YouTube/GitHub links, or filter by exam type, year, contributor, or size.
4. **Preview or Download:** Click any resource card to preview it right in the modal (or watch an embedded YouTube video), or click the download/external-link button to save it for offline study or open it in a new tab.
5. **Contribute Back:** Click **Switch** in the footer to open the dedicated upload portal for your academic year and share PYQs or study materials with fellow students.

---

## Technical Overview

RPSA is built with a **zero-build static frontend** paired with a **Google Apps Script + Google Drive serverless backend**, making it simple to host and inexpensive to maintain.

| Layer | Technologies & Tools |
| :--- | :--- |
| **Frontend** | HTML5, Vanilla JavaScript (ES6+), CSS3 |
| **Styling & UI** | Tailwind CSS (`2.2.19`), Flowbite (`2.3.0`), Font Awesome (`6.4.0`), Plus Jakarta Sans & JetBrains Mono fonts, Custom SVG Icons |
| **Media & UI Libraries** | PDF.js (`3.4.120`), Lottie (`@dotlottie/player-component`) |
| **Backend API** | Google Apps Script (`DriveApp`, `Docs`, `PropertiesService`, `ScriptApp` triggers) |
| **Storage & Hosting** | Google Drive (cloud file repository), Static Web Hosting (Cloudflare Pages) |

### Key Implementation Highlights
- **Serverless Google Drive API (`RPSA_Admin (Code.gs)`):** Exposes a JSON `doGet` endpoint (`getFolders`, `getFiles`, `getFileContent`, `getTemporaryUrl`, `revokeTemporaryAccess`, `ensureFileAccess`) that serves folder hierarchies, file metadata, and base64 content directly from Google Drive without requiring a dedicated server or database.
- **Structured Filename Metadata & Encoded URLs:** `script.js` parses structured filenames (`<Course>_<ExamType>_SEM<N>(<Uploader>)<YYYY-YY>{<GoogleDocID>}.<ext>`) and Base64URL-encoded link prefixes (`!!u:<encoded>!!`) to extract contributor names, academic years, exam types, and link providers (`youtube`, `github`, `gdoc`, `gslide`, `gsheet`, `drive`) with zero extra database lookups.
- **Automated Duplicate Cleanup:** The Google Apps Script backend includes a `deleteDuplicateFiles()` job (scheduled via `createDuplicateFileDeletionTrigger()`) that recursively scans the Drive root folder daily and moves older duplicate uploads to Trash, keeping the shared repository clean.
- **Hash Routing & State Caching:** Supports deep linking (`#/course/:courseId` and `#/course/:courseId/subject/:subjectId`), daily cache invalidation, and 5-second background polling for live updates.
- **Client-Side Content Controls:** Disables printing and restricts right-click/DevTools shortcuts in the viewer to keep resource consumption focused within the portal while allowing intentional file downloads.

---

## Getting Started

Because the frontend uses pure HTML, CSS, and JavaScript with CDN-loaded styles and libraries, no build tools or package installations are required.

### Prerequisites
- A modern web browser
- A static file server (e.g., VS Code Live Server, Python, or Node.js `serve`)
- *(Optional)* A Google account if you want to deploy your own Google Apps Script + Google Drive backend

### Running Locally

1. **Clone the repository:**
   ```bash
   git clone https://github.com/CODE-INAYAT/RPSA_Admin.git
   cd RPSA_Admin
   ```

2. **Serve the project locally:**
   Using Python:
   ```bash
   python -m http.server 8000
   ```
   Or using Node.js:
   ```bash
   npx serve .
   ```

3. **Open in your browser:**
   Visit `http://localhost:8000` (or the port shown by your server).

---

## Future Improvements

- **Integrated Upload & Moderation Workflow:** Bring file and link submission directly inside the main application with an admin review/approval queue before resources go live.
- **Global Cross-Department Search:** Allow students to search for subjects, exam papers, or keywords across all departments at once rather than one folder at a time.
- **Student Accounts & Bookmarks:** Enable saving favorite subjects, bookmarking frequently referenced PYQs, and tracking personal contributions.
- **In-Browser Archive Inspection:** Allow students to preview the file tree inside `.zip` and `.rar` bundles before downloading.
- **Accessibility & Theme Controls:** Add an explicit light/dark mode toggle alongside system preferences and remove restrictive keyboard interceptions to improve accessibility.

---

## Conclusion

**RPSA** transforms scattered college study materials and Previous Year Question Papers into a single, structured, and collaborative academic platform. By combining familiar department-and-semester organization with multi-format previews, smart filtering, and community contributions, it helps students spend less time hunting for resources and more time learning.

---
<p align="center">
  Made with <img src="https://gist.githubusercontent.com/CODE-INAYAT/d41bdabb511a33c1a78a4bc4ef3db04f/raw/5ba92b8951ec1fd5bbadfbf0781c228b91ad08be/icon.svg" width="18" height="18" align="absmiddle" alt="heart" /> by Inayat Shaikh
</p>