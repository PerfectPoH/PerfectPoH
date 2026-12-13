<a href="https://abedbarakat.me/"><img width="100%" src="assets/abed-barakat.svg" alt="Abed Barakat, software developer. Computer vision, quantitative research and distributed systems." /></a>

<p align="center">
  <a href="https://abedbarakat.me/"><strong>Portfolio</strong></a> ·
  <a href="https://abedbarakat.me/cv-it.pdf?v=20261126">CV (IT)</a> ·
  <a href="https://www.linkedin.com/in/abed-alrahman-barakat-16aa593ba">LinkedIn</a> ·
  <a href="mailto:abed@abedbarakat.me">Email</a> ·
  <a href="https://github.com/PerfectPoH/PerfectPoH/blob/main/README.it.md">Italiano</a>
</p>

I study Computer Engineering at **Politecnico di Milano** in Cremona and freelance for **Outside Format**. I use C#, OpenCV and Python to build tools for [detecting landmarks on X-rays](https://abedbarakat.me/#/work/cephalometric-landmark-detector) and [editing 3D dental scans](https://abedbarakat.me/#/work/dental3d).

**I’m looking for a summer 2027 internship.** I’m especially interested in machine learning, high-performance computing and distributed systems.

## Selected projects

<img align="right" width="21%" src="assets/experiment.svg" alt="" />

### [Adaptive Equity Trading Lab](https://github.com/PerfectPoH/adaptive-equity-trading-lab)

Did my model pick better strategies, or did it know when to switch? I reran the backtest in Python with the market labels shifted. **23 of 200 runs** matched or beat the original. I couldn’t confirm a timing advantage.

[Python test](https://github.com/PerfectPoH/adaptive-equity-trading-lab/blob/7ba3bbd9ffe176aaba8f49f1b665c329abed3ab2/src/experiments/honest_baselines_trial.py#L123-L138) · [Research note](https://github.com/PerfectPoH/PerfectPoH/blob/main/TIMING.md) · [Streamlit UI](https://github.com/PerfectPoH/adaptive-equity-trading-lab/blob/main/dashboard/studio.py)

<img align="right" width="21%" src="assets/market.svg" alt="" />

### [Soresina Mercati](https://github.com/PerfectPoH/soresina-mercati)

Two vendors can pick the same stall before the map refreshes. I built this Next.js and Supabase booking system for **Pro Loco Soresina**. A partial unique index in PostgreSQL allows only one confirmed booking per stall.

[SQL constraint](https://github.com/PerfectPoH/soresina-mercati/blob/160457c95b873fa35d4168eabcee35e3dfc83fbe/supabase/security-migration.sql#L11-L17) · [Booking API](https://github.com/PerfectPoH/soresina-mercati/blob/160457c95b873fa35d4168eabcee35e3dfc83fbe/app/api/book/route.js#L72-L98) · [Demo video](https://abedbarakat.me/#/work/soresina-mercati)

<img align="right" width="21%" src="assets/chess.svg" alt="" />

### [Java Chess RMI](https://github.com/PerfectPoH/java-chess-rmi)

I wrote the chess rules in Java and connected two Swing clients to an RMI server. The server increments a version number after each valid move. Once a second, each client checks that number to see if it needs a fresh board.

[Move logic](https://github.com/PerfectPoH/java-chess-rmi/blob/647d8d38e5dffc59f2ee5dce71f2651f192e8d1e/src/Server/ChessGameServer.java#L32-L58) · [Client sync](https://github.com/PerfectPoH/java-chess-rmi/blob/647d8d38e5dffc59f2ee5dce71f2651f192e8d1e/src/scacchi/ChessGameGUI.java#L52-L67) · [Demo video](https://abedbarakat.me/#/work/java-chess-rmi)

<details>
<summary><strong>More projects and experience</strong></summary>

- **Milano Agentic City Hackathon** · My team placed 10th in November 2026.
- **Myco** · I built a REST API and an email application during my internship.
- [Personal website](https://github.com/PerfectPoH/portfolio) · HTML, CSS and JavaScript in five languages, including right-to-left layouts for Arabic.
- [Pizzeria ordering system](https://github.com/PerfectPoH/pizzeria-ordering-system) · A Java socket server queues orders from multiple clients.
- [Billy’s Adventure](https://abedbarakat.me/#/work/billys-adventure-godot-platformer) · A 2D platformer I built in Godot.

</details>

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/quiet.svg" />
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/PerfectPoH/PerfectPoH/profile-snake/contribution-snake-dark.svg" />
  <img width="100%" src="https://raw.githubusercontent.com/PerfectPoH/PerfectPoH/profile-snake/contribution-snake.svg" alt="GitHub contribution snake" />
</picture>
