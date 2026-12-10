<!-- Profile page for github.com/swethshaw. Images come from assets/; each has a dark and a light version, plus a phone version where the text would get too small. -->

<p align="center">
<picture><source media="(max-width: 600px)" srcset="assets/hero-mobile.svg" /><source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg" /><img src="assets/hero-light.svg" width="100%" alt="Sweth Shaw. Software Engineer. Full-Stack Engineering, Backend Systems, Cloud and DevOps." /></picture>
</p>

### About Me

I'm a software engineer who takes applications **from first design to running infrastructure**.

I build web interfaces in React and Next.js, backend services in Node.js, NestJS and FastAPI, and mobile apps in React Native, backed by PostgreSQL and MongoDB. Then I test them, package them in Docker and automate their path to the cloud with GitHub Actions, Terraform and AWS.

Working on every layer shapes how I engineer: permissions enforced on the server, infrastructure kept in code, and releases that are routine.

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

### What I Do

<table>
<tr>
<td width="50%" valign="top"><img src="assets/icon-fullstack.svg" width="40" height="40" alt="" /><br /><b>Full-Stack Engineering</b><br />Complete applications, from React and Next.js interfaces to the services and data behind them.</td>
<td width="50%" valign="top"><img src="assets/icon-backend.svg" width="40" height="40" alt="" /><br /><b>Backend &amp; API Development</b><br />REST APIs in Node.js, Express, NestJS and FastAPI, with validated input and clear permissions.</td>
</tr>
<tr>
<td width="50%" valign="top"><img src="assets/icon-database.svg" width="40" height="40" alt="" /><br /><b>Database Engineering</b><br />PostgreSQL and MongoDB data models that change safely through Prisma and Alembic migrations.</td>
<td width="50%" valign="top"><img src="assets/icon-mobile.svg" width="40" height="40" alt="" /><br /><b>Mobile Development</b><br />React Native and Expo apps that use location, secure storage and scheduled notifications.</td>
</tr>
<tr>
<td width="50%" valign="top"><img src="assets/icon-cloud.svg" width="40" height="40" alt="" /><br /><b>Cloud &amp; DevOps</b><br />Docker images delivered to AWS through GitHub Actions, and Kubernetes autoscaling with monitoring.</td>
<td width="50%" valign="top"><img src="assets/icon-infrastructure.svg" width="40" height="40" alt="" /><br /><b>Infrastructure Automation</b><br />Servers defined in Terraform and configured by Ansible, so an environment can be rebuilt from code.</td>
</tr>
<tr>
<td width="50%" valign="top"><img src="assets/icon-security.svg" width="40" height="40" alt="" /><br /><b>Application Security</b><br />Server-side access checks, rate limits, hashed passwords and automated secret scanning.</td>
<td width="50%" valign="top"><img src="assets/icon-testing.svg" width="40" height="40" alt="" /><br /><b>Software Testing</b><br />API and regression tests with Jest, pytest and Vitest, so a fixed bug stays fixed.</td>
</tr>
</table>

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

### Technical Arsenal

<p align="center">
<picture><source media="(prefers-color-scheme: dark)" srcset="assets/stack-languages-dark.svg" /><img src="assets/stack-languages-light.svg" width="400" alt="Languages: TypeScript, JavaScript, Python, SQL" /></picture>
<picture><source media="(prefers-color-scheme: dark)" srcset="assets/stack-frontend-dark.svg" /><img src="assets/stack-frontend-light.svg" width="400" alt="Frontend: React, Next.js, Tailwind CSS, HTML and CSS" /></picture>
<picture><source media="(prefers-color-scheme: dark)" srcset="assets/stack-backend-dark.svg" /><img src="assets/stack-backend-light.svg" width="400" alt="Backend: Node.js, Express, NestJS, FastAPI" /></picture>
<picture><source media="(prefers-color-scheme: dark)" srcset="assets/stack-data-dark.svg" /><img src="assets/stack-data-light.svg" width="400" alt="Databases: PostgreSQL, MongoDB, Prisma, Alembic" /></picture>
<picture><source media="(prefers-color-scheme: dark)" srcset="assets/stack-cloud-dark.svg" /><img src="assets/stack-cloud-light.svg" width="400" alt="Cloud and containers: AWS, Docker, Kubernetes, Linux" /></picture>
<picture><source media="(prefers-color-scheme: dark)" srcset="assets/stack-automation-dark.svg" /><img src="assets/stack-automation-light.svg" width="400" alt="Automation and delivery: Terraform, Ansible, GitHub Actions, Nginx" /></picture>
<picture><source media="(prefers-color-scheme: dark)" srcset="assets/stack-mobile-dark.svg" /><img src="assets/stack-mobile-light.svg" width="400" alt="Mobile: React Native, Expo, Redux" /></picture>
<picture><source media="(prefers-color-scheme: dark)" srcset="assets/stack-quality-dark.svg" /><img src="assets/stack-quality-light.svg" width="400" alt="Testing and monitoring: Jest, pytest, Prometheus, Grafana" /></picture>
</p>

