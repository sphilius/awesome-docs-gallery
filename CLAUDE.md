# CLAUDE.md - Awesome Docs Gallery

## Project Overview

**Awesome Docs Gallery** is an open-source, crowdsourced showcase of the best developer documentation sites on the internet. Built and maintained by Hashnode, this project helps developers discover high-quality documentation resources across various technology categories.

- **Live Site**: https://awesome-docs.gallery
- **Repository**: https://github.com/Hashnode/awesome-docs-gallery
- **License**: MIT
- **Maintained by**: Hashnode

## Purpose & Goals

The gallery serves multiple purposes:

1. **Discovery Platform**: Help developers find exemplary documentation sites for inspiration and learning
2. **Quality Showcase**: Curate only the highest-quality developer documentation
3. **Community Resource**: Build a community-driven directory maintained by developers, for developers
4. **Tool Directory**: Highlight documentation platforms and tools available to teams

## Tech Stack

### Core Technologies
- **Framework**: Next.js 14.2.15 (App Router)
- **Language**: TypeScript 5
- **UI Library**: React 18
- **Styling**: Tailwind CSS 3.4
- **Component Library**: shadcn/ui (Radix UI primitives)
- **Animations**: Framer Motion 11.11
- **Deployment**: Vercel
- **Image CDN**: Hashnode CDN

### Key Dependencies
```json
{
  "next": "14.2.15",
  "react": "18",
  "typescript": "5",
  "tailwindcss": "3.4.1",
  "framer-motion": "11.11.8",
  "@radix-ui/react-*": "latest",
  "lucide-react": "0.452.0"
}
```

## Project Structure

```
awesome-docs-gallery/
├── src/
│   ├── app/                    # Next.js App Router pages
│   │   ├── contribute/         # Contribution guide page
│   │   ├── tools/              # Documentation tools page
│   │   ├── fonts/              # Custom fonts
│   │   ├── layout.tsx          # Root layout
│   │   ├── page.tsx            # Home page
│   │   └── globals.css         # Global styles
│   ├── components/             # React components
│   │   ├── ui/                 # shadcn/ui components
│   │   ├── DocCard.tsx         # Documentation card component
│   │   ├── Header.tsx          # Site header with navigation
│   │   ├── Footer.tsx          # Site footer
│   │   ├── SearchBar.tsx       # Search functionality
│   │   ├── HomePageContent.tsx # Home page logic
│   │   ├── ToolsPageContent.tsx # Tools page logic
│   │   └── ContributePageContent.tsx # Contribute page logic
│   ├── data/
│   │   └── data.json           # Documentation entries (51 sites)
│   └── lib/                    # Utility functions
├── public/
│   └── images/                 # Static assets
├── CONTRIBUTING.md             # Contribution guidelines
├── README.md                   # Project README
├── LICENSE                     # MIT License
└── package.json                # Dependencies
```

## Key Features

### 1. Documentation Gallery (Home Page)
- **51 curated documentation sites** across 20+ categories
- **Categories**: Framework, API, Cloud, DevOps, ML-AI, DB, Web, VCS, Payment, SaaS, and more
- **Featured Section**: Highlights top-tier documentation (Stripe, MDN, Next.js, React, Docker, Auth0)
- **Search**: Real-time filtering by title and description
- **Category Filter**: Filter by specific technology category
- **Responsive Grid**: Adaptive layout for all screen sizes
- **Dark Mode**: Full dark mode support with smooth transitions

