# Bonus 1 - Refresh the Pool - Rubric

## Score: / 20

Grading notes:
- Worth up to 5% extra credit, scaled by score (e.g. 15 / 20 = 3.75%).
- 1 point per box unless noted.
- **No documentation, no credit** - without documentation in `AWS-LB/BONUS/README.md`, this bonus earns 0.
- Documentation items are scaled - partial credit for incomplete or unclear explanations.
- Implementation items that don't work earn **up to half** their points when the README clearly identifies the roadblock and the debugging attempted. Non-working items that aren't documented as incomplete earn 0.
- Documented values (IPs, ports, image names, commands) must match your files, template, and running stack.

## Repository Contents ( / 2)

- [ ] `BONUS/README.md` with a `Bonus 1` section
- [ ] Files organized in `proxy/` and `hosts/`, and `YOURLASTNAME-bonus1-cf.yml`

## Implementation ( / 8)

2 pts each:
- [ ] Listener rejects requests that don't come from the trusted sender (signature for GitHub; token for DockerHub)
- [ ] One payload refreshes **every** host in the pool - not by polling
- [ ] Each refresh stops / removes the old container, pulls `latest`, and runs it detached with a restart policy
- [ ] Listeners run as services, enabled and started on boot; Security Group rules open listener ports only to the sources that need them

## Documentation ( / 5)

- [ ] Overview: goal, trigger source and why, DockerHub repository
- [ ] Diagram renders on GitHub and shows the image source, the payload's path to each host, and the image pull path, with notes that walk through it
- [ ] Design: how one payload reaches every host, and why this approach over the alternatives
- [ ] Security: how listeners validate requests, what that does not protect against, and why each new Security Group rule is needed
- [ ] Files linked and explained, plus step-by-step instructions to recreate the setup (including the webhook)

## Testing & Proof ( / 5)

Screenshots embedded in the README, each with a sentence saying what it proves.

- [ ] Each listener service `active` and `enabled`
- [ ] Before: container ID on **each** host
- [ ] Payload delivery in DockerHub or GitHub, and the matching listener log entry
- [ ] After: new container ID on **each** host, and the change visible at the load balancer
- [ ] Negative test: a request that fails validation - the response, the log entry, and unchanged container IDs

## Point Deductions - Penalty Total: 

- [ ] Security Group rule more open than the design needs - 1 point per rule
- [ ] Secret committed (`.pem` key or DockerHub PAT) - 1 point
- [ ] Screenshots or diagram not embedded / not displaying - up to 1 point
- [ ] Poor markdown formatting, or task text left in the documentation - up to 2 points, scaled by severity
- [ ] Single or mass commit - not built up over multiple small, descriptive commits - 1 point
- [ ] No citations - sources (including AI tools, with the prompts used) not cited - 2 points
- [ ] Submission appears AI-generated without citation or describes work not done - score held at 0 pending an instructor meeting
