# Matheus Magalhães

**Senior Full Stack Developer**

I build APIs, distributed services, and web applications. My core stack is PHP, Laravel, and React, and I’ve also built APIs with Node.js, FastAPI, and Go.

I value clean architecture because the foundations of a system determine how well it can grow and adapt. I use domain-driven design to model business rules, clear boundaries to keep changes local, and automated tests to protect important behavior. For asynchronous systems, I pay particular attention to how jobs are monitored and what happens when they fail.

## Selected work

- **API design and integrations.** I’ve designed versioned REST APIs, implemented token-based authentication, and integrated third-party services through webhooks.
- **Microservices and background processing.** I’ve moved long-running workflows such as batch document operations and data exports into dedicated services and queue workers.
- **Full-stack web applications.** I’ve built React interfaces with Laravel and Inertia.js, including server-side rendering. I’ve also worked with Next.js and Angular, and used Vite for frontend builds.

## Featured project

### [Swoole Micro](https://github.com/matheushasm/swoole-micro)

I built a framework-agnostic PHP toolkit for running asynchronous jobs with Swoole. It keeps job handlers separate from worker execution, supports interchangeable in-memory and Redis queues, and provides a CLI to run workers and monitor their status.

```mermaid
flowchart TD
    Queue["In-memory or Redis queue"] --> Worker["Swoole worker process"]
    Worker --> Pool["Coroutines with configurable concurrency"]
    Pool --> Handler["Job handler"]
    Worker -->|Heartbeat| Monitor["Redis liveness tracking"]
```

## GitHub activity

[![GitHub activity for Matheus Magalhães](https://github-readme-stats.vercel.app/api?username=matheushasm&show_icons=true&theme=dracula&include_all_commits=true&count_private=true)](https://github.com/matheushasm)

## Contact

[Email](mailto:m.magalhaes@matheushasm.com) · [LinkedIn](https://www.linkedin.com/in/matheus-magalh%C3%A3es-a73aaa204/) · [WhatsApp](https://wa.me/353870954796)
