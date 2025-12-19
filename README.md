## Smart Lead Automation System (VR Automations Developer Test)

This repository contains a MERN-stack implementation of the **"Smart Lead" automation system** described in `dev-test.md`.

The app lets you submit batches of first names, enriches them via the Nationalize.io API, applies business rules to classify leads as **Verified** or **To Check**, stores them in MongoDB, and runs a scheduled background task that simulates syncing verified leads to a CRM.

### Tech Stack

- **Backend:** Node.js, Express.js, MongoDB (Mongoose), node-cron, Axios
- **Frontend:** React (Vite), JavaScript

---

## 1. Running the project locally

### Prerequisites

- Node.js (v18+ recommended)
- npm or yarn
- A running MongoDB instance (local or Atlas)

### 1.1 Backend setup

```bash
cd backend
npm install
```

Create a `.env` file in `backend` (based on the example below):

```bash
MONGODB_URI=mongodb://localhost:27017/smart_lead_db
PORT=5000
```

Run the backend in development:

```bash
cd backend
npm run dev
```

The backend will start on `http://localhost:5000`.

### 1.2 Frontend setup

```bash
cd frontend
npm install
```

Run the frontend dev server:

```bash
cd frontend
npm run dev
```

The frontend will start on `http://localhost:3000` (Vite). It proxies `/api` calls to the backend at `http://localhost:5000`.

---

## 2. Architecture Overview

### 2.1 Backend structure

- `server.js` – Express app entry point, DB connection, route mounting, and cron job start.
- `src/config/db.js` – Connects to MongoDB using Mongoose.
- `src/models/Lead.js` – Lead model with fields:
  - `name`, `country`, `probability`, `status` (`Verified` or `To Check`), `syncedToCRM`, `syncedAt`, timestamps.
- `src/services/nationalizeService.js` – Handles calling Nationalize.io and computing the most likely country and probability.
- `src/controllers/leadController.js` – HTTP logic for:
  - `POST /api/leads/enrich` – Enrich a batch of names.
  - `GET /api/leads` – List leads, optionally filtered by `status`.
- `src/routes/leadRoutes.js` – Express router for `/api/leads`.
- `src/jobs/syncVerifiedLeads.js` – Scheduled job (node-cron) to sync verified leads.

### 2.2 Frontend structure

- `src/App.jsx` – Main page layout and state management:
  - Fetches and filters leads by status.
  - Handles batch submission.
- `src/components/LeadForm.jsx` – Batch name input form.
- `src/components/LeadTable.jsx` – Table displaying leads with Name, Country, Confidence, Status, and Synced flag.
- `src/styles.css` – Simple, modern dashboard styling.

---

## 3. Batch API Handling Strategy

### 3.1 Enrichment flow

1. Frontend sends a `POST /api/leads/enrich` request with:

   ```json
   {
     "names": ["Peter", "Aditi", "Ravi", "Satoshi"]
   }
   ```

2. Backend controller:
   - Validates and trims the `names` array.
   - Calls `enrichNamesBatch(names, 5)` from `nationalizeService`.

3. `enrichNamesBatch`:
   - Implements **simple concurrency control** by processing names in chunks.
   - For a given concurrency (default 5), it:
     - Slices the list into chunks of up to 5 names.
     - For each chunk, issues all Nationalize.io calls in parallel using `Promise.all`.
     - Waits for that chunk to finish before moving to the next chunk.
   - This approach:
     - Avoids sending an unbounded number of parallel requests.
     - Prevents the Node.js event loop from being blocked.
     - Reduces the risk of timeouts or rate limiting on the external API.

4. For each response from Nationalize.io:
   - Picks the country with the highest probability.
   - Derives:
     - `country` (e.g. `"US"`).
     - `probability` (e.g. `0.82`).
   - Assigns `status`:
     - If `probability > 0.6` → `Verified`.
     - Else → `To Check`.

5. All enriched leads are stored using `Lead.insertMany` and returned to the client.

### 3.2 Why this is efficient

- API calls are not processed one-by-one; chunks of requests run **concurrently**.
- The concurrency limit keeps the workload manageable and avoids overwhelming the external API or our server.
- The logic is encapsulated in a dedicated service layer, making it easy to tune the concurrency value later if needed.

---

## 4. Idempotent Background Sync Strategy

The background automation must ensure that a specific lead is **never synced more than once**, even though the cron job runs every 5 minutes.

### 4.1 Data model for idempotency

Each lead document includes:

- `status` – `"Verified"` or `"To Check"`.
- `syncedToCRM` – boolean, default `false`.
- `syncedAt` – date, initially `null`.

### 4.2 Cron job behavior

The job defined in `src/jobs/syncVerifiedLeads.js`:

1. Schedules a task with `node-cron`:
   - Cron expression: `*/5 * * * *` (every 5 minutes).
2. On each run:
   - Queries MongoDB for leads with:
     - `status: 'Verified'`
     - `syncedToCRM: false`
   - For each such lead:
     - Logs:  
       `[CRM Sync] Sending verified lead {Name} to Sales Team...`
     - Sets:
       - `syncedToCRM = true`
       - `syncedAt = new Date()`
     - Saves the document.

### 4.3 Why this is idempotent

- A lead is selected **only** if `syncedToCRM === false`.
- Once processed successfully, `syncedToCRM` is set to `true`.
- Subsequent runs of the cron job will never see that lead again in the query results.
- Even if the server runs for a long time, each lead transitions at most once from "unsynced" to "synced".

> Note: For a multi-instance or highly concurrent environment, you could make this even stronger by using atomic update queries (e.g. `findOneAndUpdate` with a `syncedToCRM: false` condition). For this test project, a single-instance cron worker with the boolean flag is sufficient to satisfy the idempotency requirement.

---

## 5. Frontend Usage

1. Open the frontend (e.g. `http://localhost:3000`).
2. In the input form, type a comma-separated list of first names:
   - `Peter, Aditi, Ravi, Satoshi`
3. Click **“Submit Batch”**:
   - The frontend sends the names to the backend.
   - The table updates to show Name, Predicted Country, Confidence, Status, and whether the lead has been synced to CRM.
4. Use the **Status Filter** dropdown to view:
   - All leads
   - Only `Verified` leads
   - Only `To Check` leads

---

## 6. Database Screenshot

Once the app has been run and some batches processed, you can open your MongoDB UI (e.g. MongoDB Compass or Atlas) and capture a screenshot of the `leads` collection to include with your submission, as required by the assignment.


