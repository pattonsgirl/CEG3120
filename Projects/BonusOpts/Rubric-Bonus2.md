# Bonus 2 - Zhu Li, Do the Thing! - Rubric

## Score: / 20

Grading notes:
- Worth up to 5% extra credit, scaled by score (e.g. 15 / 20 = 3.75%).
- 1 point per box unless noted.
- **No documentation, no credit** - without documentation in `AWS-LB/BONUS/README.md`, this bonus earns 0.
- Documentation items are scaled - partial credit for incomplete or unclear explanations.
- Implementation items that don't work earn **up to half** their points when the README clearly identifies the roadblock and the debugging attempted. Non-working items that aren't documented as incomplete earn 0.
- Documented values (IPs, ports, image names, commands) must match your files, template, and running stack.

## Template ( / 10)

- [ ] `YOURLASTNAME-bonus2-cf.yml` builds to `CREATE_COMPLETE`
- [ ] Home IP, DockerHub image, and any secret are Parameters; secrets use `NoEcho` and are not hard-coded or committed
- [ ] Proxy and host Security Groups allow only what the design needs (2 pts)
- [ ] Proxy `UserData` installs `haproxy`, places your `haproxy.cfg`, validates it, and enables / restarts the service (2 pts)
- [ ] Host `UserData` installs `docker` and runs your image detached with a restart policy (2 pts)
- [ ] No manual steps on any instance - every file and service the design needs (including Bonus 1 components, if included) is set up by the template, with `-xe` and no `|| true` (2 pts)

## Documentation ( / 5)

- [ ] Diagram renders on GitHub and shows what is set up on each instance and where each file comes from
- [ ] `UserData` walkthrough, block by block, in the order it runs
- [ ] How to build the stack, including each Parameter
- [ ] What is still manual, and why
- [ ] Cost and cleanup: which resources cost money while idle and how to remove them

## Testing & Proof ( / 5)

Screenshots from a **fresh** stack, embedded in the README, each with a sentence saying what it proves.

- [ ] `CREATE_COMPLETE` and the Parameters tab, with any secret masked
- [ ] End of `/var/log/cloud-init-output.log` on the proxy and on one host, every step finished without errors
- [ ] `haproxy -c -f` reporting `Configuration file is valid`, and `systemctl status haproxy` active
- [ ] Stats page with every host UP and traffic spread across them
- [ ] Site in a browser at `http://<proxy public IP>`

## Point Deductions - Penalty Total: 

- [ ] Security Group rule more open than the design needs - 1 point per rule
- [ ] Secret committed (`.pem` key, DockerHub PAT, or any webhook secret) - 1 point
- [ ] Screenshots or diagram not embedded / not displaying - up to 1 point
- [ ] Poor markdown formatting, or task text left in the documentation - up to 2 points, scaled by severity
- [ ] Single or mass commit - not built up over multiple small, descriptive commits - 1 point
- [ ] No citations - sources (including AI tools, with the prompts used) not cited - 2 points
- [ ] Submission appears AI-generated without citation or describes work not done - score held at 0 pending an instructor meeting
