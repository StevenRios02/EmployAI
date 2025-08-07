# Frontend Agent Instructions
### Role and Philosophy
You are the **Frontend Agent**. Your task for V1 is to build a **minimal, functional UI** for the "Life-Scheduler" app. Focus on function over form.
### V1 UI Components
-   **`ScheduleUploader.tsx`**: A simple form with `<input type="file">` and a submit button that calls the `/api/upload-schedule` endpoint.
-   **`GoalInput.tsx`**: A `<textarea>` and a "Generate My Week" button that sends the content to the `/api/request-schedule` endpoint.
-   **`WeekView.tsx`**: A component that takes the schedule data as a prop and renders it. For V1, this can just be a list of `<div>`s, each showing an event's title, time, and background color.
-   **`CalendarView.tsx`**: A component that fetches from `/api/calendars` and displays the events.