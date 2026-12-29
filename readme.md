# Awesome Services 4 Iranian Developers [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of services and tools for Iranian developers.

Availability notes distinguish hosted signup, payment, and self-hosting. If an entry has no availability note, don't assume users in Iran can sign up or pay.

## Contents (A to Z)

- [AI Tools](#ai-tools)
  - [AI Clients](#ai-clients)
    - [Desktop Apps](#desktop-apps)
    - [Web Apps](#web-apps)
  - [AI Coding Harnesses](#ai-coding-harnesses)
  - [AI Providers](#ai-providers)
  - [Local Model Runtimes](#local-model-runtimes)
- [Chat and Support](#chat-and-support)
- [Cloud PaaS, IaaS](#cloud-paas-iaas)
- [Content Delivery Networks (CDNs)](#content-delivery-networks-cdns)
- [Customer Relationship Management (CRM)](#customer-relationship-management-crm)
- [Dashboards](#dashboards)
- [Development Tools](#development-tools)
  - [Backend Platforms](#backend-platforms)
  - [IDE Plugins and Extensions](#ide-plugins-and-extensions)
    - [LLM Plugins](#llm-plugins)
- [Form Builders](#form-builders)
- [Freelancing Sites](#freelancing-sites)
- [Landing Pages](#landing-pages)
- [Monitoring Tools](#monitoring-tools)
- [Outgoing Email Services](#outgoing-email-services)
- [Payment Gateways](#payment-gateways)
- [Productivity & Organization](#productivity--organization)
  - [Boards](#boards)
  - [Documents and Office Suites](#documents-and-office-suites)
- [SMS and Messaging](#sms-and-messaging)
- [Storage Services](#storage-services)
- [Tools for Small businesses and startups](#tools-for-small-businesses-and-startups)
- [Web Hosting](#web-hosting)
- [WordPress Themes and Plugins](#wordpress-themes-and-plugins)

## AI Tools

Cloud model signup and billing depend on the provider. A locally installed app can still require a hosted model account or API key.

### AI Clients

#### Desktop Apps

- [Jan](https://jan.ai/) - Desktop chat client that runs [local models offline without an API key](https://docs.jan.ai/desktop/quickstart#local-or-cloud) and can also connect to cloud providers.
- [Nod](https://github.com/n8n-io/nod) - Desktop personal agent from n8n for everyday web and app tasks, with approval prompts before it acts on your behalf. **Research preview.** Runs on your machine and requires a supported AI account or API key.

#### Web Apps

- [LibreChat](https://www.librechat.ai/docs) - [Self-hosted](https://www.librechat.ai/docs/quick_start) web chat client that supports multiple model providers and local endpoints such as Ollama.
- [Open WebUI](https://docs.openwebui.com/) - Self-hosted web chat client that connects to local Ollama models and OpenAI-compatible APIs. Its [license](https://github.com/open-webui/open-webui/blob/main/LICENSE) restricts changes to branding in some deployments.

### AI Coding Harnesses

- [Aider](https://aider.chat/) - Terminal-based AI pair programmer that edits code in Git repositories and supports [local models through Ollama](https://aider.chat/docs/llms/ollama.html).
- [Cline](https://github.com/cline/cline) - Coding agent for VS Code and the terminal that supports cloud models and local runtimes such as Ollama and LM Studio.
- [OpenCode](https://opencode.ai/docs/) - Coding agent with terminal, desktop, and web interfaces that supports cloud providers and [local models through Ollama](https://opencode.ai/docs/providers/#ollama).

### AI Providers

- [9RouterX](https://github.com/yanstd888/9routerx) - Self-hosted LLM gateway in one Go binary (MIT) that routes Claude Code, Codex, Cursor, and Cline across 416 provider entries with 248 cataloged free models, auto-failover, and per-key budgets. Availability: self-hosting only, no hosted signup or payment to the gateway itself; upstream providers keep their own access rules.
- [ArvanCloud](https://www.arvancloud.ir/fa/products/aiaas) - Hosted AI service with [model APIs](https://www.arvancloud.ir/fa/products/aiaas/api) for OpenAI and Gemini. See the [AI service pricing page](https://www.arvancloud.ir/fa/pricing/aiaas).
- [AvalAI](https://docs.avalai.ir/) - Multi-provider model gateway with an OpenAI-compatible API and a browser-based chat app. See the [API billing guide](https://docs.avalai.ir/fa/product-guides/developer/billing) for credit and invoicing details.
- [GapGPT](https://gapgpt.app/) - Persian-language chat, image generation, and voice with a separate [developer API portal](https://gapgpt.app/login?api=true). The provider documents mobile-number signup and [chat subscriptions priced in tomans](https://gapgpt.app/pricing).
- [Liara AI API](https://liara.ir/products/ai/) - Hosted API for models including GPT, Claude, Gemini, and DeepSeek. Liara publishes pricing in tomans.

### Local Model Runtimes

- [llama.cpp](https://github.com/ggml-org/llama.cpp) - C/C++ inference engine for running GGUF models on CPUs and GPUs, with a command-line interface and an OpenAI-compatible API server.
- [Ollama](https://ollama.com/) - Runs language models on your machine and exposes a local API for editors and chat clients. Local models don't require a hosted model account.
- [Strata](https://github.com/Niko1221/Strata) - Local inference engine with desktop and terminal apps and OpenAI- and Anthropic-compatible APIs. No account required.
- [vLLM](https://docs.vllm.ai/en/stable/) - High-throughput inference engine for self-hosting language and multimodal models, with continuous batching and an OpenAI-compatible API server.

## Chat and Support

- [FreshDesk](https://freshdesk.com/) - Intuitive, feature-rich, affordable customer support software
- [RayChat](https://raychat.io/) - What better way to offer them help than through a quick chat on your website? It’s way faster than email and more efficient than phone. Don’t make your customers wait.

## Cloud PaaS, IaaS

- [Abrfa](https://abrfa.com/) - Reselling Digital Ocean droplets in Iran.
- [ArvanCloud](https://www.arvancloud.com/en) - Get a Cloud Server in 30 Seconds
- [Fandogh PaaS](https://fandogh.cloud/) - PaaS based on containers with two free running containers.
- [Hamravesh](https://hamravesh.com/) - Iranian cloud provider offering [Darkube](https://hamravesh.com/darkube), a Kubernetes-based PaaS for containerized apps, as well as [managed databases](https://hamravesh.com/managed-database), [dedicated managed Kubernetes](https://hamravesh.com/managed-kubernetes), and a [container registry](https://docs.hamravesh.com/container-registry/introduction/). See [pricing](https://hamravesh.com/pricing).
- [Kubit](https://kubit.ir/) - Providing managed Kubernetes platform (KaaS) with an exhaustive toolset, we solve any DevOps needs at scale and take on your zero to one hundred software infrastructure to focus solely on developing your service.
- [Liara](https://liara.ir) - Cloud platform for applications with Pay As You Go payment policy.
- [MahtaOnline](https://www.mahtaonline.ir/) - VPS in France, US, Germany, and Netherlands.
- [SainaCloud](http://www.sainacloud.ir/) - Iran/France Open-Stack based machines.
- [XaaS](https://xaas.ir/) - XaaS service with Pay As You Go payment policy.

## Content Delivery Networks (CDNs)
- [ArvanCloud](https://www.arvancloud.com/en) - Content Delivery Network Solutions, CDN, DDoS Protection, Video Platform.
- [CDN.js](https://cdnjs.com/) - The best FOSS CDN for web related libraries to speed up your websites!
- [Cloudflare](https://cloudflare.com/) - Cloudflare speeds up and protects millions of websites, APIs, SaaS services, and other properties connected to the Internet. Our Anycast technology enables our benefits to scale with every server we add to our growing footprint of data centers.

## Customer Relationship Management (CRM)

- [ParsVtiger](https://parsvt.com/) - The Farsi version of Vtiger CRM
- [Vtiger](https://www.vtiger.com/) - Get the full picture with a unified CRM that breaks silos between Marketing, Sales & Support teams and offers a comprehensive view of your customer.

## Dashboards

- [Apache Superset](https://superset.apache.org/) - A modern data exploration and visualization platform (also known as a BI dashboard).
- [Appsmith](https://www.appsmith.com/) - Self-hostable low-code builder for internal tools and admin panels that connect to databases and APIs.
- [LumexBI](https://lumexbi.ir/) - Business-intelligence dashboards for sales, inventory, finance, cheques and customers built on Sepidar ERP data, with a Persian question assistant (LUME) in the Professional and Enterprise licences.
- [Metabase](https://www.metabase.com/) - Business intelligence tool for querying databases with SQL or a visual editor and building dashboards. [Self-host with Docker or a JAR](https://www.metabase.com/docs/latest/installation-and-operation/installing-metabase#self-hosting-metabase).
- [Portainer](https://portainer.io/) - Portainer a powerful, open-source management toolset that allows you to easily build, manage and maintain Docker environments
- [ThingsBoard](https://thingsboard.io/) - ThingsBoard IoT Platform; Device management, data collection, processing and visualization for your IoT solution.
- [Umami](https://umami.is/) - Self-hostable website analytics with traffic reports, event tracking, and funnels.
- [Webmin](http://www.webmin.com/) - Webmin is a web-based interface for system administration for Unix. Using any modern web browser, you can setup user accounts, Apache, DNS, file sharing and much more.

## Development Tools
#### Backend Platforms
- [Appwrite](https://appwrite.io/) - [Self-hostable](https://appwrite.io/docs/advanced/self-hosting) backend platform with authentication, databases, file storage, and server-side functions.

#### Code Review
- [Gerrit](https://www.gerritcodereview.com/) - Open source git code review tool originating out of Google.
- [SonarQube](https://www.sonarqube.org/) - Your teammate for Code Quality and Security, SonarQube empowers all developers to write cleaner and safer code. 

#### IDE Plugins and Extensions

##### Code Completion
- [Tabnine](https://www.tabnine.com/) - AI coding assistant.

##### Grammar and spell Checkers
- [Code Spell Checker](https://marketplace.visualstudio.com/items?itemName=streetsidesoftware.code-spell-checker) - A VSCode basic spell checker that works well with camelCase code.
- [Grazie](https://plugins.jetbrains.com/plugin/12175-grazie) - Provides intelligent spelling and grammar checks for text that you write in the JetBrains IDEs.
- [LanguageTool](https://languagetool.org/) - LanguageTool checks your writing in more than 20 languages with more than 25 [plugins](http://wiki.languagetool.org/software-that-supports-languagetool-as-a-plug-in-or-add-on) for different environments.

##### LLM Plugins

- [Continue](https://docs.continue.dev/ide-extensions/install) - VS Code and JetBrains extensions for chat, autocomplete, and inline edits, with support for hosted models and [local models through Ollama](https://docs.continue.dev/customize/model-providers/top-level/ollama).
- [JetBrains AI Assistant](https://www.jetbrains.com/help/ai-assistant/use-custom-models.html) - Coding assistant for JetBrains IDEs that supports OpenAI-compatible endpoints and local models through Ollama or LM Studio.
- [twinny](https://github.com/twinnydotdev/twinny) - Open-source VS Code extension for chat, code completion, and inline edits using local or hosted models.

## Form Builders
- [DigiForm](https://digiform.ir/) - Easily build standard forms and share to others.
- [Formlander](https://formlander.com/) - Open-source, [self-hosted](https://formlander.com/docs/deployment/) backend for HTML forms on static sites. Stores submissions in SQLite and supports email forwarding, webhooks, and CSV export.
- [Porsline](https://porsline.ir/) - Speed up your business using conversational forms and powerful analysis.

## Freelancing Sites

- [Parscoders](https://parscoders.com/) - For your project, hire a telework and freelance workforce.
- [Ponisha](https://ponisha.ir/) - Find experts in Ponisha and start working with them with secure Ponisha payment.

## Landing Pages
- [Landik](https://landik.ir/) - In Landik clicks become customers.
- [Landin](https://landin.ir/) - Designing landing pages like professionals. Easy, no-code, and no waste of time.

## Monitoring Tools
- [Hamravesh Monitoring](https://docs.hamravesh.com/monitoring/introduction/) - Monitoring and log collection for cloud workloads. Hamravesh also offers [managed Sentry](https://hamravesh.com/sentry) for application error tracking.
- [LumexNet](https://lumexnet.ir/) - Self-hosted monitoring for MikroTik, Cisco, Ubiquiti, UniFi and SNMP devices, with daily configuration backup and config audit for all but SNMP devices, running on Windows or Docker so device data and passwords stay on your own machine.
- [OpenObserve](https://openobserve.ai/) - Self-hostable observability platform for collecting and querying logs, metrics, and traces.
- [Sentry](https://sentry.io/) - Sentry’s real-time error tracking gives you insight into production deployments and information to reproduce and fix crashes.
- [Uptime Kuma](https://github.com/louislam/uptime-kuma) - Self-hosted uptime monitoring with alerts and status pages.

## Outgoing Email Services

- [MailChi](https://mailchi.in/) - Iranian marketing email; Drag&Drop items and create your emails.
- [MailChimp](https://mailchimp.com/) - World’s leading email marketing platform, sending over a billion emails every day.

## Payment Gateways

- [Bahamta Web Pay](https://webpay.bahamta.com/) - Secure and easy to use payment gateway.
- [IMBA Wallet](https://imbawallet.com/) - Crypto-funded (USDT TRC-20/TON/BTC) virtual Visa/Mastercard cards, 150+ country travel eSIMs, ~20,000 digital gift cards, and an open-source Ed25519 API & MCP server (`https://api-docs.imbawallet.com/agent`) for global SaaS and developer payments.
- [NextPay](https://www.nextpay.com/) - Personal Pay Page, Pay Form Builder, Various Plugins, Professional Programming, Professional Support, Smart Switch
- [pay](https://www.pay.ir/) - Payment gateway, Wallet, Payment with USSD, Invoice and Payment Form
- [ZarinPal](https://www.zarinpal.com/) - Zarinpal is the first pioneer payer in Iran, with the new style and standard of online payment, the most suitable electronic payment service for all businesses online and offline.


## Productivity & Organization

#### Boards
- [Mizito](https://mizito.ir/) - Persian-language project management tool with Scrum and Kanban boards, task tracking, Gantt charts, and project calendars.
- [Taskulu](https://taskulu.com/fa/) - Iranian alternative for Trello.
- [Trello](https://trello.com/) - Trello’s boards, lists, and cards enable you to organize and prioritize your projects in a fun, flexible and rewarding way.

#### Documents and Office Suites

- [Craft](https://www.craft.do/) - Workspace for notes, documents, and tasks with sharing and collaboration features.
- [DocuSeal](https://www.docuseal.com/) - Self-hostable electronic signature platform for preparing PDFs and sending signature requests.
- [Memento](https://memento-note.com/) - Note-taking app with a Persian right-to-left interface, search by meaning, flashcards, and web publishing. A source-available **[self-hosted](https://github.com/serameza/memento/blob/main/README.fa.md)** edition runs with Docker and has installation steps in Persian.
- [WPS Office](https://www.wps.com/) - Office suite for documents, spreadsheets, presentations, and PDFs, with [desktop and mobile downloads](https://www.wps.com/download/).

#### Meeting Platform
- [Alocom](https://alocom.co/) - Virtual meetings and events system.
- [Gharar](https://gharar.ir/) - Iranian customized version of Jitsi. 
- [Jitsi](https://meet.jit.si/) - Jitsi is a collection of free and open-source multiplatform voice, video conferencing and instant messaging applications for the web platform, Windows, Linux, macOS, iOS and Android. 

#### Meeting Scheduler
- [ZEEG](https://zeeg.me/) - Schedule meetings and meetups without any hassle! Zeeg connects with your calendars and shows your availability to your audience based on your preferences, consolidated on one page. No more last minute and conflicting meetings.

#### Project and Source Code Management
- [Azure DevOps Server](https://azure.microsoft.com/en-gb/services/devops/server/) - Azure DevOps Server is a Microsoft product that provides version control, reporting, requirements management, project management, automated builds, lab management, testing and release management capabilities. It covers the entire application lifecycle, and enables DevOps capabilities.
- [Forgejo](https://forgejo.org/) - Self-hosted Git forge with pull requests, issue tracking, and Actions-based CI.
- [GitHub](https://github.com/) - Git repository hosting, code review, and CI/CD. **GitHub.com signup from Iran supported** under [GitHub's trade-controls policy](https://docs.github.com/en/site-policy/other-site-policies/github-and-trade-controls#githubcom); third-party processors may block payments from Iran. GitHub Copilot and GitHub Enterprise Server have separate restrictions.
- [GitLab](https://about.gitlab.com/) - Git repository hosting, issue tracking, and CI/CD. **[Self-hosted](https://docs.gitlab.com/install/)** option available.
- [HamGit](https://hamgit.ir/) - Hamravesh’s managed GitLab service for private repositories and CI/CD, with [dedicated GitLab runners](https://hamravesh.com/gitlab-runner) available separately.

#### Team Chatting
- [Balonet](https://balonet.net/) - Communicate with your team and organization.
- [Element (formerly Riot.im)](https://github.com/element-hq/element-web) - Matrix chat client for web and desktop. **[Self-hosted](https://github.com/element-hq/element-web/blob/develop/docs/install.md)** web client available; account signup depends on the Matrix server you choose.
- [Rocket.Chat](https://rocket.chat/) - Team messaging and collaboration platform. **[Self-hosted](https://docs.rocket.chat/docs/deploy-rocket-chat)** option available.
- [Slack](https://slack.com/) - Team messaging and collaboration platform.

## SMS and Messaging

- [Faraz SMS](https://farazsms.com) - Iranian SMS & OTP webservice platform with instant pattern OTP API, REST `Api-Key` auth, and official SDKs.
- [Ghasedak](http://sms.ghasedak-ict.com/) - Send and receive SMSs in bulk, location based, Job based, ... using APIs.
- [Kavenegar](http://kavenegar.com/) - Send and receive SMSs.
- [Rahyab](http://sms.rahyab.ir/) - The main operator for 1000XXXX SMS numbers.
- [SMS.ir](https://www.sms.ir/) - The sms.ir system offers you the popular RESTful service and various plugins.

## Storage Services

- [Backtory](https://backtory.com/) - The infrastructure will make your infrastructure more quality, faster and more secure ; Services: Content Distribution Network (CDN), Storage and file management, Video services.
- [Hamravesh Object Storage](https://hamravesh.com/object-storage) - Cloud object storage, with a separate [backup service](https://hamravesh.com/backup).

## Tools for Small businesses and startups
- [Bizily (NivoPlus)](https://www.bizilyapp.com/) - A Business Finance Management application which try to make your financial flow easy and simple.
- [FAX.IR](https://www.fax.ir/) - Fax as a service; Send and receive faxes.
- [Hamkaran](https://hamkaran.cloud/) - Cloud telephony. IVR, call queue, call scenario and recording of conversations and reports, etc.
- [Hesabit](https://www.hesabit.com/) - Creating a Receipt, sending to customer, getting paid.
- [Lumex](https://lumexinv.ir/) - Persian online accounting software for contractors, with sales and purchase invoices, pro-formas kept up to date with live market prices, inventory and customer ledgers in toman.
- [Lumex Commerce](https://lucom.ir/) - Self-hosted Persian online store builder with 15 storefront designs, instant delivery of digital files and licence keys, and Iranian bank and credit gateways.
- [Lumex Integrator](https://lumexin.ir/) - Sends prices and stock, read-only, from Holoo, Sepidar or Asan accounting to WooCommerce or Lumex Commerce online stores.
- [n8n](https://n8n.io/) - Workflow automation platform with a visual editor for connecting apps and APIs. A **[self-hosted](https://docs.n8n.io/hosting/)** option is available.

## Web Hosting

- [Coolify](https://coolify.io/) - Self-hosted deployment platform for running apps, databases, and Docker services on your own servers.
- [Hostinja](https://hostinja.com/) - Hosting and VPS especially supports Python.
- [IranServer](https://www.iranserver.com/) - Host, VPS, MailServer, MailServer, DNS, ... .
- [Parspack](https://parspack.com/) - Host, VPS, MailServers, DNS, ... .

## WordPress Themes and Plugins
- [Hamyar WordPress](https://hamyarwp.com/) - Free WordPress themese, plugins, and training materials.
- [Zhaket](https://www.zhaket.com/) - The most reputable specialized market for WordPress templates and plugins.


# Similar Awesome lists

- [GetStream/awesome-saas-services](https://github.com/GetStream/awesome-saas-services)
- [ripienaar/free-for-dev](https://github.com/ripienaar/free-for-dev)

# Contribute

Contributions welcome! Read the [contribution guidelines](contributing.md) first.


# License

[![CC0](http://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg)](http://creativecommons.org/publicdomain/zero/1.0)

To the extent possible under law, Mahdi Fooladgar has waived all copyright and
related or neighboring rights to this work.
