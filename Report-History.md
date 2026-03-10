# Report History

Every time you upload documents and run an analysis, HealthWeave automatically saves the full report. The **Report History** feature lets you go back and view or download any past report without re-uploading your documents.

---

## How to use it

### Opening the history list

Click the **Past Reports** button in the top-right corner of the header. This is always visible, no matter which screen you are on.

You will see a list of all your previous analyses. Each card shows:

- The date the analysis was run
- How many documents were analyzed, and their file names
- A short preview of the AI summary
- The number of findings and recommendations in that report
- Which AI model generated it

### Viewing a past report

Click **View** on any card to open the full analysis — it looks exactly the same as when you first ran it, including the AI summary, key findings, recommendations, and questions for your doctor.

### Downloading a PDF from history

Click **PDF** on any card to download that report as a PDF directly from the history list. You do not need to open the report first.

### Getting back

| Where you are | Button | Takes you to |
|---------------|--------|-------------|
| History list | **New Analysis** | Upload form |
| Viewing a past report | **Analyze New Documents** | Upload form |
| Viewing a past report | **Past Reports** | History list |

---

## User workflow with history

```
Upload documents → Run analysis → View results → Download PDF
                                       ↓
                              Report saved automatically
                                       ↓
                    Later: Past Reports → find report → View or PDF
```

---

## Saved Patient Context

Related feature: the **Save for next time** button on the upload form saves your patient context (e.g. conditions, medications) to the database so it is automatically pre-filled on your next visit. See [User Interface](User-Interface) for details on the upload form.

---

## Technical notes (for developers)

- The backend endpoint `GET /api/reports` already existed before this feature — this was a frontend-only addition to expose that data in the UI.
- The frontend component is `ReportHistory.tsx`. It fetches reports on mount, maps them into the same format `AnalysisResults.tsx` expects, and renders them as cards.
- The main page (`page.tsx`) manages three views: `upload`, `results`, and `history`. The Past Reports button toggles between them.
- Reports are stored in DynamoDB (`healthweave-reports` table) and currently scoped to `test-user` until authentication (issue #4) is implemented.

For a deeper technical walkthrough see [Architecture](Architecture).
