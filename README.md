# Texas Click Digital website

Built with Jekyll and published by GitHub Pages at https://www.texasclickdigital.com.

## Where to edit

- `_config.yml`: business name, phone, email, city, and service areas. These feed the page text, footer, Google structured data, and `llms.txt`.
- `_config.yml` → `newsletter`: the "Get tips and offers" email signup in the footer. Paste your Mailchimp embedded form URL into `action` to send signups to Mailchimp instead of Formspree.
- `_data/services.yml`: the service cards.
- `_data/ai.yml`: the AI & automation cards.
- `_data/faq.yml`: the FAQ (also used for Google FAQ structured data).
- `_data/testimonials.yml`: client reviews.
- `_services/`: one file per service page (for example `/services/web-design/`). Front matter holds the title, search description, "what's included" cards, and FAQ; the text below it is the page body.
- `_areas/`: one file per city page (for example `/areas/lewisville-tx/`). Add a city by copying one of these files; it then shows up in the footer, menus, sitemap, and `llms.txt` automatically. Keep its `title` the same as the city name in `_config.yml` so the homepage links to it.
- `services/index.html` and `areas/index.html`: the overview pages that list every service and city.
- `_layouts/`: page templates for the service and city pages.
- `_includes/`: one file per page section.
- `assets/css/style.css`: all styling.

## Preview locally

```
gem install jekyll
jekyll serve
```
