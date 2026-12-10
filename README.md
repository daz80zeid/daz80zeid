<picture>
  <source media="(prefers-color-scheme: dark)" srcset="banner-dark.svg">
  <img src="banner-light.svg" alt="Dzmitry Zubakin. Senior Product Engineer, Munich, Germany" width="100%">
</picture>

I build the parts of a product that have to survive real use: interrupted setups,
integrations that fail halfway, edits made as the connection drops. 6+ years across
web, mobile, backend and AWS, now at **Tools for Humanity**.

[zubakin.dev](https://zubakin.dev) · [LinkedIn](https://www.linkedin.com/in/dzmitry-zubakin/) · [CV](https://zubakin.dev/Dzmitry_Zubakin_CV.pdf)

## At work

I build the software around a device that operators order, set up and keep
running: self-service scheduling, device setup and updates on web and React
Native, and enterprise controls for verification policies and access. I also work
on the engineering side of delivery: test migration, CI that selects suites by
what changed, and faster linting.

Since 2023 my scope grew from operator-facing UI to end-to-end workflows, device
operations APIs, and shared services and CI across products.

## Selected results

| What | Before | After |
| --- | --- | --- |
| Key-page LCP ([case](https://zubakin.dev/work/performance)) | ~5.5 s | ~2.1 s |
| CI wall time, compared runs | 17 min 52 s | 12 min 34 s |
| Monorepo lint in CI (ESLint to Oxlint) | 5 min 42 s | 2 min 10 s |
| Local component tests, median, controlled benchmark | 94 s | 33 s |

## Building now

<table>
  <tr>
    <td width="46%">
      <a href="https://zubakin.dev/work/dumka"><img src="https://zubakin.dev/projects/dumka/lesson-board.jpg" alt="A lesson board in Dumka"></a>
    </td>
    <td>
      <b>Dumka</b> (alpha): a real-time whiteboard for one-to-one lessons, on
      Cloudflare Workers and Durable Objects with Excalidraw as the drawing engine.
      <br><br>
      Saved means stored. A dropped connection loses nothing. Access follows the board.
      <br><br>
      <a href="https://zubakin.dev/work/dumka">How it's built</a> ·
      <a href="https://dumka-board.app">Open app</a>
    </td>
  </tr>
</table>

## How I work with AI agents

Agents work inside a harness I maintain: written repository rules, lint and type
gates, and separate roles for planning, execution, review and visual testing.
I decide the design, read the diff and try the real flow myself.
[More on zubakin.dev](https://zubakin.dev/#ai)

## Stack

**At work:** TypeScript · React · React Native · Next.js · Node.js · GraphQL · PostgreSQL · AWS  
**On Dumka:** TanStack Start · Hono · Cloudflare Workers · Durable Objects · D1 · R2  
**Quality:** Vitest · Playwright · Storybook · Oxlint · GitHub Actions · Datadog · PostHog

<sub>Most of my code lives in private repositories. The write-ups are on
<a href="https://zubakin.dev">zubakin.dev</a>.</sub>
