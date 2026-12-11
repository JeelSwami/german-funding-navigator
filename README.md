# German Funding Navigator

[![Live](https://img.shields.io/badge/Live-GitHub%20Pages-2a78d6)](https://jeelswami.github.io/german-funding-navigator/)
![Stack](https://img.shields.io/badge/Stack-HTML%20%2B%20CSS%20%2B%20vanilla%20JS-1baf7a)
![Status](https://img.shields.io/badge/Status-Active-brightgreen)
[![License](https://img.shields.io/badge/License-Educational%20use-52514e)](LICENSE.md)

**Deployed at: [jeelswami.github.io/german-funding-navigator](https://jeelswami.github.io/german-funding-navigator/)**

An interactive guide for international researchers who want to build a research career in Germany. It covers three early career funding routes:

- **DFG Walter Benjamin Programme** (your own postdoc project, in Germany or abroad)
- **DFG Emmy Noether Programme** (your own independent junior research group)
- **ERC Starting Grant** (a European grant of up to five years, hosted at a German institution)

![The navigator's home page: eligibility check, programme cards for Walter Benjamin, Emmy Noether and the ERC Starting Grant, and the ERC deadline banner](assets/screenshot-home.png)

## What it does

- Eligibility navigator: answer questions about your PhD date, career stage, childcare periods and location, and see which programmes are open to you
- Programme guides: what each programme funds, who can apply, how much, how long, and how the decision process works
- Timelines: how long each application takes, from first draft to funded start
- Checklists: the documents and commitments each application needs
- Questions and answers: questions international researchers ask, answered from official sources and, where marked, community discussions

## Why I built it

Germany funds research generously, but the system is hard to read from the outside. Programme pages assume you already know how German academia works. This project pulls the official rules into one place, organised around the questions a researcher abroad has: am I eligible, from my country, with my PhD date, and what happens next.

Built by [Jeel Swami](https://github.com/JeelSwami), a physicist.

## How to run it locally

It is a static site with no build step. Clone and serve:

```bash
git clone https://github.com/JeelSwami/german-funding-navigator.git
cd german-funding-navigator
python3 -m http.server 4173
```

Then open http://localhost:4173. Or open `index.html` in a browser.

## How it's built

- Plain HTML, CSS and JavaScript without a framework or build step. The pages load no third-party scripts.
- The eligibility logic is a hand-written decision tree that encodes the official programme rules, with every fact linked to its source document
- Pages: the navigator (`index.html`), a blog (`blog.html`) and a legal note (`legal.html`), one stylesheet (`styles.css`)

## Related project

[funding-qa-de](https://github.com/JeelSwami/funding-qa-de) is a question-answering system over the DFG and ERC documents this site cites. It covers eleven of them, with the DFG forms in their German editions. It answers German questions with cited passages and reports retrieval accuracy on 45 test questions and answer support on 50.

## Sources and credits

Programme facts come from official public sources, all credited on the site. The main ones are the Deutsche Forschungsgemeinschaft (DFG), the European Research Council (ERC), the EU Funding and Tenders Portal and EURAXESS Germany. Five answers also link Academia Stack Exchange threads.

## Independence

This is a personal, educational project by Jeel Swami. It is not affiliated with, endorsed by, or commissioned by the DFG, the ERC, the European Commission, or any other organisation named here. Programme rules change; always confirm details on the official pages before you apply.

## Licence

Free for study and educational use. Not for commercial use. See [LICENSE.md](LICENSE.md).
