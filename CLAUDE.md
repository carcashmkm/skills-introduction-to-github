# CLAUDE.md - AI Assistant Guide

## Repository Overview

This is a **GitHub Skills learning repository** ("Introduction to GitHub") - an educational course template designed to teach GitHub fundamentals through hands-on practice. The repository serves as both documentation and an interactive learning environment where users complete guided steps to learn Git/GitHub concepts.

**Type**: Educational template repository
**License**: MIT (GitHub, Inc.)
**Course Duration**: Less than 1 hour

## Directory Structure

```
skills-introduction-to-github/
├── .github/
│   ├── dependabot.yml              # Monthly GitHub Actions dependency updates
│   ├── steps/                      # Course step documentation
│   │   ├── -step.txt               # Current step tracker (contains step number)
│   │   ├── 0-welcome.md            # Welcome/intro step
│   │   ├── 1-create-a-branch.md    # Branch creation instructions
│   │   ├── 2-commit-a-file.md      # Commit instructions
│   │   ├── 3-open-a-pull-request.md # PR instructions
│   │   ├── 4-merge-your-pull-request.md # Merge instructions
│   │   └── X-finish.md             # Course completion
│   └── workflows/                  # GitHub Actions for course automation
│       ├── 0-welcome.yml           # Triggers on initial setup
│       ├── 1-create-a-branch.yml   # Triggers on branch creation
│       ├── 2-commit-a-file.yml     # Triggers on commit
│       ├── 3-open-a-pull-request.yml # Triggers on PR open
│       └── 4-merge-your-pull-request.yml # Triggers on merge
├── images/                         # Tutorial screenshots (14 PNGs)
├── .gitignore                      # Excludes compiled/OS/archive files
├── LICENSE                         # MIT License
├── README.md                       # Main course content and instructions
├── 01_Jupyter_Notebook_Overview.ipynb    # Python basics notebook
├── Project_IMDB_Movie_Reviews_Solution.ipynb # NLTK movie review analysis
├── STor.ipynb                      # Additional notebook
└── user_st_mm                      # Text data file
```

## Key Files

### Course Configuration
- **`.github/steps/-step.txt`**: Contains current step number (0-4 or X). Workflows read this to determine which automation to run.
- **`README.md`**: Primary course content with embedded HTML comments for template instructions.

### GitHub Actions Workflows
All workflows follow a consistent pattern:
1. Read current step from `-step.txt`
2. Check if repository is not a template
3. Validate specific conditions (branch name, event type)
4. Use `skills/action-update-step@v2` to advance course progression

### Step Documentation
Step files in `.github/steps/` contain markdown instructions for each course phase:
- **Step 0**: Welcome and course overview
- **Step 1**: Create branch named `my-first-branch`
- **Step 2**: Create and commit `PROFILE.md` file
- **Step 3**: Open a pull request
- **Step 4**: Merge pull request and clean up
- **Step X**: Course completion and next steps

## Development Conventions

### Branch Naming
- **`main`**: Primary branch, target for PRs
- **`my-first-branch`**: Expected branch name for course automation triggers
- **`claude/*`**: AI assistant working branches

### File Naming
- Kebab-case for markdown and YAML: `1-create-a-branch.md`
- Numbered prefixes for ordered content: `0-welcome.yml`, `1-create-a-branch.yml`

### Markdown Style
- GitHub-flavored markdown
- HTML comments for author/template notes (hidden in rendered view)
- Emoji for emphasis (`:wave:`, `:tada:`)
- Relative image paths: `/images/filename.png`
- Links to `docs.github.com` for GitHub documentation

### YAML/Actions Style
- Explicit `permissions` blocks
- Two-job pattern: `get_current_step` + `on_<action>` jobs
- Action version pinning: `actions/checkout@v4`
- Comments documenting trigger conditions

## Workflow Automation

The course uses GitHub Actions for automated progression:

| Event | Workflow | Advances To |
|-------|----------|-------------|
| Push to main (initial) | 0-welcome.yml | Step 1 |
| Branch `my-first-branch` created | 1-create-a-branch.yml | Step 2 |
| Push to `my-first-branch` | 2-commit-a-file.yml | Step 3 |
| PR opened from `my-first-branch` | 3-open-a-pull-request.yml | Step 4 |
| Push to main (after merge) | 4-merge-your-pull-request.yml | Step X |

## Working with This Repository

### For Course Content Changes
1. Edit step files in `.github/steps/` for instruction updates
2. Update `README.md` for main course content
3. Modify workflow files in `.github/workflows/` for automation changes
4. Add/replace images in `images/` directory

### For Course Progression Testing
1. Create branch `my-first-branch` to trigger Step 1 completion
2. Commit a file to the branch to trigger Step 2 completion
3. Open a PR to trigger Step 3 completion
4. Merge the PR to trigger Step 4 completion

### Git Commands
```bash
# Check current step
cat .github/steps/-step.txt

# Create the expected branch for course
git checkout -b my-first-branch

# Standard commit flow
git add <files>
git commit -m "Description"
git push -u origin <branch-name>
```

## Important Notes

- The `.github/steps/-step.txt` file controls course progression - changing it manually affects which workflows respond to events
- Workflows only run when the repository is NOT a template (checked via `github.event.repository.is_template` condition)
- The course expects specific branch names (`my-first-branch`) - using different names won't trigger automation
- Wait ~20 seconds after completing a step before refreshing to see README updates

## Supplementary Content

The repository includes additional Jupyter notebooks for Python/ML learning:
- `01_Jupyter_Notebook_Overview.ipynb`: Python basics crash course
- `Project_IMDB_Movie_Reviews_Solution.ipynb`: NLTK sentiment analysis example
- `STor.ipynb`: Additional notebook content

These are supplementary materials not directly related to the GitHub fundamentals course.
