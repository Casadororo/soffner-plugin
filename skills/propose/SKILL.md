---
name: propose
description: Use when the operator asks for a researched proposal of how to build something in their product (research how other tools do X and propose it for Y, faz um research de como, cria uma proposta em html), or invokes `/propose <topic> -- <context>`. Researches on the web how the products known for the topic solve it, studies and measures the product and the code it would land in, and writes one self-contained local HTML proposal from the skill's template that opens on the measured gains, then the recommendation, the options weighed against this code, the design and a phased plan, in short direct pt-BR, and opens it in the browser. On the operator's pick (vamos de C), closes the open questions that are theirs and, when they name an aboard board, breaks the chosen option into a subboard of dependent cards. Never writes product code.
---

# propose

```
/propose <topic> -- <context>
```

| Argument | Read as |
|---|---|
| `topic` | what to research, in the operator's words (`real-time co-editing, like Google Sheets and Docs`). |
| `context` | where it would land and what makes it hard here (`the BI dashboards; Assis not only adds indicators, it can reorganize the whole panel`). Handed verbatim to every subagent. The hard part it names is the center of the proposal, not a footnote. An idea of how to do it, when the context carries one, becomes one of the options and is measured like the others. |

No `--`: the whole text is the topic, and the context is the current repository plus the conversation. Ask only when neither names a product area.

