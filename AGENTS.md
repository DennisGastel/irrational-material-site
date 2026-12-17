# Irrational Material — website development workflow

Production: https://irrationalmaterial.space/
Production branch: `main` (GitHub Pages).
Development branch: `development`.

## Iterate locally first
- Check out `development` and use a local working tree for design edits. Do not edit `main` directly.
- Start the preview from the repository root with `python3 -m http.server 4174 --bind 127.0.0.1`. Open http://127.0.0.1:4174/ in the development browser. This is a local preview, not a public staging URL.
- Keep the preview running during an active local development session. Show actual browser previews or screenshots where possible; use desktop and mobile widths, and test relevant interactions. Do not claim browser verification without performing it.
- Iterate without committing or pushing every small change. Checkpoint to `development` only when useful or requested.
- If working in a remote chat without a local checkout, use the development branch for staged changes and disclose preview limitations.

## Publish only with explicit user approval
- Never push, merge, or deploy production changes until Dennis explicitly requests publication.
- When approved, review the diff against `main`, check HTML/JavaScript and relevant browser interactions, then open a pull request from `development` to `main` and merge only the approved changes.
- Verify the GitHub Pages deployment and public URL. Report any unverified behavior.
- Keep production DNS and hosting settings intact; do not modify them during design iteration.

## Site-specific constraints
The public teaser is index.html. Preserve the typewriter animation, noise field, existing wording and shared navigation unless explicitly revised. Do not copy from or publish the private irrational-material writing/research repository. Keep the original CNAME unchanged.
The shared project navigation links to https://meand.world/, https://irrationalmaterial.space/, and https://powderbunnies.com/. In local development, these absolute links may open the live sites. Do not edit Powder Bunnies without an explicit request.
