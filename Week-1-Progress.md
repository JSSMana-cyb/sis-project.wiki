# Week 1 Progress (25/11 – 02/12)

## Done
- Created the GitHub repository with main and develop branches (develop is the default branch)
- Added README, LICENSE (MIT), .gitignore and .env.example
- Created the folder structure: src, include, tests, scripts, docs
- Added start.sh and stop.sh skeletons (set -euo pipefail, EXIT trap, shellcheck clean)
- Added a Dockerfile skeleton and a PR template with a self-review checklist
- Created milestones (Week 1–3), 16 issues and the project board

## Pull requests
- #2 Set up repository structure
- #18 Add script and Dockerfile skeletons
- #19 Add PR template with self-review checklist

## Closed issues
- #1, #3, #4, #5

## Plan for Week 2
- #6 start.sh: network, volume and PostgreSQL container
- #7 start.sh: pg_isready wait, build and run the app container
- #8 stop.sh and status.sh
- #9 Push the first image to Docker Hub