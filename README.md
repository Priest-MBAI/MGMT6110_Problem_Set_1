# TICK

A web app that shows a postgraduate student 1 thing: the task to do next, by when, and the first 3 steps. I built it for MGMT 6110 at SMU. I had never read React before.

[Open the app](https://mgmt-6110-problem-set-1.vercel.app)

## What is real, and what is a sample

| On the screen | Source |
|---|---|
| Bus arrivals | Real and live, from LTA DataMall |
| The student, the tasks, the deadlines and the weightings | Samples that I made up. The school does not publish them as data |

## What I learned

**TICK does not rank the tasks yet.** It shows the first open task in the file. It looks right only because the most urgent one is at the top. I opened the code and did not see it. I found it only when I wrote about the project.

The rule that it needs: the nearest deadline first, then the higher weighting, then the longer work.

My full notes are in [REFLECTION.md](REFLECTION.md), [assessment.md](assessment.md) and [predictions.md](predictions.md). All my prompts are in [prompts.md](prompts.md).

## Run it

```bash
npm install
npm run dev
```

It opens on port 3000. The bus times come from `api/arrivals.js`, which runs on Vercel and needs an `LTA_ACCOUNT_KEY` there.

Built with React, Vite and Google AI Studio. The live page uses Microsoft Clarity and Disqus, which set cookies.
