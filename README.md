# CampusPulse — REVA Smart Campus Monitoring (Prototype)

A React/Vite front-end concept for a **consent-based GPS smart campus monitoring system**, styled using the selected **Option 3 — Emerald Green & Orange** visual direction. The interface uses a deep emerald navigation rail, REVA campus-photo banner, white and mint panels, saffron-orange actions, and consistent styling across the sign-in screen, dashboard, classrooms, campus explorer, attendance, analytics, alerts, reports and settings.

## Run locally

Requirements: Node.js 18+ and npm.

```bash
npm install
npm run dev
```

Open the local URL printed by Vite (usually `http://localhost:5173`).

Create a production build:

```bash
npm run build
npm run preview
```

## Demo sign-in

The login screen is a front-end demonstration. It accepts any valid email and any non-empty password. The prefilled demo values are:

- Email: `admin@reva.edu.in`
- Password: `Campus@123`

The Google button explains where to configure OAuth. It is **not real Google authentication** until a Google Identity Services client ID and server-side token verification are implemented. Never treat a client-side-only login as secure authentication.

## GPS / privacy behaviour

- After demo sign-in, the app shows a location-permission prompt. The user may enable location or continue without it.
- GPS attendance requires two steps: verify the device location, then press **Mark attendance**. The mark button remains disabled unless the browser reports a position inside the configured demo radius (500 m) around the REVA campus reference point (13.11554, 77.63588). Outside the radius or denied permission means attendance cannot be marked.
- The browser displays coordinates in the current session only. No GPS coordinates are sent to a server.
- The 500 m circle is a prototype approximation, not an official surveyed campus boundary. Replace it with an institution-approved polygon/geofence and server-side location verification before real attendance use.
- The 120 classrooms and 7,197 generated student profiles vary between 50 and 70 students per room. These are synthetic demo records, not actual REVA room assignments or student data.
- The schematic campus locator is illustrative; selecting or searching a place also updates an embedded Google Maps search. Facility cards use separate image references, including the venue references supplied for this project.

For a real deployment, use explicit opt-in, role-based access, purpose limitation, visible tracking status, retention limits, audit logs, encryption, and a documented emergency process. Do not use location data as a covert surveillance or disciplinary tool.

## Google authentication (production integration)

1. Create a project in Google Cloud Console and configure the OAuth consent screen.
2. Create a **Web application** OAuth client. Add your production origin and local development origin to Authorized JavaScript origins.
3. For a secure implementation, add a backend endpoint that verifies Google ID tokens using Google's supported server library. Map verified Google identities to institution-approved accounts and roles.
4. Store secrets only in server environment variables. Never put a client secret in this Vite app or commit credentials.
5. Replace the demo `onGoogle` handler in `src/App.jsx` with the Google Identity Services flow and send the returned ID token to your backend for verification.

Official guidance: https://developers.google.com/identity/gsi/web

## REVA campus image

The login background uses an image hosted by REVA University's image gallery:
`https://files.reva.ac.in/uploads/album/1640163228.jpg`

The image is loaded from the internet; a connection is required. Confirm image reuse permissions with the university before public/commercial deployment.

## Selected UI/UX direction

The complete interface uses the selected third concept: an emerald-green and orange palette, light neutral workspace, clean rounded cards, campus photography, clearer text hierarchy, and orange primary actions. This is applied to the dashboard, login, location prompt, GPS attendance, classrooms, student listings, campus explorer, and supporting modules.

## What is included

1. Emerald-green and orange dashboard with REVA campus-photo banner and KPI cards
2. Location permission prompt after sign-in
3. GPS geofence attendance demonstration
4. 120 generated classrooms across seven departments, with 50–70 synthetic students per room
5. Searchable campus explorer for academic blocks, the Administration Block, Central Library, Library Seminar Hall, Kalpana Chawla Seminar Hall, Food Court and other campus landmarks
6. Dedicated Parking & Slots page with 132 individually numbered illustrative spaces across car, two-wheeler, visitor and accessible parking categories
7. Zone search and illustrative campus map
8. People directory, safety alerts, reports and admin settings

## Added REVA campus locations

