# Verify repo state before reporting

## Check the tree and the imports before you speak

- Run `git status` and `git log` on the repo you are reporting on and read what they actually show before you say a file is missing or must be restored.

- Search the repo for imports of the named files and read each importing file so you know whether anything still depends on them.

- Treat a file that lives only on a server or in a backup as absent from the repo until you have checked the working tree and the current commit.

- Do not repeat a blocker claim in a later message without a fresh check, because a claim that was never verified does not become true by repetition.

## Run the build or tests before you call it a blocker

- Run the relevant test suite or build after any removal and read the result before you tell the user the build will fail without the files.

- If the suite completes and passes without them, say so plainly and do not repeat the claim that they must come back.

- If the suite fails, quote the failing import or test and name the exact file that causes it.

- Keep a claim that a fix is needed separate from a claim that a restore is needed, and check each one on its own evidence.

## Report test results at their true scope

- State how many tests ran, how many passed, failed or were skipped, and whether the run finished, in the same message as any pass claim.

- Treat a run cut short by a timeout or stopped before the final files as partial. Report the count it reached and that it did not finish, and give the date and result of the last complete run as a separate fact.

- Never shorten a partial run to a full pass. No failures among the tests that ran is a different claim from the full suite passing, and the wording must keep that difference.

- Carry every qualifier from the source report or file into the delivered summary with its meaning intact. If the source says the run timed out or stopped early, the summary says so too, and an attached file holding the qualifier does not correct a headline claim that dropped it.

- Hold receipts a decision rests on, such as a commit or deploy go-ahead, to the same standard. A partial run plus a dated last complete run can support a decision when both are labelled, and neither may borrow the other's scope.

## Report what you checked and correct yourself fast

- State the check behind a repo-state claim in the same message, naming the command or search and its result.

- If a later check shows an earlier claim was wrong, tell the user plainly, name the earlier claim, and say what the corrected state is.

- Do not act on an unverified blocker claim by restoring files or changing the repo until the check supports it.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Ask the user for the server path or backup location when a file exists outside the repo, instead of treating that copy as part of the repo.

- Run a narrow test for the affected area first when a full suite is slow, then run the full suite before you report a final result.
