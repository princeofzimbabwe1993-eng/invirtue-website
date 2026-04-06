# InVirtue FZC Website

Clean, minimalist website for InVirtue FZC - an e-commerce consulting firm based in UAE.

## Pages

- `index.html` - Homepage with hero and services
- `about.html` - Company story and expertise
- `contact.html` - Contact page with Calendly CTA

## Design

- Pure black background (#000)
- White text (#fff)
- Space Grotesk font (Google Fonts)
- Subtle gradient blob animations
- Floating particle effects
- Corner bracket decorations
- Mobile responsive

## Local Development

```bash
# Simple Python server
python3 -m http.server 8080

# Then open http://localhost:8080
```

## Deployment (Cloudflare Pages)

1. Go to [Cloudflare Pages](https://pages.cloudflare.com/)
2. Connect your GitHub account
3. Select this repository (`invirtue-website`)
4. Build settings:
   - Framework preset: None
   - Build command: (leave empty)
   - Build output directory: `/` (or leave empty)
5. Deploy

### Custom Domain

1. After deployment, go to Custom Domains
2. Add `invirtue.org`
3. Update DNS at your registrar:
   - Add CNAME record: `@` → `invirtue-website.pages.dev`
   - Or use Cloudflare DNS for automatic setup

## License

© 2024 InVirtue FZC. All rights reserved.
