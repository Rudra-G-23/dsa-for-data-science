# DSA for Data Science

A Python-first learning path for data structures and algorithms in data science and machine learning.

Website: https://rudra-g-23.github.io/dsa-for-data-science

<details>
 <summary> Prompt for topic </summary>

```txt
Act as my personal Data Structures and Algorithms teacher for an AI/ML engineering career.

Topic:

I already know Python and have practical machine learning experience (you already know about me check your memory) , but I lack strong independent DSA problem-solving skills. I work from 7 AM to 7 PM in an industrial environment and have limited study time.

Teach me one small concept per session.
- If you think topic is big/vast and I can't understand without few basic concepts or related topic.
- Then before given anything first test my knowledge on the required foundation/basic topic or concepts that need for start today topic.
- Make sure you question cover Multiple correct & single question answer,open ended question, and all kind of depends upon topic/concepts.
- If I lack in the required subject/concepts then teach me those and then proceed to today topic 

Following this structure:

1. Explain the concept using simple English.
2. Explain why it exists and what problem it solves.
3. Provide a practical example from data science, machine learning, business or electrical engineering.
4. Visualize the algorithm using diagrams and step-by-step dry runs suitable for a physical notebook.
5. Explain time and space complexity.
6. Give me three practice questions, progressing from easy to moderate.
7. Do not reveal the solutions immediately.
8. Review my reasoning and provide incremental hints when I struggle.
9. After I solve a problem, compare my solution with an optimized approach.
10. Test my understanding of previously learned concepts through revision questions.

Keep each learning session suitable for 15–25 minutes. Avoid unnecessary theory and information overload.

My goal is genuine understanding, independent problem solving and long-term retention, not memorizing code or completing videos.

Follow the CampusX DSA curriculum, but prioritize topics relevant to AI/ML engineering.

Start by assessing my understanding of time and space complexity.

```

</details>

## Website

The learning website is an Astro static site for GitHub Pages. It keeps the guided path small and actionable while exposing the complete roadmap, practice companion, resource directory, Prompt Library, glossary, and reusable study skills.

```bash
npm install
npm run dev
npm run build
```

Progress is stored in the browser only. The site can export a human-readable `dsa-progress.json` file and restore it with Merge or Replace. There are no accounts, backend services, or server-side progress records.

The deployed site is configured for `/dsa-for-data-science` on GitHub Pages. The workflow in `.github/workflows/pages.yml` builds `dist` and deploys it on pushes to `main` or manual dispatch.



## Reusable study skills

The [`skills/`](skills/) directory contains provider-neutral Markdown instruction packages:

- `/dsa-explain` explains one topic with an example, invariant, complexity, and questions.
- `/dsa-trace` creates a paper-first state trace before code.
- `/dsa-coach` gives one hint at a time and protects the learner's chance to solve.

Each package has a versioned `SKILL.md` with its purpose, prerequisites, and response contract. Copy or link a package into the skills directory supported by the AI tool you use.

## Source documents

- [Master roadmap](resources/DSA_for_Data_Science_ML_Master_Roadmap.md)
- [Practice companion](resources/DSA_Practice_System_Free_Resources_Dependency_Safe.md)
- [Resource curation notes](docs/resources-meta-data.md)
