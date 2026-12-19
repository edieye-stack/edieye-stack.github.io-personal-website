# El Hadji Dieye: Data Science Portfolio

This repository holds the source code for my personal data science website, built with [Quarto](https://quarto.org) and published with GitHub Pages.

**Website:** <https://edieye-stack.github.io/edieye-stack.github.io-personal-website/>

## What's on the site

| Page | What it covers | Methods |
| --- | --- | --- |
| About | Who I am, education, and links | Quarto about page |
| Water Access Points | Which countries have the most recorded water points (WPDx data) | dplyr, ggplot2 |
| Food and CO2 Emissions | Which foods have the biggest carbon footprint per person | dplyr, ggplot2 |
| Waiting for Netflix | How many years titles wait between release and being added to Netflix | stringr, regular expressions (including a lookbehind), forcats |
| Texting Simulation | The probability you're still waiting for a text back, for three kinds of texters | writing functions, `sample()`, `purrr::map_dbl()` |
| Airline Customer Service | Data ethics case study: racial bias in airline replies on Twitter | written analysis |
| Traffic Stops | Police stops and search rates in San Diego, San Francisco, and Oakland | SQL (MariaDB), ggplot2 |
| Presentation | A 5-minute revealjs talk tying the projects together | Quarto revealjs |

## How the site is built

- Each page is a `.qmd` file in the main folder.
- `_quarto.yml` sets up the website and the navigation bar.
- Running `quarto render` builds the site into the `docs/` folder, which GitHub Pages publishes.
- The Traffic Stops page connects to a database, so it needs login details stored in a local `.Renviron` file, which is not included in this repository.
