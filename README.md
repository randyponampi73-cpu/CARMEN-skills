# CARMEN Private Built-in Skills Repository

This private repository stores CARMEN's 71 built-in `SKILL.md` packages outside the public CARMEN repository.

## Configuration in CARMEN

Configure one of the following in CARMEN's `.env`:

1. **Private Git repository (HTTPS + read-only token):**
   ```env
   CARMEN_BUILTIN_SKILLS_REPO_URL=https://github.com/<owner>/CARMEN-skills.git
   CARMEN_BUILTIN_SKILLS_REPO_BRANCH=main
   CARMEN_BUILTIN_SKILLS_GIT_TOKEN=<read-only-pat>
   ```

2. **Local directory / Docker read-only volume mount:**
   ```env
   CARMEN_BUILTIN_SKILLS_DIR=/path/to/CARMEN-skills
   ```
