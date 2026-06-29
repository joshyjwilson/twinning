# Images

Place all photos in this directory. To swap a placeholder for a real photo,
replace the `<div class="photo-placeholder ...">` block in the HTML with:

```html
<img src="images/your-photo.jpg" alt="Descriptive alt text" loading="lazy">
```

---

## Suggested naming conventions

### Hero images (1600 × 900px minimum, JPEG)
| Filename | Used on |
|---|---|
| `hero-home.jpg` | Home page full-height hero |
| `hero-about.jpg` | About page hero |
| `hero-twin-towns.jpg` | Twin Towns page hero |
| `hero-events.jpg` | Events page hero |
| `hero-contact.jpg` | Contact page hero |

To apply a hero image, find the `.hero` section in the relevant HTML file
and add `background-image: url('../images/hero-xxx.jpg');` to the inline
style, or update the CSS selector in `style.css`.

### Twin town photos (800 × 500px, JPEG)
| Filename | Description |
|---|---|
| `mezidon-canon-town.jpg` | Scenic view of Mézidon-Canon |
| `mezidon-canon-market.jpg` | Market or town square |
| `gronau-town.jpg` | Gronau (Leine) town centre |
| `gronau-weinfest.jpg` | Annual Weinfest |

### Group / event photos (800 × 600px, JPEG)
| Filename | Description |
|---|---|
| `visit-mezidon-2024.jpg` | 50th anniversary visit, May 2024 |
| `visit-gronau-2023.jpg` | Weinfest visit, August 2023 |
| `charter-signing-2018.jpg` | 30th anniversary charter signing |
| `anniversary-2023.jpg` | 50th anniversary celebrations in Honiton |

---

## Image optimisation

- **Hero images**: aim for < 400 KB. Use a tool like [Squoosh](https://squoosh.app) or ImageOptim.
- **Card / content images**: aim for < 200 KB.
- Use JPEG for photos, PNG for graphics or logos with transparency.
- Recommended max width: 1600px for hero images, 800px for content images.
- Always provide a meaningful `alt` attribute describing the photo content.
