# Bonus Options

- [Overview](#overview)
- [Where Your Work Goes](#where-your-work-goes)
- [Bonus 1 - Refresh the Pool](#bonus-1---refresh-the-pool---5-extra-credit)
- [Bonus 2 - Zhu Li, Do the Thing!](#bonus-2---zhu-li-do-the-thing---5-extra-credit)
- [Bonus 3 - Better Basics Guide](#bonus-3---better-basics-guide---5-extra-credit)
- [Documentation and Partial Credit](#documentation-and-partial-credit)
- [Formatting, Commits, Sources, and AI](#formatting-commits-sources-and-ai)
- [Submission](#submission)
- Rubrics: [Bonus 1](Rubric-Bonus1.md), [Bonus 2](Rubric-Bonus2.md), [Bonus 3](Rubric-Bonus3.md)

## Overview

Each bonus revisits earlier work with what you have learned since:

| Bonus | Revisits | Repository |
|---|---|---|
| [Bonus 1 - Refresh the Pool](#bonus-1---refresh-the-pool---5-extra-credit) | your load balancer - payload-triggered container updates across the pool | aws |
| [Bonus 2 - Zhu Li, Do the Thing!](#bonus-2---zhu-li-do-the-thing---5-extra-credit) | your load balancer - a CloudFormation template that builds it with no manual setup | aws |
| [Bonus 3 - Better Basics Guide](#bonus-3---better-basics-guide---5-extra-credit) | your Project 1 Basics Guide - new semester topics | basics |

You may complete **any or all** of them. They are independent - none requires another. Each is worth up to **5% extra credit**, scaled by its rubric score (e.g. 15 / 20 = 3.75%). Bonus 3 splits its 5% between required sections and an optional section.

## Where Your Work Goes

**Bonus 1 and Bonus 2:** in the folder where you completed your load balancer project (`AWS-LB` in your aws repository), create a folder named exactly `BONUS` containing:

- `README.md` - documentation for the bonus(es) you attempted, with a `Bonus 1` and / or `Bonus 2` heading
- `proxy/` - files you put on the proxy (scripts, hook definitions, service files, `haproxy.cfg`)
- `hosts/` - files you put on the hosts, if any
- your CloudFormation template(s) - named below
- `images/` - your screenshots and diagram(s)

**Bonus 3:** in your basics repository (`ceg3120-basics-lastname-f26`), keep working in `basics-guide/README.md` - the same guide you submitted for Project 1. See [Bonus 3](#bonus-3---better-basics-guide---5-extra-credit).

## Bonus 1 - Refresh the Pool - 5% Extra Credit

Make the hosts in your pool update to the newest `latest` image of your web application when a **payload** tells them to.

### Requirements

1. **Pick a trigger source** and justify it in your documentation:
   - a **DockerHub webhook**, sent when a new image is pushed to your repository, or
   - a **GitHub webhook**, sent by an event that happens *after* your new image is in DockerHub
2. **One payload refreshes every host.** After one valid payload, **all** hosts in the pool run a new container from the new `latest` image. Your hosts are on a private subnet - getting the payload to all of them is part of your design.
3. **Each refresh** stops and removes the old container, pulls `latest`, and runs the new container detached with a restart policy, on the same port mapping as before.
4. **Only trust valid payloads.** Any listener that can trigger a refresh must reject requests that don't come from your trusted sender.
   - GitHub signs its payloads - validate the signature with a shared secret.
   - DockerHub does not sign its payloads - use the best protection you can (such as a secret token in the hook URL) and document what it does **not** protect against.
5. **Listeners run as services** - enabled, and started on boot.
6. **Security Groups** - any port you open for a listener is open only to the sources that need it. Add these rules to a copy of your load balancer template named `YOURLASTNAME-bonus1-cf.yml`.

Pull-based updaters that check DockerHub on a timer (Watchtower, `cron` polling, etc.) **do not** meet the requirement - the refresh must be triggered by a payload.

### Documentation

In `BONUS/README.md`, under a `Bonus 1` heading:

1. **Overview** - the goal, your trigger source and why you chose it, and the DockerHub repository your hosts run
2. **Diagram** that renders on GitHub, showing where the new image comes from, the payload's path to **each** host, and the path each host uses to pull the image - with notes that walk the reader through it
3. **Design** - how one payload reaches every host, and why you chose that approach over the alternatives you considered
4. **Security** - how each listener validates requests, what that does not protect against, and why each new Security Group rule is needed
5. **Files** - a link to and explanation of each file in `proxy/` and `hosts/`, and where it lives on the instance
6. **Recreate it** - step-by-step instructions, including configuring the DockerHub or GitHub webhook
7. **Testing and proof** - see below
8. **Roadblocks** - if anything does not work, see [Documentation and Partial Credit](#documentation-and-partial-credit)

### Testing and Proof

Add screenshots to `BONUS/images/` and embed each one in your README **with a sentence saying what it proves**.

1. **Services** - each listener service `active` and `enabled`
2. **Before** - on **each** host, `docker ps` showing the running container's ID
3. **Payload delivery** - the delivery in DockerHub's webhook history or GitHub's **Recent Deliveries**, and the matching log entry from your listener
4. **After** - on **each** host, `docker ps` showing a new container ID, and your visible change at the load balancer's public IP
5. **Negative test** - a request that fails your validation (for example, a `curl` POST without a valid signature or token): the response, the listener log entry, and unchanged container IDs

## Bonus 2 - [Zhu Li, Do the Thing!](https://www.youtube.com/watch?v=mofRHlO1E_A) - 5% Extra Credit

Rebuild your load balancer's CloudFormation template so that once the stack reaches `CREATE_COMPLETE` and `UserData` finishes, **the load balancer serves your site without logging in to any instance**.

Name your template `YOURLASTNAME-bonus2-cf.yml`.

### Requirements

1. **Proxy:** `UserData` installs `haproxy`, places **your** `haproxy.cfg`, validates it, and enables / restarts the service.
2. **Hosts:** `UserData` installs and enables `docker`, then pulls and runs your web application image detached with a restart policy.
3. **Everything else your design needs** - software, files, and service files - is set up by the template. If you also completed Bonus 1, that includes its listeners, scripts, and hook definitions.
4. **Files:** write file contents directly in `UserData` (heredocs) or download them from your repository (for example, from `raw.githubusercontent.com`). Downloaded files must match the files in `BONUS/`.
5. **Parameters:** your home IP, your DockerHub image, and any secret are template `Parameters`. Secrets use `NoEcho: true` and are never hard-coded or committed.
6. **Security Groups:** proxy and host rules allow only what your design needs.
7. **Fail loudly:** `UserData` runs with `#!/bin/bash -xe` and no `|| true`, so a failed step shows in `/var/log/cloud-init-output.log`.

Some steps can't happen in the template (for example, creating a webhook in DockerHub or GitHub). Document what is still manual and why.

> [!WARNING]
> The NAT Gateway is charged by the hour, whether or not you are using it. Delete your stack (or the NAT Gateway) when you are not testing.

### Documentation

In `BONUS/README.md`, under a `Bonus 2` heading:

1. **Diagram** that renders on GitHub, showing what the template sets up on each instance and where each file comes from
2. **`UserData` walkthrough** - what each block does, in the order it runs
3. **Build it** - how to build the stack, including each Parameter and what to enter
4. **What is still manual** - each step that is not automated, and why
5. **Cost and cleanup** - which resources cost money while idle and how to remove them
6. **Testing and proof** - see below
7. **Roadblocks** - if anything does not work, see [Documentation and Partial Credit](#documentation-and-partial-credit)

### Testing and Proof

Build a **fresh** stack from `YOURLASTNAME-bonus2-cf.yml` and do not log in to configure anything. Add screenshots to `BONUS/images/` and embed each one in your README **with a sentence saying what it proves**.

1. **Stack build** - `CREATE_COMPLETE` (stack name visible) and the **Parameters** tab, with any secret masked
2. **`UserData` ran** - the end of `/var/log/cloud-init-output.log` on the proxy and on one host, showing every step finished without errors
3. **`haproxy`** - `haproxy -c -f <config file>` reporting `Configuration file is valid`, and `systemctl status haproxy` active
4. **Pool is up** - the `haproxy` stats page showing every host UP, with traffic spread across them
5. **Site** - your site in a browser at `http://<proxy public IP>`

## Bonus 3 - Better Basics Guide - 5% Extra Credit

Revisit your [Project 1 Basics Guide](../Project1/README.md) and add the `git`, GitHub, and `docker` topics covered since. The new sections below are scored with the [Bonus 3 rubric](Rubric-Bonus3.md) in two parts:

| Part | Score | Worth up to |
|---|---|---|
| Required sections - `.github` folder, GitHub Actions, Command Line Docker additions, Dockerfiles | / 20 | 3% |
| Optional section - Docker Compose | / 8 | 2% |

Each part is scaled by its score (e.g. 15 / 20 on the required sections = 2.25%).

Bonus 3 does not change your Project 1 score.

> [!TIP]
> Your guide is still your reference for the rest of this course and beyond. We recommend reading your Project 1 feedback and making sure the rest of the guide meets the [Project 1 requirements](../Project1/README.md) - formatting, real-argument examples, the `DEMONSTRATE` items, and the Resources section.

### Requirements

Add the following sections to `basics-guide/README.md`. As in Project 1, write in your own words, and every command example uses **real arguments** (an image name, a port, a file) - not just the bare command.

#### `.github` folder

Add to your **git files & folders** section:

- `.github` folder - what it holds and why GitHub looks for it

#### GitHub Actions

A basic guide to writing a GitHub Actions workflow. Cover:

- where workflow files must be located to be enabled
- a way to disable or archive a workflow you no longer want to run
- the format of a workflow file (`name`, `on`, `jobs`, `runs-on`, `steps`)
- a sample trigger
- where to find information on other triggers
- a sample job
- where to find information about runners
- where to browse the GitHub Actions Marketplace

#### Command Line Docker - additions

Add to your **Command Line Docker** section, each with what it does and an example:

- `run` - add the `-d`, `--restart`, and `-v` flags
- `login` - include how to create a Personal Access Token (PAT) and use it in place of a password - you may point to / link to project documentation
- `build` - include tagging the image (`-t`)
- `pull`
- `push`

Never put a real PAT in your guide - use a placeholder in examples.

#### Dockerfiles

A basic guide to writing a `Dockerfile`. For each instruction, explain what it does and give an example:

- `FROM`
- `COPY`
- `ADD` - including how it differs from `COPY`
- `RUN`
- `CMD`
- `EXPOSE`

#### Docker Compose - optional

This section is **optional** and worth up to an additional **2%**, scored separately from the required sections.

A basic guide to Docker Compose. Cover:

- what Docker Compose is, and when you would use it instead of `docker run`
- the compose file's name and where it goes (`compose.yaml`; `docker-compose.yml` is the older name)
- the top-level structure of the file - `services`, plus `networks` and `volumes`
- `image` versus `build` for a service
- `ports` and `volumes` for a service
- `environment`, `restart`, and `depends_on` for a service
- a complete sample compose file with **at least two services**, with a sentence on what each part does
- commands to start (`docker compose up -d`), stop and remove (`docker compose down`), list (`docker compose ps`), and view logs (`docker compose logs`)

### Showing What Changed

Only the new sections are graded. So the grader can see what you added, submit a GitHub **compare link** from your last Project 1 commit to your latest commit (see [Submission](#submission)).

## Documentation and Partial Credit

- **No documentation, no credit.** A bonus without documentation earns 0, regardless of what is in your repository.
- **Documentation credit is scaled.** Each documentation item earns credit for how completely and clearly it explains *your* work.
- **Partial progress counts when you document it.** For Bonus 1 and Bonus 2, if part of your implementation doesn't work, you can earn **up to half** of that item's points when your README clearly identifies:
   - the roadblock - what doesn't work and where it fails
   - your debugging attempts - what you tried and what you observed (logs, error messages, commands)
   - research on how the rest should be done, clearly labeled as research
- Work that doesn't function and isn't documented as incomplete earns no implementation credit.
- Document what **you** built, with your actual values (IPs, ports, image names, commands) - no placeholders like `YOURLASTNAME` or `<YOUR_IP>`.

## Formatting, Commits, Sources, and AI

- **Formatting:** headings, lists, code formatting for commands and file names, and tables that render on GitHub. Don't paste task text from this page into your documentation.
- **Images (Bonus 1 and 2):** every screenshot and diagram must be **embedded** with relative paths (`images/delivery.png`) and display on GitHub.
- **Commits:** build the bonus over **multiple small commits** with messages that say what changed.
- **Sources:** cite every source you use and say what you used it for. For generative AI, give the tool name and the prompt(s) used.
- **Your work must be your own and must describe what you built.** Submissions that appear AI-generated without citation, or that describe work you didn't do, are held at 0 until you meet with the instructor.
- **Never commit secrets** - your `.pem` key or DockerHub PAT. For Bonus 1, a webhook secret in a committed hook definition is not penalized. For Bonus 2, secrets must be `NoEcho` Parameters.

## Submission

1. Commit and push your changes. Open your documentation on GitHub and confirm it renders and every image displays.
2. In Pilot, state which bonus(es) you attempted and paste:
   - **Bonus 1 / Bonus 2:** the link to `AWS-LB/BONUS/README.md`
   - **Bonus 3:** the link to `basics-guide/README.md`, **and** a compare link from your last Project 1 commit to your latest commit:
     `https://github.com/WSU-kduncan/ceg3120-basics-lastname-f26/compare/<last Project 1 commit>...main`

## Rubrics

- [Bonus 1 - Refresh the Pool](Rubric-Bonus1.md)
- [Bonus 2 - Zhu Li, Do the Thing!](Rubric-Bonus2.md)
- [Bonus 3 - Better Basics Guide](Rubric-Bonus3.md)
