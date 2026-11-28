
# Legal issues in the age of AI ...

As the development of Claude Code progressed during the autumn of 2026,
I started thinking about what this could mean for the software industry.
Would it trigger massive layoffs if anyone could suddenly build complex software?

To explore this, I started a small project focused on vector graphics--specifically
looking at the technology that originally brought them to the general public:
Adobe PostScript, which is both trademarked and copyrighted. An idea was born
to build my own implementation first, and then compare the outcome against Ghostscript,
the long-standing, partly open-source clone licensed under the AGPL--but
only after my own implementation was finished. We did finish it as a
book about the development: [dscript](./book.pdf).

Rather than the usual workflow where the human guides the AI, we reversed the
roles for this experiment: Claude took the lead in directing the build,
while I provided input along the way.

I began this project right before similar controversies started making
headlines--most notably the ArtCraft issue ...


## ... The ArtCraft and the Adobe Creative Cloud question

Adobe has not issued (2026-11-28) a formal public response or lawsuit targeting ArtCraft--the free,
open-source suite of Creative Cloud clones (like PhotoCraft and FilmCraft) built in
Rust using AI in October 2026.
[1](https://www.youtube.com/watch?v=TQSnCBzgeeU),
[2](https://petapixel.com/2026/10/07/someone-rebuilt-free-open-source-versions-of-photoshop-premiere-and-lightroom-using-ai/),
[3](https://www.tiktok.com/@reachfilms/video/7695129844903890189)


### Key Points

Instead of making a direct counter-move against ArtCraft,
Adobe's position revolves around a few key fronts:

* No public legal action yet: While commentators have pointed to potential trade dress,
  patent, and terms-of-service issues around "clean-room" AI reimplementations,
  Adobe hasn't publicly sued or issued a statement on ArtCraft. Analysts also note the PR
  risk for Adobe after its $150 million U.S. Department of Justice settlement over
  subscription cancellation practices.
  [1] (https://www.linkedin.com/posts/rorycanavan_adobe-settled-a-150-million-lawsuit-in-march-activity-7516078388168740864-7N28),
  [2] (https://github.com/storytold/artcraft/issues/2016),
  [3] (https://finance.biggo.com/news/3969ffe0-e181-451e-8cc7-f21136f246ed),
  [4] (https://mergesociety.com/latest/adobe-in-trouble-after-a-developer-reverse-engineered-its-creative-suite),
  [5] (https://www.youtube.com/watch?v=TQSnCBzgeeU),
  [6] (https://www.tiktok.com/@reachfilms/video/7695129844903890189)

* Free tiers and AI tools: Adobe already offers free entry points--such as free daily generations on Adobe Firefly
  and free trials for apps like Illustrator and Acrobat Pro--while leaning on paid Creative Cloud plans and AI
  add-ons for full professional workflows.
  [1] (https://www.adobe.com/products/firefly.html),
  [2] (https://www.adobe.com/acrobat/free-trial-download.html),
  [3] (https://www.adobe.com/products/illustrator/free-trial-download.html)

* Reliability and ecosystem gap: Early testers noted that ArtCraft's apps are rough alpha/experimental
  builds with missing formats, file-compatibility gaps, and no enterprise support or SLAs--areas where
  Adobe's mature tools and file ecosystems still hold an advantage.
  [1] (https://www.youtube.com/watch?v=_pojeQDbt5Q),
  [2] (https://medium.com/predict/artcraft-adobe-clones-end-of-subscription-793cfcf8080e),
  [3] (https://www.youtube.com/watch?v=TQSnCBzgeeU),
  [4] (https://www.linkedin.com/posts/rorycanavan_adobe-settled-a-150-million-lawsuit-in-march-activity-7516078388168740864-7N28)




### Legal Analysis: AI-Built Software Clones in the EU and U.S.

While U.S. law treats software cloning largely through contract enforcement and fair use,
European Union legislation establishes statutory rights to study and reimplement software
functionality that cannot be overridden by Terms of Service. However, AI-driven cloning
still faces significant legal hurdles across both jurisdictions in patent law, trade dress,
and AI training compliance.

Below is a breakdown comparing U.S. and EU legal frameworks and judicial practices
regarding AI-built software clones.


#### 1. Copyright and the "Clean-Room" Defense

*European Union Legislation & Practice*

* Protection of expression, not function. Under Directive 2009/24/EC
  (the EU Software Directive, Article 1(2)), copyright protects the
  written source and object code of a program, but explicitly excludes
  the underlying ideas, principles, logic, and algorithms.
  [1](https://cms.law/en/gbr/legal-updates/sas-v-wpl-who-dares-loses),
  [2](https://www.legal500.com/intelligence/european-union/intellectual-property/software-functionality-or-language-not-protected-says-ecj)

* The SAS Institute precedent. In the landmark ruling SAS Institute Inc.
  v. World Programming Ltd (Case C-406/10), the Court of Justice of the
  European Union (CJEU) ruled that neither a program's functionality,
  its programming language, nor the format of its data files are protected
  by copyright. Replicating what a program does without accessing or
  copying its source code is lawful.
  [1](https://eur-lex.europa.eu/LexUriServ/LexUriServ.do?uri=CELEX:62010CJ0406:EN:HTML),
  [2](https://en.wikipedia.org/wiki/SAS_Institute_Inc_v_World_Programming_Ltd),
  [3](https://www.legal500.com/intelligence/european-union/intellectual-property/software-functionality-or-language-not-protected-says-ecj)

* Decompilation limits. Under Article 6 of Directive 2009/24/EC, decompiling
  object code without permission is strictly limited to achieving interoperability
  with an independently created program. You cannot decompile an app merely to
  build a competing clone.
  [1](https://link.springer.com/article/10.1007/s40319-021-01120-3),
  [2](https://www.promleeblog.com/en/blog/post/484-rea-reverse-engineering-law-ethics),
  [3](https://cms.law/en/gbr/legal-updates/sas-v-wpl-who-dares-loses)

*United States Legislation & Practice*

* Idea-expression dichotomy. Under 17 U.S.C. § 102(b), copyright does not extend to
  any idea, procedure, process, system, or method of operation.
* Clean-room engineering. Historically, U.S. developers isolated "Team A" (who
  analyzed original software) from "Team B" (who wrote new code from functional specs).
  With AI agents, clean-room separation is compromised because LLMs are trained on
  massive public code repositories, making it difficult to prove the AI did not
  output memorized proprietary code.

*Ownership of AI-Generated Clone Code*

* Human authorship requirement. Both the U.S. Copyright Office and EU national courts
  require human intellectual creation for copyright protection. Purely AI-generated
  code lacks copyright protection, meaning creators of AI clones cannot stop others
  from copying their software.


#### 2. Terms of Service (ToS) and Reverse Engineering


| Legal Aspect | European Union | United States |
|--------------|----------------|---------------|
| Observing & Testing |	Protected by statute. Under Article 5(3) of the Software Directive, any lawful user may observe, study, or test a program to understand its underlying ideas. |	Governed by contract. Permitted under copyright fair use (Sega v. Accolade), but easily restricted by private licenses.|
| Contract Overrides (ToS) | Null and void. Under Article 8 of Directive 2009/24/EC, any EULA or ToS clause prohibiting observation, testing, or interoperability decompilation is legally void. | Generally enforceable. Following Bowers v. Baystate Technologies, U.S. courts routinely uphold EULA bans on reverse engineering as valid breach-of-contract claims.|
| Anti-Circumvention | Article 7(1)(c) of Directive 2009/24/EC prohibits cracking technical copy-protection devices unless strictly necessary for lawful interoperability. | DMCA (17 U.S.C. § 1201) strictly prohibits bypassing technological protection measures, with a narrow interoperability exception under § 1201(f).|

* Practical takeaway. In the EU, Adobe's Terms of Use prohibiting users from studying
  the app's behavior to replicate its ideas are unenforceable. In the U.S., violating
  those exact same terms exposes a developer to breach-of-contract damages.
  [1] (https://www.legal500.com/intelligence/european-union/intellectual-property/software-functionality-or-language-not-protected-says-ecj),
  [2] (https://www.torbengross.com/articles/is-it-legal-to-copy-software)


#### 3. Patent Law (No Clean-Room Safe Harbor)

* Strict liability. Unlike copyright, patent law grants a monopoly over technical
  inventions and processes regardless of how the code was written. Rewriting a
  patented algorithm from scratch in Rust or C++ using AI is still patent infringement.

* EU software patent standards. Under Article 52 of the European Patent Convention (EPC),
  computer programs "as such" are excluded from patentability. However, the European
  Patent Office (EPO) routinely grants patents for "computer-implemented inventions"
  that solve a technical problem with a further technical effect--such as image compression,
  color-space math, video codecs, and rendering pipelines.

* U.S. treble damages risk. U.S. software patents are broader, and AI prompt logs
  instructing an agent to "recreate Feature X from Photoshop" can be used in discovery
  to prove willful infringement, tripling financial damages.
  [1] (https://www.reedsmith.com/our-insights/blogs/technology-law-dispatch/102nbig/clean-room-coding-in-the-age-of-ai-who-owns-the-code/)


#### 4. EU AI Act & Training Data Compliance

* Text and Data Mining (TDM) rules. Under Article 4 of the EU Digital Single Market (DSM)
  Directive (2019/790), AI developers can train models on lawfully accessible code and data
  unless rightsholders explicitly opt out via machine-readable means (like robots.txt or metadata).

* EU AI Act obligations. Under Article 53 of the EU AI Act, providers of General-Purpose AI
  (GPAI) models placed on the EU market must comply with EU copyright opt-outs and publish
  detailed summaries of their training data.

* No U.S.-style Fair Use. As legal analysts at Stibbe emphasize, Europe has no flexible 
  "fair use" defense. If an AI coding agent was trained on proprietary code or scraped
  data in violation of an opt-out, deploying that model or its outputs in the EU carries
  direct regulatory and civil liability.
  [1] (https://www.europarl.europa.eu/RegData/etudes/ATAG/2025/769585/EPRS_ATA(2025)769585_EN.pdf),
  [2] (https://www.gulliksson.se/can-copyright-protected-material-be-used-to-train-ai-models/),
  [3] (https://iapp.org/news/a/the-eu-ai-act-and-copyrights-compliance),
  [4] (https://www.stibbe.com/publications-and-insights/ai-copyright-claims-in-europe-key-considerations)


#### 5. User Interface, Trade Dress, and Unfair Competition

* UI copyright protection. In Bezpečnostní softwarová asociace (Case C-393/09),
  the CJEU ruled that while a graphic user interface (GUI) is not protected under
  the Software Directive, it is protected under general copyright (Directive 2001/29/EC)
  if its layout, icons, and visual arrangement represent the author's own intellectual creation.

* Unfair competition & passing off. Across EU member states (such as Germany's UWG or
  Sweden's Marknadsföringslagen) and under U.S. Lanham Act trade dress rules, slavishly
  imitating a competitor's visual interface, toolbar icons, and branding colors can
  trigger injunctions for misleading consumers or unfairly exploiting a competitor's reputation.

