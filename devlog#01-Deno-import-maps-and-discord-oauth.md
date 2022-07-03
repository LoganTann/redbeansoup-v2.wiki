## 2022-07-01

This is the first entry of this dev log. I don't expect to write it at each change, though.

Most of my explanations here will be very short to be easily understandable (i.e. simplified and may not be relevant to what was really done during code writing). Also, it's been approximately three weeks I started working in this project, so I don't plan to create log entries before this one, sorry.

Today, I worked almost one hour on the bot : 
- Yesterday, I finished implementing a basic backend using aqua, and a sqlite database using denodb.
- Now, I have to implement discord authentication to my dashboard. But before starting, I made minor changes.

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

However, it becomes very hard to import dependencies if your source code is nested in multiple folders. In deno, you have to import using relative paths, so it's common to write `import {something} from "../../../deps.ts"`.

Import maps can solve this problem :

```js
{
    "imports": {
        // 👇 I replace the deps.ts file into an alias called "discordeno" 
        "discordeno": "./deps.ts", 
        // 👇 Hey, I also discovered today that we can import URLs as well as files
        "aqua": "https://deno.land/x/aqua@v1.3.4/mod.ts",
        "denodb": "https://raw.githubusercontent.com/Aiko-Suzuki/denodb/master/mod.ts"
    }
}
```

Now, instead of doing a relative import, I can just do `import {something} from "discordeno"`. Also, import maps supports URLs so it's much easier and cleaner to declare dependencies here instead of multiple dirty imperative `export` calls in `deps.ts`.

## OpenAI changed their hidden API.

Thanks to OpenAI's API, my bot haves a powerful AI-based completion service that is fun to interact with.

However, they do not provide official endpoints to see billing and remaining credits of the current token. So I reverse engineered their requests (it's pretty easy thanks to the browser's network tab) some weeks ago.

But now, they changed their response structure. It's not that easy to get remaining credits, so I'll have to fix that after I get some time.

TL;DR : using private APIs is fun, but are subject to changes.

## Oauth with discord

Today, my main mission was to implement an SSO login system using discord. In the paper, the system is simple : you provide a custom discord link, the user clicks on the button and discord will give you a token that can be used to request their API.

I followed a tutorial in [discordjs.guide](https://discordjs.guide/oauth2/), but it seemed outdated... I take advantage of this little log to make a very quick tutorial :

1. First, create an app and store the client ID, its client secret and fill the correct redirect URL
   ![image](https://user-images.githubusercontent.com/28659185/176972415-b946656a-6b47-4887-8569-6ce928ef75a6.png)
2. Go to the "URL Generator" section, check the required permissions and generate a URL. The end-user should be redirected to that link.
3. After the user validates the connection, discord will redirect to the link you gave and will also provide a code.  
   In my case, it was something like `http://localhost:3000/api/login?code=HSjXEwJAt1VGABCDEcE8qibhjQ03Bu`
4. Huh... a code ? Why not a token ? It's because our server needs to verify the connection using the code below : 

```ts
const data = new URLSearchParams({
    code: code, // <<= the code you just got
    client_id: "your client id", // otherwise, just some constants to check authenticity.
    client_secret: "your client secret",
    grant_type: "authorization_code",
    redirect_uri: "http://localhost:3000/api/login",
});
const request = await fetch(
    "https://discord.com/api/v10/oauth2/token",
    {
        headers: {"Content-Type": "application/x-www-form-urlencoded"},
        method: "POST",
        body: data.toString(),
    }
);
console.log(await request.json());
```

If success, it will return 

```js
{
    "access_token": "6qrZcUqja7812RVdnEKjpzOL4CvHBFG",
    "expires_in": 604800,
    "refresh_token": "D43f5y0ahjqew82jZ4NViEr2YafMKhue",
    "scope": "guilds identify",
    "token_type": "Bearer"
}
```

Yayy, we just got the access token. Just doing our requests to the discord API by adding the header `Authorization: bearer 6qrZcUqja7812RVdnEKjpzOL4CvHBFG` should work !

That's all for today. I hope this post was useful !