- **Administration Block** is the UI label; REVA's official page calls it the **Administrative Block** and lists its university offices there.
- **Kalpana Chawla Auditorium** is a user-facing search label; REVA's published facility record identifies the venue as **Kalpana Chawla Seminar Hall**, C.V. Raman Block, basement, Room B-001, with a listed 200-seat capacity.
- **Library Seminar Hall** is listed within the Central Library; REVA's seminar-hall documentation gives a 180-seat capacity.
- The venue list uses the correct **Kalpana Chawla Seminar Hall** name.
- **Parking & Slots** is a new sidebar page. It displays 132 sample numbered spaces across four illustrative categories. The slot numbers, parking zone names, capacities and occupied/available states are demo data only; they are not an official REVA parking inventory or live sensor readings. Confirm actual parking area names, positions and restrictions with the university before using these values operationally. REVA's public Campus Facilities page notes that vehicle entry inside campus is restricted in order to reduce the carbon footprint.

Official reference pages:
- https://www.reva.edu.in/academic-blocks
- https://www.reva.edu.in/campus-facilities
- https://www.reva.edu.in/naac2023/Criterion-4/4.3.1/ICT-Facility/Kalpana_Chawla_Seminar_Hall.pdf
- https://www.reva.edu.in/naac2023/Criterion-4/4.1.1/Tutorials_Seminar_Halls.pdf

## Important production gaps

This is a complete runnable **UI prototype**, not a deployed institutional monitoring product. It intentionally does not include a production database, real-time tracking backend, verified Google OAuth, official attendance integration, production geofencing enforcement, verified Google OAuth, actual room/student records, or a surveyed campus map. Those require institutional approval, secure infrastructure, consent and privacy review, and integration with authorized campus systems.


## December 2026 refinement update

- Refined the overview hero image to use the REVA image reference supplied for this project, with cover-fit cropping and compact typography.
- GPS attendance now separates location verification from attendance marking. The **Mark attendance** action stays disabled until the browser confirms the device is inside the demo campus geofence; being outside or denying location keeps it disabled.
- Classroom enrolments vary between 50 and 70 sample students, and selecting a room opens its student roster. All generated student identities are clearly demo data.
- Removed the Campus Facilities navigation item and kept Reports. The campus explorer now uses distinct photo references per location.
- Added clickable campus map markers and search-to-highlight behavior for Central Library, Administration Block, academic blocks, auditoriums and seminar halls. The map is a schematic locator, not a surveyed campus plan; directions open Google Maps search.
- Expanded Safety & Alerts with a historical sample log.
- Added a faculty directory with names, designation, school and published specialization/research areas from REVA pages. This is not a current teaching timetable.

### Faculty directory sources
- https://www.reva.edu.in/school-of-computer-science-and-applications
- https://www.reva.edu.in/school-of-computer-science-and-engineering-overview
- https://www.reva.edu.in/school-member-list/faculty-of-engineering-and-technology/school-of-computer-science-and-engineering
- https://www.reva.edu.in/research-and-innovation-council

### Prototype limitations
GPS geofencing, map positions, student rosters, alert history and occupancy values remain front-end demo behavior. Production attendance needs an approved geofence and server validation. Faculty course allocations should be verified with REVA before treating specialization areas as teaching assignments.


## Expanded campus content and visual refresh (December 2026)

- Added dedicated **Events & Notices**, **Notice Board**, **Campus Assistant**, **Timetable**, **Digital Campus ID**, and **Feedback** pages to the sidebar.
- Expanded the event archive to 40 entries, notice archive to 42 entries, feedback register to 42 entries, assistant knowledge base to 35 topics, and weekly timetable to 35 sample class entries. These are a mixture of publicly documented REVA events and clearly identified illustrative records; they are not a live university database.
- Expanded the faculty directory to 100+ named entries from REVA school/faculty pages across Computer Science & Applications, Computer Science & Engineering, Mechanical Engineering, Civil Engineering, and Applied Sciences/Chemistry. The school pages are not a live HR feed; confirm current employment, photo, and semester teaching allocation with the university. Subject/specialization details are shown only where the public source supports them.
- Added department/school filtering for the faculty directory.
- Updated the login background to the official REVA Saugandhika open-air stage photograph: https://files.reva.ac.in/uploads/images/1638772596_ed5c116bd509019c8370.jpg
- Updated campus facility naming to **EP Maggi** and **YIPPEE, EP Point**. Saugandhika is described as an open-air stage.
- Added a colourful overview hero and pastel emerald, orange, aqua, violet, blue and pink cards for the dashboard and expanded modules.

