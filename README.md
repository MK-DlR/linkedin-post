<a id="readme-top"></a>

<!-- PROJECT SHIELDS -->
<!--
*** I'm using markdown "reference style" links for readability.
*** Reference links are enclosed in brackets [ ] instead of parentheses ( ).
*** See the bottom of this document for the declaration of the reference variables
*** for contributors-url, forks-url, etc. This is an optional, concise syntax you may use.
*** https://www.markdownguide.org/basic-syntax/#reference-style-links
-->

[![Contributors][contributors-shield]][contributors-url]
[![Forks][forks-shield]][forks-url]
[![Stargazers][stars-shield]][stars-url]
[![Issues][issues-shield]][issues-url]
[![project_license][license-shield]][license-url]
[![LinkedIn][linkedin-shield]][linkedin-url]

<!-- PROJECT LOGO -->
<br />
<div align="center">
  <a href="https://github.com/MK-DlR/linkedin-post">
    <img src="images/logo.png" alt="Logo" width="80" height="80">
  </a>

<h3 align="center">LinkedIn Post Drafter</h3>

  <p align="center">
    A Claude Code skill that drafts a LinkedIn project post from a GitHub README, and asks you for what the README can't tell it.
    <br />
    <a href="https://github.com/MK-DlR/linkedin-post"><strong>Explore the docs »</strong></a>
    <br />
    <br />
    <a href="https://github.com/MK-DlR/linkedin-post/issues/new?labels=bug&template=bug-report---.md">Report Bug</a>
    &middot;
    <a href="https://github.com/MK-DlR/linkedin-post/issues/new?labels=enhancement&template=feature-request---.md">Request Feature</a>
  </p>
</div>

<!-- TABLE OF CONTENTS -->
<details>
  <summary>Table of Contents</summary>
  <ol>
    <li>
      <a href="#about-the-project">About The Project</a>
      <ul>
        <li><a href="#built-with">Built With</a></li>
      </ul>
    </li>
    <li>
      <a href="#getting-started">Getting Started</a>
      <ul>
        <li><a href="#prerequisites">Prerequisites</a></li>
        <li><a href="#installation">Installation</a></li>
        <li><a href="#notes">Notes</a></li>
      </ul>
    </li>
    <li>
      <a href="#usage">Usage</a>
      <ul>
        <li><a href="#how-to-use-the-skill">How to Use the Skill</a></li>
        <li><a href="#what-it-asks-and-returns">What It Asks and Returns</a></li>
      </ul>
    </li>
    <li><a href="#roadmap">Roadmap</a></li>
    <li><a href="#contributing">Contributing</a></li>
    <li><a href="#license">License</a></li>
    <li><a href="#contact">Contact</a></li>
    <li><a href="#acknowledgments">Acknowledgments</a></li>
  </ol>
</details>

<!-- ABOUT THE PROJECT -->

## About The Project

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Built With

- [![Claude Code][Claude-Code]][Claude-Code-url]
- [![Markdown]][Markdown-url]

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- GETTING STARTED -->

## Getting Started

To add the skill to your own Claude Code, follow these steps.

### Prerequisites

