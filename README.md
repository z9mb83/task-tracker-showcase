# Task Tracker — Role-Based Ticketing for Small Teams

> A ticketing and attendance system for a small team, built on Google Sheets and Apps Script, with a dashboard on Vercel.
> **This is a project showcase. The source code lives in a private repository.**

**Live:** https://task-tracker-five-taupe.vercel.app (sign in as admin, task manager or employee)

---

## What it does

- **Timed tickets.** Each task has a date, a start time and a 30, 45 or 60 minute limit. Employees see a live countdown; admins see time taken against the limit.
- **Three roles.** Admins create, assign and approve tasks. Task managers add and edit tasks, which go to the admin for approval. Employees see only their approved tasks and update status, progress, remarks and work links.
- **Approvals by email.** Approve / Reject buttons in the email open a confirm page, so link scanners can't approve anything. Links are signed and expire after 7 days.
- **Review loop.** Every Done ticket waits for review: mark it reviewed, or send it back with a note, which reopens it and emails the employee.
- **Repeating tasks.** Daily, weekly or monthly rules that skip the weekly off and office holidays.
- **Attendance.** Check in with a selfie and location (within a set radius of an office). Late, left-early and auto check-out are flagged, and there's a monthly report with a calendar per employee and a CSV export.
- **Emails.** Instant "send now" emails, approval requests, PIN welcome emails and an evening summary.
- **Dashboards refresh themselves** every minute without interrupting an open form, and work on phones.

## How it works

```text
 Admin sheet (Google Sheets)                 Employees sheet
   Tasks · Team · Settings · Dashboard         one tab per employee
        │                                       ▲
        └──── Apps Script (bound to Admin sheet) ┘
                - every 15 min: push approved tasks, pull employee updates
                - on approval: push immediately
                - daily: summary emails; 7 AM: repeating tasks
                - JSON API, protected by a shared secret
                     ▲
                     │  POST {key, fn, args}
 Vercel /api/rpc ────┘  (adds the secret; the browser never sees it)
        /            "Sign in as" page
        /admin       admin dashboard (password)
        /task-manager   task manager dashboard (name + PIN)
        /employee    employee dashboard (email + PIN)
```

The admin sheet is the single source of truth. Employees write only to their own tab, through the sheet or the dashboard, and the script copies their updates back.

## Security

- The admin password and employee PINs are stored only as salted SHA-256 hashes.
- After 5 wrong attempts an account is locked for 15 minutes; sessions expire after 8 hours.
- The task manager PIN never reaches the browser or the sheet: the Vercel function checks it.
- The Apps Script URL and secret live only in Vercel environment variables, and the proxy only allows the dashboard's own actions.
- Attendance photos are private to the owner and go to the trash the month after next.

## Testing

Offline tests run the real dashboard code in a headless DOM against a mock Apps Script (including Google's POST-then-redirect behaviour), and check the due-time and time-taken calculations.

## Stack

`Google Apps Script` · `Google Sheets` · `JavaScript` · `HTML/CSS` · `Vercel serverless functions`

## Related

- [Portfolio](https://z9mb83.github.io/portfolio/) · [GitHub profile](https://github.com/z9mb83)
