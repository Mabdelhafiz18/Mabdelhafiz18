<p align="center">
  <img src="./assets/summit.svg" width="100%" alt="Mohamed Abdelhafiz — Software Engineer working on backends, databases and Linux" />
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&amp;size=23&amp;duration=2700&amp;pause=1400&amp;color=BB9AF7&amp;center=true&amp;vCenter=true&amp;width=650&amp;lines=Building+APIs+with+Node.js+and+PostgreSQL;Exploring+compilers+one+query+at+a+time;Passionate+about+Linux+and+problem+solving+%F0%9F%90%A7" alt="Building APIs, exploring compilers and solving problems on Linux" width="92%" />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/mohamed-abdelhafiz-8ba3b9255/"><img src="./assets/linkedin.svg" width="25%" alt="LinkedIn" /></a>　<a href="mailto:mabdelhafizm@gmail.com"><img src="./assets/email.svg" width="25%" alt="Email" /></a>　<a href="https://github.com/Mabdelhafiz18?tab=repositories"><img src="./assets/repos.svg" width="25%" alt="Repos" /></a>
</p>

I’m **Mohamed**, a computer science graduate from **Nile University** (Spring 2026). I like working out what happens when two requests arrive at exactly the same time. That question has shaped how I build everything from signups to publishing tools.

## Tech stack

<a href="https://github.com/seuthootDev/github-readme-insight-terminal-ascii">
  <img src="./assets/skills.svg" width="100%" alt="Skills: JavaScript, TypeScript, React, Node.js, Express, PostgreSQL, Python, C, Linux, GNU Bash, Git, Docker" />
</a>

## Selected projects

### [Bahya ↗](https://github.com/Ebaheya/bahya_website)

Our team built a care platform where patients can complete assessments and care teams can review them. I worked on the authentication API, making refresh-token rotation atomic and using a PostgreSQL advisory lock so only one request can create the first administrator.

<p>
  <img src="https://img.shields.io/badge/TypeScript-1a1b27?style=for-the-badge&amp;logo=typescript&amp;logoColor=7AA2F7" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Express-1a1b27?style=for-the-badge&amp;logo=express&amp;logoColor=BB9AF7" alt="Express" />
  <img src="https://img.shields.io/badge/Prisma-1a1b27?style=for-the-badge&amp;logo=prisma&amp;logoColor=FF9E9D" alt="Prisma" />
  <img src="https://img.shields.io/badge/PostgreSQL-1a1b27?style=for-the-badge&amp;logo=postgresql&amp;logoColor=73DACA" alt="PostgreSQL" />
</p>

### [Mini SQL Analyzer ↗](https://github.com/Mabdelhafiz18/mini-sql-analyzer)

I wrote a SQL parser and type checker in Python. It resolves column references and catches mistakes without connecting to a database.

**Can you spot the SQL error?**

<img src="./assets/query.svg" width="100%" alt="Books has id and author_id. Authors has id. SELECT id FROM books JOIN authors ON books.author_id = authors.id;" />

<details>
<summary><b>Reveal the diagnostic and fix</b></summary>

The analyzer flags `id` at **line 3, column 8**. Both tables have an ID, and the join condition doesn’t tell SQL which one you want to return.

To get the book ID, qualify the column with its table name.

```sql
SELECT books.id FROM books JOIN authors ON books.author_id = authors.id;
```

[Try a JOIN](https://github.com/Mabdelhafiz18/mini-sql-analyzer/blob/main/examples/join.sql) · [Explore the tests](https://github.com/Mabdelhafiz18/mini-sql-analyzer/tree/main/tests)

</details>

### [Paper Trail ↗](https://github.com/Mabdelhafiz18/paper-trail)

I turned a course blog into a publishing app with private drafts, autosave and conflict recovery. In a [local benchmark with 1,000 synthetic articles](https://github.com/Mabdelhafiz18/paper-trail/blob/main/docs/benchmarks/README.md), switching from full articles to paginated summaries cut the feed response from **4.24 MB to 4 KB**.

<p>
  <img src="https://img.shields.io/badge/Node.js-1a1b27?style=for-the-badge&amp;logo=nodedotjs&amp;logoColor=7AA2F7" alt="Node.js" />
  <img src="https://img.shields.io/badge/Express-1a1b27?style=for-the-badge&amp;logo=express&amp;logoColor=BB9AF7" alt="Express" />
  <img src="https://img.shields.io/badge/PostgreSQL-1a1b27?style=for-the-badge&amp;logo=postgresql&amp;logoColor=FF9E9D" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/React-1a1b27?style=for-the-badge&amp;logo=react&amp;logoColor=73DACA" alt="React" />
</p>

<a href="https://github.com/Mabdelhafiz18/paper-trail">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Mabdelhafiz18/paper-trail/main/docs/screenshots/home-dark.png" />
    <img src="https://raw.githubusercontent.com/Mabdelhafiz18/paper-trail/main/docs/screenshots/home-light.png" width="100%" alt="Paper Trail homepage with article search, topic filters and recent posts" />
  </picture>
</a>

### [KoraVision ↗](https://github.com/Mabdelhafiz18/football-analysis-system)

Our team built a football analysis platform that turns match footage into tactical reports. The web app tracks video processing jobs and brings player movement, match events and expected goals into one dashboard.

<p>
  <img src="https://img.shields.io/badge/Python-1a1b27?style=for-the-badge&amp;logo=python&amp;logoColor=7AA2F7" alt="Python" />
  <img src="https://img.shields.io/badge/TypeScript-1a1b27?style=for-the-badge&amp;logo=typescript&amp;logoColor=BB9AF7" alt="TypeScript" />
  <img src="https://img.shields.io/badge/React-1a1b27?style=for-the-badge&amp;logo=react&amp;logoColor=FF9E9D" alt="React" />
  <img src="https://img.shields.io/badge/PostgreSQL-1a1b27?style=for-the-badge&amp;logo=postgresql&amp;logoColor=73DACA" alt="PostgreSQL" />
</p>

## Linux tooling

I ported a [GPU diagnostic toolkit](https://github.com/SimphiweGithub/Nvidia-RTX-Mobile-210MHz-Fix) to Linux in C11. In a related [driver update tool](https://github.com/Panchovix/nvidia-linux-vbios-vix-loader), I changed how package hooks schedule work so events arriving during an update stay queued.

<p>
  <img src="https://img.shields.io/badge/C11-1a1b27?style=for-the-badge&amp;logo=c&amp;logoColor=7AA2F7" alt="C11" />
  <img src="https://img.shields.io/badge/Python-1a1b27?style=for-the-badge&amp;logo=python&amp;logoColor=BB9AF7" alt="Python" />
  <img src="https://img.shields.io/badge/Linux-1a1b27?style=for-the-badge&amp;logo=linux&amp;logoColor=FF9E9D" alt="Linux" />
</p>

## GitHub activity

<p align="center">
  <img src="https://streak-stats.demolab.com/?user=Mabdelhafiz18&amp;theme=tokyonight&amp;hide_border=true" alt="GitHub contributions, current streak and longest streak" width="72%" />
  <a href="https://github.com/egorthinks/git-bonsai"><img width="24%" src="./assets/bonsai-sakura.gif" alt="Animated pixel tree from the Git Bonsai gallery" /></a>
</p>

**Currently learning**　Java and Spring Boot, with a focus on building and testing REST APIs.