### Content provenance and limitations
- REVA official facilities: https://www.reva.edu.in/campus-facilities
- REVA Saugandhika image / campus facilities: https://www.reva.edu.in/why-reva
- School of Computer Science & Applications faculty: https://www.reva.edu.in/school/school-of-computer-science-and-applications
- School of Computer Science & Engineering faculty: https://www.reva.edu.in/school-of-computer-science-and-engineering-overview
- School of Mechanical Engineering faculty: https://www.reva.edu.in/school/school-of-mechanical-engineering
- School of Civil Engineering faculty: https://www.reva.edu.in/school/school-of-civil-engineering
- Applied Sciences / Chemistry: https://www.reva.edu.in/school-of-applied-science-overview

Events, notices, feedback submissions, assistant conversations, timetable entries, classroom rosters, parking counts and occupancy metrics are front-end demonstration data unless explicitly identified as sourced public information. They are intentionally not presented as official live records. Real records require an authorised REVA system/API or verified data export.

## Latest classroom, directory and map refinements
- Selecting a classroom opens a dedicated classroom roster page with each generated student, roll number, sample ID, check-in time and Present / Absent / On leave status.
- The Swami Vivekananda Block · Room 113 example contains exactly 57 generated students; other demo rooms contain 50–70 students.
- The separate Campus Explorer navigation has been removed. Use Campus map for location search and place details; map actions from Zone Analytics open the map page.
- Zone Analytics is now a separate occupancy overview with map links.
- Faculty profiles are grouped under branch headings (CSE, IT, Civil, Mechanical and Applied Sciences), with branch filtering. These are navigation groupings based on published school labels; confirm actual current allocations with REVA.
- Timetable defaults to Semester 7 for the sample B.Tech IT profile and lets the viewer preview semester-specific sample subjects for Semesters 1–8.
- Event cards now include small event images.
- Digital Campus ID includes a QR image encoding a demonstration identity payload. It is not an official attendance credential and does not write attendance to university systems.

All student rosters, attendance statuses, timetables and zone counts are generated demonstration data. Replace them with authenticated university data before operational use.


## Added CampusPulse modules

- **Live bus tracking:** 32 sample route records with route origins including Magadi Road and Rajajinagar, stops, sample ETAs, bus cards and driver placeholders.
- **Indoor navigation:** destination search and illustrated wayfinding guides for campus buildings and facilities.
- **Emergency SOS:** `tel:112` call link opens the device phone handler; the user must confirm the call. Includes a demo campus-assistance log and history.
- **Lost & found:** image-led listings, filters, report form and sample previous records.
- **Visitor management:** visitor registration form, purpose/host fields and sample visit register.

**Important:** Bus routes, driver details, ETAs, indoor paths, visitor records and incident histories are demonstration data, not verified REVA operational records. The application does not receive live bus GPS, dispatch emergency calls to campus security, or issue production visitor credentials. Confirm actual REVA routes, fleet roster, emergency contacts, building floor plans and gate procedures before deployment.


## Google authentication setup

CampusPulse now uses **Firebase Authentication with Google sign-in**. The Google button opens Google's real account chooser; it does not use a fake/demo login. To activate it:

1. Create or open a project at https://console.firebase.google.com/.
2. Add a Web App in Project settings and copy its Firebase web configuration.
3. In Firebase Console, open **Authentication → Sign-in method** and enable **Google**.
4. Under **Authentication → Settings → Authorized domains**, add `localhost` for local development and your deployed website domain when you deploy.
5. Copy `.env.example` to `.env` in the project root and fill in `VITE_FIREBASE_API_KEY`, `VITE_FIREBASE_AUTH_DOMAIN`, `VITE_FIREBASE_PROJECT_ID`, and `VITE_FIREBASE_APP_ID` with your Firebase Web App values.
6. Run `npm install` and restart Vite with `npm run dev`.

The Google sign-in button will show a setup message until valid Firebase values are added. Never commit your `.env` file to a public repository. For a real university deployment, configure authorized users or restrict access to approved REVA email addresses and add server-side authorization; a frontend sign-in alone does not secure protected data or APIs.
