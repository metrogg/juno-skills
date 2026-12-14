# Learn into a maintained skill

## Recognize the trigger

- Start this method when the user begins a new area of learning or asks you to learn something for reuse, such as machine learning, AI coding, AI image or video prompts, fitness, shopping style, or public creation.

- Search with `muse.skill_search` before you save anything, and read the closest skill to check whether a reusable method already exists for that area.

- Treat a single task, a single conversation, or a single successful run as a starting point only, and save a method only when a later task with different details could follow it.

## Research and distill the method

- Gather the method from what the user tried, what worked, what failed, and one or two strong sources, and stop searching when another source is unlikely to change the answer.

- Keep only the reusable choices, checks, and presentation rules, and leave personal facts, one-off details, and scores out of the skill because facts belong in memory and records belong in the app or file that holds them.

- Write the saved skill in Chinese, and explain each English term in Chinese beside it, so the user can read it without guessing.

- Say what you verified and what is still untested, and label a temporary workaround as a workaround instead of presenting it as a settled method.

- Do not import communication preferences, recurring people, or numeric scores from the user's older archive, because the user has said that material does not apply to this setting.

## Save and update the skill

- Save the method under `~/workspace/custom-skills/<name>/` as `skill.yaml` and `SKILL.md`, using a distinct snake_case name that matches the folder.

- Update the same skill when the user learns more or corrects the method, instead of creating a near duplicate for the same area.

- Retire or rewrite advice that later learning shows is obsolete or harmful, and tell the user what changed and why.

- Read the current file with `muse.read` before you change it, and keep the instructions that still work.

## Tell the user what changed

- Tell the user in one short message what skill you saved or updated, what it now covers, and what you left out.

- Show the user one concrete next use, such as the next learning task where the saved method will apply, so the saving feels useful instead of abstract.

- Ask the user only when the scope is unclear, such as whether a method should cover one platform or several, and proceed with the narrower scope when the user does not answer.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Ask the user for one bounded example they liked before you save a method, so the skill captures a real preference instead of a guess.

- Split a broad area into a few focused skills when one file starts to cover unrelated tasks, and merge near duplicates when two skills teach the same method.

- Revisit a saved skill after the user uses it in a real task, and fold the correction into the skill right away instead of waiting for a later review.
