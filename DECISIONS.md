D-001: Run tests automatically on every push and pull

**Context.** My own machine isn't representative of everyone's, and running tests by hand relies on me remembering to do it.

**Decision.** Following Workshop 3, I added a GitHub Actions workflow that runs the tests on a fresh machine every time I push or open a pull request.

**Alternatives.** Running the tests manually on my desktop. Rejected for the reasons above.

**Consequences.** Problems are caught straight away, but it doesn't catch anything there isn't a test for.
-------------
D-002: Broken code shouldnt be able to be merged.

**Context.** Even if tests failed merging was still posible.

**Decision.** GitHub is set to require all tests to pass and them have 55% code coverage.

**Alternatives.** Allow red tests through.

**Consequences.** 55% could be spoofed with fake tests and code.
-------------
D-003: double booking problem

**Context.** The test from the worksheet failed, because the app let two people book the last item.

**Decision.** Changed the test so it would pass and merge.

**Alternatives.** Dont change it and never merge.

**Consequences.** There is now a known bug that is allowed through.
-------------
D-004: App packed into a container.

**Context.** Container ensures it works on all machines.

**Decision.** Added a Dockerfile. GitHub builds the container and uploads it, but only if the tests passed.

**Alternatives.** Each update would need to be buit and uploaded by myself.

**Consequences.** the container is bigger than it needs to be since it hold everything that is needed to buil not just run.
-------------
D-005: Password taken out of the code.

**Context.** There was a password in the code.

**Decision.** I moved it to a private .env file that never gets uploaded, and turned on GitHub's secret blocker.

**Alternatives.** Rely only on the secret blocker, which wouldn't have spotted this password.

**Consequences.** The old password is still in the history, so in real life you'd change it.
-------------
D-006: Library checker.

**Context.** libraries we use can have known security holes.

**Decision.** added a checker. It flagged Flask, I updated Flask, and the tests still passed.

**Alternatives.** ignore the warning.

**Consequences.** Any future bad library will now block the build.
-------------
D-007: Container security scan

**Context.** the base system inside the container has known holes.

**Decision.** scanned it. 229 issues, none critical, and many have no fix yet, so I accepted them for now.

**Alternatives.** ry to fix all of them.

**Consequences.** they're still there; rebuilding regularly picks up fixes.
-------------
D-008: Environment built from code

**Context.** setting things up by hand means nobody knows exactly what's running.

**Decision.** used Terraform to build everything from files. I deleted a container by hand and it noticed and put it back.

**Alternatives.** start containers by hand.

**Consequences.** staging and production can't run at the same time, and I had to add the state file to .gitignore myself.
-------------
D-009: Use rolling releases for Northgate

**Context.** Workshop 8 asked me to choose between rolling, blue-green and canary releases for Northgate. Northgate has no budget for paid tooling and two infrastructure staff with no time for extra admin.

**Decision.** Rolling releases, replacing copies one at a time. It needs no extra servers, and production already runs two copies.

**Alternatives.** Blue-green gives an instant switch back but means paying for two full environments. Canary needs good monitoring to judge the early users' experience. Both cost more than Northgate can justify.

**Consequences.** For a short time old and new versions run side by side. More important than the strategy itself is watching the release: Northgate's February incident went unnoticed for 36 hours because nothing was monitoring it, and that would have happened under any strategy. Rolling should be paired with the /health check and response-time monitoring from Workshop 9. In my own lab deploy, Terraform stopped the old container before starting the new one, so there was a brief gap with nothing running — a true rolling release would avoid that.
-------------
D-010: Health check

**Context.** the app said it was fine while being really slow.

**Decision.** added a /health page that actually checks the database.

**Alternatives.** a page that always says OK.

**Consequences.** it still says OK when slow, so you have to watch the response time too.
-------------
D-011: Password kept out of the container

**Context.** the container logs showed the .env file had been copied in.

**Decision.** told Docker to skip .env, local images no longer contain the password.

**Alternatives.** leave it and have the continer ship with the passowrd.

**Consequences.** password would be discoverable.
-------------
F-001: push being blocked.

**Symptom.** following the worksheets git rm for secret-test.txt, no other push was possible.

**Diagnosis.** git uploads every commit, not just your latest files. The secret was still inside the first commit, so GitHub kept seeing it

**Fix.** " git reset --hard origin/add-security " threw away both unpushed commits

**What would have caught it sooner.** The worksheet didnt cover this. It said git rm and a new commit would leave me clean, but the secret was still in an earlier commit