<script setup lang="ts">
import ProjectSection from './ProjectSection.vue'
import AppScreenshot from './AppScreenshot.vue'
import TechChip from '../shared/TechChip.vue'

const highlights = [
    {
        title: 'Local First',
        body: 'There are no accounts and no server. Everything lives in a SQLite file and a documents folder on your computer, and the database is backed up before each update migrates it.',
    },
    {
        title: 'Bring Your Own AI',
        body: 'AI is off by default. Turned on, it runs a tool you already have, like Claude Code, Codex or a local model through Ollama, and the app never sees your credentials.',
    },
    {
        title: 'Private Data Stays Off the Web',
        body: "An AI session gets web search or your files, never both, so a web page can't talk the model into sending your work history somewhere.",
    },
    {
        title: 'One Codebase, Three Platforms',
        body: 'Windows, macOS and Linux installers are built by GitHub Actions. pandoc and typst ship inside the app, so there is nothing extra to install.',
    },
]
</script>

<template>
    <ProjectSection title="two weeks" role="Personal Project">
        <p class="body-text">A free, open source desktop app that keeps a whole job search in one place: every application, company, interview and resume.</p>
        <p class="body-text">I built it during my last job search. The AI resume tools I tried gave me skills I don't have and numbers that were made up, so I made one that works from a journal of what I've actually done. It's now in public beta.</p>
        <div class="project-links">
            <a href="https://github.com/arc-menace/two-weeks" target="_blank" rel="noopener noreferrer" class="text-link">
                <i class="fa-brands fa-github" aria-hidden="true"></i> GitHub
            </a>
            <a href="https://two-weeks.net" target="_blank" rel="noopener noreferrer" class="text-link">
                <i class="fa-solid fa-arrow-up-right-from-square" aria-hidden="true"></i> two-weeks.net
            </a>
        </div>

        <AppScreenshot
            class="lead-screenshot"
            name="home"
            alt="The app's home page: a weekly goal at 6 of 10 applications, a board of this week's applications and interviews, and a list of what is waiting on you."
            :width="1160"
            :height="556"
            :narrow="{ name: 'home-narrow', width: 520, height: 620 }"
        />

        <div class="features">
            <div class="feature">
                <AppScreenshot
                    name="applications"
                    alt="Two application cards, each with its pay range and a timeline. One runs from saved to an upcoming interview, the other from an interview to an offer."
                    :width="400"
                    :height="448"
                />
                <h4 class="item-title">From Saved to Signed</h4>
                <p class="item-body">Paste a listing's link and the app reads in the title, pay and description. Each application then gets a timeline with its people, documents and notes.</p>
            </div>
            <div class="feature">
                <AppScreenshot
                    name="claim-check"
                    alt="The claim check, flagging two of 14 resume claims: a number that isn't in the journal, and a line that says more than the journal does."
                    :width="400"
                    :height="448"
                />
                <h4 class="item-title">Resumes That Stay True</h4>
                <p class="item-body">AI can tailor a resume to a job, then check every claim in it against your journal. You accept or reject each edit.</p>
            </div>
            <div class="feature feature--wide">
                <AppScreenshot
                    name="editor"
                    alt="The resume editor with my own resume open: the Markdown on the left and the finished PDF on the right."
                    :width="1160"
                    :height="640"
                />
                <h4 class="item-title">Markdown In, PDF Out</h4>
                <p class="item-body">Resumes and cover letters are plain Markdown, rendered to PDF as you write. Every version is kept, along with the copy you sent.</p>
            </div>
        </div>

        <ul class="highlights">
            <li v-for="item in highlights" :key="item.title" class="highlight">
                <span class="item-title">{{ item.title }}</span>
                <span class="item-body">{{ item.body }}</span>
            </li>
        </ul>

        <div class="tag-list">
            <TechChip label="Electron" url="https://www.electronjs.org/"/>
            <TechChip label="Vue" icon="fa-brands fa-vuejs" url="https://vuejs.org/"/>
            <TechChip label="TypeScript" url="https://www.typescriptlang.org/"/>
            <TechChip label="Tailwind CSS" url="https://tailwindcss.com/"/>
            <TechChip label="Pinia" url="https://pinia.vuejs.org/"/>
            <TechChip label="SQLite" icon="fa-solid fa-database" url="https://www.sqlite.org/"/>
            <TechChip label="Drizzle" url="https://orm.drizzle.team/"/>
            <TechChip label="Vitest" url="https://vitest.dev/"/>
            <TechChip label="pandoc" url="https://pandoc.org/"/>
            <TechChip label="typst" url="https://typst.app/"/>
        </div>
    </ProjectSection>
</template>

<style scoped>
.project-links {
    display: flex;
    flex-wrap: wrap;
    gap: 0.5rem 1.75rem;
}

.lead-screenshot {
    margin-top: 0.75rem;
}

.features,
.highlights {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 2rem 2.5rem;
}

.features {
    margin-top: 1rem;
}

.feature,
.highlight {
    display: flex;
    flex-direction: column;
    gap: 0.35rem;
}

.feature--wide {
    grid-column: 1 / -1;
}

.feature .item-title {
    margin-top: 0.6rem;
}

.highlights {
    list-style: none;
    margin: 0.75rem 0 0;
    padding: 0;
    row-gap: 1.75rem;
}

.item-title {
    margin: 0;
    font-size: 1rem;
    font-weight: 600;
    line-height: 1.5;
    color: rgb(var(--v-theme-text));
}

.item-body {
    margin: 0;
    font-size: 0.9375rem;
    line-height: 1.6;
    color: var(--text-muted);
    max-width: 65ch;
}

.tag-list {
    display: flex;
    flex-wrap: wrap;
    gap: 0.5rem;
    margin-top: 0.5rem;
}

@media only screen and (max-width: 600px) {
    .features,
    .highlights {
        grid-template-columns: 1fr;
    }

    .highlights {
        row-gap: 1.25rem;
    }
}
</style>
