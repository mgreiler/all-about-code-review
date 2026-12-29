# All About Code Review

This is a curated collection of articles, tools, checklists and other awesome resources about code reviews.
For more insights into code reviews go to [awesomecodereviews.com](https://www.awesomecodereviews.com/).

Contributions welcome - especially highlighting how different companies do code reviews.
If you want to suggest a new resource, please open a pull request.

*Last reviewed: December 23, 2026.*

## Contents
- [Company Insights](#company-insights)
- [Code Review Articles](#code-review-articles)
- [Interesting Discussions](#interesting-discussions)
- [Code Review Videos](#code-review-videos)
- [Code Review Tools](#code-review-tools)
- [Emerging code review tools](emerging-code-review-tools.md)
- [Code Review Checklists](#code-review-checklists)
- [Developer Discussions about Code Review](#developer-discussions-about-code-review)
- [Live Code Reviews](#live-code-reviews)
- [Software Failures and Lessons for Change Oversight](#software-failures-and-lessons-for-change-oversight)
- [Initiatives](#initiatives)
- [Practice Code Snippets](#practice-code-snippets)


## Company Insights

How teams approach code review in practice. Older case studies describe practices at the time of publication. See [Risk-based change oversight and AI](#risk-based-change-oversight-and-ai) for the Meta and Zalando risk-based examples.

- [Facebook: Scaling Static Analyses at Facebook](https://discovery.ucl.ac.uk/id/eprint/10084236/)
- [GitLab's Code Review Values](https://handbook.gitlab.com/handbook/engineering/workflow/reviewer-values/)
- [Google: Code review guidelines](https://google.github.io/eng-practices/review/)
- [Google: Focusing on fast code reviews](https://www.michaelagreiler.com/code-reviews-at-google/)
- [Meta: Catching bugs before they land with just-in-time tests (2026)](https://engineering.fb.com/2026/10/29/security/catching-bugs-before-they-land-jittestings-human-on-the-loop-approach-at-full-scale/) — A production deployment of change-specific test generation with human oversight.
- [Microsoft: Enhancing Code Quality at Scale with AI-Powered Code Reviews (2025)](https://devblogs.microsoft.com/engineering-at-microsoft/enhancing-code-quality-at-scale-with-ai-powered-code-reviews/) — Lessons from rolling out an internal AI review assistant across the company's pull requests.
- [Microsoft: Understanding code review best practices](https://www.michaelagreiler.com/code-reviews-at-microsoft-how-to-code-review-at-a-large-software-company/)
- [Netlify: Feedback Ladders to encode review feedback](https://www.netlify.com/blog/2020/03/05/feedback-ladders-how-we-encode-code-reviews-at-netlify/)
- [Palantir: How we do code reviews](https://blog.palantir.com/code-review-best-practices-19e02780015f)
- [PayPal's take on code reviews](https://medium.com/paypal-tech/effective-code-reviews-53d62a203b2f)
- [Plaid Code Review Culture](https://engineering.plaid.com/building-an-inclusive-code-review-culture-at-plaid-ccd4ba601694)
- [Raycast: No code reviews by default](https://www.raycast.com/blog/no-code-reviews-by-default)
- [Shopify: Code Review Superpower](https://shopify.engineering/great-code-reviews)
- [SIG: how we do code reviews](https://medium.com/softwareimprovementgroup/how-we-do-code-reviews-at-sig-6e5189fb1e6c)
- [Squarespace: Creating a Code Review Culture Part 1](https://engineering.squarespace.com/blog/2019/code-review-culture-part-1)
- [Squarespace: Creating a Code Review Culture Part 2](https://engineering.squarespace.com/blog/2019/code-review-culture-part-2)

## Code Review Articles

A selection of practical guidance, research, and perspectives, grouped by the question you are trying to answer. Within each topic, resources are alphabetical.

### Best practices and review workflow

- [20 questions for a valuable code review](https://www.darraghoriordan.com/2021/12/28/21-questiosn-how-to-do-valuable-code-reviews) — A practical set of questions to ask while reviewing.
- [Command Line Code Review](https://blog.jez.io/cli-code-review/) — An alternative to reviewing changes through a web interface.
- [Making Good Code Reviews Better](https://stackoverflow.blog/2019/09/30/how-to-make-good-code-reviews-better/) — Practical guidance on improving the review experience.
- [Using labels to make comments clearer: Conventional Comments](https://conventionalcomments.org/) — A consistent vocabulary for expressing the intent of review feedback.

### Bias and fairness

- [Did gender bias drive code review differences at Facebook?](https://medium.com/inclusion-insights/did-gender-bias-drive-code-review-differences-at-facebook-2e1e4dbd8d62) — A discussion of possible explanations for observed differences.
- [Facebook rejects female engineers' code more often, analysis finds](https://www.theverge.com/2017/5/2/15517302/facebook-female-engineers-gender-bias-studies-report) — Historical reporting on differences in review outcomes.
- [Research study: Gender bias in open source pull requests](https://peerj.com/articles/cs-111.pdf) — Empirical research on gender differences in pull request acceptance.

### Clean code, smells and anti-patterns

- [Code Smells series by Maxi Contieri](https://dev.to/mcsee/series/9470) — Examples of code smells and possible refactorings; use as prompts for discussion rather than rigid rules.

### Open source collaboration and contribution review

- [Building Welcoming Communities](https://opensource.guide/building-community/) — Practices for creating an inclusive contributor community.
- [Conflict management in OSS](https://codeengineered.com/blog/2018/open-source-conflict/) — Reflections on handling conflict in open source.
- [Linus Torvalds rejecting a security fix](https://lkml.org/lkml/2020/6/1/726) — A historical example of contentious review discussion.
- [Open source maintainer guide](https://opensource.guide/best-practices/) — Practical guidance for maintainers.
- [Open source, not open contribution](https://news.ycombinator.com/item?id=25940195) and [the Litestream project](https://github.com/benbjohnson/litestream) — A discussion of maintainers' choices about accepting contributions.
- [SO discussion: unhelpful contribution](https://opensource.stackexchange.com/questions/1556/how-to-react-to-unhelpful-contributions-to-otherwise-unnoticed-projects) — Community perspectives on responding to unwanted changes.
- [Ten simple rules for helping newcomers become contributors to open projects](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1007296) — Research-informed recommendations for welcoming new contributors.
- [The art of closing](https://blog.jessfraz.com/post/the-art-of-closing/) — Reflections on closing issues and pull requests in open source.

### Research and surveys

- [SmartBear historical code review survey (2021)](https://smartbear.com/blog/top-10-insights-on-the-state-of-code-review/) — Historical survey findings; not necessarily representative of current practices.

### Review feedback and collaboration

- [Code Review Guidelines for Humans](https://phauer.com/2018/code-review-guidelines/) — Guidance for making reviews collaborative and constructive.
- [How to Do Code Reviews Like a Human by Michael Lynch](https://mtlynch.io/human-code-reviews-1/) — Techniques that account for the person receiving feedback.
- [How to Give Respectful and Constructive Code Review Feedback](https://www.michaelagreiler.com/respectful-constructive-code-review-feedback/) — Practical advice for phrasing feedback.
- [Interpersonal conflicts in code reviews](https://arxiv.org/pdf/2201.05425.pdf) — Empirical research into conflicts during review.
- [Satirical post about how to make code reviews soul crushing](https://daedtech.com/how-to-use-a-code-review-to-execute-someones-soul/) — A humorous illustration of destructive review behavior.
- [Unlearning Toxic Behaviors in a Code Review Culture by Sandya Sankarram](https://medium.com/@sandya.sankarram/unlearning-toxic-behaviors-in-a-code-review-culture-b7c295452a3c) — Recognizing and countering harmful feedback practices.

### Risk-based change oversight and AI

- [Martin Fowler: Fragments, April 2, 2026](https://www.martinfowler.com/fragments/2026-04-02.html) — Reflections on cognitive debt and preserving understanding when agents generate software.
- [Meta: Automating Low-Risk Code Review with RADAR (2026)](https://arxiv.org/abs/2605.30208) — Industry study of a layered low-risk review and landing process: eligibility checks, risk calibration, automated review and deterministic checks.
- [Meta: Diff Risk Score — AI-driven risk-aware software development (2025)](https://engineering.fb.com/2025/08/06/developer-tools/diff-risk-score-drs-ai-risk-aware-software-development-meta/) — Estimates incident risk for code changes to inform proportionate safeguards, reviewer selection and release decisions.
- [SCOPE: A Staged Change Oversight Model for Agentic Development (2026)](https://michaelagreiler.com/scope/) — Adjust the type and depth of oversight based on change risk, alignment and the need for human understanding.
- [Zalando: Agentic Engineering at Zalando — Risk-based PR approval (2026)](https://engineering.zalando.com/posts/2026/08/agentic-engineering-at-zalando-a-snapshot.html#risk-based-pr-approval) — Classifies change risk using incident-informed rules, auto-approves eligible low-risk changes and preserves human judgment where necessary.

### Small and focused pull requests

- [Breaking up code](https://softwareengineering.stackexchange.com/questions/244688/breaking-up-classes-and-methods-into-smaller-units) — Discussion of decomposing large changes.
- [Planning Fallacy: Why we underestimate work](https://thedecisionlab.com/biases/planning-fallacy) — The cognitive bias behind overly optimistic estimates.
- [Shrinking Code Reviews](https://alexgaynor.net/2015/dec/29/shrinking-code-review/) — Practical advice for reviewing smaller changes.
- [Splitting PRs](https://www.thedroidsonroids.com/blog/splitting-pull-request) — Git strategies for breaking up large pull requests.
- [Strategies for Small PRs](https://artsy.github.io/blog/2021/03/09/strategies-for-small-focused-pull-requests/) — Approaches to keeping pull requests focused and reviewable.

### Stacked pull requests

- [Stacked Diffs: Keeping Phabricator Diffs Small by Kurtis Nusbaum](https://kurtisnusbaum.medium.com/stacked-diffs-keeping-phabricator-diffs-small-d9964f4dcfa6) — How a stacked workflow can keep dependent changes small.
- [Stacked Pull Request Tools](https://roman.pt/posts/large-pull-requests/) — A discussion of dealing with large pull requests and supporting tools.
- [Stacked Pull Requests — The Complete Guide for Developers (Awesome Code Reviews)](https://www.awesomecodereviews.com/best-practices/stacked-prs/) — A practical guide to splitting larger features into dependent pull requests, managing the Git workflow and keeping stacks up to date.
- [Stacked Pull Requests for easier and faster code reviews by Michaela Greiler](https://www.michaelagreiler.com/stacked-pull-requests/) — Why stacked changes can improve the review process.
- [Stacked Pull Requests: Hacker News discussion](https://news.ycombinator.com/item?id=18119570) — Practitioner discussion of stacked-diff and pull request workflows.

### Trunk-based development

- [Code Reviews in Trunk Based Development by Robert Ecker](https://team-coder.com/code-reviews-in-trunk-based-development/) — How review fits into frequent integration on the main branch.

## Interesting Discussions

- [Ask HN: How do you review code?](https://news.ycombinator.com/item?id=11416746)
- [Comprehension Debt: The Hidden Cost of AI-Generated Code (2026 discussion)](https://news.ycombinator.com/item?id=47761005) — Practitioners reflect on review burden and maintaining understanding.

## Code Review Videos

- [10 Tips on How to give respectful code review feedback by Michaela Greiler](https://youtu.be/NNXk_WJzyMI)
- [Agentic AI and Code Reviews: Patterns and Case Studies (AI Summit 2026)](https://videos.itrevolution.com/watch/1233844564/?playlist=event%3AAI+Summit+Fall+2026) — Randy Shoup and Michelle Gill discuss adapting review workflows for agent-generated code (free account required to watch).
- [Amazing Code Reviews: Creating a Superhero Collective by Alejandro Lujan for GOTO 2019](https://www.youtube.com/watch?v=ly86Wq_E18o)
- [Small PRs, Big Impact: The Art and Science of Effective Code Reviews (GOTO 2025)](https://gotopia.tech/articles/359/small-prs-big-impact-art-and-science-of-code-reviews) — Adrienne Braganza Tacke and Saša Jurić discuss focused changes and constructive review feedback.

## Code Review Tools

A single alphabetical list of established review tools, combining human review, AI assistance, automated analysis and supporting infrastructure. The criteria are current availability and credible evidence of sustained adoption (such as customer deployments, marketplace use or established public production use). Tools with early or uncertain maturity are listed separately in [Emerging code review tools](emerging-code-review-tools.md).

- [Codacy](https://www.codacy.com/) — Automated static analysis, code quality and security checks.
- [CodeRabbit](https://coderabbit.ai/) — AI-assisted PR reviews with summaries, inline findings and configurable guidance; provider reports 20,000 customers and publishes [named customer cases](https://www.coderabbit.ai/case-studies). (Upstream #78.)
- [CodeSandbox CI](https://ci.codesandbox.io/) — Builds preview sandboxes for pull requests, so reviewers can examine working changes.
- [CodeScene](https://codescene.com/) — Behavioral code analysis and code health metrics for risky changes, architectural problems and technical debt. [Named customer cases](https://codescene.com/customers), including Carterra, DFDS and StickerApp. (Upstream #67.)
- [Collaborator](https://smartbear.com/product/collaborator/) — Formal peer review for code and documents, with annotations and traceability. The vendor publishes customer experiences. (Contributor source: upstream #67.)
- [contrib-gate](https://github.com/Havertz2/contrib-gate) — GitHub Action and CLI that checks a pull request against a repository’s contribution rules (linked issue, tests, AI-use disclosure, scope) and keeps one checklist comment up to date. A newer project; it is listed on the [GitHub Marketplace](https://github.com/marketplace/actions/contrib-gate).
- [DeepSource](https://deepsource.com/) — Static and AI-assisted quality and security analysis for pull requests. [Vendor customer cases](https://deepsource.com/customers). (Upstream #73.)
- [Gerrit](https://www.gerritcodereview.com/) — Open-source Git code review system.
- [GitHub](https://github.com/) — Repository hosting with pull request review, comments, approvals and branch protection.
- [GitHub code scanning / CodeQL](https://docs.github.com/en/code-security/concepts/code-scanning/code-scanning) — Security analysis integrated with pull requests, the successor to LGTM.com.
- [GitHub scheduled reminders](https://docs.github.com/en/subscriptions-and-notifications/concepts/scheduled-reminders) — Slack notifications for outstanding reviews, replacing the retired Pull Reminders service.
- [HackerOne Code (formerly PullRequest)](https://www.pullrequest.com/about/) — Code review and security assessment combining human expertise and AI.
- [Kodus](https://github.com/kodustech/kodus-ai) — AI-assisted PR review with team-specific rules, model choice and self-hosting; [Brendi's vendor-published deployment case](https://kodus.io/en/how-brendi-cut-review-time-by-70) describes a 25-developer team. (Upstream #88.)
- [Octotree](https://chromewebstore.google.com/detail/octotree-github-code-tree/bkhaagjahfmjljalopjnoealnfndnagc) — Browser extension for code navigation and GitHub review; Chrome Web Store reports 200,000 extension users. (Upstream #41.)
- [Phorge](https://github.com/phorgeit/phorge) — Community-maintained successor to Phabricator, including code review and auditing. An independent instance is documented by [ClusterLabs](https://projects.clusterlabs.org/book/phorge/article/introduction/).
- [Prout: Deploy Reminder](https://github.com/guardian/prout) — Deployment notifications for pull requests; [public Guardian CI activity](https://github.com/guardian/support-frontend/actions/workflows/playwright-smoke.yml) provides evidence of internal adoption (a narrow complementary tool, not a general-purpose code reviewer).
- [Qlty](https://qlty.sh/) — Code quality and coverage checks to flag regressions; the [successor to Code Climate Quality](https://codeclimate.com/legacy/code-climate-quality-is-now-qlty-software). [Marketplace](https://github.com/marketplace/code-climate) shows approximately 8,854 installs, which may include inherited historical installs; [a public user report](https://github.com/qltysh/qlty-action/issues/145) demonstrates Qlty usage. (Upstream #72.)
- [Qovery](https://www.qovery.com/) — Temporary deployment environments for pull requests; reviewers can evaluate actual behavior in addition to the diff. Vendor customer case studies. (Upstream #53.)
- [Review Board](https://www.reviewboard.org/) — Open-source, SCM-independent review tool.
- [Reviewable](https://reviewable.io/) — GitHub pull request review interface.
- [ReviewNB](https://www.reviewnb.com/) — Reviews changes to Jupyter notebooks.
- [RhodeCode](https://rhodecode.com/) — Self-hosted repository management with review workflows; supports multiple version control systems. Vendor reports customer use. (Upstream #67.)
- [Snyk](https://snyk.io/) — Automated source and dependency security checks that supplement code review. Vendor publishes customer cases. (Upstream #74.)
- [Softagram Analyzer](https://softagram.com/en/softagram-analyzer) — Visual reports of the architectural impact of pull requests. The [GitHub Marketplace listing](https://github.com/marketplace/softagram) showed 260 installs.
- [SonarQube Cloud (formerly SonarCloud)](https://www.sonarsource.com/products/sonarqube/cloud/) — Automated code quality and security analysis.
- [StackHawk](https://www.stackhawk.com/) — API security testing during development and CI; complementary to code review. [ITV customer case](https://www.stackhawk.com/customers/itv-automated-api-security-testing-openapi-spec-generation/). (Upstream #75.)
- [Tugboat](https://www.tugboatqa.com/) — Deploy previews for branches and pull requests so reviewers can test actual behavior. [Vendor customer stories](https://www.tugboatqa.com/customer-stories).
- [Veracode](https://www.veracode.com/) — Application-security analysis and risk management that supplements human review. Vendor publishes customer cases. (Upstream #67.)
- [Visual Expert](https://www.visual-expert.com/) — Static analysis of SQL and application code for database-heavy changes. Provider lists customers. (Upstream #67.)
- [What the Diff](https://whatthediff.ai/) — AI-assisted PR descriptions, change summaries and suggested improvements. The provider lists named customer testimonials.

<details>
<summary>Legacy and retired tools (historical context)</summary>

The following products may appear in older articles but are no longer recommended for new adoption:

- [Amazon CodeGuru Reviewer](https://docs.aws.amazon.com/codeguru/latest/reviewer-ug/codeguru-reviewer-availability-change.html) — No new repository associations since November 7, 2025; existing associations can continue. AWS recommends considering Amazon Q Developer or Inspector for relevant capabilities.
- [Atlassian Crucible](https://www.atlassian.com/software/crucible) — New sales ended in May 2025; Atlassian states support and maintenance end May 15, 2028.
- [CodeSee](https://gitkraken.com/press/gitkraken-acquires-codesee-launches-devex-platform) — Acquired by GitKraken in 2024; the original standalone product site is no longer available.
- [CodeStream](https://docs.newrelic.com/eol/2026/05/eol-05-11-26-codestream/) — New Relic's IDE extension reached end-of-life November 5, 2026.
- [LGTM.com](https://github.blog/news-insights/product-news/the-next-step-for-lgtm-com-github-code-scanning/) — Discontinued in favor of GitHub code scanning.
- [Phabricator](https://github.com/phacility/phabricator) — No longer actively maintained upstream since June 2021; see Phorge instead.
- [Pull Reminders / Pull Panda](https://github.blog/changelog/2022-03-23-pull-panda-is-shutting-down/) — Discontinued; use GitHub's built-in reviewer assignment and reminders.
- [Upsource](https://blog.jetbrains.com/upsource/2022/01/31/upsource-end-of-sales-announcement/) — JetBrains stopped new and renewal sales in February 2022 and ended technical support in January 2023.

The original GitRise and Codemindai domains are parked; Kiro's old PR coach, Rubberduck's browser extension and Sider's original review service could not be verified as current offerings. Gitpod Classic moved to Ona; it is primarily development environment infrastructure rather than a dedicated review tool. Those outdated or unverified listings have been removed from the recommendations.

</details>

## Code Review Checklists

- [30+ items for Reviewing Java Code](https://www.java-success.com/30-java-code-review-checklist-items/) A checklist with concrete examples, covering aspects relevant to object-oriented programming.
- [A curated list of code review checklists](https://github.com/mgreiler/awesome-code-review-checklists) Contains code review checklists from General to Language-based (Java, C# etc.)
- [Frontend pull request checklist](https://github.com/sapegin/frontend-pull-request-checklist) This a meta checklist that makes sure you have done all necessary checks before your frontend code goes through a pull request.
- [General Code Review Checklists](https://github.com/mgreiler/code-review-checklist) A language agnostic code review checklist containing all relevant aspects.
- [OWASP Secure Code Review Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secure_Code_Review_Cheat_Sheet.html) — A structured checklist for security-sensitive changes and the kinds of vulnerabilities requiring contextual human judgment.
- [Practical short checklist](https://github.com/ryanmcdermott/code-review-tips): Shows a couple of basic readability/maintainability and security issues to check for.
- [Short Checklist for C#](https://github.com/samuelwill/csharp-code-review-checklist): Highlighting some basic checks.

## Developer Discussions about Code Review

- [Discussion on UX of Google Critique and other code review tools](https://news.ycombinator.com/item?id=19102930)
- [Harvard researchers find AI coding agents shifted the bottleneck to code review (2026 discussion)](https://news.ycombinator.com/item?id=50538303) — Discussion of the role of code review in onboarding, architectural alignment and risk.

## Live Code Reviews

- [Code Review on YouTube for Python](https://youtu.be/Tf70szZwWgA): Small Python game, where the reviewer also uses tests to see how the code works. Part of the review is fixing one bug, and making it Pep 8 conform, as well as fixing static analysis problems.
- [Java code review with a focus on making the code DRY](https://www.youtube.com/watch?v=uD37ZTosqmI): Applying the don't repeat yourself principle during a code review.
- [Live Code Review - CTRE](https://www.youtube.com/watch?v=h1Qf_DYpfqs): Reviewing a compile-time PCRE-compatible regular expression matcher.
- [Live refactoring of React code](https://www.youtube.com/watch?v=CF7uDDDe2BM)
- [Review for/by data scientists](https://pycon.de/archive/2022/talks/a-data-scientist-s-guide-to-code-reviews/)
- [The Most Professional C++ Project I've Ever Reviewed (The Cherno, 2025)](https://www.youtube.com/watch?v=8bNsCBkX_bA) — A real project walkthrough and review.

## Software failures and lessons for change oversight

These incident reports illustrate the consequences of change risk and inadequate validation; they do not establish that code review alone would have prevented the incidents.

- [Cloudflare: November 18, 2025 outage postmortem](https://blog.cloudflare.com/18-november-2025-outage/) — The impact of a configuration change and lessons for failure containment.
- [CrowdStrike: Channel File 291 incident root cause analysis (2024)](https://www.crowdstrike.com/content/dam/crowdstrike/www/en-us/wp/2024/08/Executive-Summary_Root-Cause-Analysis_Channel-File-291.pdf) — Configuration changes, testing gaps and rollout safeguards.
- [Frequent Software Releases, Updates May Injure App Security](https://www.darkreading.com/application-security/frequent-software-releases-updates-may-injure-app-security)

## Initiatives

- [Awesome Code Review Research](https://github.com/mgreiler/awesome-code-review-research) — A collection of research on code review for readers wanting to go beyond practitioner guidance.
- [Code Review in Research by the Oxford Code Review Network](https://github.com/OxfordCodeReviewNet/)

## Practice Code Snippets

- [OWASP WebGoat](https://owasp.org/projects/webgoat/) — Deliberately vulnerable training application for practicing security-oriented code inspection in a controlled environment.
- [Vulnerable code snippets from YesWeHack](https://github.com/yeswehack/vulnerable-code-snippets)

