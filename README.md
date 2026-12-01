# Prosjektlogg

Jekyll-side for GitHub Pages. Fagområdene ligger i `_data/omrader.yml` (+ én fil per område i `omrade/`).

Nytt innlegg = ny fil i `_posts/` med navn `ÅÅÅÅ-MM-DD-tittel.md`:

    ---
    layout: post
    title: Tittel
    omrade: skolelab        # slug fra _data/omrader.yml
    tags: [pfsense, vpn]
    ---
    Tekst i Markdown.
