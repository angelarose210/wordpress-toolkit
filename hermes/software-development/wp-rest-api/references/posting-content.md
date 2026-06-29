# Posting Content via REST API (Client Usage)

## The wpautop problem

When posting HTML content to the WordPress REST API (`POST /wp-json/wp/v2/posts`), WordPress processes it through `wpautop()`, which converts line breaks to `<p>` tags. This breaks custom HTML/CSS layouts.

## Solution: Use Gutenberg block wrappers

Wrap your HTML content in Gutenberg block comments to preserve it exactly:

### Custom HTML block (recommended for raw HTML)

```json
{
  "title": "My Post",
  "content": "<!-- wp:html -->\n<div class=\"my-custom-layout\">Your HTML here</div>\n<!-- /wp:html -->",
  "status": "draft"
}
```

### Multiple blocks

You can combine multiple blocks:

```json
{
  "content": "<!-- wp:paragraph -->\n<p>Intro paragraph.</p>\n<!-- /wp:paragraph -->\n\n<!-- wp:html -->\n<div class=\"custom-section\">Raw HTML preserved here</div>\n<!-- /wp:html -->\n\n<!-- wp:paragraph -->\n<p>Closing paragraph.</p>\n<!-- /wp:paragraph -->"
}
```

### Common block wrappers

| Block Type | Opening | Closing |
|------------|---------|---------|
| Custom HTML | `<!-- wp:html -->` | `<!-- /wp:html -->` |
| Paragraph | `<!-- wp:paragraph -->` | `<!-- /wp:paragraph -->` |
| Heading | `<!-- wp:heading {"level":2} -->` | `<!-- /wp:heading -->` |
| Image | `<!-- wp:image {"id":123} -->` | `<!-- /wp:image -->` |
| Group | `<!-- wp:group -->` | `<!-- /wp:group -->` |

## Example: Posting styled HTML via curl

```bash
# Wrap HTML in Custom HTML block to prevent wpautop
HTML_CONTENT='<!-- wp:html -->
<style>
  .my-class { color: red; }
</style>
<div class="my-class">
  Styled content here
</div>
<!-- /wp:html -->'

# Escape for JSON
JSON_CONTENT=$(echo "$HTML_CONTENT" | python3 -c 'import sys,json; print(json.dumps(sys.stdin.read()))')

curl -X POST "https://example.com/wp-json/wp/v2/posts" \
  -H "Authorization: Basic $(echo -n 'user:app_password' | base64)" \
  -H "Content-Type: application/json" \
  -d "{\"title\":\"My Post\",\"content\":$JSON_CONTENT,\"status\":\"draft\"}"
```

## When to use each approach

- **`<!-- wp:html -->`**: For raw HTML with inline styles, scripts, or complex layouts that must be preserved exactly.
- **`<!-- wp:paragraph -->`**: For simple text content that should follow theme styling.
- **No wrapper**: Only for plain text or when you intentionally want WordPress to process the content.

## Troubleshooting

If your HTML is still being modified:

1. Verify the block comments are on their own lines
2. Check for extra whitespace inside the block comments
3. Ensure the content type is `application/json`
4. View the post in the Block Editor to confirm it's recognized as a Custom HTML block
