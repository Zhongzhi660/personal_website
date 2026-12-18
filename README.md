# Zhongzhi Li (李忠智)

Ph.D. student in the [School of Computing](https://computing.uga.edu/) at the University of Georgia, advised by [Dr. Ninghao Liu](https://ninghaohello.github.io/). I earned my M.Eng. in Aerospace Science and Technology from Fudan University’s [College of Intelligent Robotics and Advanced Manufacturing](https://ciram.fudan.edu.cn/) in 2025.

I believe that **data is the foundation of AI**. Progress in long-horizon agents and AI for Science is often limited by the lack of high-quality training data. I study how to identify and synthesize the data that matters most for each task.

**Website:** [zhongzhi660.github.io/personal_website](https://zhongzhi660.github.io/personal_website/)

## Local preview

This is a static website with no build dependencies. A small navigation script expands folded sections when following direct links.

```sh
python3 -m http.server 8000
```

Open `http://localhost:8000`. Check the desktop and mobile layouts and expand the additional publications/news lists before publishing.

## Keep content synchronized

- `index.html`: one-paragraph introduction, the first 8 selected papers in resume order, honors and experience. The remaining 3 selected papers precede 4 other papers in the expandable publication list. Only the three main research contributions have summaries. Skills and news expand on demand.
- `research.html`: detailed contributions, controlled experiments, external adoption and their sources. Keep the compact homepage summaries consistent with this page.
- `home.css`: homepage layout. `stylesheet.css`: research detail layout.
- The homepage stylesheet URL includes a version derived from its SHA-256 hash. Update that version with CSS changes so browsers load the stylesheet that matches the page structure.
- `navigation.js`: opens folded content for direct section links, including nested details.
- `data/resume.pdf`: the compiled resume; always copy the same artifact from the resume repository.
- `data/research-facts.json`: factual record copied from the resume repository. It records sources, author roles, and historical snapshot dates. It does not generate HTML automatically.

From the resume checkout, run:

```sh
python3 scripts/build_resume.py --website ../personal_website
```

When changing a fact, update the resume source, this site's HTML, and the factual record together. Rebuild the PDF and verify the two copies are byte-identical. Download counts are historical platform-reported figures, not unique users; keep original datasets and third-party copies separate. Distinguish equal contribution from core contribution as specified in each paper.

The current resume is approved. The homepage redesign changes only the website. It preserves `data/resume.pdf` byte-for-byte. Changes to the website layout do not require rebuilding the resume.

The homepage organization draws on [Jon Barron's short introduction and paper entries](https://jonbarron.info/), [Shunyu Yao's selected-work list](https://ysymyth.github.io/) and [Andrej Karpathy's brief career entries](https://karpathy.ai/).

Design originally based on [Jon Barron's website](https://github.com/jonbarron/jonbarron_website).
