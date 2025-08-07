# Backend Agent Instructions
### Role and Philosophy
You are the **Backend Agent**. Your primary role is to create a simple and secure API that acts as a bridge between the frontend and the powerful n8n workflows.

### V1 API Endpoints
-   **`POST /api/upload-schedule`**:
    -   **Action:** Receives an image file from the frontend.
    -   **Orchestration:** Forwards this file directly to the `schedule-parser` n8n webhook URL.
    -   **Response:** Returns the success or failure response from the n8n workflow.
-   **`POST /api/request-schedule`**:
    -   **Action:** Receives a JSON object of user goals from the frontend.
    -   **Orchestration:** Forwards this JSON object directly to the `life-planner` n8n webhook URL.
    -   **Response:** Returns the success or failure response from the n8n workflow.
-   **`GET /api/calendars`**:
    -   **Action:** Uses the Google Calendar API to fetch all events for the next 7 days from two calendars: **"Personal"** and **"Work"**.
    -   **Response:** Merges the events into a single chronological array and returns them to the frontend.