The invocation authorizes web searches, reading the repository, reading production telemetry through the observability connector the session has (read-only), measuring on this machine (a dev database, a devslot slot, a script), and writing the page under `~/Documents/propose/` with, when something was measured, a folder of the same name beside it for the scripts and results. Writing to aboard is authorized only by an answer in [step 5](#5-the-answer) that names a board. Nothing else: no product code, no branch, no commit, no write to a shared environment, nothing posted anywhere.

## 1. Research and study, in parallel

Two subagents in one message, so the sources and the code dumps stay out of this context. Each prompt carries the topic and the context verbatim, plus its brief:

**Research** (`general-purpose`, with WebSearch and WebFetch). How the products known for the topic solve it: the technique, what the user sees, what they gave up for it, and what it took them to get there. Engineering blogs, papers, official docs and conference talks over listicles. Also the open-source libraries that do it today, with their maturity (last release, who runs them in production). Returns one entry per approach: who uses it, how it works in a few lines, trade-offs, the numbers the source published (before and after, with the unit and what was measured), and a URL for every claim. A number seen only in a search snippet, because the page refused the fetch, is flagged as such.

**Scenario** (`Explore`, very thorough). The product and the code the context names: what the feature does today and for whom (from `CLAUDE.md`, the project's docs, and the knowledge base when the session has one); its models, persistence, endpoints and front-end; the infrastructure already in place the topic would reuse (websockets, background jobs, cache, pub/sub, versioning, audit trail); and the hard part of the context traced in the code (in the example: through which entry point Assis changes a dashboard, and whether it is the same path as a human edit). Then what today costs, in numbers: from production telemetry when the session has an observability connector (with Datadog, the request count and the p50, p95 and p99 of the endpoints involved over 30 days, and the traces of the slow ones to see where the time goes), the data volume of the largest customer (rows, table sizes), and the counts the code fixes (requests per screen, queries per request). Returns a map with `file:line` for every claim and a source and window for every number: what exists, what is missing, what it costs, and the constraints (stack versions, deploy topology, tenancy).

## 2. Decide

Cross the two returns here, before writing a line of HTML:

- **2 or 3 options that fit this code**, not the catalog of the market. Each one names what it reuses from the code and what it adds.
- **The hard part of the context gets its own answer in every option.** An option that only works without it is not an option.
- **One recommendation**, the smallest step that delivers the value, with the step after it named.
- **Every option has a number for what the user gets, and the recommendation's is measured.** When the choice hinges on a number nobody has and a local measurement settles it in about an hour (the SQL the code generates, run on a dev database at the largest customer's volume; a request timed against a slot), measure it: one `general-purpose` subagent, scripts and results in `~/Documents/propose/<slug>/`, the median of 3 runs, and, when a change claims to return the same result, the rows compared before and after. A number that cannot be measured now is labelled an estimate, says how it was made, and phase 0 of the plan measures it.
- A claim about this code without `file:line`, about another product without a URL, or a number without its source, does not go on the page.

## 3. Write the page

`~/Documents/propose/<slug>.html`, with `-2`, `-3` when the name is taken. Start from `<SKILL_DIR>/template.html`: copy it, keep its `<style>` exactly as it is, drop its opening comment, replace every `{placeholder}`, repeat a component as often as the content needs and delete the ones this proposal has no use for. The template holds the look: a sidebar table of contents, each section a card, three big numbers up top, light and dark through `prefers-color-scheme`. One self-contained file: diagrams and charts as inline SVG with the template's classes (`box`, `box hi`, `box bad`, `box good`, `arr`, `arr dash`, `bar`), no CDN and no web font, so it opens offline and travels as an attachment.

The page is pt-BR, headings included: it is a proposal the operator takes to the pt-BR team (the plugin's "content published elsewhere" exception; do not translate it).

### How it reads

The reader decides from the first screen. Everything below the Resumo is there to be checked, not read through.

- **Numbers, not adjectives.** `13,5 s → 0,14 s`, `−25%`, `16 → 1 requisição`, never "muito mais rápido" or "bem mais barato". Each number says what was measured and where, in its label or in the sentence around it. An estimate says so (`estimativa`, `≈`).
- **The conclusion first**, in every section and every paragraph. The `.lead` under each heading says what the section answers, and the first sentence answers it. Name the cause, not the symptom.
- **Short sentences, one idea each.** At most three sentences a paragraph. A bullet holds one fact, with its key phrase in bold, never a whole bold sentence.
- **The words the user sees on screen**: the screen, the button, the label, the customer. Not class, table or column names.
- **Code stays in the collapsibles.** `file:line`, class names, SQL, settings and config go inside `<details>` ("Onde isso está no código", "O que muda no código", "Fontes"), never in the visible text. A PR number or a rule id shows only where a decision refers to it.
- **Tables to compare, a timeline to follow a change, bullets for facts.** Paragraphs only connect them.
- **Cut** the path that led here, "este documento", hedges and the restated topic. A sentence with no fact and no number goes.

The same summary, before and after (pt-BR, as the page is written):

> Antes: O dataset dinâmico é uma linha no banco do cliente que monta, em tempo de execução, a mesma classe que os datasets do código usam (`MaterializedViewBlueprint`), sobre uma relação do Postgres que o ciclo de vida das MViews já sabe criar.
>
> Depois: **Um dataset novo entra no ar pelo /admin, sem deploy.** Ele vale em todo o BI de uma vez: filtros do painel, recorte por usuário, Assis e dashboards padrão.

### Sections, in this order

1. **Resumo**: three measured numbers (`big3`): the recommendation's gain, the number that rules out the obvious idea, and the first step's gain alone. The cause in a bold first sentence, with its evidence. "O que propomos, em N passos" (`steps`): a verb and what changes, the reason in a few words, the gain as a number, each step shippable alone. Then `decision`: the one decision that is the operator's, with the facts behind it.
2. **Como os outros fazem**: the lesson in one `callout` sentence, then one table: the product with its link, two columns that ask the question this proposal hinges on, and "O que serve para nós".
3. **Onde estamos hoje**: today's flow as a diagram, with the numbers on the boxes and where the time or the trouble goes in `box bad`. "Em palavras" in four to six bullets. Production numbers as four `kpis`, with source and window in the heading. Every percentile and the code, collapsed.
4. **O desafio**: why the obvious answer looks good, why it is not (its variations as `chips`), the measurement as a bar chart, and a `callout warn` with what is left that is hard. The hard part of the context lives here.
5. **Opções**: a table with the options as columns and the same questions as rows (what the user gets, each hard part, effort and risk), winners and losers colored. Then a card per option with its tag (`recomendada`, `medida e descartada`, `não agora`), how it works, the measured gain, why or why not, and a small diagram. The recommended one says, collapsed, how it answers each hard part.
6. **Proposta**: the architecture diagram, "Um dia no/na <screen>" following one change end to end as a `timeline` with the time and the number at each event, and, collapsed, the pieces to build, the data model change and the guards.
7. **Plano**: a table of Fase, Entrega, Ganho, Tamanho, each phase shippable alone. Phase 0 measures what is still an estimate.
8. **Perguntas e riscos**: the operator's questions, numbered, each with its options. The risks, each a bold sentence, its size and what the plan does about it. "O que não foi verificado", collapsed.
9. **Fontes**: all collapsed: Como medimos, Código (branch and date), Produção, Web.

## 4. Check it, then open it

No placeholder left (this prints nothing, or only code a collapsible shows on purpose):

```bash
sed '/<style>/,/<\/style>/d' <page> | grep -n '{[^ }"][^}]*}'
```

Screenshot it headless and look at the picture: the diagrams and the bars render, nothing overflows, the sidebar shows, dark mode is not a white page.

```bash
D=$(mktemp -d); google-chrome --headless --disable-gpu --user-data-dir=$D --window-size=1280,2400 \
  --screenshot=$D/page.png file://<page>; echo $D/page.png
```

Then open it in the operator's own browser, detached:

```bash
nohup google-chrome <page> >/dev/null 2>&1 &
```

Never `xdg-open`: on the operator's machine it opens HTML in Slack.

Report, in English: the path, the recommendation and its measured gain in one line, and the questions the page leaves for the operator. Then wait for the answer.

## 5. The answer

The operator answers in their own words, for example `vamos de C, fecha as dúvidas que são pra mim e abre um subboard a partir de https://aboard.v360.io/boards/<slug>`. Only the pick is required; do the parts the answer asks for, in this order. When the conversation no longer holds the proposal, read the page back first.

### Close the operator's questions

Sort the open questions of the chosen option into two piles:

- **The operator's**: product, scope, priority, what the user sees, what is left out, who else has to agree. All of them are asked now, in one pass: AskUserQuestion, up to 4 per call, concrete options, the recommendation first. None is left "to define later".
- **The build's**: a library, a schema detail, a name, anything the code or a test settles. Decide each one here, with its reason. Never ask them.

Then update the page: the chosen option tagged `escolhida`, the `decision` box stating what was decided and when, **Plano** redone for it, and **Perguntas e riscos** becoming **Decisões e riscos** (table of contents included), with every answer and every decision in one line each. Check and reopen it as in step 4.

### Subboard, when the answer names a board

The board's slug is the last part of its URL. A subboard always hangs from a card, so:

1. **Read the parent.** `use_board(<slug>)` returns its usage text (the board's prompt) and its columns.
2. **The parent card.** The card the answer names, or a new one in the parent board (`create_card`, default column): first line the proposal in one sentence, then the chosen option, the decisions and the plan. The content goes in the card, not a path to the local page: nobody else can open it.
3. **The subboard.** `create_subboard(card_id, usage=<derived prompt>)`. Derive the prompt from the parent's: keep its text and every rule that still holds (base branch, skills, review and test criteria). Change only what this subboard narrows: its goal (the chosen option in a few lines), the decisions it is bound by, the order of its cards and what is out of scope. An agent that knows the parent's prompt should recognize this one.
4. **Columns stay as born.** The subboard comes with the parent's columns. Never `add_column`, `rename_column`, `move_column` or `delete_column`: no column per phase, no column per area.
5. **The cards**, in the subboard, all in the default column (todo), with no assignee.

**As few cards as possible.** A card is one PR that ships, is reviewed and is tested on its own. Never split by layer (backend, frontend, tests) when one PR carries all of it. Split only where an order is forced, where one PR would be too big to review, or where two parts can run in parallel.

**Each card stands alone.** The agent that picks it up never saw this conversation. First line the title, a verb and what changes. Then what to do, where in the code (the `file:line` from step 1), the decisions it applies, the number it should move and how to measure it, verifiable acceptance criteria and what is out of it.

**Dependencies with `blocked_by`.** It holds one card of the same board, and the board offers the card only once that one reaches review or done. Create the cards in dependency order, so the number exists when it is needed. A card that waits on two points to the one that lands last and names the other in its body. Cards that can run in parallel have no `blocked_by`.

The parent card, the subboard prompt and the cards are pt-BR: they are read by the pt-BR team and by the agents working its boards (the plugin's "content published elsewhere" exception; do not translate them).

Report, in English: the decisions closed, the subboard link, and the cards as `#id title ← #id` with what each waits on.