<p align="center"><b>Also:</b> AWS EC2 and ECR · Docker Compose · PM2 · Vercel · Helm · Socket.io · Zustand · Vite</p>

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

### Engineering Architecture

<p align="center">
<picture><source media="(max-width: 600px)" srcset="assets/architecture-mobile.svg" /><source media="(prefers-color-scheme: dark)" srcset="assets/architecture-dark.svg" /><img src="assets/architecture-light.svg" width="100%" alt="Client applications lead to the API layer, business logic, database, containerization, CI/CD and cloud infrastructure, in that order." /></picture>
</p>

<p align="center"><sub>My general approach to a full-stack application, not the architecture of a specific production system.</sub></p>

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

### Engineering Practices

| Practice | How I apply it |
| :-- | :-- |
| **Modular architecture** | Routes, business rules and data access live in separate modules |
| **Secure authentication** | Token sign-in, hashed passwords and permission checks on the server |
| **REST API design** | Validated input, consistent routes and meaningful status codes |
| **Database management** | Schema changes go through versioned migrations |
| **Automated testing** | Security fixes come with tests that fail if the fix is removed |
| **Containerized applications** | Multi-stage Docker images with health checks |
| **Infrastructure as code** | Terraform and Ansible, checked in CI before anything is applied |
| **Continuous integration and delivery** | GitHub Actions builds, tests and scans each change for leaked secrets |

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

### Selected Projects

<table>
<tr>
<td width="50%" valign="top"><b><a href="https://github.com/swethshaw/terraform">AWS Infrastructure as Code</a></b><br />Provisions an app server and a monitoring server on AWS, then configures both with Ansible. SSH is limited to approved addresses and disks are encrypted.<br /><br /><code>Terraform</code> <code>Ansible</code> <code>AWS&nbsp;EC2</code> <code>Docker</code> <code>Nagios</code></td>
<td width="50%" valign="top"><b><a href="https://github.com/swethshaw/micromouse-maze">Micromouse Maze Solver</a></b><br />Draw a maze, then watch a simulated mouse find its way to the goal, step by step, using the flood-fill algorithm.<br /><br /><code>Python</code> <code>Tkinter</code> <code>Pathfinding</code></td>
</tr>
</table>

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

### GitHub Analytics

<p align="center">
<picture><source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=swethshaw&amp;theme=tokyonight&amp;exclude=HTML" /><img src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=swethshaw&amp;theme=github&amp;exclude=HTML" width="340" alt="Languages by commit: mostly TypeScript and JavaScript, then Python" /></picture>
<picture><source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=swethshaw&amp;theme=tokyonight&amp;exclude=HTML" /><img src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=swethshaw&amp;theme=github&amp;exclude=HTML" width="340" alt="Languages by repository: mostly JavaScript, then Python and TypeScript" /></picture>
</p>

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

### Current Focus

<p align="center">
<code>Full-stack&nbsp;software&nbsp;engineering</code> <code>Backend&nbsp;architecture</code> <code>System&nbsp;design</code> <code>Cloud&nbsp;infrastructure</code> <code>DevOps&nbsp;automation</code> <code>Secure&nbsp;software&nbsp;development</code>
</p>

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

### Connect With Me

<p align="center">
<a href="https://github.com/swethshaw"><img src="assets/button-github.svg" width="176" height="48" alt="GitHub" /></a>
<a href="https://www.linkedin.com/in/swethshaw/"><img src="assets/button-linkedin.svg" width="176" height="48" alt="LinkedIn" /></a>
<a href="https://swethshaw.github.io/Portfolio/"><img src="assets/button-portfolio.svg" width="176" height="48" alt="Portfolio" /></a>
</p>

<p align="center">
<picture><source media="(max-width: 600px)" srcset="assets/footer-mobile.svg" /><source media="(prefers-color-scheme: dark)" srcset="assets/footer-dark.svg" /><img src="assets/footer-light.svg" width="100%" alt="Design thoughtfully. Engineer reliably. Deploy confidently." /></picture>
</p>
