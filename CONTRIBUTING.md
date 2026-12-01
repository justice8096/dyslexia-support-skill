# Contributing

Contributions are welcome! Here's how to get started.

## Development Setup

```bash
git clone https://github.com/justice8096/dyslexia-support-skill.git
cd dyslexia-support-skill
cd tooling
npm install
```

## Workflow

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/my-change`)
3. Make your changes in `source/` (the single source of truth)
4. Build all formats: `npm run build`
5. Run tests: `npm test`
6. Run type check: `npx tsc --noEmit`
7. Run security audit: `npm run audit`
8. Commit and push your branch
9. Open a Pull Request

## Source Structure

All content lives in `source/`. The build system (`tooling/build.ts`, run from the `tooling/` directory so the plugin root carries no package.json) generates 6 output formats from this single source. Never edit files in `dist/` directly — they are overwritten on every build.

- `source/manifest.json` — Central definition of skills and commands
- `source/skills/*.md` — Skill content (one file per skill)
- `source/commands/*.md` — Command content (one file per command)
- `source/templates/*.md` — Document templates
- `source/directory.json` — What goes into the Anthropic directory edition

## Anthropic Directory Edition

The repository root is the generic source and holds tooling, tests and audit output. The Anthropic plugin directory accepts only Markdown, text, JSON, YAML and image files from a publisher that is not a Verified organization, so the root is not what gets submitted.

`npm run build:directory` (from `tooling/`) copies the plugin's own files into `dist/directory/`, trims the README, and gates the result: allowed file types only, no shebang, no install or launcher commands, size and count limits, manifest and front matter checks, and links that stay inside the folder. A finding fails the build. CI runs the same gate on every push.

Pushing a version tag runs `.github/workflows/publish-directory.yml`, which commits that folder to the `directory` branch. The plugin directory follows that branch.

When the directory changes its rules, edit the lists at the top of `tooling/build-directory.ts`. When the README gains or loses a section, edit `source/directory.json`.

## Testing

The test suite (`tooling/test-build.ts`) runs 42 tests across 7 suites covering all build formats. Tests must pass before merging.

```bash
npm test              # Run all tests
npx tsx test-build.ts --verbose          # Verbose output
npx tsx test-build.ts --format openai    # Test a single format
```

## Areas Where Help Is Needed

- State-specific dyslexia mandate data
- Additional evidence-based program profiles
- Translations and multilingual support
- Validation studies for gap-analysis measures
- Integration examples with EdTech platforms

## Code of Conduct

Be respectful and constructive. This project serves educators and students with learning differences — keep that mission in mind.
