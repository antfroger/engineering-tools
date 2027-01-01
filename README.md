# Awesome Software Engineering Tools

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of very useful tools, platforms and resources to build high quality web applications.

----

## Api

* [Postman](https://www.getpostman.com/) - A powerful GUI platform to make your API development faster & easier, from building API requests through testing, documentation and sharing.
* [Bruno](https://www.usebruno.com/) - An open source API client that stores requests as plain text files you version in Git, with no mandatory cloud sync.
* [Hoppscotch](https://hoppscotch.io/) - A lightweight open source web-based API client for REST, GraphQL and WebSocket, self-hostable.
* [Swagger / OpenAPI](https://swagger.io/) - The specification and tooling set for designing, documenting and mocking REST APIs.
* [Stoplight Studio](https://stoplight.io/) - An API-first design studio for OpenAPI and JSON Schema, with visual editing and review.

## Code versioning

* [Git](https://git-scm.com/) - Git is a free and open source distributed version control system designed to handle everything from small to very large projects with speed and efficiency.
* [GitHub](https://github.com/) - GitHub fosters a fast, flexible, and collaborative development process that lets you work on your own or with others.
* [GitLab](https://about.gitlab.com/) - GitLab unifies issues, code review, CI and CD into a single UI.
* [Bitbucket](https://bitbucket.org/) - Distributed version control system that makes it easy for you to collaborate with your team.
* [Jujutsu (jj)](https://github.com/jj-vcs/jj) - A Git-compatible version control system with a simpler model for stacked branches, still experimental for production use.
* [GitButler](https://gitbutler.com/) - A Git client built around stacked branches and parallel work in the same workspace.
* [pre-commit](https://pre-commit.com/) - A framework for managing shared Git hooks, running linters and checks before every commit.
* [lefthook](https://github.com/evilmartians/lefthook) - A fast, dependency-free Git hooks manager written in Go, with parallel execution.

## Continuous Integration (CI)

* [GitHub Actions](https://github.com/features/actions) - The most adopted CI/CD platform, built into GitHub, with a large marketplace of reusable actions.
* [GitLab CI/CD](https://about.gitlab.com/stages-devops-lifecycle/continuous-integration/) - The second most adopted option, with pipelines versioned next to the code and built-in DevSecOps scanning.
* [Jenkins](https://jenkins.io/) - The leading open source automation server, Jenkins provides hundreds of plugins to support building, deploying and automating any project.
* [Circle CI](https://circleci.com/) - The modern continuous integration and delivery platform that software teams love to use.
* [Buildkite](https://buildkite.com/) - A hybrid CI platform that orchestrates your own runners, for teams that need control over cost and infrastructure.
* [Act](https://github.com/nektos/act) - Runs GitHub Actions workflows locally before you push them.
* [SonarCloud](https://www.sonarsource.com/products/sonarcloud/) - Hosted automated code quality and security analysis for coverage, bugs, duplication and vulnerabilities.
* [SonarQube](https://www.sonarsource.com/products/sonarqube/) - The self-hosted version of the same code quality and security analysis.

## Deployment tools

* [Argo CD](https://argo-cd.readthedocs.io/) - GitOps continuous delivery for Kubernetes, with the cluster state reconciled from a Git repository.
* [Vercel](https://vercel.com/) - Front-end and JAMstack hosting with a preview URL for every branch.
* [Netlify](https://www.netlify.com/) - Front-end hosting with branch previews, forms and serverless functions.
* [Fly.io](https://fly.io/) - Run applications close to users with lightweight Firecracker VMs and managed Postgres.
* [Railway](https://railway.app/) - Application and database hosting without managing the underlying infrastructure.
* [Render](https://render.com/) - Deploy web services, static sites and databases from a Git repository.
* [Vagrant](https://www.vagrantup.com/) - Create and configure lightweight, reproducible, and portable development environments, still useful for local VMs.
* [Dev Containers](https://containers.dev/) - Containerized development environments, now the common standard for web projects.

## Email

* [Resend](https://resend.com/) - A modern transactional email API, widely adopted in recent stacks.
* [Postmark](https://postmarkapp.com/) - Transactional email with a strong reputation for deliverability.
* [Amazon SES](https://aws.amazon.com/ses/) - High-volume sending options, depending on the cloud ecosystem you already use.
* [SendGrid](https://sendgrid.com/) - High-volume sending options, depending on the cloud ecosystem you already use.
* [Litmus](https://litmus.com/email-testing) - See screenshots of your emails across 70+ apps and devices to ensure compatibility in all environments.
* [Mail tester](https://www.mail-tester.com/) - Test the Spammyness of your Emails.
* [Mosaico](https://mosaico.io/) - Open source email template builder.
* [Mailpit](https://mailpit.axllent.org/) - A local inbox for catching and inspecting emails during development.

## Infrastructure

* [Terraform](https://developer.hashicorp.com/terraform) - Declarative infrastructure as code from HashiCorp.
* [OpenTofu](https://opentofu.org/) - The open source fork of Terraform, maintained by the Linux Foundation.
* [Ansible](https://www.ansible.com/) - Automation for everyone.
* [Docker](https://www.docker.com/) - Docker is the world's leading software containerization platform.
* [Kubernetes](https://kubernetes.io/) - Automated container deployment, scaling, and management.
* [Podman](https://podman.io/) - A daemonless, rootless container engine, drop-in compatible with Docker for most workflows.
* [Pulumi](https://www.pulumi.com/) - Infrastructure as code in TypeScript, Python or Go, for teams that prefer general-purpose languages.
* [Spacelift](https://spacelift.io/) - Flexible management platform for Infrastructure as Code.

## Message queueing service

* [RabbitMQ](https://www.rabbitmq.com/) - The most widely deployed open source message broker.
* [Apache Kafka](https://kafka.apache.org/) - Event streaming at high throughput, with durable logs and consumer groups.
* [Redpanda](https://redpanda.com/) - A Kafka-compatible streaming platform that avoids ZooKeeper and JVM overhead.
* [Amazon SQS (Simple Queue System)](https://aws.amazon.com/sqs/) - Fully managed message queues for microservices, distributed systems, and serverless applications.
* [NATS](https://nats.io/) - A lightweight, low-latency messaging system for cloud-native applications.
* [Redis Streams](https://redis.io/) - An append-only log in Redis, a simple option when Redis is already in the stack.
* [BullMQ](https://bullmq.io/) - A Redis-based job queue with delayed jobs, retries and repeatable tasks for Node applications.

## Monitoring

* [OpenTelemetry](https://opentelemetry.io/) - The vendor-neutral instrumentation standard; adopt it first, it keeps observability independent from any vendor.
* [Prometheus](https://prometheus.io/) - From metrics to insight. Power your metrics and alerting.
* [Grafana](https://grafana.com/) - The leading tool for querying and visualizing time series and metrics.
* [Loki](https://grafana.com/oss/loki) - Logs aggregation from Grafana Labs, indexed by labels rather than full text.
* [Tempo](https://grafana.com/oss/tempo) - Trace storage from Grafana Labs, compatible with OpenTelemetry and Jaeger formats.
* [Datadog](https://www.datadoghq.com/) - Cloud-Scale Monitoring. Monitoring that tracks your dynamic infrastructure and applications.
* [Sentry](https://sentry.io/) - Error and performance tracking for front-end and back-end applications.
* [SigNoz](https://signoz.io/) - A full observability backend built on OpenTelemetry, self-hostable.
* [Better Stack](https://betterstack.com/) - Uptime monitoring, status pages and log management in one SaaS.
* [Uptime Kuma](https://uptime.kuma.pet/) - A simple self-hosted uptime checker with status pages.
* [Kibana](https://www.elastic.co/kibana) - Kibana lets you visualize your Elasticsearch data and navigate the Elastic Stack, so you can do anything from learning why you're getting paged at 2:00 a.m. to understanding the impact rain might have on your quarterly numbers.
* [NetData](https://www.netdata.cloud/) - Unparalleled insights, in real-time, of everything happening on your Linux systems and applications.
* [New Relic](https://newrelic.com/) - Performance monitoring for today's digital business.
* [Supervisor](http://supervisord.org/) - Supervisor is a client/server system that allows its users to control a number of processes on UNIX-like operating systems.
* [Tideways](https://tideways.com/) - Your mission control center for PHP application performance.
* [Middleware](https://middleware.io/) - A full-stack cloud observability platform designed to empower developers and organizations to monitor, optimize, and streamline their applications and infrastructure in real-time.

## Project Management

* [Linear](https://linear.app/) - A fast, opinionated issue tracker and product planning tool, now the default for modern product and engineering teams.
* [Jira](https://www.atlassian.com/software/jira) - The #1 software development tool used by agile teams.
* [GitHub Issues](https://github.com/features/issues) - Issue tracking that lives next to the code, enough for many engineering teams.
* [GitHub Projects](https://github.com/features/project-management) - Kanban boards and roadmaps built on top of issues and pull requests.
* [Notion](https://www.notion.com/) - Documentation and light project tracking in a single collaborative workspace.
* [Trello](https://trello.com/) - Trello lets you work more collaboratively and get more done.
* [Plane](https://plane.so/) - An open source issue tracker and project management tool, self-hostable.
* [OpenProject](https://www.openproject.org/) - A full open source project management suite with Gantt charts and time tracking.

## Project Preparation

### Feedback

* [Pastel](https://usepastel.com/) - Build better websites with live sticky-note feedback.
* [Figma](https://www.figma.com/) - Collaborative design reviews on the same file as the mockups.
* [Mural](https://www.mural.co/) - A digital whiteboard for visual collaboration, workshops and design thinking sessions.
* [FigJam](https://www.figma.com/figjam/) - A shared whiteboard for workshops, journeys and reviews, built into the Figma ecosystem.
* [Miro](https://miro.com/) - A shared whiteboard for workshops, journeys and reviews.

### Mockups

* [Penpot](https://penpot.app/) - An open source, self-hostable design and prototyping tool.
* [Balsamiq](https://balsamiq.com/) - Rapid, effective and fun wireframing software.
* [Mockuuups Studio](https://mockuuups.studio/) - Drag-and-drop tool for creating beautiful app previews and marketing materials.
* [Octopus.do](https://octopus.do/) - Build and share sitemaps and information architecture before wireframing.

### Specifications

* [Confluence](https://www.atlassian.com/software/confluence) - Product specifications and documentation, tightly integrated with Jira.
* [Stoplight Studio](https://stoplight.io/) - API specifications written and reviewed directly as OpenAPI documents.
* [Mermaid](https://mermaid.js.org/) - Diagrams written as text and versioned with the code.
* [Excalidraw](https://excalidraw.com/) - A virtual hand-drawn style whiteboard for quick architecture sketches and diagrams, open source and embeddable.

## Security

* [Dependabot](https://github.com/dependabot) - Automated dependency update pull requests, built into GitHub.
* [Renovate](https://docs.renovatebot.com/) - Automated dependency update pull requests for GitHub, GitLab, Bitbucket and more.
* [GitHub Advanced Security / CodeQL](https://github.com/features/security) - Code and dependency analysis built into GitHub.
* [Snyk](https://snyk.io/) - Application and dependency scanning with assisted remediation.
* [Semgrep](https://semgrep.dev/) - Fast static analysis with custom rules you can write for your own codebase.
* [Trivy](https://trivy.dev/) - Image and filesystem vulnerability scanning.
* [Grype](https://github.com/anchore/grype) - A vulnerability scanner for container images and filesystems.
* [OWASP ZAP](https://www.zaproxy.org/) - Dynamic application security testing for web applications.
* [Pixee](https://pixee.ai) - Pixeebot finds security and code quality issues in your code and creates merge-ready pull requests with recommended fixes.
* [Molosk](https://molosk.com) - Proprietary/freemium dependency security platform with a free account: dependency reputation score (0-100), 3D dependency map, local scanner (84 rules, code stays local), GitHub PR check, and MCP integration. Actively maintained..

## Testing

### Browser testing

* [Playwright](https://playwright.dev/) - The default for new projects: Chromium, Firefox and WebKit, native parallelism, trace viewer, and screenshot comparison built in.
* [Cypress](https://www.cypress.io/) - Fast, easy and reliable testing for anything that runs in a browser, still excellent for interactive debugging and front-end component tests.
* [Selenium](https://www.selenium.dev/) - Selenium is a suite of tools to automate web browsers across many platforms.
* [BrowserStack](https://www.browserstack.com/) - Live, Web-Based Browser Testing.
* [Sauce Labs](https://saucelabs.com/) - Cloud testing on real browsers and devices, an alternative to BrowserStack.

### Functional testing

* [Vitest](https://vitest.dev/) - Unit testing for recent Vite / JS-TS projects, with a Jest-compatible API.
* [Jest](https://jestjs.io/) - Still widely used, especially on existing JavaScript codebases.
* [pytest](https://pytest.org/) - The standard unit testing framework for Python, with fixtures and a rich plugin ecosystem.
* [JUnit 5](https://junit.org/junit5/) - The standard unit testing framework for Java and the JVM.
* [Testcontainers](https://testcontainers.com/) - Integration tests against real databases and services in throwaway containers.
* [k6](https://k6.io/) - Load testing with scripted scenarios that run in CI.
* [Artillery](https://www.artillery.io/) - Load and performance testing with scripted scenarios that run in CI.

### Visual testing

* [Chromatic](https://www.chromatic.com/) - Visual regression and review for Storybook components.
* [Applitools](https://applitools.com/) - AI-based visual comparison across browsers and devices.
* [Storybook](https://storybook.js.org/) - Component development and testing in isolation.

### Responsive testing

* [Sizzy](http://sizzy.co/) - A tool for developing responsive websites crazy-fast. A bunch of devices display your website at the same time, allowing you to visualize how it works on them.
* [Responsively App](https://responsively.app/) - A free open source alternative for previewing a site on several viewports at once.

### Other

* [Ngrok](https://ngrok.com/) - Secure introspected tunnels to localhost.
* [Cloudflare Tunnel](https://www.cloudflare.com/products/tunnel/) - A free, long-lived alternative for exposing a local service.
* [mkcert](https://github.com/FiloSottile/mkcert) - Locally trusted TLS certificates for development.
* [MSW (Mock Service Worker)](https://mswjs.io/) - API mocking in tests and in the browser during development.

----

# Contributing

Contributions are welcome! Please state whether each tool is open source or proprietary, and its maintenance status.

# License

Licensed under a [Creative Commons Attribution-ShareAlike 4.0 International License](http://creativecommons.org/licenses/by-sa/4.0/).
