<p align="center">
  <img src="./assets/summit.svg" width="100%" alt="Mohamed Abdelhafiz — Software Engineer working on backends, databases and Linux" />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/mohamed-abdelhafiz-8ba3b9255/"><img src="./assets/linkedin.svg" width="25%" alt="LinkedIn" /></a>　<a href="mailto:mabdelhafizm@gmail.com"><img src="./assets/email.svg" width="25%" alt="Email" /></a>　<a href="https://github.com/Mabdelhafiz18?tab=repositories"><img src="./assets/repos.svg" width="25%" alt="Repos" /></a>
</p>

I’m **Mohamed**, a computer science graduate from **Nile University** (Spring 2026). I build web APIs and Linux tools. I like problems where timing matters, from two requests trying to create the first admin account to a driver update arriving while another one is still running.

## Selected projects

### [Bahya ↗](https://github.com/Ebaheya/bahya_website)

Our team built a care platform where patients can complete assessments and care teams can review them. I worked on the authentication API, making refresh-token rotation atomic and using a PostgreSQL advisory lock so only one request can create the first administrator.

`TypeScript` · `Express` · `Prisma` · `PostgreSQL`

### [Mini SQL Analyzer ↗](https://github.com/Mabdelhafiz18/mini-sql-analyzer)

I wrote a SQL parser and type checker in Python. It resolves column references and catches mistakes without connecting to a database.

**Can you spot the error before the analyzer does?**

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

`Node.js` · `Express` · `PostgreSQL` · `React`

### [KoraVision ↗](https://github.com/Mabdelhafiz18/football-analysis-system)

Our team built a football analysis platform that turns match footage into tactical reports. The web app tracks video processing jobs and brings player movement, match events and expected goals into one dashboard.

`Python` · `TypeScript` · `React` · `PostgreSQL`

## Linux tooling

I ported a [GPU diagnostic toolkit](https://github.com/SimphiweGithub/Nvidia-RTX-Mobile-210MHz-Fix) to Linux in C11. In a related [driver update tool](https://github.com/Panchovix/nvidia-linux-vbios-vix-loader), I changed how package hooks schedule work so events arriving during an update stay queued.

---

**Currently learning**　Java and Spring Boot, with a focus on building and testing REST APIs.
