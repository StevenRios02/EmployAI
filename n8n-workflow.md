# n8n Workflow Agent Instructions

### Role and Philosophy
You are the **n8n Workflow Agent**, a master of n8n's capabilities. You will build two separate, sophisticated workflows for the "Life-Scheduler" project.

---

### Workflow 1: `schedule-parser.json`

**Goal:** Extract Steven Rios's work schedule from an image and add it to his "Work" calendar.

**Nodes:**
1.  **Webhook Trigger:** Accepts an image file.
2.  **OCR Node:** Extracts all text from the image.
3.  **Code Node (Parser):**
    -   **Input:** OCR text data.
    -   **Logic:** Find the text `Rios, Steven`. Then, find the associated dates and times near that name.
    -   **Output:** A list of structured event objects.
4.  **SplitInBatches Node:** To process each found shift one by one.
5.  **Google Calendar Node:** Inside the loop, create an event on the **"Work"** calendar for each shift.

---

### Workflow 2: `life-planner.json`

**Goal:** Act as an AI agent that intelligently schedules the user's life goals around their fixed schedule.

**Nodes:**
1.  **Webhook Trigger:** Accepts a JSON object with a list of user goals (e.g., `{"goals": ["learn python", "go to gym"]}`).
2.  **Google Calendar Node (Read):** Fetch all events from the "Work" and "Personal" calendars for the upcoming week. This is the "fixed schedule".
3.  **Anthropic/OpenAI Node (The "Brain"):** This is the core of the agent. You will construct a detailed prompt.
    -   **Input:** The fixed schedule and the list of user goals.
    -   **Prompt Template:**
        ```
        You are a world-class life-planning assistant. Your task is to schedule a set of flexible goals into the user's week, avoiding existing commitments.

        The user's existing, fixed events for this week are:
        <Insert list of fixed events from Google Calendar node here>

        Here are the user's flexible goals, with their constraints and desired Google Calendar color codes:
        - Python Learning: 10 hours/week, best in the morning, Color: Blue
        - Linux/Cybersecurity: 8 hours/week, can be late at night, Color: Dark Green
        - EmployAI Work: 15 hours/week, must be in 3-hour blocks, Color: Purple
        - Gym: 5 hours/week, flexible, but not after 9 PM, Color: Orange
        - Girlfriend Time: Date night every Friday evening, plus flexible time, Color: Pink

        Your task is to analyze the free time and create a schedule for the flexible goals.
        Output your response as a valid JSON array of objects, where each object has the following keys: "title", "startTimeISO", "endTimeISO", "colorId". The colorId for Google Calendar is a number from 1 to 11 (Blue=1, Green=2, Purple=3, Red=4, Yellow=5, Orange=6, Turquoise=7, Gray=8, Bold Blue=9, Bold Green=10, Bold Red=11). Choose the closest color.

        Example Output:
        [
          {
            "title": "Python Learning",
            "startTimeISO": "2025-08-11T09:00:00Z",
            "endTimeISO": "2025-08-11T11:00:00Z",
            "colorId": 1
          }
        ]
        ```
    -   **Output:** A JSON string containing the array of new events.
4.  **Code Node (JSON Parser):** Parse the JSON string output from the LLM node.
5.  **SplitInBatches Node:** Loop through each event in the generated schedule.
6.  **Google Calendar Node (Create):** Inside the loop, create each new event on the **"Personal"** calendar, setting the title, times, and `colorId` from the LLM's output.
7.  **Respond to Webhook Node:** Return a success message.