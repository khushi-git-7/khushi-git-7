### Hi, I'm Khushi.

I break software for a living, politely, and before your users do.

By day I'm an AI QA Engineer. I test LLM copilots and RAG pipelines, which mostly means asking a very confident chatbot "are you sure?" until one of us admits it made something up. Usually it's the chatbot.

### Things I've built

**[RAGProbe](https://github.com/khushi-git-7/ragprobe)**: an open-source tool that attacks LLM and RAG apps the way the OWASP Top 10 for LLM Applications describes, proves every hit with a planted canary instead of asking another model to judge, and fails CI when a change makes things worse. It started as an evaluation and regression harness for RAG answers, and still is one. Method and results: [technical report](https://doi.org/10.5281/zenodo.24543112).

**[Crowd Shield](https://github.com/khushi-git-7/Crowd_shield)**: crowd-density monitoring for Indian public spaces, rebuilt from our four-person final-year project. It counts heads in photos and video (86.1% accurate on packed crowds and 92.1% on street scenes in the ShanghaiTech test sets), turns counts into people per m², raises a movement alarm and plans where to move people. It also taught me humility: on a Mumbai railway platform, the first version counted the gravel between the tracks as 1,267 people. There were 415. [Live app](https://crowd-shield-india.streamlit.app) · [technical report](https://doi.org/10.5281/zenodo.24543018).

**[TestVerse](https://github.com/khushi-git-7/Saucedemo-playwright-framework)**: an e-commerce UI and API automation framework in Playwright and Pytest. Page objects, data-driven tests, parallel runs, Docker, and CI that keeps screenshots, video and traces of every failure, so nobody has to say "works on my machine".

### Open source

55 pull requests merged into 17 open-source projects so far, each reviewed and accepted by the project's maintainers. A few of them:

- **[Microsoft PyRIT](https://github.com/microsoft/PyRIT)** (an AI red-teaming toolkit): ten PRs. Two new image converters that add random pixel noise ([#4432](https://github.com/microsoft/PyRIT/pull/4432)) and Gaussian blur ([#4433](https://github.com/microsoft/PyRIT/pull/4433)), the removal of seven deprecated features at the end of their deprecation window, from legacy `pyrit_scan` flags to an old API field ([#4425](https://github.com/microsoft/PyRIT/pull/4425), [#4426](https://github.com/microsoft/PyRIT/pull/4426), [#4427](https://github.com/microsoft/PyRIT/pull/4427), [#4428](https://github.com/microsoft/PyRIT/pull/4428), [#4429](https://github.com/microsoft/PyRIT/pull/4429), [#4430](https://github.com/microsoft/PyRIT/pull/4430), [#4431](https://github.com/microsoft/PyRIT/pull/4431)), and a test for the attack-details view in its web interface ([#4434](https://github.com/microsoft/PyRIT/pull/4434))
- **[NVIDIA garak](https://github.com/NVIDIA/garak)** (an LLM vulnerability scanner): its Hugging Face classifier detectors no longer crash with an IndexError when every output of an attempt is empty; they now skip the classifier and report no result ([#2458](https://github.com/NVIDIA/garak/pull/2458)); its toxicity detector tests now score their test texts instead of asserting nothing ([#2465](https://github.com/NVIDIA/garak/pull/2465))
- **[promptfoo](https://github.com/promptfoo/promptfoo)** (LLM red-teaming and evaluation): the Python, Ruby and Go script providers no longer write their config, where API keys usually go, into the debug log in plain text; it now goes through the logger's redaction instead ([#12415](https://github.com/promptfoo/promptfoo/pull/12415))
- **[Tracekit](https://github.com/Cygnux-Labs/Tracekit)** (tracing and policy gates for AI agents): 20 PRs, including a CI job that runs the CrewAI example against the real thing instead of quietly skipping it ([#493](https://github.com/Cygnux-Labs/Tracekit/pull/493)) and a garbage-collector setting that took about 4 minutes off a full serial Python 3.12 test run ([#1053](https://github.com/Cygnux-Labs/Tracekit/pull/1053))
- **[Patroni](https://github.com/patroni/patroni)** (PostgreSQL high availability): accepted a Windows drive-letter path as a unix socket directory ([#3787](https://github.com/patroni/patroni/pull/3787))
- **[Zalando's postgres-operator](https://github.com/zalando/postgres-operator)** (PostgreSQL on Kubernetes): creates extensions in name order and retries the ones that need another, so `postgis_topology` no longer fails before `postgis` exists ([#3216](https://github.com/zalando/postgres-operator/pull/3216))
- **[Deutsche Telekom's Scale](https://github.com/telekom/scale)**, **[ING's Lion](https://github.com/ing-bank/lion)** and **[Siemens iX](https://github.com/siemens/ix)** design systems: a read-only dropdown that could still be opened and changed ([#2568](https://github.com/telekom/scale/pull/2568)), main navigation links announced as menu items to screen readers ([#2571](https://github.com/telekom/scale/pull/2571), [#2584](https://github.com/telekom/scale/pull/2584)), a button that clicked when a key pressed elsewhere was released on it ([#2973](https://github.com/ing-bank/lion/pull/2973)), and a select whose search didn't hide non-matching options inside a shadow root ([#3099](https://github.com/siemens/ix/pull/3099))
- **[ngx-daterangepicker-material](https://github.com/fetrarij/ngx-daterangepicker-material)**: stopped two date pickers from staying open at once ([#625](https://github.com/fetrarij/ngx-daterangepicker-material/pull/625)), added `provideDaterangepicker()` for standalone Angular apps ([#627](https://github.com/fetrarij/ngx-daterangepicker-material/pull/627)), and taught `ng add` to use it ([#631](https://github.com/fetrarij/ngx-daterangepicker-material/pull/631))

My favourite kind of PR comes with a test that fails without it.

### What I work with

Python, TypeScript, Playwright, Pytest, REST APIs, SQL, LLM and RAG evaluation, GitHub Actions, Docker, and a healthy distrust of the green checkmark.

### Say hi

[LinkedIn](https://www.linkedin.com/in/khushipf) or jainkhushibts@gmail.com. Bug reports welcome. Compliments too.
