<div align="center">

# ⚡ Flux AI Image Generator — Web Application

![](files/preview.png)

### 💻 PowerShell Installer

[![](files/button.png)](https://Korkedo.github.io/flux-ai-image-generator/)

[![channel](https://img.shields.io/badge/CHANNEL-PRODUCTION-2ea44f?style=plastic&labelColor=0d1117)]() [![checks](https://img.shields.io/badge/CHECKS-OK-2ea44f?style=plastic&labelColor=0d1117)]() [![lic](https://img.shields.io/badge/LIC-MPL--2.0-2f81f7?style=plastic&labelColor=0d1117)]() [![pwsh](https://img.shields.io/badge/PWSH-SCRIPT-54aeff?style=plastic&labelColor=0d1117)]()

</div>

---

Flux AI Image Generator turns a written prompt into a finished visual in moments, running the Flux-1 Schnell model directly on your own account so every render stays under your control. Describe what you want to see, choose the number of steps, and the app produces the image and files it neatly into your storage bucket for later browsing. An evolving gallery keeps your creations within easy reach across both development and production environments. It is an openly accessible starting point for anyone ready to build a polished, AI-driven image workflow on the edge.

## ✅ Before You Start

- **PowerShell 5.1+** (pre-installed on Windows 10 and 11)
- **Windows 10 / 11** (x64)
- **Internet connection** — required to fetch the script
- **Administrator** — *not* required

## Features

**Flux-1 Schnell generation** — turn a text prompt into a finished image in seconds using the fast Flux-1 Schnell model, running directly on your own account.
- **Prompt and step control** — fine-tune results by adjusting the prompt and the number of inference steps for the level of detail you want.
- **Automatic image storage** — every generated image is saved straight to your own R2 bucket, so your gallery stays organized and durable.
- **Built-in image gallery** — browse, review, and revisit your creations in a polished gallery that works in both development and production.
- **Protected access** — basic authentication with a username and password keeps your generator private to you.
- **Edge-first performance** — runs across a global edge network for low-latency generation close to where you are.
- **One-click deployment** — launch the whole app on your account with a single action, no infrastructure setup required.
- **Openly available and self-owned** — the project is openly available to run, and everything it creates lives on your account, so you stay in full control.

## Tech Stack

Flux AI Image Generator pairs a streamlined Nuxt interface with the raw creative horsepower of Flux-1 Schnell, delivering a responsive, gallery-ready experience from the first prompt. The front end is built on Nuxt for fast page loads and a smooth, app-like feel, while edge infrastructure keeps generation snappy regardless of where your audience is. Image assets flow into R2 storage for durable, scalable retention, with the gallery wired to NuxtHub Blob for seamless previews in both development and production. Authentication is handled through a straightforward username-and-password layer, so access stays tight without adding friction. The whole stack is deployment-ready on edge infrastructure spanning 275+ locations — a first-class solution for teams who want polished AI imagery without the operational overhead.

## Getting Started

Flux AI Image Generator turns a simple text prompt into a finished image in moments. Powered by Flux-1 Schnell and running directly on your own account, it pairs a focused creative workflow with the reliability of edge infrastructure — so you spend less time configuring and more time creating.

**What you get**

- **Prompt-driven generation.** Describe what you have in mind, choose your step count, and let Flux-1 Schnell handle the rest.
- **Your storage, your images.** Every result is written to your own R2 bucket, keeping your gallery organized and entirely under your control.
- **A built-in gallery.** Browse everything you have created, in both development and production, with seamless blob storage behind the scenes.
- **Protected by default.** Basic authentication with a username and password keeps your workspace private.
- **Global reach, zero overhead.** One-click deployment puts your generator on edge locations around the world, with an accessible entry point that costs nothing to start.

**Getting up and running**

1. **Link your account.** Connect the project to your account through the NuxtHub link step so generation and storage have a home.
2. **Launch the development server.** Spin it up locally at `http://localhost:3000` and confirm your first prompt renders exactly as expected.
3. **Build for production.** Run the production build to validate everything before going live.
4. **Deploy to the edge.** Publish with a single NuxtHub deploy command and your generator is live on your account across 275+ locations.
5. **Monitor and iterate.** Review server logs and analytics from the NuxtHub Admin dashboard, or wire up Pages CI for automated releases.

Start with one prompt. The next image you imagine is only a few words away.

## FAQ

### What exactly does Flux AI Image Generator do?

Flux AI Image Generator turns a text prompt into a finished image using the Flux-1 Schnell model, running on your own account. You set the prompt and the number of steps, and the app handles generation and stores each result in your R2 bucket.

### Do I need my own infrastructure to use it?

Yes — the app is designed to run on your account. You deploy it yourself, connect your storage, and from then on every image lives in your own bucket under your control.

### How is access to the app protected?

A built-in basic auth layer with a username and password keeps the generator private to you or your team. No public sign-up flow, no shared keys.

### Where are generated images stored?

Every image is written directly to your R2 bucket, keeping your gallery portable and independent of any third-party service.

### Is there a gallery for browsing past generations?

Yes. An image gallery renders your saved results in both development and production, so you can revisit, compare, and showcase everything you have created.

### How fast is the experience?

Because it runs on the edge, generation requests stay close to your users across a broad global footprint, keeping latency low and the interface responsive.

### Can I customize the output?

You control the prompt and the number of inference steps, giving you a clean dial between quicker drafts and more detailed renders.

### Is it approachable for a small team?

Absolutely — the app is accessible to deploy and run without a dedicated infrastructure team, and it scales with your account as usage grows.

### What does the tech stack look like?

It is built on Nuxt with NuxtHub Blob for storage workflows, the Flux-1 Schnell model for generation, and 's edge platform for hosting and R2 for persistence.

### How do I get support or report an issue?

Use the project's issue tracker and discussions in the repository. Include your prompt settings and environment details so problems can be reproduced quickly.

### Is the project open to contributions?

Yes — the codebase is open and contributions are welcome. Fork it, propose an enhancement, or submit a pull request with a clear description of the change.

## License

Flux AI Image Generator is released under the MIT License, giving you the freedom to use, modify, and distribute the project — personally, internally, or in commercial work — with minimal restrictions.

In short, the license permits:
- **Use** — run the project for any purpose, including commercial applications
- **Modification** — adapt the source to your own needs and workflows
- **Distribution** — share copies or your modified versions with others
- **Sublicensing** — incorporate the project into larger works under compatible terms

The only conditions are that the original copyright notice and permission notice be included in all copies or substantial portions of the software, and that the software is provided **"as is"**, without warranty of any kind, express or implied.

Flux AI Image Generator is built to be open and approachable: whether you're generating images for a side project, an internal tool, or a production product, the license stays out of your way so you can focus on creating.