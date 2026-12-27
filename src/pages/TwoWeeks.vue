<script setup lang="ts">
import PageSection from '../components/layout/PageSection.vue'
import AppScreenshot from '../components/twoweeks/AppScreenshot.vue'
import TechChip from '../components/shared/TechChip.vue'
import { SECTION_IDS } from '../config/sections'

const engineering = [
    {
        title: 'Local first',
        body: 'There are no accounts and no server. Everything lives in a SQLite file and a documents folder on your computer, and the database is backed up before each update migrates it.',
    },
    {
        title: 'Bring your own AI',
        body: 'AI is off by default. Turned on, it runs a tool you already have, like Claude Code, Codex or a local model through Ollama, and the app never sees your credentials.',
    },
    {
        title: 'Private data stays off the web',
        body: "An AI session gets web search or your files, never both, so a web page can't talk the model into sending your work history somewhere.",
    },
    {
        title: 'One codebase, three platforms',
        body: 'Windows, macOS and Linux installers are built by GitHub Actions. pandoc and typst ship inside the app, so there is nothing extra to install.',
    },
]
</script>

<template>
    <PageSection :id="SECTION_IDS.twoWeeks" title="two weeks">
        <div class="two-weeks">
            <div class="intro">
                <p class="lead">A free, open source desktop app that keeps a whole job search in one place: every application, company, interview and resume.</p>
                <p class="body-text">I built it during my last job search. The AI resume tools I tried gave me skills I don't have and numbers that were made up, so I made one that works from a journal of what I've actually done. It's now in public beta.</p>
                <div class="links">
                    <a href="https://two-weeks.net" data-umami-event="project-link-click" data-umami-event-project="two-weeks" data-umami-event-link="live" target="_blank" rel="noopener noreferrer" class="text-link">
                        <i class="fa-solid fa-arrow-up-right-from-square" aria-hidden="true"></i> two-weeks.net
                    </a>
                    <a href="https://github.com/arc-menace/two-weeks" data-umami-event="project-link-click" data-umami-event-project="two-weeks" data-umami-event-link="github" target="_blank" rel="noopener noreferrer" class="text-link">
                        <i class="fa-brands fa-github" aria-hidden="true"></i> GitHub
                    </a>
                </div>
            </div>

            <AppScreenshot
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
                    <h3 class="sub-heading">From saved to signed</h3>
                    <p class="body-text">Paste a listing's link and the app reads in the title, pay and description. Each application then gets a timeline with its people, documents and notes.</p>
                </div>
                <div class="feature">
                    <AppScreenshot
                        name="claim-check"
                        alt="The claim check, flagging two of 14 resume claims: a number that isn't in the journal, and a line that says more than the journal does."
                        :width="400"
                        :height="448"
                    />
                    <h3 class="sub-heading">Resumes that stay true</h3>
                    <p class="body-text">AI can tailor a resume to a job, then check every claim in it against your journal. You accept or reject each edit.</p>
                </div>
            </div>

            <div class="feature">
                <AppScreenshot
                    name="editor"
                    alt="The resume editor with my own resume open: the Markdown on the left and the finished PDF on the right."
                    :width="1160"
                    :height="640"
                />
                <h3 class="sub-heading">Markdown in, PDF out</h3>
                <p class="body-text">Resumes and cover letters are plain Markdown, rendered to PDF as you write. Every version is kept, along with the copy you sent.</p>
            </div>

            <div class="engineering">
                <h3 class="sub-heading">Under the hood</h3>
                <dl class="engineering-list">
                    <div v-for="item in engineering" :key="item.title" class="engineering-item">
                        <dt>{{ item.title }}</dt>
                        <dd>{{ item.body }}</dd>
                    </div>
                </dl>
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
            </div>
        </div>
    </PageSection>
</template>

<style scoped>
.two-weeks {
    display: flex;
    flex-direction: column;
    gap: 3.5rem;
}

.intro {
    display: flex;
    flex-direction: column;
    gap: 1.25rem;
}

.links {
    display: flex;
    flex-wrap: wrap;
    gap: 0.5rem 1.75rem;
}

.features {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 2.5rem;
}

.feature {
    display: flex;
    flex-direction: column;
    gap: 0.75rem;
}

.feature .sub-heading {
    margin-top: 0.5rem;
}

.engineering {
    display: flex;
    flex-direction: column;
    gap: 1.5rem;
}

.engineering-list {
    margin: 0;
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 1.75rem 2.5rem;
}

.engineering-item {
    display: flex;
    flex-direction: column;
    gap: 0.35rem;
}

.engineering-item dt {
    font-size: 1rem;
    font-weight: 600;
    color: rgb(var(--v-theme-text));
}

.engineering-item dd {
    margin: 0;
    font-size: 0.9375rem;
    line-height: 1.6;
    color: var(--text-muted);
}

.tag-list {
    display: flex;
    flex-wrap: wrap;
    gap: 0.5rem;
}

@media only screen and (max-width: 600px) {
    .features,
    .engineering-list {
        grid-template-columns: 1fr;
    }

    .engineering-list {
        gap: 1.25rem;
    }
}
</style>
