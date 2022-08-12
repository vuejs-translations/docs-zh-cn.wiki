## Introduction

What do you need to do for the translation?

- translate the content into the target language
- code sync for the website
- necessary code modifications for localization or network issues
- contribute back once you found anything to improve during the maintenance

And it's nice to:

- have a translation convension for your target language
- have a guideline for contributors
- encourage or forward feedbacks to the English docs

## General process

1. Start on the guidelines -> discussion to find other people work together with you.
2. Set up the repo by cloning from `vuejs/docs`. If it's maintained by official team members, it could be in this `vuejs-translations` org.
    - Optionally, it's better to set up a CI/CD to preview the docs for every pull request in the future. (Netlify would be a good choice.)
3. Then you can feel free to start to translate the content.
    - Optionally, it's also recommended to find and encourage more people to join you for the translating and reviewing.
4. After the translation, you still need to keep the docs up-to-date, which is as same important as the translation. A proper long-term syncing & conflict-solving strategy would be recommended.
5. Deploy into a CDN and bind it into a domain. (GitHub Pages would be a good choice.) If it's maintained by official team members, it could be under `*.vuejs.org`.

## Details for each step and recommended tools & platforms

(WIP)

- How to find other people work together?
- How to set up a CI/CD strategy with Netlify?
- How to translate the VitePress theme behind the docs?
- How to organize people translate articles together by GitHub issues, PRs, and projects?
- How to sync up from the English docs?
- How to deploy your docs by GitHub Pages?
- How to deploy your docs by Netlify?

## Other suggestions

(WIP)

<details>
<summary>a diagram by @veaba</summary>
<img src="https://user-images.githubusercontent.com/206848/184356335-f66f71f1-0427-4207-a226-f51dc1bb4962.png" />
</details>