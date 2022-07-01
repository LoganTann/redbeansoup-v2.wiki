## 2022-07-01

This is the first entry of this dev log. I don't expect to write it at each change though.

Most of my explainations here will be very short to be easily understandable (ie. simplified and may not be relevant to what was really done during code writing). Also, it's been approximately three weeks I started working in this project, so I don't plan to create log entries before this one, sorry.

Today, I worked almost one hour on the bot : 
- Yesterday, I finished implementing a basic backend using aqua, and a sqlite database using denodb.
- Now, I have to implement discord authentification to my dashboard. But before starting, I made minor changes.

## What are deno import-maps ?

Unlike the `package.json` file used in node, most deno projects are using a single file called `deps.ts` in which we export all required modules from their URL

Here's what looks mine : 

```ts
// discordeno lib
export * from "https://deno.land/x/discordeno@13.0.0-rc45/mod.ts";
// discordeno plugins
export * from "https://deno.land/x/discordeno@13.0.0-rc45/plugins/mod.ts";
// Terminal Colors!
export * from "https://deno.land/std@0.117.0/fmt/colors.ts";
```

However, it becomes very hard to import dependancies if your source code is nested in multiple folders. In deno, you have to import using relative paths, so it's very easy to fall into a `import {something} from "../../../deps.ts`.

Import maps are at the rescue :

```json
{
    "imports": {
        "discordeno": "./deps.ts",
        "aqua": "https://deno.land/x/aqua@v1.3.4/mod.ts",
        "denodb": "https://raw.githubusercontent.com/Aiko-Suzuki/denodb/master/mod.ts"
    }
}
```

Now, instead of doing a relative import, I can just do `import {something} from "discordeno"`. Also, 
*I discovered just today that we can import URLs* as well as files ! It's much easier and cleaner to declare dependancies using an import map instead of multiple dirty exports in `deps.ts`.

## OpenAI changed their hidden Api.

Thanks to OpenAI's API, my bot haves a powerful AI-based completion service that is fun to interact with.

However, they do not provide official endpoints to see billing and remaining credits of the current token. So I reverse-engeenered their requests (it's pretty easy thanks to the network tab) some weeks ago.

But now, they changed their response structure. It's not that easy to get remaining credits, so I'll have to fix that after I get some time.

TL;DR : using private APIs is fun but are subject to changes.

## Oauth with discord

Today, my main mission was to implement a SSO login system using discord. I followed a tutorial in [discordjs.guide](https://discordjs.guide/oauth2/) but it seemed outdated...


je profite donc de ce petit log pour faire un tutoriel :
