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

- How to find other people to work together?

  You can check out this [GitHub Discusions](https://github.com/vuejs-translations/guidelines/discussions) to find the ongoing translation or create a new one.

- How to set up a CI/CD strategy with Netlify?

  Usually, just reusing the [config](https://github.com/vuejs/docs/blob/main/netlify.toml) from the original English repo would be OK. However, you can still manually set them up in other ways which are mentioned on their [docs](https://docs.netlify.com/site-deploys/overview/).

  Another notable thing is the static routing setup about the [`_redirects`](https://github.com/vuejs/docs/blob/main/src/public/_redirects) and the [`_headers`](https://github.com/vuejs/docs/blob/main/src/public/_headers). Please double-check whether it's suitable for your scenarios and deployment environment. For more information, here are the [docs](https://docs.netlify.com/routing/overview/). Also, don't forget to modify the [`CNAME`](https://github.com/vuejs/docs/blob/main/src/public/CNAME) to your own CNAME appropriately.

- How to translate the VitePress theme behind the docs?

  You can edit all of them via the VitePress [config file](https://github.com/vuejs/docs/blob/main/.vitepress/config.ts), including `title`, `description`, and the `nav`, `sidebar`, `i18n` fields in `themeConfig`.

  For setting up `themeConfig.i18n`, there is a general [template](https://github.com/vuejs/theme/blob/b3fdf859218e7e541ecfd8f3142c123f12281299/demo/.vitepress/config.js#L354:L388)

  For all the above, there is also a Chinese config as an [example](https://github.com/vuejs-translations/docs-zh-cn/blob/main/.vitepress/config.ts) you can refer to.

- How to organize people to translate articles together by GitHub issues, PRs, and projects?

  (WIP https://github.com/vuejs-translations/docs-zh-cn/issues/8)

- How to sync up from the English docs?

  (WIP 协作指南 -> 如何定期同步最新的翻译等网站改动)

- How to deploy your docs easily?

  You can choose any mainstream services, like GitHub Pages, Netlify, etc.

  And here is a GitHub Action config file for the Chinese doc site as an [example](https://github.com/vuejs-translations/docs-zh-cn/blob/main/.github/workflows/deploy.yml) to refer to.

## Other suggestions

- You can consider adding an issue template. Here is the bug report issue template for the Chinese doc site as an [example](https://github.com/vuejs-translations/docs-zh-cn/blob/main/.github/ISSUE_TEMPLATE/bug_report.yaml) to refer to.
- You can consider adding some credits for contributors. Here is the credit image generator for Chinese doc site as an [example](https://github.com/ShenQingchuan/github-contributor-svg-generator) to refer to.
- You can create a PR back to the [translations](https://vuejs.org/translations/) index page to add a link to your doc site once it's completed.

<details>
<summary>a diagram by @veaba</summary>

![diagram-docs-zh-cn](https://user-images.githubusercontent.com/8652596/185786106-9778b284-4649-46f0-9022-a82c3258bde2.svg)


<!-- maybe we neet svg, mermaid can not click the links in Github.  -->

```mermaid
graph TD
    start[Start] -->|Apply| container(Maintainer) --> |Clone| clone(vuejs/docs)
    clone --> update{Has upstream repo <br> been updated?}
    update --> |yes| bese1(Pull upstream update) --> |Best prctice| best2(Automatic pull + manual merged)
    update --> |no| translate(Translate) --> |Best pritice| best3(Chapter Request Lists)
    translate --> review(Review) --> |Best pritice| best4(Projects Tracking)
    review --> merged(Merged)
    merged --> deploy(Deploy) --> |Best pritice| best5(Best pritice: netlify.com)
    deploy --> done(Done) --> |Apply for a subdomain of vuejs-translations org| best6(like: cn.vuejs.org)
    deploy --> |redeploy| update
    done --> EDN(End)
    click container "https://github.com/vuejs-translations/guidelines/discussions"
    click clone "https://github.com/vuejs-translations/docs-zh-cn"
    click bese1 "https://github.com/vuejs-translations/docs-zh-cn/pull/122/files"
    click bese2 "https://github.com/vuejs-translations/docs-zh-cn/blob/main/scripts/sync.js"
    click bese3 "https://github.com/vuejs-translations/docs-zh-cn/issues?q=is%3Aissue+is%3Aclosed++%E7%BF%BB%E8%AF%91"
    click bese4 "https://github.com/vuejs-translations/docs-zh-cn/projects?query=is%3Aclosed&type=classic"
    click bese5 "https://www.netlify.com/"
    click bese6 "https://cn.vuejs.org/"

```
</details>