# Awesome DeAI [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Articles, research, and tools for editing AI-assisted writing, design, and code before publishing.

DeAI is the review and editing you do after an AI tool gives you a draft. In an article, that might mean checking citations and cutting claims the sources don’t support. In a design, it might mean replacing a generic layout with one that serves the task. In code, it means reading the diff and testing the behavior you plan to ship.

## Contents

- [Foundations](#foundations)
- [Spotting AI Writing](#spotting-ai-writing)
- [The Em Dash Debate](#the-em-dash-debate)
- [DeAI Your Writing](#deai-your-writing)
- [Checking Facts, Citations, and Translations](#checking-facts-citations-and-translations)
- [DeAI Your Design](#deai-your-design)
- [DeAI Your Code](#deai-your-code)
- [Spotting AI Images](#spotting-ai-images)
- [Audio, Video, Music, and Transcripts](#audio-video-music-and-transcripts)
- [Detectors and Their Limits](#detectors-and-their-limits)
- [Provenance and Watermarking](#provenance-and-watermarking)
- [Slop at Work](#slop-at-work)
- [Production with AI](#production-with-ai)
- [Evals](#evals)
- [Research](#research)
- [Tools and Skills](#tools-and-skills)
- [Editorial and Community Standards](#editorial-and-community-standards)
- [Essays](#essays)

## Foundations

- [Slop is the new name for unwanted AI-generated content](https://simonwillison.net/2024/May/8/slop/) - Simon Willison on why publishing AI output you haven’t reviewed wastes readers’ time.
- [Slop, the 2025 Word of the Year](https://simonwillison.net/2025/Dec/15/2025-word-of-the-year-slop/) - Merriam-Webster's pick and what it says about where the term went.
- [AI Slop: How Every Media Revolution Breeds Rubbish and Art](https://www.scientificamerican.com/article/ai-slop-how-every-media-revolution-breeds-rubbish-and-art/) - Scientific American places slop in the long history of new media producing junk first.

## Spotting AI Writing

- [Wikipedia: Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) - The field guide by Wikipedia editors. Inflated significance, "stands as a testament", rule-of-three lists and more, with examples.
- [WikiProject AI Cleanup](https://en.wikipedia.org/wiki/Wikipedia:WikiProject_AI_Cleanup) - The editors behind the guide, and how they find and fix AI text at scale.
- [The best guide to spotting AI writing comes from Wikipedia](https://techcrunch.com/2025/11/20/the-best-guide-to-spotting-ai-writing-comes-from-wikipedia/) - TechCrunch on why the Wikipedia guide beats commercial detectors.
- [Here's a handy guide to help you spot AI writing](https://lithub.com/heres-a-handy-guide-to-help-you-spot-ai-writing/) - Literary Hub's read of the same tells, from a writer's point of view.
- [Here's how to spot AI writing, according to Wikipedia editors](https://the-decoder.com/heres-how-to-spot-ai-writing-according-to-wikipedia-editors/) - Short summary of the main patterns.

## The Em Dash Debate

- [What Em Dashes Say About AI Writing and Us](https://every.to/learning-curve/what-em-dashes-say-about-ai-writing-and-us) - Every on how the em dash came to be read as a sign of AI authorship.
- [Is This a ChatGPT Hyphen or Just Good Writing?](https://www.bloomberg.com/opinion/articles/2025-03-26/is-this-a-chatgpt-hyphen-or-just-good-writing) - Bloomberg Opinion on the em dash as an AI tell.
- [Are Em Dashes Really a Sign of AI Writing?](https://www.rollingstone.com/culture/culture-features/chatgpt-hypen-em-dash-ai-writing-1235314945/) - Rolling Stone talks to writers who used the dash long before chatbots.
- [The days of the em dash being a ChatGPT giveaway are over](https://www.techradar.com/ai-platforms-assistants/chatgpt/the-days-of-the-em-dash-being-a-chatgpt-giveaway-are-over-its-time-to-bring-it-back) - TechRadar argues punctuation alone tells you nothing.

## DeAI Your Writing

- [How to Make AI Writing Sound More Human](https://quillbot.com/blog/ai-writing-tools/make-ai-writing-sound-human/) - Practical edits: vary sentence length, cut stock transitions, break the intro-benefits-conclusion template.
- [ChatGPT Is Changing the Words We Use in Conversation](https://www.scientificamerican.com/article/chatgpt-is-changing-the-words-we-use-in-conversation/) - "GPT words" now show up in podcasts and YouTube, so the word list you cut keeps moving.
- [Politics and the English Language](https://www.orwellfoundation.com/the-orwell-foundation/orwell/essays-and-other-works/politics-and-the-english-language/) - Orwell’s 1946 essay on replacing stock phrases and abstractions with concrete language.
- [Writes and Write-Nots](https://paulgraham.com/writes.html) - Paul Graham on why outsourcing writing means outsourcing thinking.

## Checking Facts, Citations, and Translations

- [Evaluating Verifiability in Generative Search Engines](https://aclanthology.org/2023.findings-emnlp.467/) - Checks whether claims have citations and whether the cited pages actually support them.
- [Fabrication and errors in the bibliographic citations generated by ChatGPT](https://www.nature.com/articles/s41598-023-41032-5) - An audit of generated bibliographies found both invented references and incorrect details in references to real works.
- [Hallucinations in Large Multilingual Translation Models](https://aclanthology.org/2023.tacl-1.85/) - A study across more than 100 language pairs finds more hallucinations in low-resource directions and when translating out of English.

## DeAI Your Design

- [Improving frontend design through Skills](https://claude.com/blog/improving-frontend-design-through-skills) - Anthropic names "distributional convergence" (Inter, purple gradient, white background) and shows the prompt that steers away from it.
- [AI Makes Bad Design Look Good Enough](https://builtin.com/articles/ai-design-slop-era) - Built In on the era of interchangeable AI-built interfaces.
- [Everything looks the same. Now what?](https://www.creativebloq.com/ai/everything-looks-the-same-now-what) - Creative Bloq on visual sameness and what designers do about it.
- [Why every AI-built website looks the same: blame Tailwind's indigo-500](https://dev.to/alanwest/why-every-ai-built-website-looks-the-same-blame-tailwinds-indigo-500-3h2p) - How one framework default became the AI house color.
- [AI slop in design](https://venngage.com/blog/ai-slop-in-design/) - A swap test: if the text and images of two designs trade places and nothing breaks, both are slop.
- [Design slop](https://www.gigazine.net/gsc_news/en/20260423-design-slop) - GIGAZINE on the spread of generic AI design.
- [Can Generative AI Create Accessible Websites?](https://doi.org/10.1145/3663547.3759755) - Audits generated pages against WCAG 2.2 and cognitive accessibility guidance.

## DeAI Your Code

- [The 70% problem: Hard truths about AI-assisted coding](https://addyo.substack.com/p/the-70-problem-hard-truths-about) - Addy Osmani on the gap between generating a working prototype and shipping reliable software.
- [Not all AI-assisted programming is vibe coding](https://simonwillison.net/2025/Mar/19/vibe-coding/) - Where the line sits between reviewed AI code and code nobody read.
- [Here's how I use LLMs to help me write code](https://simonwillison.net/2025/Mar/11/using-llms-for-code/) - A long working method from someone who ships with LLMs daily.
- [AI Copilot Code Quality: 2025 research](https://www.gitclear.com/ai_assistant_code_quality_2025_research) - GitClear's data on rising duplicated code and falling refactoring.
- [AI-Generated Smells](https://arxiv.org/abs/2605.02741) - A taxonomy of code smells specific to LLM and agent output, including the "Modular Mirage".
- [Inside the AI Code Surge Reshaping Developer Jobs](https://spectrum.ieee.org/ai-code-review-software-engineers) - IEEE Spectrum, including survey data on why reviewing AI code takes more effort than reviewing a colleague's.
- [Measuring the Impact of Early-2025 AI on Experienced Open-Source Developer Productivity](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/) - In METR’s controlled study, experienced open-source developers thought AI saved them time and took longer to finish their tasks when using it.
- [We Have a Package for You!](https://www.usenix.org/conference/usenixsecurity25/presentation/spracklen) - Measures how often code models recommend nonexistent packages, a reason to confirm new dependencies against the package registry.

## Spotting AI Images

- [How to Distinguish AI-Generated Images from Authentic Photographs](https://arxiv.org/abs/2406.08651) - Northwestern's taxonomy of artifacts: anatomical, stylistic, functional, physics and sociocultural.
- [How to spot AI-generated images](https://fullfact.org/online/how-to-spot-ai-images/) - Full Fact's fact-checker guide, with the warning that every tip has a shelf life.
- [How to really spot AI-generated images, with Google's help](https://www.popsci.com/diy/how-to-spot-ai-generated-images/) - Popular Science on reverse search and provenance checks.
- [GenImage: A Million-Scale Benchmark for Detecting AI-Generated Image](https://arxiv.org/abs/2306.08571) - Tests whether detectors generalize across generators and how they handle degraded images.
- [Fake or JPEG? Revealing Common Biases in Generated Image Detection Datasets](https://arxiv.org/abs/2403.17608) - Shows how JPEG compression and image dimensions can give detectors shortcuts that inflate benchmark performance.

## Audio, Video, Music, and Transcripts

- [Deepfake-Eval-2024](https://arxiv.org/abs/2503.02857) - Tests image, audio, and video detectors on deepfakes that circulated online, where benchmark performance dropped.
- [Careless Whisper: Speech-to-Text Hallucination Harms](https://arxiv.org/abs/2402.08021) - Finds invented text in Whisper transcripts and examines how long pauses in speech relate to hallucinations.
- [ASVspoof 5: Evaluation of Spoofing, Deepfake, and Adversarial Attack Detection Using Crowdsourced Speech](https://arxiv.org/abs/2601.03944) - Finds that speech deepfake detector performance drops when audio is compressed with neural codecs.
- [AI-generated tracks represent 44% of new uploaded music on Deezer](https://newsroom-deezer.com/2026/04/ai-generated-tracks-represent-44-of-new-uploaded-music/) - Deezer reports what it detects at upload and how it handles tagging, recommendations, and streaming fraud.

## Detectors and Their Limits

- [GPT detectors are biased against non-native English writers](https://arxiv.org/abs/2304.02819) - Seven detectors flagged over 61% of TOEFL essays as AI.
- [AI-Detectors Biased Against Non-Native English Writers](https://hai.stanford.edu/news/ai-detectors-biased-against-non-native-english-writers) - Stanford HAI's plain-language write-up of the same study.
- [AI Detection Tools Falsely Accuse International Students of Cheating](https://themarkup.org/machine-learning/2023/08/14/ai-detection-tools-falsely-accuse-international-students-of-cheating) - The Markup on what false positives cost real students.
- [New AI classifier for indicating AI-written text](https://openai.com/index/new-ai-classifier-for-indicating-ai-written-text/) - OpenAI's own detector, later withdrawn for low accuracy (see the note at the top).

## Provenance and Watermarking

- [C2PA](https://c2pa.org/) - The open standard for content credentials that record how a file was made.
- [SynthID](https://deepmind.google/technologies/synthid/) - Google DeepMind's watermark for AI-generated text, images, audio and video.
- [C2PA and Content Credentials Explainer](https://spec.c2pa.org/specifications/specifications/2.4/explainer/Explainer.html) - Explains what a signed credential can verify, how edits affect it, and why a valid signature cannot establish the truth of the content.
- [Reducing Risks Posed by Synthetic Content](https://doi.org/10.6028/NIST.AI.100-4) - NIST surveys provenance, watermarking, detection, and the limits of each approach.

## Slop at Work

- [AI-Generated "Workslop" Is Destroying Productivity](https://hbr.org/2025/09/ai-generated-workslop-is-destroying-productivity) - Harvard Business Review on output that looks finished and moves nothing forward.
- [Workslop](https://simonwillison.net/2025/Sep/22/workslop/) - Simon Willison's notes on the HBR piece.
- [AI workslop is killing productivity and making workers miserable](https://www.404media.co/ai-workslop-is-killing-productivity-and-making-workers-miserable/) - 404 Media on the cost passed to whoever receives the slop.

## Production with AI

- [What We've Learned From A Year of Building with LLMs](https://applied-llms.org/) - Six practitioners share what they learned about building and operating LLM products.
- [What We Learned from a Year of Building with LLMs (Part I)](https://www.oreilly.com/radar/what-we-learned-from-a-year-of-building-with-llms-part-i/) - The original O'Reilly series.
- [Building LLM applications for production](https://huyenchip.com/2023/04/11/llm-engineering.html) - Chip Huyen on ambiguity, prompt versioning, cost and latency.
- [Patterns for Building LLM-based Systems & Products](https://eugeneyan.com/writing/llm-patterns/) - Eugene Yan's seven patterns: evals, RAG, fine-tuning, caching, guardrails, defensive UX, feedback.
- [Building effective agents](https://www.anthropic.com/research/building-effective-agents) - Anthropic: start with simple workflows, add agents only when they earn it.
- [Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) - Treat context as a finite budget.
- [Best practices for Claude Code](https://www.anthropic.com/engineering/claude-code-best-practices) - Working habits for agentic coding: plan, verify, keep context clean.
- [The lethal trifecta for AI agents](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/) - Private data, untrusted content and outbound access together equal data theft.
- [Building LLM applications for production (notes)](https://simonwillison.net/2023/Apr/14/building-llm-applications-for-production) - Simon Willison's commentary on Chip Huyen's essay.
- [Lost in the Middle: How Language Models Use Long Contexts](https://aclanthology.org/2024.tacl-1.9/) - Tests how answer quality changes when the same evidence is moved to the middle of a long input.
- [Expanding on What We Missed With Sycophancy](https://openai.com/index/expanding-on-sycophancy/) - A rollout postmortem on how favorable user feedback masked overly agreeable behavior, and why the update was rolled back.
- [Generative Artificial Intelligence Profile](https://doi.org/10.6028/NIST.AI.600-1) - NIST guidance on pre-deployment testing, monitoring, incident disclosure, and assigning responsibility for failures.

## Evals

- [Your AI Product Needs Evals](https://hamel.dev/blog/posts/evals/) - Hamel Husain's case that evals, not prompts, decide whether an AI product gets better.
- [Using LLM-as-a-Judge For Evaluation](https://hamel.dev/blog/posts/llm-judge/) - How to build a judge that agrees with your domain expert.
- [A Field Guide to Rapidly Improving AI Products](https://hamel.dev/blog/posts/field-guide/) - Error analysis first, metrics second.
- [Building eval systems that improve your AI product](https://www.lennysnewsletter.com/p/building-eval-systems-that-improve) - Hamel Husain and Shreya Shankar in Lenny's Newsletter.
- [A pragmatic guide to LLM evals for devs](https://newsletter.pragmaticengineer.com/p/evals) - The Pragmatic Engineer's walkthrough.
- [Who Validates the Validators?](https://arxiv.org/abs/2404.12272) - Research on aligning LLM graders with human judgment.
- [Demystifying Evals for AI Agents](https://www.anthropic.com/research/demystifying-evals-for-ai-agents) - Explains how to repeat trials, inspect tool traces, and grade the state left behind by an agent.
- [Why Language Models Hallucinate](https://arxiv.org/abs/2509.04664) - Shows how accuracy-only scoring can reward guessing and proposes giving models credit for abstaining.

## Research

- [Why Does ChatGPT "Delve" So Much?](https://arxiv.org/abs/2412.11385) - COLING 2025 paper on 21 words LLMs overuse and where the habit comes from.
- [Delving into LLM-assisted writing in biomedical publications through excess vocabulary](https://arxiv.org/abs/2406.07016) - Excess-word analysis puts a floor on how many 2024 abstracts were LLM-processed.
- [Mapping the Increasing Use of LLMs in Scientific Papers](https://arxiv.org/abs/2404.01268) - LLM-modified text measured across arXiv, bioRxiv and Nature.
- [Monitoring AI-Modified Content at Scale](https://arxiv.org/abs/2403.07183) - Estimates of how much AI conference peer review was written by ChatGPT.
- [AI models collapse when trained on recursively generated data](https://www.nature.com/articles/s41586-024-07566-y) - Nature paper on what happens when models train on their own slop.
- [Practitioners' Discussions on Building LLM-based Applications for Production](https://arxiv.org/abs/2411.08574) - What engineers report as the real deployment problems.

## Tools and Skills

- [humanizer](https://github.com/blader/humanizer) - Claude Code skill that strips the Wikipedia-listed tells from text, with optional voice matching.
- [impeccable](https://github.com/pbakaus/impeccable) - Design vocabulary and audit commands that steer coding agents off default AI aesthetics.
- [slop-forensics](https://github.com/sam-paech/slop-forensics) - Finds the words and phrases a model overuses compared to human writing.
- [antislop-sampler](https://github.com/sam-paech/antislop-sampler) - Backtracking sampler that suppresses slop phrases at generation time.
- [humanpen-skill](https://github.com/humanpen/humanpen-skill) - Agent skill that rewrites whole DOCX and PPTX documents in place in the document's original language (35 languages including Arabic), keeping layout.


## Editorial and Community Standards

- [Updates to Generative AI Standards](https://www.ap.org/the-definitive-source/behind-the-news/updates-to-generative-ai-standards/) - The Associated Press explains when it uses AI for translation and summaries and where journalists review the output.
- [Reuters Journalistic Standards](https://reutersagency.com/about/standards-values/) - Sets expectations for editorial accountability and transparency when reporters use generative AI.
- [Stack Overflow’s Policy on Generative AI Content](https://stackoverflow.com/help/gen-ai-policy) - Explains the community’s limits on generated posts and how it treats AI-assisted translation.

## Essays

- [ChatGPT Is a Blurry JPEG of the Web](https://www.newyorker.com/tech/annals-of-technology/chatgpt-is-a-blurry-jpeg-of-the-web) - Ted Chiang on LLMs as lossy compression, and why that makes their prose sound the way it does.
- [Why A.I. Isn't Going to Make Art](https://www.newyorker.com/culture/the-weekend-essay/why-ai-isnt-going-to-make-art) - Ted Chiang on art as a series of choices, and what you lose when the model makes them.
- [One Useful Thing](https://www.oneusefulthing.org/) - Ethan Mollick's newsletter on using AI at work without handing it your judgment.

## Related Lists

- [awesome](https://github.com/sindresorhus/awesome) - The list of awesome lists.

## Contributing

See the [contribution guidelines](contributing.md) to suggest an article.
