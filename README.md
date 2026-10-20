# Християнски Център Прелом (prelom.bg)

Статично Jekyll огледало на [prelom.bg](https://prelom.bg), тема [Minimal Mistakes](https://mademistakes.com/work/minimal-mistakes-jekyll-theme/), деплой към GitHub Pages чрез Actions.

Каноничен адрес: **https://prelom.bg** (`url: "https://prelom.bg"`, `baseurl: ""`). `www.prelom.bg` сочи с CNAME към `oneinterweb.github.io` и GitHub го пренасочва към apex.

Този PR към `main` трябва да се merge-не **само при DNS cutover**. Merge чупи preview-а на `https://oneinterweb.github.io/prelom/`.

## Локално пускане

Нужни са Ruby 3.2+, Bundler и (за повторна миграция) Python 3.

```bash
bundle install
bundle exec jekyll serve
```

Сайтът е на http://127.0.0.1:4000/ .

Пълна повторна миграция от публичния HTML:

```bash
python3 -m pip install -r migration/requirements.txt
python3 migration/migrate.py
bundle exec jekyll build
python3 migration/verify_urls.py
```

Подробности: [`migration/README.md`](migration/README.md).

## Как да добавите публикация

1. Създайте файл в `_posts/` с име `ГГГГ-ММ-ДД-кратък-slug.md` (датата е в часова зона Europe/Sofia).
2. Попълнете YAML front matter. За да запазите точния WordPress адрес, задайте `permalink` със същия slug (включително кирилица):

```markdown
---
title: "Заглавие на публикацията"
date: 2026-09-24 12:00:00
permalink: /заглавие-на-публикацията/
slug: заглавие-на-публикацията
author: admin
categories:
  - pouchenie
excerpt: "Кратко резюме за списъка и SEO."
---
```

3. Сложете оригиналните картинки в `wp-content/uploads/ГГГГ/ММ/`, по същата схема като стария WordPress път.
4. Commit и push към `main`. Actions прави build и публикува сайта.

Страниците живеят в `_pages/` със собствен `permalink: /slug/`.

## Домейн prelom.bg

Конфигурацията вече е за apex `prelom.bg` (`CNAME` в корена, празен `baseurl`).

1. Насочете apex `prelom.bg` към GitHub Pages (A записи към [IP-тата на GitHub Pages](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site)). Запазете MX, SPF, DMARC, DKIM и google-site-verification.
2. `www.prelom.bg` → CNAME `oneinterweb.github.io` (GitHub пренасочва към apex).
3. В GitHub: **Settings → Pages → Source = GitHub Actions** (не „Deploy from a branch“) и Custom domain = `prelom.bg`. Репозиторият трябва да е **public** за безплатен GitHub Pages план.
4. Merge към `main` **само при DNS cutover** — preview-ът `oneinterweb.github.io/prelom` спира да работи.

## Премахнати / заменени функции

| WordPress | Тук |
|---|---|
| Коментари | Премахнати, без заместител |
| Jetpack контактна форма (`/contact/`) | Статична HTML форма към **Formspree** (`formspree_endpoint` в `_config.yml`) |
| Търсене `?s=` | Lunr търсене на [`/search/`](/search/) (постове и съдържателни страници; формуляри, архиви и таксономии са изключени) |
| Мъртви PTA / MC4WP / Jetpack shortcodes | Премахнати; празните страници пренасочват към `/contact/` |
| deal.ai чат уиджет | Пропуснат |
| YouTube, Rumble, Vimeo, Facebook, sermon.net, Adobe Spark, Typeform | Запазени като iframe |
| PayPal (`/donate/`) и Mailchimp (`/newsletter/`) | Статични форми |
| Начална CRM форма | Премахната (мъртъв `threefold.life` скрипт) |
| `/category/<slug>/` и `/tag/<slug>/` | Статични архиви |

## Какво трябва да направи собственикът

1. **Settings → Pages → Source: GitHub Actions.** (готово)
2. Хранилището е **public**. (готово)
3. Formspree: `/contact/` и `/justice21/` пращат към `https://formspree.io/f/meaozyyk`. (готово)
4. PayPal на `/donate/` използва hosted button `DXW5MGAQ43QSJ` (`paypal_hosted_button_id` в `_config.yml`).
5. Домейн: `CNAME` + празен `baseurl` са готови; merge към `main` само при DNS cutover (виж по-горе).

## Лиценз на съдържанието

Текстът и медията принадлежат на Християнски център Прелом. Темата Minimal Mistakes е MIT.
