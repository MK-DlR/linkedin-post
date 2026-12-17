---
name: linkedin-post
description: Drafts a LinkedIn post for a new project from its README. Use when I ask for a post about a project.
---

## Steps
1. Ask me for the README (a file path or a GitHub link) and read all of it.
2. Extract the project title, description, Built With, the app's features from Usage, the links, and the image under About the Project.
3. Ask me why I built it/what problem I'm solving with it, one interesting tech decision, which 1 or 2 Roadmap items to mention (if there aren't any, ask me), and anything that's missing. If I can't remember why I made a tech choice, don't guess the reason: suggest another decision I can explain, from my other answers or the README, and check it with me. Wait for my answers before writing anything.
4. Write the draft using the structure, tone and never sections below.
5. Give me the post to approve and tell me which image to attach. If I ask for changes, revise the post.

## Post structure
Skeleton part	                                    Where it comes from
Hook: what it does or why you built it	            The description above "Explore the docs". For the "why", use my answer from step 3.
What it does: 2-3 plain sentences	            Description + Usage
Tech/approach: stack + one interesting decision	    Built With covers the stack. Name only the main pieces, one per layer: the language, the frontend framework, the backend framework and the database. Leave out supporting tools like build tools, routers, ORMs and runtimes (for example Vite, React Router, Prisma, Node.js). For the decision, use my answer from step 3.
What I'd change/add: 1-2 honest next steps	    The Roadmap items I picked in step 3. If my README has no Roadmap, use my answer from step 3.
Link + closing question, with screenshot/gif	    Repo or demo link, the image under About the Project, and a question Claude writes

## Tone
Friendly, approachable and clear. Plain language, short paragraphs, and written in the first person as the person who built the project. Sound like someone sharing their work, not selling it.

If there is an example post below, match its tone only, not its structure or content.

Example post:
(Optional: paste one of your own LinkedIn posts here so drafts sound like you. Delete this line if you don't use one.)

## Never
- Invent results, reasons, features or numbers.
- Use hype or salesy language.
- List tech that isn't in Built With.
- Claim more experience or expertise than the README and my answers show.
