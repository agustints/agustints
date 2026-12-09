# Profile icons

The profile README stores its SVGs in this directory, so rendering does not depend on a third-party icon API. Every displayed image is 28 px high; square marks use a 28 × 28 box and wordmarks retain their source proportions. The rows use consistent spacing and descriptive alt text.

## Sources and rights

The files depict actual product or project marks; none of the old generic Tabler glyphs remain. Logos are not automatically copyright-free: collection licenses do not grant rights to the underlying marks, and brand guidelines still apply. Read the linked owner terms before reusing an asset.

- Devicon's MIT license covers its SVG code; it does not grant trademark rights or override owner brand policies: [DEVICON-LICENSE.txt](licenses/DEVICON-LICENSE.txt).
- Simple Icons releases its collection under CC0, but its own disclaimer says that this does not make every icon CC0. The only displayed Simple Icons entry with an explicit per-icon license is Zod (MIT); assets from Simple Icons are pinned to commit `0f54c2ddbf50ec971b8ae81da3188617a0aead10`: [SIMPLE-ICONS-LICENSE.txt](licenses/SIMPLE-ICONS-LICENSE.txt) and [SIMPLE-ICONS-DISCLAIMER.md](licenses/SIMPLE-ICONS-DISCLAIMER.md).
- Devicon source files are pinned to commit `78b1fb34b259a8d35585bb3f76c597e43e352873`.
- The HTML5 mark is licensed CC BY 3.0 and is attributed to W3C in the profile README.
- Owner-published marks are used for GitHub, Figma, OpenAI, TanStack, Vercel/Next.js, and Django under their published brand rules. These owner permissions are not open-source licenses and may be changed or revoked by the owners.
- Hasura explicitly allows its brand assets to be used in applications and websites. Decap CMS's logo is from its MIT-licensed repository. Their marks remain the property of their owners.
- The dark variants for Express, Sentry, and Socket.io change only the fill of a monochrome mark to white for contrast. They are local color variants; follow the linked brand rules.
- MySQL, PostgreSQL, CircleCI, Miro, 1Password, and Strapi are linked as text instead of logos because this review did not find an explicit open license or clear permission for this profile use. AWS service names are text links because AWS describes its architecture icon package for diagrams and related materials. See [MySQL's logo terms](https://www.mysql.com/about/legal/logos.html), [PostgreSQL's trademark policy](https://www.postgresql.org/about/policies/trademarks/), [CircleCI's trademark guidelines](https://circleci.com/legal/trademark-guidelines/), [AWS architecture icons](https://aws.amazon.com/architecture/icons/), and [1Password's media-kit page](https://1password.com/press).

## Asset sources

| File | Asset source | Owner source or usage terms |
| --- | --- | --- |
| `html5.svg` | [W3C HTML5 mark download](https://www.w3.org/html/logo/) | [W3C FAQ and CC BY 3.0 terms](https://www.w3.org/html/logo/faq.html) |
| `css3.svg` | [Devicon original](https://github.com/devicons/devicon/blob/78b1fb34b259a8d35585bb3f76c597e43e352873/icons/css3/css3-original.svg) | Devicon code is MIT; no separate logo license is claimed |
| `javascript.svg` | [Devicon original](https://github.com/devicons/devicon/blob/78b1fb34b259a8d35585bb3f76c597e43e352873/icons/javascript/javascript-original.svg) | [JavaScript logo source](https://github.com/voodootikigod/logo.js/blob/1544bdeed6d618a6cfe4f0650d04ab8d9cfa76d9/js.svg) |
| `typescript.svg` | [Devicon original](https://github.com/devicons/devicon/blob/78b1fb34b259a8d35585bb3f76c597e43e352873/icons/typescript/typescript-original.svg) | [TypeScript branding](https://www.typescriptlang.org/branding) |
| `nodejs.svg` | [Devicon original](https://github.com/devicons/devicon/blob/78b1fb34b259a8d35585bb3f76c597e43e352873/icons/nodejs/nodejs-original.svg) | [Node.js branding](https://nodejs.org/en/about/branding) |
| `python.svg` | [Devicon original](https://github.com/devicons/devicon/blob/78b1fb34b259a8d35585bb3f76c597e43e352873/icons/python/python-original.svg) | [Python logos](https://www.python.org/community/logos/) |
| `hasura.svg` | [Simple Icons SVG](https://github.com/simple-icons/simple-icons/blob/0f54c2ddbf50ec971b8ae81da3188617a0aead10/icons/hasura.svg) | [Hasura source logo](https://github.com/hasura/graphql-engine/blob/5e2f5d470cdc2a7e59db7a3d5e94475a00bb2ac6/docs/static/img/logo.svg); [Hasura permits its brand assets on websites](https://github.com/hasura/graphql-engine#brand-assets) |
| `mongodb.svg` | [Devicon original](https://github.com/devicons/devicon/blob/78b1fb34b259a8d35585bb3f76c597e43e352873/icons/mongodb/mongodb-original.svg) | [MongoDB pressroom](https://www.mongodb.com/pressroom) |
| `react.svg` | [Devicon original](https://github.com/devicons/devicon/blob/78b1fb34b259a8d35585bb3f76c597e43e352873/icons/react/react-original.svg) | [React logo source](https://github.com/facebook/create-react-app/blob/282c03f9525fdf8061ffa1ec50dce89296d916bd/test/fixtures/relative-paths/src/logo.svg) |
| `tanstack-query.svg`, `tanstack-query-dark.svg` | [TanStack theme-aware marks](https://tanstack.com/favicon-light.svg) | [TanStack brand guide](https://tanstack.com/brand-guide) |
| `socketio.svg`, `socketio-dark.svg` | [Devicon original](https://github.com/devicons/devicon/blob/78b1fb34b259a8d35585bb3f76c597e43e352873/icons/socketio/socketio-original.svg) | [Socket.IO](https://socket.io) |
| `zod.svg` | [Simple Icons SVG](https://github.com/simple-icons/simple-icons/blob/0f54c2ddbf50ec971b8ae81da3188617a0aead10/icons/zod.svg) | [Zod logo source](https://github.com/colinhacks/zod/blob/ff89187172ac6aa4a6264592980d1628ee785242/logo/Logo%20White.ai); Simple Icons records MIT for this contribution |
| `openai.svg`, `openai-dark.svg` | [OpenAI 2025 logo package](https://cdn.openai.com/brand/OpenAI-Logos-2025.zip) | [OpenAI brand and usage terms](https://openai.com/brand/) |
| `nextjs.svg`, `nextjs-dark.svg` | [Next.js symbol assets](https://vercel.com/geist/brands) | [Next.js usage rules](https://vercel.com/geist/brands#next-js) |
| `django.svg`, `django-dark.svg` | [Official Django positive and negative SVGs](https://docs.djangoproject.com/community/logos/) | [Django trademark and logo terms](https://www.djangoproject.com/trademarks/); the profile links the logo to Django |
| `express.svg`, `express-dark.svg` | [Devicon original](https://github.com/devicons/devicon/blob/78b1fb34b259a8d35585bb3f76c597e43e352873/icons/express/express-original.svg) | [OpenJS Express artwork](https://github.com/openjs-foundation/artwork/blob/3816245ebbf4707bdafde748350ac8476b6b5b62/projects/express/express-icon-black.svg) |
| `github.svg`, `github-dark.svg` | [GitHub logo package](https://brand.github.com/foundations/logo) | [GitHub logo rules](https://brand.github.com/foundations/logo); the icon links to the profile |
| `slack.svg` | [Devicon original](https://github.com/devicons/devicon/blob/78b1fb34b259a8d35585bb3f76c597e43e352873/icons/slack/slack-original.svg) | [Slack media kit and terms](https://slack.com/media-kit) |
| `jira.svg` | [Devicon original](https://github.com/devicons/devicon/blob/78b1fb34b259a8d35585bb3f76c597e43e352873/icons/jira/jira-original.svg) | [Atlassian logo rules](https://atlassian.design/foundations/logos/) |
| `trello.svg` | [Devicon original](https://github.com/devicons/devicon/blob/78b1fb34b259a8d35585bb3f76c597e43e352873/icons/trello/trello-original.svg) | [Atlassian logo rules](https://atlassian.design/foundations/logos/) |
| `sentry.svg`, `sentry-dark.svg` | [Devicon original](https://github.com/devicons/devicon/blob/78b1fb34b259a8d35585bb3f76c597e43e352873/icons/sentry/sentry-original.svg) | [Sentry logo and dark-mode options](https://sentry.io/branding/) |
| `postman.svg` | [Devicon original](https://github.com/devicons/devicon/blob/78b1fb34b259a8d35585bb3f76c597e43e352873/icons/postman/postman-original.svg) | [Postman media assets](https://www.getpostman.com/resources/media-assets/) |
| `figma.svg` | [Figma full-color icon package](https://www.figma.com/using-the-figma-brand/) | [Figma brand rules](https://www.figma.com/using-the-figma-brand/) |
| `vercel.svg`, `vercel-dark.svg` | [Vercel symbol assets](https://vercel.com/geist/brands) | [Vercel brand rules](https://vercel.com/geist/brands) |
| `decapcms.svg` | [Simple Icons SVG](https://github.com/simple-icons/simple-icons/blob/0f54c2ddbf50ec971b8ae81da3188617a0aead10/icons/decapcms.svg) | [Decap CMS logo source](https://github.com/decaporg/decap-cms/blob/ba158f4a56d6d79869811971bc1bb0ef15197d30/website/static/img/decap-logo.svg); [MIT license](https://github.com/decaporg/decap-cms/blob/ba158f4a56d6d79869811971bc1bb0ef15197d30/LICENSE) |
| `cloudflare.svg` | [Devicon original](https://github.com/devicons/devicon/blob/78b1fb34b259a8d35585bb3f76c597e43e352873/icons/cloudflare/cloudflare-original.svg) | [Cloudflare logo and trademark rules](https://www.cloudflare.com/trademark/) |

## Display notes

- “React Query” is now named **TanStack Query**, and “Netlify CMS” is now **Decap CMS**; the README labels use current names.
- “AWS Fargate” is used for the current service name.
- MySQL, PostgreSQL, CircleCI, Miro, 1Password, Strapi, and AWS services remain factual text links, without logo artwork whose license or permitted use was unclear.
