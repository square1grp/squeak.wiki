> _Note: This article is WIP. For now, you can find API endpoints in the [/pages/api](https://github.com/PostHog/squeak/tree/master/pages/api) folder._

| Task | URL | Docs | Body |
| --- | --- | --- | --- |
| Adding a new question | /api/question | Docs | subject: string, body: string, organizationId: string, token: string,slug: string |
| Adding a reply to a message | /api/reply | Docs | body: string, organizationId: string, messageId: string, token: string |
| Getting threads | /api/questions |  | organizationId: string, slug: [string], published: boolean, perPage: number |
| Resolving threads | /api/question/resolve |  | token: string, messageId: string, replyId: string, organizationId: string, resolved: boolean |