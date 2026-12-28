<p align="center">
  <img src="./assets/summit.svg" width="100%" alt="Mohamed Abdelhafiz — Software Engineer working on backends, databases and Linux" />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/mohamed-abdelhafiz-8ba3b9255/"><strong>LinkedIn</strong></a>　 · 　<a href="mailto:mabdelhafizm@gmail.com"><strong>Email me</strong></a>　 · 　<a href="https://github.com/Mabdelhafiz18?tab=repositories"><strong>Repositories</strong></a>
</p>

I’m **Mohamed**, a computer science graduate from **Nile University** (Spring 2026). I build web APIs and Linux tools. I like problems where timing matters, from two requests trying to create the first admin account to a driver update arriving while another one is still running.

## Selected projects

### [Bahya ↗](https://github.com/Ebaheya/bahya_website)
Our team built a care platform where patients can complete assessments and care teams can review them. I worked on the authentication API, making refresh-token rotation atomic and using a PostgreSQL advisory lock so only one request can create the first administrator.

`TypeScript`　`Express`　`Prisma`　`PostgreSQL`

### [Mini SQL Analyzer ↗](https://github.com/Mabdelhafiz18/mini-sql-analyzer)
A SQL checker I built in Python. It catches ambiguous column names, invalid references and type mismatches before a query runs. The CLI prints an annotated syntax tree for humans or JSON diagnostics for other tools.

[`Try a JOIN`](https://github.com/Mabdelhafiz18/mini-sql-analyzer/blob/main/examples/join.sql) · [`See the tests`](https://github.com/Mabdelhafiz18/mini-sql-analyzer/tree/main/tests)

### [Paper Trail ↗](https://github.com/Mabdelhafiz18/fullstack-scrimba-course/tree/main/14-fullstack-blog)
A Markdown publishing app I built during my full-stack coursework. I used PostgreSQL full-text search to give matches in titles more weight than matches in article bodies, and React for live previews.

`Node.js`　`Express`　`PostgreSQL`　`React`

### [KoraVision ↗](https://github.com/Mabdelhafiz18/football-analysis-system)
Our team built a football analysis platform that turns match footage into tactical reports. The web app tracks video processing jobs and brings player movement, match events and expected goals into one dashboard.

`Python`　`TypeScript`　`React`　`PostgreSQL`

## Engineering work

**Linux tooling**　I ported a [GPU diagnostic toolkit](https://github.com/SimphiweGithub/Nvidia-RTX-Mobile-210MHz-Fix) to Linux in C11. In a related [driver update tool](https://github.com/Panchovix/nvidia-linux-vbios-vix-loader), I changed how package hooks schedule work so events arriving during an update stay queued.

---

**Currently learning**　Java and Spring Boot, with a focus on building and testing REST APIs.
