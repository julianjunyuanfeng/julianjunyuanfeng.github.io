---
layout: single
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
# Option 1 (recommended): In Google Docs, go to File -> Share -> Publish to web -> Embed,
# and paste the src URL (https://docs.google.com/document/d/e/.../pub?embedded=true).
# Option 2: Set sharing to "Anyone with the link can view" and use:
# https://docs.google.com/document/d/<DOC_ID>/preview
gdoc_embed_url: "https://docs.google.com/document/d/e/2PACX-1vQvjU3ny52dmLKLNGGycD_PB4Jgzm3Ms9GGeSQPDZE7j2rBEKFzQSIlKnCtftCwvQEQWp5_wSlaac2j/pub?embedded=true"
# Optional: link for visitors to open the Google Doc directly in a new tab.
gdoc_view_url: "https://docs.google.com/document/d/e/2PACX-1vQvjU3ny52dmLKLNGGycD_PB4Jgzm3Ms9GGeSQPDZE7j2rBEKFzQSIlKnCtftCwvQEQWp5_wSlaac2j/pub"
# Optional: fallback PDF link (e.g. "/files/cv.pdf").
pdf_url: ""
---

{% include base_path %}

{% if page.gdoc_embed_url and page.gdoc_embed_url != "" %}
{% assign has_gdoc_view = false %}
{% if page.gdoc_view_url and page.gdoc_view_url != "" %}{% assign has_gdoc_view = true %}{% endif %}
{% assign has_pdf = false %}
{% if page.pdf_url and page.pdf_url != "" %}{% assign has_pdf = true %}{% endif %}
{% if has_gdoc_view or has_pdf %}
<p style="margin-bottom: 0.75rem;">
{% if has_gdoc_view %}<a href="{{ page.gdoc_view_url }}" target="_blank" rel="noopener">Open in Google Docs</a>{% endif %}
{% if has_gdoc_view and has_pdf %}&nbsp;|&nbsp;{% endif %}
{% if has_pdf %}<a href="{{ base_path }}{{ page.pdf_url }}" target="_blank" rel="noopener">Download PDF</a>{% endif %}
</p>
{% endif %}
<iframe
  src="{{ page.gdoc_embed_url }}"
  title="Curriculum Vitae"
  style="width: 100%; height: 85vh; min-height: 680px; border: 1px solid var(--global-border-color, #d8d8d8); border-radius: 4px; background: #fff;"
  loading="lazy">
</iframe>
{% else %}
<div style="padding: 1.25rem 1.5rem; border: 1px dashed var(--global-border-color, #ccc); border-radius: 4px; color: var(--global-text-color-light, #666);">
<em>CV placeholder — set <code>gdoc_embed_url</code> in <code>_pages/cv.md</code> to embed your Google Doc here.</em>
</div>
{% if page.pdf_url and page.pdf_url != "" %}
<p style="margin-top: 1rem;">
<a href="{{ base_path }}{{ page.pdf_url }}" target="_blank" rel="noopener">Download PDF</a>
</p>
{% endif %}
{% endif %}
