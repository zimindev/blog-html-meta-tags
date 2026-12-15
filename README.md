# HTML Meta Tags for SEO and Social Media 🏷️

![HTML Meta Tags for SEO and Social Media](cover.png)

> A ready head section: title, description, viewport, canonical, robots, Open Graph and favicons, with notes on what works.

📖 Read on the blog: [blog.zimin.dev/html-meta-tags-for-seo-and-social-media](https://blog.zimin.dev/html-meta-tags-for-seo-and-social-media/)

▶️ Live demo: [zimindev.github.io/blog-html-meta-tags](https://zimindev.github.io/blog-html-meta-tags/)

Hi, friends! Visitors do not see the `<head>`, but it decides how your page looks in Google, in Telegram and in a browser tab. Here is a set you can copy into any project.

## The required minimum

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Coffee Beans with Delivery | My Shop</title>
  <meta name="description" content="Freshly roasted coffee beans. Delivery in 1-2 days, free from $30.">
</head>
```

- **title**: the tab and the link in search results. Unique for each page, the main words first. Long ones are cut, so about 60 characters is a sensible guide.
- **description**: often becomes the text under the link, about 150 characters. Google may choose another fragment of the page.
- **viewport**: without it, a phone shows a shrunken desktop version. Do not add `user-scalable=no`: people need zoom.

## How it looks in search

```html
<div class="result">
  <div class="result__url">https://example.com › coffee</div>
  <div class="result__title">Coffee Beans with Delivery | My Shop</div>
  <div class="result__text">Freshly roasted coffee beans. Delivery in 1-2 days, free from $30.</div>
</div>
```

## Open Graph: a preview in social media

```html
<meta property="og:type" content="website">
<meta property="og:title" content="Coffee Beans with Delivery">
<meta property="og:description" content="Freshly roasted, delivery in 1-2 days.">
<meta property="og:url" content="https://example.com/coffee/">
<meta property="og:image" content="https://example.com/img/coffee-og.jpg">
<meta name="twitter:card" content="summary_large_image">
```

The address of the image must be full, with `https://`. The usual size is 1200×630. Social networks keep the preview in their cache, so after changes refresh it in their debugging tools.

```html
<div class="preview">
  <div class="preview__image">☕</div>
  <div class="preview__body">
    <small>example.com</small>
    <strong>Coffee Beans with Delivery</strong>
    <span>Freshly roasted, delivery in 1-2 days.</span>
  </div>
</div>
```

## For search engines

```html
<!-- the main address, if the page opens at several -->
<link rel="canonical" href="https://example.com/coffee/">

<!-- keep the page out of search: thank-you page, cart -->
<meta name="robots" content="noindex">
```

Do not block a `noindex` page in `robots.txt`: the robot will not open it and will not see the tag.

## Icons and colour

```html
<link rel="icon" href="/favicon.svg" type="image/svg+xml">
<link rel="icon" href="/favicon.ico" sizes="32x32">
<link rel="apple-touch-icon" href="/apple-touch-icon.png">
<meta name="theme-color" content="#0d1117">
```

## What you do not need

Google has ignored `<meta name="keywords">` for many years. You can safely delete it.

Read more: [the meta tag on MDN](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/meta).

## Code examples

The demo is in `index.html` and `style.css`. All snippets from the article as separate files:

- [01-the-required-minimum.html](examples/01-the-required-minimum.html)
- [02-how-it-looks-in-search.html](examples/02-how-it-looks-in-search.html)
- [03-open-graph-a-preview-in-social-media.html](examples/03-open-graph-a-preview-in-social-media.html)
- [04-open-graph-a-preview-in-social-media.html](examples/04-open-graph-a-preview-in-social-media.html)
- [05-for-search-engines.html](examples/05-for-search-engines.html)
- [06-icons-and-colour.html](examples/06-icons-and-colour.html)

---

Author: [Sasha Zimin](https://zimin.dev) · Blog: [blog.zimin.dev](https://blog.zimin.dev)
