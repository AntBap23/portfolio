# Anthony Baptiste — Portfolio & Consulting Website

Source for [anthony-baptiste.com](https://anthony-baptiste.com), a portfolio and consulting site presenting analytics, experimentation, research, and applied AI work.

The site connects project examples and professional background with consulting services and sample deliverables, giving visitors a path from a business problem to supporting evidence.

## Site areas

- [Projects](projects/index.html), [research](research/index.html), and [experience](experience/index.html).
- [Resume](resume/index.html).
- [Consulting services](consulting/services/index.html), [process](consulting/process/index.html), and [sample deliverables](consulting/samples/index.html).

## Technical approach

HTML, CSS, and JavaScript with shared Jekyll includes for site navigation and footer content. Discovery files include `robots.txt`, `sitemap.xml`, and `llms.txt`; [CNAME](CNAME) records the custom domain.

The repository also includes QA tools for rendered-content checks, desktop/mobile screenshots, and visual comparisons. Those checks help detect unintended copy, metadata, form, and layout changes during redesigns.

## Preview and QA

See the [QA guide](_qa/README.md) for prerequisites and detailed commands. From the repository root:

```bash
bash _qa/build.sh
python3 -m http.server 8080 --directory _qa/_site
```

Open [http://localhost:8080](http://localhost:8080). Jekyll rendering is needed to expand the shared includes correctly.

## Repository map

| Path | Responsibility |
| --- | --- |
| `index.html`, page directories | Portfolio and consulting content |
| `_includes/` | Shared header and footer |
| `css/`, `js/`, `images/` | Styles, interactions, and assets |
| `_qa/` | Build, content-integrity, and visual QA tooling |

Project claims and outcomes are presented in their individual case studies. This repository implements the website that presents them.
