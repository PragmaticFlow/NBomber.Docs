---
title: NBomber AI Skills
tags: [nbomber, load-testing, ai]
---

import TitleImage from './img/nbomber-ai-skills/nbomber-ai-skills.jpg'

AI coding agents are getting pretty good at writing code. Give one a task, and it can produce an NBomber scenario in seconds.

But there's a catch: a load test that compiles isn't necessarily a good load test. It might create the wrong traffic, hide performance bottlenecks, or measure something that doesn't reflect how your application behaves under real load.

<center><img src={TitleImage} width="100%" /></center>

That's why we built [NBomber AI Skills](https://github.com/PragmaticFlow/NBomber.AI.Skills). They give coding agents the NBomber-specific knowledge they need to write better load tests and, just as importantly, catch problems in tests you've already written.

In this post, we show how to install the skills and how to use them.

<!--truncate-->

## What is an Agent Skill?

Think of an Agent Skill as a set of instructions that gives an AI coding agent expertise in a particular area.

Without a skill, an agent has to rely on what it already knows about NBomber. That knowledge might be incomplete, outdated, or simply not specific enough for the task.

With NBomber AI Skills installed, the agent can look up the relevant instructions when it needs them. For example, when you ask it to review a load test, it can check the scenario against NBomber-specific rules and suggest improvements.

You don't need to learn a new command or change how you work. Just ask the agent to do something, as you normally would.

## Available skills

