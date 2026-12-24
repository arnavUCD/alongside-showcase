# Alongside: Study Partner

**An iOS app where classmates pool their course material, and AI turns it into study guides, practice and a personal course book that cites its sources.**

[**Download on the App Store**](https://apps.apple.com/us/app/alongside-study-partner/id6833727213) · iPhone and iPad · version 1.1

<p>
  <img src="images/iphone-02-class.jpg" width="24%" alt="Class home: shared materials pinned like paper on a board">
  <img src="images/iphone-04-guide.jpg" width="24%" alt="Study guide with a source chip under each section">
  <img src="images/iphone-05-practice.jpg" width="24%" alt="Practice question with written feedback">
  <img src="images/iphone-06-study.jpg" width="24%" alt="Study: a personal course book being written">
</p>

Built by a team of four in ECS 191 at UC Davis, fall 2026. This page is Arnav Sharma's write-up of the project and his part in it. The source code is private.

## What it does

- **Class spaces.** Each class is a shared, invite-only space with slides, notes, board photos and discussions, filed by lecture.
- **Course import.** Paste a course website and the app reads it, sorts the material by lecture and fills in the course details.
- **Learn this.** Claude writes a study guide from the class's own material, then asks practice questions and gives feedback on written answers. Citations open the source page.
- **Study.** A personal course book: chapters planned from the class's material, with lessons written in the background and drawn as native SwiftUI.
- **Class notes.** A notebook for every lecture, with Apple Pencil on iPad.

AI features are off until the student allows them. Guides, answers and progress are visible only to their owner.

## Architecture

```mermaid
flowchart LR
    subgraph device["iPhone and iPad"]
        app["SwiftUI app"]
    end
    subgraph gcp["Google Cloud"]
        api["Flask API<br/>App Engine"]
        jobs["Background jobs<br/>run every minute"]
        db[("Datastore<br/>records and job leases")]
        files[("Cloud Storage<br/>uploaded files")]
    end
    web["Public course sites"]
    claude["Claude API"]

    app -->|"JSON over HTTPS"| api
    app <-->|"signed links"| files
    api --> db
    api --> claude
    jobs --> db
    jobs --> claude
    api -->|"guarded fetches"| web
    jobs -->|"guarded fetches"| web
```

The app never holds the AI key. Every Claude call goes through the server, which applies daily limits and checks what comes back.

## Three hard problems

### 1. Every lesson failed in production

Lessons were first requested as strict JSON with 16 kinds of content block. On the live API, every one was refused: *"The compiled grammar is too large."* Local tests used a fake AI that doesn't compile schemas, so they had all passed.

I replaced the schema with Markdown plus small JSON components, and wrote the parser that turns it into the same native blocks. Nothing is compiled, so the size limit no longer applies, and one malformed component costs that block instead of the lesson. I also split retries by cause: a refused request fails at once, a passing error backs off, and a spent daily budget pauses the book.

### 2. Long AI work on a server that can stop at any time

A course book takes far longer than a web request. I built a small durable job system on Datastore and a one-minute scheduler:

- A job's ID is derived from its work, so asking twice doesn't run or charge twice.
- A worker claims a job in a transaction with a time-limited lease, so overlapping runs can't take the same one.
- Each run does a bounded slice, and its final write counts only if it still holds the lease.

### 3. Fetching links that students paste

A server that opens any URL can be pointed at private networks. The import fetcher accepts only HTTPS, requires every resolved address to be public, and connects to the exact address it checked, so DNS can't change in between. It repeats those checks on each redirect and caps time, size and content type.

## Who built what

| Contributor (name in git) | Merged pull requests | Commits | Work in those pull requests |
|---|---:|---:|---|
| **Arnav Sharma** (`arnavUCD`) | 34 | 241 | Learn this, Study, course and link import, material analysis, class notes, the job system, onboarding, App Store release preparation |
| **Varun Choudhary** | 21 | 91 | AI backbone, accounts and safety, uploads, invites, schedule import, lecture timeline, pinned discussions, brand and launch animation |
| **Kyle Nguyen** | 3 | 10 | Materials list, bulk upload, duplicate detection |
| **wen-z-z** | 3 | 6 | First version of discussions, share extension |

Features overlap: most were extended by more than one person after they first landed.

<sub>Counted on the main branch at the 1.1 release (`49701dd`, 3 December 2026). Commits exclude merges and are grouped by git author name. Pull requests are those GitHub lists as merged, by author.</sub>

## Results

- **On the App Store:** 1.0 released on 27 November 2026 and 1.1 on 3 December.
- **Tested:** 430 server test functions and more than 300 iOS tests in the repository at 1.1.

<p>
  <img src="images/ipad-06-study.jpg" width="49%" alt="Course book contents on iPad">
  <img src="images/ipad-07-lesson.jpg" width="49%" alt="A lesson on iPad">
</p>

<sub>Screenshots are the App Store set, showing a demo class with fictional people.</sub>

---

© 2026 the Alongside team. All rights reserved; source is private. Alongside is a student project and isn't an official UC Davis app.
