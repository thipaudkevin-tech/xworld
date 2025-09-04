# Wikipedia-Style Static Site

## Overview

This is a Wikipedia-style static site built with Astro and designed for deployment on Netlify. The project creates a multilingual encyclopedia-like website with French and English content, featuring articles organized by categories, client-side search functionality, and a responsive design that mimics Wikipedia's structure and appearance.

The site generates static pages from Markdown content, includes automated SEO features like sitemaps and robots.txt, and provides a seamless user experience with dark/light mode switching and language selection capabilities.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Framework
- **Astro**: Chosen for static site generation optimized for Netlify deployment
- **Tailwind CSS**: Utility-first CSS framework for responsive styling
- **Client-side rendering**: Minimal JavaScript for search and theme switching

### Content Management
- **Markdown-based content**: Articles stored as `.md` files in language-specific directories
- **YAML frontmatter**: Metadata including title, description, category, tags, and references
- **File-based routing**: Astro's convention-based routing with dynamic `[category]/[slug]` patterns
- **Multilingual structure**: Separate content directories for French (`/fr`) and English (`/en`)

### Search Implementation
- **MiniSearch**: Lightweight client-side search library
- **JSON search indices**: Auto-generated search data for each language
- **Real-time search**: Instant results without server round-trips
- **Content preprocessing**: Markdown syntax stripped from search content

### Content Structure
- **Category-based organization**: Articles grouped by topics (technology, science, history)
- **Cross-referencing**: Support for internal links between articles
- **Infoboxes**: Structured metadata display in article sidebars
- **Auto-generated table of contents**: Extracted from heading structure

### SEO and Discoverability
- **Dynamic sitemap generation**: XML sitemap created from content files
- **Robots.txt**: Search engine crawling instructions
- **Meta tags**: Title, description, and language metadata
- **Semantic HTML**: Proper heading hierarchy and article structure

### Styling and UX
- **Wikipedia-inspired design**: Familiar layout and typography
- **Responsive layout**: Mobile-first design with collapsible navigation
- **Dark/light mode**: Theme switching with system preference detection
- **Language switching**: Seamless transition between French and English versions

### Build and Deployment
- **Static site generation**: All pages pre-built for optimal performance
- **Netlify optimization**: Configuration for edge deployment and CDN distribution
- **Asset optimization**: Automated image and CSS optimization

## External Dependencies

### Core Framework
- **Astro 5.13.5**: Static site generator and build tool
- **@astrojs/markdown-remark**: Markdown processing and rendering

### Styling
- **Tailwind CSS 4.1.12**: Utility-first CSS framework
- **@tailwindcss/vite**: Vite integration for Tailwind

### Search Functionality
- **MiniSearch 7.1.2**: Client-side full-text search engine
- **Marked 16.2.1**: Markdown parser for content processing

### Development Tools
- **TypeScript**: Type safety and development experience
- **Vite**: Fast development server and build tool (via Astro)

### Deployment Platform
- **Netlify**: Static site hosting with CDN and automatic deployments
- **Git-based workflow**: Continuous deployment from repository changes

### Content Processing
- **GitHub Slugger**: URL-safe slug generation from headings
- **JS-YAML**: YAML frontmatter parsing
- **Shiki**: Syntax highlighting for code blocks
- **Remark/Rehype**: Markdown processing pipeline