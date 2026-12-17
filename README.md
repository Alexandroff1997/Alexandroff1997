<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <img src="assets/banner.svg" width="100%" alt="Александр Александров — Backend Developer · AI / LLM">
  </picture>
</p>

<p>Проектирую микросервисы и REST API на <strong>Node.js, TypeScript и NestJS</strong>. Интегрирую языковые модели в поиск, модерацию и клиентскую поддержку.</p>

<p>В CityAds Media запустил бэкенд для <strong>пяти купонных платформ</strong>. Настроил кеширование в Redis и оптимизировал курсорную пагинацию. Повторные запросы к каталогу стали выполняться <strong>более чем в 100 раз быстрее</strong>.</p>

<p>Внедрил <strong>PromoPilot&nbsp;AI</strong> для модерации акций. Языковая модель выявляет противоречия в условиях акции, а pgvector находит похожие купоны. Система использует RAG, чтобы показать редактору конкретное правило, которое нарушает акция.</p>

<p>
  <img src="assets/backend.svg" width="24" align="absmiddle" alt=""> &nbsp;<strong>Backend</strong> &nbsp;·&nbsp; Node.js · NestJS · PostgreSQL · Redis · Kafka · RabbitMQ
</p>
<p>
  <img src="assets/ai.svg" width="24" align="absmiddle" alt=""> &nbsp;<strong>AI / LLM</strong> &nbsp;·&nbsp; OpenAI · OpenRouter · RAG · pgvector · Tool Calling · MCP
</p>
<p>
  <img src="assets/testing.svg" width="24" align="absmiddle" alt=""> &nbsp;<strong>Инфраструктура и тесты</strong> &nbsp;·&nbsp; Docker · Kubernetes · Helm · Jest · Playwright
</p>

<h2><img src="assets/orbit.svg" width="30" align="absmiddle" alt=""> &nbsp;<a href="https://github.com/Alexandroff1997/support-desk-ai">Support Desk AI</a></h2>

<p>В чате поддержки «Рядом» AI-ассистент готовит для оператора черновик ответа с выдержками из базы знаний. На первой линии бот может отвечать сам, а по просьбе клиента передаёт оператору переписку и краткое резюме.</p>

<p>
<a href="https://github.com/Alexandroff1997/support-desk-ai">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/operator-dark.png">
    <img src="assets/operator-light.png" width="100%" alt="Рядом — диалог о возврате заказа и черновик ответа с кнопкой просмотра источников">
  </picture>
</a>
</p>

<p>API на <strong>NestJS</strong> сохраняет сообщение и запись в outbox в одной транзакции PostgreSQL. Воркер получает событие через <strong>Kafka</strong>, подбирает статьи с помощью <strong>pgvector</strong> и при необходимости запрашивает статус заказа через <strong>MCP</strong>. API отсеивает устаревшие черновики.</p>

<p align="center">
  <a href="https://github.com/Alexandroff1997/support-desk-ai/tree/main/apps/support-api"><strong>Backend</strong></a> ·
  <a href="https://github.com/Alexandroff1997/support-desk-ai/tree/main/apps/assistant-worker"><strong>AI-воркер</strong></a> ·
  <a href="https://github.com/Alexandroff1997/support-desk-ai/tree/main/apps/web"><strong>Интерфейс</strong></a> ·
  <a href="https://github.com/Alexandroff1997/support-desk-ai#локальный-запуск"><strong>Запуск&nbsp;без&nbsp;API-ключей</strong></a>
</p>

<h2><img src="assets/projects.svg" width="30" align="absmiddle" alt=""> &nbsp;Другие проекты</h2>

<p><strong><a href="https://github.com/Alexandroff1997/platform">Platform</a></strong> &nbsp;·&nbsp; NestJS · RabbitMQ · PostgreSQL<br>
API и сервис учётных записей обмениваются командами через RabbitMQ и используют общие RPC-контракты в Nx.</p>

<p><strong><a href="https://github.com/Alexandroff1997/geo-offer">Geo Offer</a></strong> &nbsp;·&nbsp; NestJS · MongoDB · Swagger<br>
Сервис загружает предложения из внешнего API, рассчитывает рейтинг и подбирает их по геолокации.</p>
