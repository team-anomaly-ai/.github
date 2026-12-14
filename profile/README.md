<p align="center">
  <a href="https://shetu-congress.vercel.app">
    <img src="banner.png" alt="Shetu by Team_Anomaly. Map the job. Hold the role. Guard the return. A bridge with four stages: before leave, cover plan, during leave, at return." width="100%">
  </a>
</p>

<p align="center">
  <a href="https://shetu-congress.vercel.app"><b>Live app</b></a> ·
  <a href="https://shetu-congress.vercel.app/docs">How it works</a> ·
  <a href="https://github.com/team-anomaly-ai/shetu-congress">Source code</a> ·
  <a href="https://youtu.be/XpyHd9gYYn0">Video, 3 minutes</a> ·
  <a href="https://shetu-api.onrender.com/docs">API reference</a>
</p>

Every long leave raises two worries: will the work get done, and will the job still be the same on return? **Shetu** (সেতু, "bridge") turns a planned leave into one checked plan, from the first day of planning to the day the leave closes. It was designed around maternity leave and works for any planned leave of two weeks or more. It never asks why someone is away.

**The AI proposes. Rules written as code check. People decide.**

## How a leave runs

| Stage | What happens |
|---|---|
| **Before leave** | An interview in Bangla, English or Banglish finds the work nobody wrote down. Every duty carries its evidence: the employee's own words, the job description, or a suggestion that waits for their answer |
| **Cover plan** | The AI proposes who covers each duty. Twelve rules decide whether the plan can be approved: coverage, spare hours, signing limits, and a different person to approve than to prepare |
| **During leave** | Colleagues ask the handover and get answers with sources, or an honest refusal. They report changes in one sentence, from a phone, without an account |
| **At return** | The employee sees what changed. Nothing stays with a colleague for good without their agreement, and they can ask for a lighter start |

## A look inside

| Manager overview | The leave, stage by stage |
|---|---|
| <img src="https://raw.githubusercontent.com/team-anomaly-ai/shetu-congress/main/docs/images/overview.png?v=2" alt="Manager overview with decisions waiting, leave figures and a leave calendar"> | <img src="https://raw.githubusercontent.com/team-anomaly-ai/shetu-congress/main/docs/images/leave-during.png?v=2" alt="A leave page with the four-stage bridge and a change waiting for a decision"> |
| **Interview and Role Map** | **A cover colleague's phone page** |
| <img src="https://raw.githubusercontent.com/team-anomaly-ai/shetu-congress/main/docs/images/interview.png?v=2" alt="A Banglish interview beside the duties it found"> | <p align="center"><img src="https://raw.githubusercontent.com/team-anomaly-ai/shetu-congress/main/docs/images/cover-link.png?v=2" alt="Phone page listing a colleague's cover duty, with a question box and a change report" width="240"></p> |

All people, organizations and figures shown are invented.

## Try it

Open the [live app](https://shetu-congress.vercel.app) and pick a suggested account; the sign-in page shows the demo password.

- **Rafiq Ahmed**, manager: check a cover plan against the rules
- **Nusrat Jahan**, employee: try the handover interview
- **Imran Kabir**, employee: back from leave, see what changed
- **Farzana Haque**, HR: see who still owes mandatory leave

## Built with

Next.js and React on the web, FastAPI and PostgreSQL behind it, and one gateway for the models: Groq first, then Gemini, then Claude, with a local model as an option for organizations that keep data in house. Tests run on every change.

## Team

Five members study Computer Science and Engineering at United International University, Dhaka, and one is at Johannes Kepler University Linz, Austria.

| Member | GitHub |
|---|---|
| Sadia Noman Tonni | [tonni19](https://github.com/tonni19) |
| Ahmad Maruf Hossain | [SpicyFalcon619](https://github.com/SpicyFalcon619) |
| Mohammad Mahadi Hasan | [HasanGMS0047](https://github.com/HasanGMS0047) |
| Nazha Tarannum Roza | [NazhaTarannum](https://github.com/NazhaTarannum) |
| Rowshonur Rahman Rizvy | [rizvy-7](https://github.com/rizvy-7) |
| Ali Emam Shahriar (Austria) | [sabin324](https://github.com/sabin324) |

---

Finalist, Final Round, International AI Builders Congress 2026 (Idea to Unicorn, InfraSphere, Human+AI challenge). Congress Day is 26 December 2026 at Daffodil International University.