- [Claude Code](https://claude.com/claude-code)

### Installation

1. Clone the repo into your Claude Code skills folder
   ```sh
   git clone https://github.com/MK-DlR/linkedin-post.git ~/.claude/skills/linkedin-post
   ```
   This makes the skill available in every project. To use it in one project only, clone it into that project's `.claude/skills/linkedin-post` folder instead.
2. Open Claude Code. The skill shows up as `/linkedin-post` (start a new session if it doesn't).

### Notes

- Skill file: `SKILL.md` holds the instructions Claude follows
- Reads: the project's README, from a file path or a GitHub link
- Writes: nothing. The draft appears in the chat for you to copy
- Asks before: writing the draft. It asks why you built the project, one tech decision, which Roadmap items to mention, and anything the README is missing
- Works best with READMEs based on [Othneil Drew's Best README Template](https://github.com/othneildrew/Best-README-Template), since it looks for sections like About The Project, Built With, Usage and Roadmap
- To get drafts in your own voice, paste one of your LinkedIn posts into the example post slot in the Tone section of `SKILL.md`

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- USAGE EXAMPLES -->

## Usage

A Claude Code skill that drafts a LinkedIn project post from a GitHub README, and asks you for what the README can't tell it.

A skill built for my own workflow, to turn a project README into a LinkedIn post without starting from a blank page. It pulls the title, description, main tech stack, features, links and screenshot from the README, asks you for the parts a README doesn't cover, then writes a draft that follows a simple structure: a hook, what the project does, the tech and one decision behind it, next steps, and a closing question with links.

### How to Use the Skill

1. In Claude Code, type `/linkedin-post` followed by a README's file path or GitHub link
   - Without one, the skill asks for it
2. Answer its questions: why you built the project, one interesting tech decision, which Roadmap items to mention, and anything the README is missing
3. Review the draft, and ask for changes until you're happy with it
4. Attach the image it points out, and post it

### What It Asks and Returns

- Waits for your answers before writing anything
- If you can't remember why you made a tech choice, suggests another decision you can explain
- Names only the main pieces of the tech stack: the language, frontend, backend and database
- Never invents results or reasons, and never uses hype
- Returns a draft post and tells you which image to attach

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- ROADMAP -->

## Roadmap

- [ ] Support update posts, for changes to an existing project

See the [open issues](https://github.com/MK-DlR/linkedin-post/issues) for a full list of proposed features (and known issues).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- CONTRIBUTING -->

## Contributing

As this is a personal project, it is currently not open for contributions.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Top contributors:

<a href="https://github.com/MK-DlR/linkedin-post/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=MK-DlR/linkedin-post" alt="contrib.rocks image" />
</a>

<!-- LICENSE -->

## License

Distributed under the MIT License. See `LICENSE.txt` for more information.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- CONTACT -->

## Contact

Adrien Newman - [@MK_DlR](https://twitter.com/MK_DlR) - adriennewman92@gmail.com

Project Link: [Repository](https://github.com/MK-DlR/linkedin-post)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- ACKNOWLEDGEMENTS -->

## Acknowledgements

- [Skill Icon](https://icons8.com/icon/0TvZuRZKQu88/critical-thinking) by [Icons8](https://icons8.com/)
- Adapted from [Othneil Drew's Best README Template](https://github.com/othneildrew/Best-README-Template), modified for Claude Code skills

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<p align="center"><img src="images/cabaret.gif" alt="Majima in a tuxedo at the cabaret"></p>

<!-- MARKDOWN LINKS & IMAGES -->
<!-- https://www.markdownguide.org/basic-syntax/#reference-style-links -->

[contributors-shield]: https://img.shields.io/github/contributors/MK-DlR/linkedin-post.svg?style=for-the-badge
[contributors-url]: https://github.com/MK-DlR/linkedin-post/graphs/contributors
[forks-shield]: https://img.shields.io/github/forks/MK-DlR/linkedin-post.svg?style=for-the-badge
[forks-url]: https://github.com/MK-DlR/linkedin-post/network/members
[stars-shield]: https://img.shields.io/github/stars/MK-DlR/linkedin-post.svg?style=for-the-badge
[stars-url]: https://github.com/MK-DlR/linkedin-post/stargazers
[issues-shield]: https://img.shields.io/github/issues/MK-DlR/linkedin-post.svg?style=for-the-badge
[issues-url]: https://github.com/MK-DlR/linkedin-post/issues
[license-shield]: https://img.shields.io/github/license/MK-DlR/linkedin-post.svg?style=for-the-badge
[license-url]: https://github.com/MK-DlR/linkedin-post/blob/main/LICENSE.txt
[linkedin-shield]: https://img.shields.io/badge/-LinkedIn-black.svg?style=for-the-badge&logo=linkedin&colorB=555
[linkedin-url]: https://linkedin.com/in/adrien-newman

<!-- Shields.io badges. You can a comprehensive list with many more badges at: https://github.com/inttter/md-badges -->

[Claude-Code]: https://img.shields.io/badge/Claude_Code-D97757?style=for-the-badge&logo=claude&logoColor=white
[Claude-Code-url]: https://claude.com/claude-code
[Markdown]: https://img.shields.io/badge/Markdown-000000?style=for-the-badge&logo=markdown&logoColor=white
[Markdown-url]: https://www.markdownguide.org/