| Skill | What it does |
|---|---|
| <span style={{whiteSpace: 'nowrap'}}>[**nb-core**](https://github.com/PragmaticFlow/NBomber.AI.Skills/blob/dev/skills/nb-core/SKILL.md)</span> | Covers the fundamentals of NBomber tests, regardless of protocol. Checks things like GC configuration, warm-up periods, scenario structure, and other load-testing essentials. |
| <span style={{whiteSpace: 'nowrap'}}>[**nb-http**](https://github.com/PragmaticFlow/NBomber.AI.Skills/blob/dev/skills/nb-http/SKILL.md)</span> | Focuses on HTTP-specific scenarios. Checks HttpClient usage, request construction, JSON serialization, headers, connection reuse, and other HTTP-related pitfalls. |

## Getting started

:::info
Prerequisites

- An AI coding agent that supports Agent Skills, such as Claude Code, Codex, Cursor, or GitHub Copilot.
- [Node.js](https://nodejs.org) 22.20 or later, for the `skills` CLI.
:::

### Step 1: Install the skills

Each coding agent looks for `skills` in its own skills directory. Instead of copying files manually, you can use the [skills.sh](https://skills.sh) CLI to install them. Run this command **from the root folder of your project** (the folder you open your agent in):

```bash
npx skills add PragmaticFlow/NBomber.AI.Skills
```

To see the skills in the repo without installing them, add `--list`:

```bash
npx skills add PragmaticFlow/NBomber.AI.Skills --list
```

You can also install the skills by hand. Clone the [NBomber.AI.Skills](https://github.com/PragmaticFlow/NBomber.AI.Skills) repo, copy the `skills/nb-core` and `skills/nb-http` folders into your agent's skills folder, then delete the clone.

### Step 2: Check the install

Once installation is complete, restart your coding agent. It needs a fresh session to discover the newly installed skills.Then ask the agent which skills it has. It should list `nb-core` and `nb-http`. In Claude Code, you can also type `/` and find them in the list.

### Step 3: Ask in your own words

The agent loads the right skill automatically. Some examples:

- "check the setup of my NBomber project"
- "review my NBomber test in LoadTests/Program.cs"
- "write an NBomber scenario that logs in and then gets the user profile"

In agents that support slash commands, such as Claude Code, you can also start a skill directly with `/nb-core` or `/nb-http`.

## Write a new test

Let's see what this looks like in practice.

Suppose you're testing an API that requires authentication. You want each virtual user to log in first, obtain a JWT token, and then use that token to request their profile.

A simple request to an AI agent would be:

> write an NBomber scenario that logs in and then gets the user profile

With the skills installed, the agent makes the new code pass every check. For this request, it:

- creates one `HttpClient` with `Http.CreateDefaultClient()`, outside the scenario lambda, and shares it between all virtual users,
- sends the login body with `WithJsonBody`, and reads the JSON response with `SendRequest<T>`,
- sends the JWT token with each request in the `Authorization` header, instead of changing `DefaultRequestHeaders` of the shared client,
- checks that the login response really contains a token, so that the next step doesn't run with an empty value,
- asks you which compression the real clients use, instead of silently keeping the default,
- turns on server garbage collection in the project.

The result looks like this:

```csharp
record LoginResult(string Token);

var httpClient = Http.CreateDefaultClient();   // one client for all virtual users

var scenario = Scenario.Create("user_profile", async context =>
{
    // log in once per virtual user, then reuse the token in every iteration
    if (!context.ScenarioInstanceData.ContainsKey("jwt_token"))
    {
        await Step.Run("login", context, async () =>
        {
            var request = Http.CreateRequest("POST", "https://nbomber.com/api/login")
                              .WithJsonBody(new { login = "user", password = "pass" });

            var response = await httpClient.SendRequest<LoginResult>(request);
            if (response.IsError)
                return response;

            var token = response.Payload.Value.Data?.Token;            

            context.ScenarioInstanceData["jwt_token"] = token;   // keep the token for the next iterations
            return response;
        });
    }

    await Step.Run("get_profile", context, async () =>
    {
        var token = (string)context.ScenarioInstanceData["jwt_token"];

        var request = Http.CreateRequest("GET", "https://nbomber.com/api/profile")
                          .WithHeader("Authorization", $"Bearer {token}");   // this token goes only with this request

        return await httpClient.SendRequest(request);
    });

    return Response.Ok();
});
```

## Review an existing test

Writing a new test is only half the story. What if you already have a load test that works, but you're not sure whether it's configured correctly?

That's another thing NBomber AI Skills can help with.

Let's ask the agent to review an existing test:

> review my NBomber test in LoadTests/Program.cs

The agent runs every nb-core and nb-http check and reports each one as passed or failed. For each failed check, it shows the file and the line, explains the problem, and proposes the exact change. **It doesn't change your code until you agree.**

Here is an example of a report for a test that has some typical problems:

```text
nb-core
  1. Server garbage collection         FAILED  LoadTests.csproj
     ServerGarbageCollection is missing. Add it and ConcurrentGarbageCollection.
  2. Useful warm-up                    passed  (default 30 seconds)
  3. No unnecessary IsError checks     passed

nb-http
  1. Http.CreateDefaultClient()        FAILED  Program.cs:14
     new HttpClient() has no connection lifetime and no load-testing settings.
  2. JSON bodies use WithJsonBody      FAILED  Program.cs:22
     Content-Type set with WithHeader is dropped, so the API returns 415.
  4. HttpClient is reused              FAILED  Program.cs:18
     A new client on every iteration: extra TCP/TLS handshakes and socket exhaustion.
  6. SendRequest, not Http.Send        FAILED  Program.cs:25
     Http.Send is obsolete (CS0618). Use httpClient.SendRequest(request).
  7. Compression                       info
     No compression. Do your real clients send Accept-Encoding?
  ...
```

Notice that the agent doesn't just flag problems. It points to the exact file and line, explains why something is wrong, and suggests a concrete fix. You stay in control of the changes and decide which recommendations to apply.

## Keep the skills up to date

NBomber is evolving, and the skills will evolve with it. We'll keep adding checks and updating the existing instructions as the library changes. To get the latest versions, use these commands:

| Command | What it does |
|---|---|
| `npx skills check` | Checks whether updates are available. |
| `npx skills update` | Updates the installed skills. |
| `npx skills remove nb-core nb-http` | Removes the skills. |

## What's next?

This is the first release of NBomber AI Skills, and we plan to add skills for more protocols. The skills are open source under the MIT license. If the agent gives you wrong advice, or you have an idea for a new check, please let us know on [GitHub](https://github.com/PragmaticFlow/NBomber.AI.Skills/issues).

Thank you for being part of the NBomber community!

Happy load testing!