### 2. Documentation Tools Page
- **12 documentation platforms** featured:
  - Hashnode Docs (headless CMS, GitHub sync, AI features)
  - Docusaurus (Meta's open-source framework)
  - GitBook (knowledge base platform)
  - ReadMe (interactive API docs)
  - Postman API Documentation
  - SwaggerHub (OpenAPI integration)
  - Redocly (customizable API docs)
  - Slate (clean API documentation)
  - Stoplight (visual API design)
  - MkDocs (static site generator)
  - Sphinx (Python documentation)
  - Fern (API platform with SDK generation)

### 3. Contribute Page
- Guidelines for adding new documentation sites
- Instructions for adding documentation tools
- Link to GitHub repository
- Image upload instructions (Hashnode CDN)

### 4. Interactive UI
- **Framer Motion animations**: Smooth page transitions, stagger effects
- **Hover effects**: Interactive cards with elevation changes
- **Gradient backgrounds**: Animated SVG backgrounds
- **Responsive navigation**: Mobile-friendly menu

## Data Structure

### Documentation Entry Schema

Each documentation site in `src/data/data.json` follows this structure:

```json
{
  "id": 1,
  "title": "Stripe Documentation",
  "description": "Comprehensive, developer-friendly guides and API references...",
  "link": "https://docs.stripe.com/",
  "logo": "https://cdn.hashnode.com/res/hashnode/image/upload/...",
  "screenshot": "https://cdn.hashnode.com/res/hashnode/image/upload/...",
  "category": "Payment",
  "featured": true,
  "x": "https://x.com/stripe",
  "github": "https://github.com/stripe",
  "linkedin": "https://www.linkedin.com/company/stripe/"
}
```

### Documentation Tool Schema

Tools are defined in `src/components/ToolsPageContent.tsx`:

```typescript
{
  id: 1,
  title: "Docs by Hashnode",
  description: "The content engine for your API docs...",
  link: "https://hashnode.com/products/docs",
  logo: "https://cdn.hashnode.com/res/hashnode/image/upload/...",
  screenshot: "https://cdn.hashnode.com/res/hashnode/image/upload/...",
  github: "https://github.com/hashnode",
  linkedin: "https://linkedin.com/company/hashnode",
  x: "https://x.com/hashnode",
  category: "",
  featured: false
}
```

## Development Workflow

### Getting Started

```bash
# Install dependencies
npm install

# Run development server
npm run dev

# Build for production
npm run build

# Start production server
npm start

# Run linter
npm run lint
```

### Adding New Documentation Sites

1. **Fork the repository**
2. **Add entry to `src/data/data.json`**:
   - Use next available ID number
   - Upload images to [Hashnode Image Uploader](https://hashnode.com/uploader)
   - Include all required fields (title, description, link, logo, screenshot, category)
   - Add social links (x, github, linkedin) when available
   - Set `featured: false` (maintainers will curate featured items)
3. **Test locally**: Ensure entry displays correctly
4. **Submit PR**: Include description of the documentation site
5. **Review**: Maintainers will review quality and accuracy

### Adding Documentation Tools

1. **Edit `src/components/ToolsPageContent.tsx`**
2. **Add to `docsTools` array** with same schema as above
3. **Test and submit PR**

## Recent Contributions & Activity

### Recently Added Documentation Sites
- React Native (cross-platform development)
- gRPC (Google's RPC framework)
- Cerbos (authorization/policy decision point)
- KitOps (MLOps workflows)
- Deno (modern JavaScript runtime)
- Kaggle (data science and ML)
- Render (cloud deployment)
- Pieces (developer tools)
- Requestly (network request modification)
- Phaser (2D game framework)
- Outerbase (no-code database management)

### Bug Fixes
- Flexbox layout issues in DocCard component
- Canonical URL configuration
- Category filtering improvements

## What's Working Well

✅ **Community Growth**: 14+ merged PRs with active community contributions
✅ **Clean Codebase**: Well-organized, maintainable TypeScript/React code
✅ **User Experience**: Smooth animations, intuitive navigation, excellent dark mode
✅ **Scalability**: Easy to add new entries via JSON structure
✅ **Modern Stack**: Leveraging Next.js 14 App Router and latest React patterns
✅ **Design System**: Consistent UI using shadcn/ui components
✅ **Performance**: Fast page loads with Vercel deployment

## Known Issues & Limitations

⚠️ **Data Management**: JSON file growing large (51 entries, 664 lines) - would benefit from database migration
⚠️ **No Validation**: No automated schema validation or URL checking for new entries
⚠️ **Limited SEO**: Missing comprehensive meta tags, structured data, and sitemap
⚠️ **No Analytics**: Can't track popular docs or user engagement
⚠️ **Manual Process**: PR review is entirely manual, could use automated checks
⚠️ **No API**: No programmatic access to gallery data
⚠️ **No Tests**: No visible test suite for components or functionality
⚠️ **Duplicate Social Links**: Some entries have incomplete or duplicate social media links

## Roadmap & Future Improvements

### Phase 1: Documentation & Quality (Current)
- [x] Create comprehensive CLAUDE.md
- [ ] Add JSON schema validation for contributions
- [ ] Implement automated PR checks (URL validation, schema compliance)
- [ ] Add comprehensive SEO (meta tags, Open Graph, structured data)
- [ ] Create sitemap.xml for better indexing
- [ ] Add robots.txt

### Phase 2: Enhancement & Features
- [ ] Database migration (Postgres/Supabase) for better scalability
- [ ] REST API endpoints for programmatic access
- [ ] Analytics integration (page views, popular docs)
- [ ] User submission form (instead of manual JSON editing)
- [ ] Advanced filtering (tags, tech stack, company size)
- [ ] RSS/Atom feed for new additions
- [ ] Newsletter integration for updates

### Phase 3: Community & Engagement
- [ ] User ratings/voting system
- [ ] Comments and discussions
- [ ] Documentation quality scoring
- [ ] Bookmark/favorites functionality
- [ ] Share functionality
- [ ] "Suggest a doc" feature
- [ ] Community badges for contributors

### Phase 4: Advanced Features
- [ ] AI-powered documentation search
- [ ] Documentation comparison tool
- [ ] Live status monitoring (docs site uptime)
- [ ] Integration with doc platforms for auto-updates
- [ ] Documentation best practices guide
- [ ] API for third-party integrations
- [ ] Mobile app

## Architecture Decisions

### Why Next.js App Router?
- Server components for better performance
- Simplified routing with file-based system
- Built-in SEO optimizations
- Excellent developer experience

### Why JSON for Data Storage?
- **Pros**: Simple, version-controlled, easy to contribute, no database overhead
- **Cons**: Scaling limitations, no relational data, manual validation
- **Future**: Plan to migrate to database when >100 entries

### Why shadcn/ui?
- Copy-paste components (no dependency bloat)
- Full customization control
- Built on Radix UI (accessibility)
- Tailwind CSS integration

### Why Hashnode CDN for Images?
- Free, fast CDN
- Consistent with Hashnode's ecosystem
- Easy for contributors to use
- No local image management

## Contributing Guidelines

### Code Style
- TypeScript for all new code
- Functional React components with hooks
- Tailwind CSS for styling (no CSS modules)
- ESLint configuration must pass
- Meaningful component and variable names

### PR Requirements
1. **Descriptive title and description**
2. **Test locally** before submitting
3. **Follow existing patterns** in codebase
4. **One feature/fix per PR**
5. **Update documentation** if needed

### Quality Standards for Documentation Sites
To be included, documentation must:
- ✅ Be actively maintained
- ✅ Have high-quality content and design
- ✅ Serve developer audience
- ✅ Be publicly accessible
- ✅ Have good navigation and search
- ✅ Provide clear examples

## Deployment

### Vercel Configuration
- **Framework**: Next.js
- **Build Command**: `npm run build`
- **Output Directory**: `.next`
- **Install Command**: `npm install`
- **Node Version**: 20.x

### Environment Variables
Currently no environment variables required (all public data).

### Custom Domain
- Production: https://awesome-docs.gallery
- Vercel automatic HTTPS

## Support & Contact

- **Issues**: [GitHub Issues](https://github.com/Hashnode/awesome-docs-gallery/issues)
- **Discussions**: [GitHub Discussions](https://github.com/Hashnode/awesome-docs-gallery/discussions)
- **Twitter**: [@hashnode](https://x.com/hashnode)
- **Website**: [hashnode.com](https://hashnode.com)

## Additional Resources

- [Next.js Documentation](https://nextjs.org/docs)
- [Tailwind CSS Docs](https://tailwindcss.com/docs)
- [shadcn/ui Components](https://ui.shadcn.com/)
- [Framer Motion Docs](https://www.framer.com/motion/)
- [Hashnode Docs](https://hashnode.com/products/docs)

## License

MIT License - see [LICENSE](./LICENSE) file for details.

Copyright (c) 2024 Hashnode

---

**Last Updated**: November 16, 2024
**Total Documentation Sites**: 51
**Total Documentation Tools**: 12
**Contributors**: 15+
**Status**: Active Development
