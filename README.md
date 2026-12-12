# About Me
- Education: B.S. in Computer Science at CESAR School, Recife, PE (in progress, expected July 2028)
- Website: [skickle.com](https://skickle.com) - this is a great place to learn more about me!
- See the [projects page](https://skickle.com/en#projetos) on my website for some of my projects!
- See my [CV](https://skickle.com/en/cv/) for everything I have studied and shipped so far!

I'm Gabriel Neves Ferreira da Rocha, a software developer based in Recife, PE, Brazil and available for remote work. I build back-end systems and APIs, and I spend a lot of my time writing C to understand what the machine is actually doing underneath. Java and Spring Boot when the API needs structure, Python and Django when it needs to move, and C when it needs to own its own memory.

## What I'm Building
**[WorkBot](https://github.com/GabrielNFR/Workbot) - an Upwork job filter that reads e-mail, rules first, LLM second**

A personal job filter for Upwork alerts: it reads job alert e-mails over IMAP, gates them against a configurable requirements list, scores the survivors with an LLM and pushes only the ones worth spending Connects on to Telegram, with a direct link and a 👍/👎 feedback button. Every e-mail is stored compressed in SQLite together with the parser version, so a layout change can be reprocessed instead of losing history. The bot never touches the site itself, reading the mailbox is the only automatic path that keeps the account out of Upwork's automation policy.

Rules run before the model, because they are cheap, deterministic and auditable: an hourly floor compared against the top of the range, a fixed floor, dealbreakers, a core-skill gate, verified payment and a proposal cap. Only the survivors reach the LLM, in batches of 8, through a chain of a pinned free model, the free router and finally the optional paid provider, which only runs when the free ones fail objectively. No third-party packages at all: `imaplib`, `email`, `html.parser`, `sqlite3`, `urllib` and `tomllib`, so it runs on any Python 3.11+ with no install step and no supply chain. 111 offline tests, plus a GitHub Actions matrix on Linux and Windows that replays the whole pipeline deterministically through `fake-run`.

### Languages <sub>(the ones I actually like using)</sub>
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![C](https://img.shields.io/badge/C-A8B9CC?style=for-the-badge&logo=c&logoColor=black)

### Languages <sub>(that I also know)</sub>
![Python](https://img.shields.io/badge/Python-FFD43B?style=for-the-badge&logo=python&logoColor=306998)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![HTML](https://img.shields.io/badge/HTML-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-1572B6?style=for-the-badge&logo=css&logoColor=white)
![Bash / Shell](https://img.shields.io/badge/Bash%20%2F%20Shell-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)

### Back-End
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![Spring Framework](https://img.shields.io/badge/Spring%20Framework-6DB33F?style=for-the-badge&logo=spring&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring%20Security-6DB33F?style=for-the-badge&logo=springsecurity&logoColor=white)
![Spring Data JPA](https://img.shields.io/badge/Spring%20Data%20JPA-6DB33F?style=for-the-badge)
![Hibernate](https://img.shields.io/badge/Hibernate-59666C?style=for-the-badge&logo=hibernate&logoColor=white)
![Bean Validation](https://img.shields.io/badge/Bean%20Validation-6DB33F?style=for-the-badge)

![Django](https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)

### Front-End
![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![Astro](https://img.shields.io/badge/Astro-BC52EE?style=for-the-badge&logo=astro&logoColor=white)

### Databases
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![H2](https://img.shields.io/badge/H2-1E4E8C?style=for-the-badge)
![Relational Modeling](https://img.shields.io/badge/Relational%20Modeling-336791?style=for-the-badge&logo=postgresql&logoColor=white)

### Testing
![JUnit 5](https://img.shields.io/badge/JUnit%205-25A162?style=for-the-badge&logo=junit5&logoColor=white)
![Mockito](https://img.shields.io/badge/Mockito-78A641?style=for-the-badge)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)
![Selenium](https://img.shields.io/badge/Selenium-43B02A?style=for-the-badge&logo=selenium&logoColor=white)

![Unit Testing](https://img.shields.io/badge/Unit%20Testing-555555?style=for-the-badge)
![Integration Testing](https://img.shields.io/badge/Integration%20Testing-555555?style=for-the-badge)
![E2E Testing](https://img.shields.io/badge/E2E%20Testing-555555?style=for-the-badge)

### Data
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge&logo=matplotlib&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-4C72B0?style=for-the-badge)
![Exploratory Analysis](https://img.shields.io/badge/Exploratory%20Analysis-555555?style=for-the-badge)


### DevOps & CI/CD
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![CI/CD](https://img.shields.io/badge/CI%2FCD-2088FF?style=for-the-badge)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)
![Deploy Hooks](https://img.shields.io/badge/Deploy%20Hooks-555555?style=for-the-badge)

### Operating Systems & Cloud
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Windows](https://img.shields.io/badge/Windows-0078D4?style=for-the-badge)
![AWS](https://img.shields.io/badge/AWS-FF9900?style=for-the-badge&logo=amazonwebservices&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=for-the-badge)
![Render](https://img.shields.io/badge/Render-46E3B7?style=for-the-badge&logo=render&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=for-the-badge&logo=cloudflare&logoColor=white)

### Protocols & Standards
![HTTP](https://img.shields.io/badge/HTTP-005571?style=for-the-badge)
![REST](https://img.shields.io/badge/REST-005571?style=for-the-badge)
![JSON](https://img.shields.io/badge/JSON-005571?style=for-the-badge)
![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)

### Tools
![git(1)](https://img.shields.io/badge/git%281%29-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)
![Swagger / OpenAPI](https://img.shields.io/badge/Swagger%20%2F%20OpenAPI-85EA2D?style=for-the-badge&logo=swagger&logoColor=black)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white)
![Jira](https://img.shields.io/badge/Jira-0052CC?style=for-the-badge&logo=jira&logoColor=white)

### Practices
![SOLID](https://img.shields.io/badge/SOLID-555555?style=for-the-badge)
![Clean Code](https://img.shields.io/badge/Clean%20Code-555555?style=for-the-badge)
![API Documentation](https://img.shields.io/badge/API%20Documentation-555555?style=for-the-badge)
![Error Handling](https://img.shields.io/badge/Error%20Handling-555555?style=for-the-badge)
![Rate Limiting](https://img.shields.io/badge/Rate%20Limiting-555555?style=for-the-badge)
