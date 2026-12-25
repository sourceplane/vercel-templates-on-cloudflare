# Vercel templates on Cloudflare Workers

**[Browse all of them on orunbase.com](https://orunbase.com/baselines/vercel-templates/)**, with what each one builds and how long a build takes.

This is an index of 68 Vercel templates that have been ported to Cloudflare Workers. Each row links the original template, the public repository of the port, and its page on Orunbase. You can read the code, copy it, or build it into a repository of your own.

The ports keep the template's own app. What changes is what it runs on: Next.js goes through [OpenNext](https://opennext.js.org/cloudflare), other frameworks use their own Cloudflare adapter, Vercel Blob becomes R2, Redis becomes Workers KV, and Postgres runs on Supabase through Hyperdrive. 14 of the 68 use Supabase. The rest need only a Cloudflare account, though some connect to an outside service, such as a CMS, that the template was made for.

## Contents

- [AI apps, agents and MCP servers](#ai-apps-agents-and-mcp-servers) (15)
- [Ecommerce storefronts](#ecommerce-storefronts) (4)
- [Blogs, docs and CMS sites](#blogs-docs-and-cms-sites) (17)
- [SaaS starters, auth and payments](#saas-starters-auth-and-payments) (9)
- [Databases, storage, search and cron](#databases-storage-search-and-cron) (6)
- [Framework boilerplates and APIs](#framework-boilerplates-and-apis) (17)
- [Use one](#use-one)
- [How this list is kept](#how-this-list-is-kept)

## AI apps, agents and MCP servers

| Original template | Framework | Port on Cloudflare | Runs on | Orunbase page |
|---|---|---|---|---|
| [Next.js AI Chatbot](https://github.com/vercel/chatbot) | Next.js | [ai-chatbot](https://github.com/sourceplane/ai-chatbot) | Cloudflare, Supabase | [AI Chatbot](https://orunbase.com/baselines/ai-chatbot/) |
| [AI SDK RAG chatbot](https://github.com/vercel-labs/ai-sdk-preview-rag) | Next.js | [rag-chatbot](https://github.com/sourceplane/rag-chatbot) | Cloudflare, Supabase | [RAG Chatbot](https://orunbase.com/baselines/rag-chatbot/) |
| [Morphic](https://vercel.com/templates/next.js/morphic-ai-answer-engine-generative-ui) | Next.js | [morphic](https://github.com/sourceplane/morphic) | Cloudflare, Supabase | [Morphic](https://orunbase.com/baselines/morphic/) |
| [Natural Language Postgres](https://github.com/vercel-labs/natural-language-postgres) | Next.js | [nl-postgres](https://github.com/sourceplane/nl-postgres) | Cloudflare, Supabase | [Natural Language Postgres](https://orunbase.com/baselines/nl-postgres/) |
| [AI SDK Image Generator](https://github.com/vercel-labs/ai-sdk-image-generator) | Next.js | [ai-image-generator](https://github.com/sourceplane/ai-image-generator) | Cloudflare | [AI Image Generator](https://orunbase.com/baselines/ai-image-generator/) |
| [Nuxt AI Chatbot](https://vercel.com/templates/nuxt/nuxt-ai-chatbot) | Nuxt | [nuxt-ai-chatbot](https://github.com/sourceplane/nuxt-ai-chatbot) | Cloudflare | [Nuxt AI Chatbot](https://orunbase.com/baselines/nuxt-ai-chatbot/) |
| [Hono MCP remote server](https://github.com/vercel/examples/tree/main/starter/hono-mcp) | Hono | [hono-mcp](https://github.com/sourceplane/hono-mcp) | Cloudflare | [Hono MCP Server](https://orunbase.com/baselines/hono-mcp/) |
| [AI SDK Slackbot](https://github.com/vercel-labs/ai-sdk-slackbot) | Hono | [ai-slackbot](https://github.com/sourceplane/ai-slackbot) | Cloudflare | [AI Slackbot](https://orunbase.com/baselines/ai-slackbot/) |
| [AI Emoji Generator](https://github.com/pondorasti/emojis) | Next.js | [ai-emoji-generator](https://github.com/sourceplane/ai-emoji-generator) | Cloudflare | [AI Emoji Generator](https://orunbase.com/baselines/ai-emoji-generator/) |
| [Semantic Image Search](https://github.com/vercel-labs/semantic-image-search) | Next.js | [semantic-image-search](https://github.com/sourceplane/semantic-image-search) | Cloudflare, Supabase | [Semantic Image Search](https://orunbase.com/baselines/semantic-image-search/) |
| [v0 clone (v0 SDK example)](https://github.com/vercel/v0-sdk/tree/main/examples/v0-clone) | Next.js | [v0-clone](https://github.com/sourceplane/v0-clone) | Cloudflare | [v0 Clone](https://orunbase.com/baselines/v0-clone/) |
| [xmcp boilerplate](https://github.com/vercel/examples/tree/main/framework-boilerplates/xmcp) | xmcp | [xmcp-boilerplate](https://github.com/sourceplane/xmcp-boilerplate) | Cloudflare | [xmcp Boilerplate](https://orunbase.com/baselines/xmcp-boilerplate/) |
| [Nuxt AI-powered Notion-like WYSIWYG editor](https://vercel.com/templates/nuxt/nuxt-ai-editor) | Nuxt | [nuxt-ai-editor](https://github.com/sourceplane/nuxt-ai-editor) | Cloudflare | [Nuxt AI Editor](https://orunbase.com/baselines/nuxt-ai-editor/) |
| [PDF to Quiz Generator](https://github.com/vercel-labs/ai-sdk-preview-pdf-support) | Next.js | [pdf-quiz-generator](https://github.com/sourceplane/pdf-quiz-generator) | Cloudflare | [PDF Quiz Generator](https://orunbase.com/baselines/pdf-quiz-generator/) |
| [Next.js Live Transcription](https://github.com/deepgram-starters/nextjs-live-transcription) | Next.js | [live-transcription](https://github.com/sourceplane/live-transcription) | Cloudflare | [Live Transcription](https://orunbase.com/baselines/live-transcription/) |

## Ecommerce storefronts

| Original template | Framework | Port on Cloudflare | Runs on | Orunbase page |
|---|---|---|---|---|
| [Next.js Commerce](https://github.com/vercel/commerce) | Next.js | [commerce](https://github.com/sourceplane/commerce) | Cloudflare | [Commerce](https://orunbase.com/baselines/commerce/) |
| [Catalyst by BigCommerce](https://github.com/bigcommerce/catalyst) | Next.js | [catalyst-commerce](https://github.com/sourceplane/catalyst-commerce) | Cloudflare | [Catalyst](https://orunbase.com/baselines/catalyst-commerce/) |
| [Next.js + Salesforce Commerce Cloud](https://github.com/vercel-partner-solutions/nextjs-salesforce-commerce-cloud) | Next.js | [sfcc-commerce](https://github.com/sourceplane/sfcc-commerce) | Cloudflare | [Salesforce Commerce Storefront](https://orunbase.com/baselines/sfcc-commerce/) |
| [Algolia Integration Example](https://github.com/algolia/algolia-supabase-vercel-starter) | Next.js | [algolia-search](https://github.com/sourceplane/algolia-search) | Cloudflare, Supabase | [Algolia Search](https://orunbase.com/baselines/algolia-search/) |

## Blogs, docs and CMS sites

| Original template | Framework | Port on Cloudflare | Runs on | Orunbase page |
|---|---|---|---|---|
| [Blog with Sanity](https://github.com/vercel/next.js/tree/canary/examples/cms-sanity) | Next.js | [cms-sanity](https://github.com/sourceplane/cms-sanity) | Cloudflare | [Sanity Blog](https://orunbase.com/baselines/cms-sanity/) |
| [Nextra Docs Starter Kit](https://github.com/shuding/nextra-docs-template) | Next.js | [nextra-docs](https://github.com/sourceplane/nextra-docs) | Cloudflare | [Nextra Docs](https://orunbase.com/baselines/nextra-docs/) |
| [Next.js Blog Starter](https://github.com/vercel/next.js/tree/canary/examples/blog-starter) | Next.js | [blog-starter](https://github.com/sourceplane/blog-starter) | Cloudflare | [Blog Starter](https://orunbase.com/baselines/blog-starter/) |
| [Portfolio Blog Starter](https://github.com/vercel/examples/tree/main/solutions/blog) | Next.js | [portfolio-starter-kit](https://github.com/sourceplane/portfolio-starter-kit) | Cloudflare | [Portfolio](https://orunbase.com/baselines/portfolio-starter-kit/) |
| [AstroWind](https://github.com/arthelokyo/astrowind) | Astro | [astrowind](https://github.com/sourceplane/astrowind) | Cloudflare | [AstroWind](https://orunbase.com/baselines/astrowind/) |
| [AstroPaper](https://github.com/satnaing/astro-paper) | Astro | [astro-paper](https://github.com/sourceplane/astro-paper) | Cloudflare | [AstroPaper](https://orunbase.com/baselines/astro-paper/) |
| [ScrewFast](https://github.com/mearashadowfax/ScrewFast) | Astro | [screwfast](https://github.com/sourceplane/screwfast) | Cloudflare | [ScrewFast](https://orunbase.com/baselines/screwfast/) |
| [Tailwind CSS Blog](https://github.com/timlrx/tailwind-nextjs-starter-blog) | Next.js | [tailwind-blog](https://github.com/sourceplane/tailwind-blog) | Cloudflare | [Tailwind Blog](https://orunbase.com/baselines/tailwind-blog/) |
| [Next.js Blog with Draft Mode (Contentful)](https://github.com/vercel/next.js/tree/canary/examples/cms-contentful) | Next.js | [cms-contentful](https://github.com/sourceplane/cms-contentful) | Cloudflare | [Contentful Blog](https://orunbase.com/baselines/cms-contentful/) |
| [Next.js Starter for WordPress Headless CMS](https://github.com/9d8dev/next-wp) | Next.js | [cms-wordpress](https://github.com/sourceplane/cms-wordpress) | Cloudflare | [Headless WordPress](https://orunbase.com/baselines/cms-wordpress/) |
| [Docus](https://github.com/nuxt-content/docus) | Nuxt | [docus](https://github.com/sourceplane/docus) | Cloudflare | [Docus](https://orunbase.com/baselines/docus/) |
| [Content Wind](https://github.com/Atinux/content-wind) | Nuxt | [content-wind](https://github.com/sourceplane/content-wind) | Cloudflare | [Content Wind](https://orunbase.com/baselines/content-wind/) |
| [Docusaurus 2](https://github.com/vercel/examples/tree/main/framework-boilerplates/docusaurus-2) | Docusaurus | [docusaurus](https://github.com/sourceplane/docusaurus) | Cloudflare | [Docusaurus](https://orunbase.com/baselines/docusaurus/) |
| [Drupal Marketing Site](https://vercel.com/templates/next.js/drupal-nextjs-marketing-site) | Next.js | [cms-drupal](https://github.com/sourceplane/cms-drupal) | Cloudflare | [Drupal Marketing Site](https://orunbase.com/baselines/cms-drupal/) |
| [Fullstack Blog with Next.js + Prisma](https://vercel.com/templates/next.js/fullstack-prisma-nextjs-blog) | Next.js | [prisma-nextjs-blog](https://github.com/sourceplane/prisma-nextjs-blog) | Cloudflare, Supabase | [Fullstack Prisma Blog](https://orunbase.com/baselines/prisma-nextjs-blog/) |
| [Vuepress](https://github.com/vercel/examples/tree/main/framework-boilerplates/vuepress) | VuePress | [vuepress-boilerplate](https://github.com/sourceplane/vuepress-boilerplate) | Cloudflare | [VuePress Boilerplate](https://orunbase.com/baselines/vuepress-boilerplate/) |
| [Next.js Blog with microCMS](https://github.com/microcmsio/simple-blog-with-microcms) | Next.js | [microcms-blog](https://github.com/sourceplane/microcms-blog) | Cloudflare | [microCMS Blog](https://orunbase.com/baselines/microcms-blog/) |

## SaaS starters, auth and payments

| Original template | Framework | Port on Cloudflare | Runs on | Orunbase page |
|---|---|---|---|---|
| [Next.js SaaS Starter](https://github.com/nextjs/saas-starter) | Next.js | [saas-starter](https://github.com/sourceplane/saas-starter) | Cloudflare, Supabase | [SaaS Starter](https://orunbase.com/baselines/saas-starter/) |
| [Subscription Payments Starter](https://github.com/vercel/nextjs-subscription-payments) | Next.js | [subscription-payments](https://github.com/sourceplane/subscription-payments) | Cloudflare, Supabase | [Subscription Payments](https://orunbase.com/baselines/subscription-payments/) |
| [Platforms Starter Kit](https://github.com/vercel/platforms) | Next.js | [platforms-starter-kit](https://github.com/sourceplane/platforms-starter-kit) | Cloudflare | [Platforms](https://orunbase.com/baselines/platforms-starter-kit/) |
| [Next.js and Supabase Starter](https://github.com/vercel/next.js/tree/canary/examples/with-supabase) | Next.js | [supabase-starter](https://github.com/sourceplane/supabase-starter) | Cloudflare, Supabase | [Supabase Auth](https://orunbase.com/baselines/supabase-starter/) |
| [Admin Dashboard](https://vercel.com/templates/next.js/admin-dashboard) | Next.js | [admin-dashboard](https://github.com/sourceplane/admin-dashboard) | Cloudflare, Supabase | [Admin Dashboard](https://orunbase.com/baselines/admin-dashboard/) |
| Liveblocks Starter Kit | Next.js | [liveblocks-starter](https://github.com/sourceplane/liveblocks-starter) | Cloudflare | [Liveblocks Starter](https://orunbase.com/baselines/liveblocks-starter/) |
| [next-forge](https://github.com/vercel/next-forge) | Next.js | [next-forge](https://github.com/sourceplane/next-forge) | Cloudflare, Supabase | [next-forge](https://orunbase.com/baselines/next-forge/) |
| [Next.js & shadcn/ui Admin Dashboard](https://vercel.com/templates/next.js/next-js-and-shadcn-ui-admin-dashboard) | Next.js | [shadcn-admin](https://github.com/sourceplane/shadcn-admin) | Cloudflare | [Studio Admin](https://orunbase.com/baselines/shadcn-admin/) |
| [Nitro + WebSockets Starter](https://github.com/vercel/examples/tree/main/websockets/nitro) | Nitro | [nitro-websockets](https://github.com/sourceplane/nitro-websockets) | Cloudflare | [Nitro WebSockets Starter](https://orunbase.com/baselines/nitro-websockets/) |

## Databases, storage, search and cron

| Original template | Framework | Port on Cloudflare | Runs on | Orunbase page |
|---|---|---|---|---|
| [Postgres + Drizzle Starter](https://github.com/vercel/examples/tree/main/storage/postgres-drizzle) | Next.js | [postgres-drizzle-starter](https://github.com/sourceplane/postgres-drizzle-starter) | Cloudflare, Supabase | [Postgres + Drizzle](https://orunbase.com/baselines/postgres-drizzle-starter/) |
| [Next.js + Turso starter](https://github.com/vercel/next.js/tree/canary/examples/with-turso) | Next.js | [turso-starter](https://github.com/sourceplane/turso-starter) | Cloudflare | [D1 Todos](https://orunbase.com/baselines/turso-starter/) |
| [Blob Next.js Starter](https://github.com/vercel/examples/tree/main/storage/blob-starter) | Next.js | [blob-starter](https://github.com/sourceplane/blob-starter) | Cloudflare | [R2 Uploads](https://orunbase.com/baselines/blob-starter/) |
| [Redis Next.js Starter](https://github.com/vercel/examples/tree/main/storage/kv-redis-starter) | Next.js | [kv-redis-starter](https://github.com/sourceplane/kv-redis-starter) | Cloudflare | [KV Counter](https://orunbase.com/baselines/kv-redis-starter/) |
| [Cron Jobs example](https://github.com/vercel/examples/tree/main/solutions/cron) | Next.js | [cron-starter](https://github.com/sourceplane/cron-starter) | Cloudflare | [Cron Jobs](https://orunbase.com/baselines/cron-starter/) |
| [Postgres + Kysely Starter](https://github.com/vercel/examples/tree/main/storage/postgres-kysely) | Next.js | [postgres-kysely](https://github.com/sourceplane/postgres-kysely) | Cloudflare, Supabase | [Postgres + Kysely](https://orunbase.com/baselines/postgres-kysely/) |

## Framework boilerplates and APIs

| Original template | Framework | Port on Cloudflare | Runs on | Orunbase page |
|---|---|---|---|---|
| [Astro boilerplate](https://github.com/vercel/examples/tree/main/framework-boilerplates/astro) | Astro | [astro-boilerplate](https://github.com/sourceplane/astro-boilerplate) | Cloudflare | [Astro](https://orunbase.com/baselines/astro-boilerplate/) |
| [Nuxt boilerplate](https://github.com/vercel/examples/tree/main/framework-boilerplates/nuxtjs) | Nuxt | [nuxt-boilerplate](https://github.com/sourceplane/nuxt-boilerplate) | Cloudflare | [Nuxt](https://orunbase.com/baselines/nuxt-boilerplate/) |
| [SvelteKit boilerplate](https://github.com/vercel/examples/tree/main/framework-boilerplates/sveltekit) | SvelteKit | [sveltekit-boilerplate](https://github.com/sourceplane/sveltekit-boilerplate) | Cloudflare | [SvelteKit](https://orunbase.com/baselines/sveltekit-boilerplate/) |
| [Hono boilerplate](https://github.com/vercel/examples/tree/main/framework-boilerplates/hono) | Hono | [hono-api](https://github.com/sourceplane/hono-api) | Cloudflare | [Hono API](https://orunbase.com/baselines/hono-api/) |
| [Edge Middleware examples](https://github.com/vercel/examples/tree/main/edge-middleware) | Hono | [edge-middleware-recipes](https://github.com/sourceplane/edge-middleware-recipes) | Cloudflare | [Edge Middleware](https://orunbase.com/baselines/edge-middleware-recipes/) |
| [TanStack Start on Vercel](https://github.com/vercel/vercel/tree/main/examples/tanstack-start) | TanStack Start | [tanstack-start](https://github.com/sourceplane/tanstack-start) | Cloudflare | [TanStack Start](https://orunbase.com/baselines/tanstack-start/) |
| [Express.js on Vercel](https://github.com/vercel/examples/tree/main/solutions/express) | Express | [express-api](https://github.com/sourceplane/express-api) | Cloudflare | [Express API](https://orunbase.com/baselines/express-api/) |
| [Nitro](https://github.com/vercel/examples/tree/main/framework-boilerplates/nitro) | Nitro | [nitro-boilerplate](https://github.com/sourceplane/nitro-boilerplate) | Cloudflare | [Nitro](https://orunbase.com/baselines/nitro-boilerplate/) |
| [Angular Boilerplate](https://github.com/vercel/examples/tree/main/framework-boilerplates/angular) | Angular | [angular-boilerplate](https://github.com/sourceplane/angular-boilerplate) | Cloudflare | [Angular](https://orunbase.com/baselines/angular-boilerplate/) |
| [Monorepo Starter: Next.js & Turborepo](https://github.com/vercel/turborepo/tree/main/examples/basic) | Next.js | [turborepo-monorepo](https://github.com/sourceplane/turborepo-monorepo) | Cloudflare | [Turborepo Monorepo](https://orunbase.com/baselines/turborepo-monorepo/) |
| [Vite - React](https://github.com/vercel/examples/tree/main/framework-boilerplates/vite-react) | Vite | [vite-react-boilerplate](https://github.com/sourceplane/vite-react-boilerplate) | Cloudflare | [Vite + React](https://orunbase.com/baselines/vite-react-boilerplate/) |
| [Gatsby 5 Boilerplate](https://github.com/vercel/examples/tree/main/framework-boilerplates/gatsby) | Gatsby | [gatsby-boilerplate](https://github.com/sourceplane/gatsby-boilerplate) | Cloudflare | [Gatsby Boilerplate](https://orunbase.com/baselines/gatsby-boilerplate/) |
| [Elysia on Vercel](https://github.com/vercel/vercel/tree/main/examples/elysia) | Elysia | [elysia-api](https://github.com/sourceplane/elysia-api) | Cloudflare | [Elysia API](https://orunbase.com/baselines/elysia-api/) |
| [Design System with Turborepo](https://github.com/vercel/turborepo/tree/main/examples/design-system) | Storybook | [turbo-design-system](https://github.com/sourceplane/turbo-design-system) | Cloudflare | [Design System with Turborepo](https://orunbase.com/baselines/turbo-design-system/) |
| [Fastify on Vercel](https://github.com/vercel/vercel/tree/main/examples/fastify) | Fastify | [fastify-api](https://github.com/sourceplane/fastify-api) | Cloudflare | [Fastify API](https://orunbase.com/baselines/fastify-api/) |
| [Next.js Enterprise Boilerplate](https://github.com/Blazity/next-enterprise) | Next.js | [next-enterprise](https://github.com/sourceplane/next-enterprise) | Cloudflare | [Next.js Enterprise Boilerplate](https://orunbase.com/baselines/next-enterprise/) |
| [On-Demand ISR](https://vercel.com/templates/next.js/on-demand-incremental-static-regeneration) | Next.js | [on-demand-isr](https://github.com/sourceplane/on-demand-isr) | Cloudflare | [On-Demand ISR](https://orunbase.com/baselines/on-demand-isr/) |

## Use one

- **Read or copy it.** Open the port's repository. Its README explains what was changed for Cloudflare and how to run it.
- **Build it.** On its Orunbase page, choose to build it. You get a repository you own with the app, the Terraform for what it needs, and CI that deploys stage and production.
- **Moving your own app instead?** Read [Vercel to Cloudflare: migrate in 8 steps](https://orunbase.com/blog/vercel-to-cloudflare-migration/) and [Next.js on Cloudflare Workers: errors and fixes](https://orunbase.com/blog/nextjs-cloudflare-workers-errors/).

## How this list is kept

The list comes from the public baseline catalogue on [orunbase.com/baselines](https://orunbase.com/baselines/), and every port on it has a published release there. If a link is broken or a port no longer builds, please open an issue here.

Made by [Orunbase](https://orunbase.com), the foundation for your software factory. This is not an official Vercel or Cloudflare project. The templates belong to their authors, and names and trademarks to their owners.
