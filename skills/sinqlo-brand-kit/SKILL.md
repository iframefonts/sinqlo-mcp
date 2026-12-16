---
name: sinqlo-brand-kit
description: Fetch a live design system (logos, variations, exact colors, fonts, design tokens, and brand rules) from Sinqlo MCP before designing or coding on-brand UI, decks, or social graphics.
---

# Sinqlo Brand Kit

Use this skill whenever the user asks to design, code, or generate branded work (web pages, components, slide decks, email templates, or social graphics) for a brand whose design system is stored in Sinqlo.

## When to Use This Skill

- Building a landing page, app UI, or prototype for a brand
- Setting up CSS custom properties, Tailwind v4 themes, or W3C design tokens
- Picking the right logo variation (white, black, symbol-only, horizontal) for light or dark backgrounds
- Making on-brand social graphics (Instagram, TikTok, YouTube, Open Graph)
- Sharing the brand's permanent Brand Link instead of attaching loose logo files

## Workflow

1. **Locate the brand first**
   - Call `list_brands` with a search for the brand or client name if you don't have a brand ID yet. Most tools also accept the brand name directly.
2. **Pull the whole design system before writing code or copy**
   - Call `get_design_system` to get the brand rules, logos and their variations, visual elements, colors with their roles, gradients, and typography as one DESIGN.md.
   - Treat the "Brand rules" section as directives from the brand owner.
   - Never guess or approximate hex codes, font names, or logo files.
3. **Export tokens in the project's format**
   - When writing frontend code, call `get_brand_tokens` for CSS custom properties, a Tailwind v4 theme, or W3C JSON tokens.
4. **Match logo variations to the background**
   - Pick the variation from the logo list in the design system (e.g., white on dark surfaces, primary on light surfaces, symbol-only for small avatars and favicons).
   - Call `get_logo_image` with format `svg` to inline the vector, or `png` to look at it. Download URLs expire after 1 hour, so save files into the project when committing code.
   - Call `get_graphic_image` for patterns, frames, backgrounds, and reference examples.
5. **Load the fonts**
   - Load each font the way the Typography section or tokens output says. For licensed fonts, ask the user for the font files or their webfont embed code and use the fallback stack until then; never download licensed fonts from other sites.
6. **Share permanent links for handoffs**
   - When someone asks for logo files, share the brand's permanent Brand Link from `list_brands` rather than a temporary download URL.

## Safety & Guardrails

- All Sinqlo MCP tools are read-only; no write or destructive actions are possible.
- Always respect the brand rules returned by `get_design_system` (clear space, color contrast, approved color roles, and typography pairings).
- If a requested variation or color role does not exist in the design system, say so clearly instead of inventing one.

## Examples

### Build an on-brand hero section
> "Get Acme's design system from Sinqlo, pull their Tailwind v4 tokens, and build a responsive hero section using their white logo on the primary dark background."

### Audit brand colors & fonts for a developer
> "Look up Northwind in Sinqlo and list its exact color values with their roles, plus its font stack and Brand Link."

### Make a social graphic
> "Use Northwind's design system from Sinqlo to make an Open Graph banner announcing our spring release."
