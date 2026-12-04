# Bonus 3 - Better Basics Guide - Rubric

## Score: / 20 required (3%), / 8 optional (2%)

Grading notes:
- Required sections are scored out of 20 and worth up to 3%; the optional Docker Compose section is scored out of 8 and worth up to 2%. Each part is scaled by its score (e.g. 15 / 20 = 2.25%).
- 1 point per box unless noted.
- **No documentation, no credit** - without the new sections in `basics-guide/README.md`, this bonus earns 0.
- Documentation items are scaled - partial credit for incomplete or unclear explanations.

Graded on the new sections in `basics-guide/README.md`. Each entry needs an explanation in your own words and an example with real arguments. Bonus 3 does not change the Project 1 score.

## `.github` folder ( / 1)

- [ ] What the `.github` folder holds and why GitHub looks for it

## GitHub Actions ( / 8)

- [ ] Where workflow files must be located to be enabled
- [ ] How to disable or archive a workflow
- [ ] Format of a workflow file (`name`, `on`, `jobs`, `runs-on`, `steps`)
- [ ] Sample trigger
- [ ] Where to find information on other triggers
- [ ] Sample job
- [ ] Where to find information about runners
- [ ] Where to browse the GitHub Actions Marketplace

## Command Line Docker - additions ( / 5)

- [ ] `run` with `-d`, `--restart`, and `-v`
- [ ] `login`, including creating a PAT and using it in place of a password (no real PAT in the guide)
- [ ] `build`, including tagging with `-t`
- [ ] `pull`
- [ ] `push`

## Dockerfiles ( / 6)

What it does and an example

- [ ] `FROM`
- [ ] `COPY`
- [ ] `ADD`, including how it differs from `COPY`
- [ ] `RUN`
- [ ] `CMD`
- [ ] `EXPOSE`

## Docker Compose - optional ( / 8)

Worth up to 2%, scaled by score (e.g. 6 / 8 = 1.5%). Scored separately from the required sections.

- [ ] What Docker Compose is, and when to use it instead of `docker run`
- [ ] Compose file name and location
- [ ] Top-level structure: `services`, `networks`, `volumes`
- [ ] `image` versus `build` for a service
- [ ] `ports` and `volumes` for a service
- [ ] `environment`, `restart`, and `depends_on` for a service
- [ ] Complete sample compose file with at least two services, with each part explained
- [ ] Commands: `docker compose up -d`, `down`, `ps`, and `logs`

## Point Deductions - Penalty Total: 

Taken from the required sections' 20 points.

- [ ] Not in `basics-guide/README.md` in your basics repository, or no compare link - 4 points
- [ ] Secret committed (such as a DockerHub PAT) - 1 point
- [ ] Poor markdown formatting, or task text left in the documentation - up to 2 points, scaled by severity
- [ ] Single or mass commit - not built up over multiple small, descriptive commits - 1 point
- [ ] No citations - sources (including AI tools, with the prompts used) not cited - 2 points
- [ ] Submission appears AI-generated without citation or describes work not done - score held at 0 pending an instructor meeting
