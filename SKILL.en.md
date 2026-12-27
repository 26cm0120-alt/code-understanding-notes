# Code Understanding Notes

How to write one note card a day so you can explain AI-written code in your own words. This skill is not for having the AI explain code to you. The learner reads the code on their own, writes the answers in their own words, and the AI only checks the answers.

Use this skill when you want to be able to explain code you wrote with AI assistance in your own words, in an interview or a code review. It is not a skill for writing code faster.

## Decide the shape of the note

- Write notes in a reference-guide format. Include only the reference location and the "check questions"; do not write explanations or answers.

- Specify the reference location with the file name and a range of line numbers. Point links at a commit, not a branch, so the same content still opens as the code moves on.

- Aim for 3 to 5 "check questions" per card. Each question should be one you can answer in your own words from the range you read.

- Leave a space for a 30-second explanation, blank at first. Fill it in with your own words when the theme is done.

- Prepare about three "check it yourself" questions. Make them hands-on, so the work does not end at reading.

## Write one card

- Pick one theme and write that day's one card. Write only one card a day.

- Write the reference location and the "check questions", but not the answers. Resist the urge to know the answer first; read it yourself first.

- Before answering a question, actually read the code at the referenced location. Do not answer questions about a range you have not read.

- Write your answers and the 30-second explanation in your own words. Do not copy someone else's text or AI output verbatim.

## Check your answers

- Once the learner has written the answers, the AI checks them against the real code, pointing out errors and gaps.

- Don't give away all the correct answers up front. Point out only what is wrong and what is missing; the learner fixes it themselves.

- Tie each point to specific line numbers. Don't stop at abstract impressions.

- Once an error is fixed, check it again against the real code. Don't leave it at "I think I fixed it."

- The approach to checking answers follows the quiz-checking part of the published article "Study Methods in the Age of AI."

## Verify line numbers

- Always verify line numbers against the raw file. Never use a retrieval method that returns compressed line numbers.

- Open and read the raw file with `browser.open`. Don't treat the line numbers shown on the hosting service's screen as evidence.

- Take the file's total line count and the referenced range from the same raw fetch. If the end of the range exceeds the total line count, that range is impossible.

- Don't treat a total line count as evidence unless you counted it from the raw file. Never record a number you haven't verified yourself as "verified."

- When you fix a reference link, re-read the fixed range from the raw file to verify it. Also make sure the link and its description are not broken.

### Provisional example

- The numbers below are a provisional example. Decide whether to replace them with your own real examples or delete them before publishing.

- One screen-drawing file had 943 lines in total; the mark-drawing definition was at L275–L322 and its caller at L692–L698. The incorrect record said 490 lines in total, with the definition at L148–L171 and the caller at L361–L363. The total of 490 lines was never counted from the raw file.

- In a controlled comparison, a file with 432 lines in its raw form came back as 229 lines through a retrieval method that compresses line numbers. The line numbers change with the retrieval method, even for the same file.

- In the initial full verification of every link, only 9 of 156 reference links were correct. Fixing the ranges once was not enough; on re-verification, only 1 of 161 was correct. Unless you build line-number verification into the process, things stay broken even when you think you fixed them.

- Since starting this method, I have made six line-range mistakes. In every case the cause was relying on line numbers I had not verified against the raw file.

## Choose a theme

- Choose themes at the core of what you're responsible for. Prioritize parts you implemented yourself and parts you're likely to be asked to explain.

- When recording, keep your collaborative work separate from the surrounding code you read to understand it. Don't mix what you did with what you only read.

- Break themes into small pieces, each fitting on one card. Split a theme that is too big.

- Order themes from an overall map first, then into the core of your responsibility. Don't dive into details without a map.

## Daily practice

- Keep a pace of one card a day. Don't push through several cards in a day; finish one card completely.

- One card is done when all four are in place: you read the referenced code, you answered the "check questions", you wrote the 30-second explanation in your own words, and you had the AI check your answers.

- A checked box alone does not mean done. Even with the box checked, the card is incomplete unless all four are in place.

- Manage your notes with Git and commit as you write. Pull the latest version before editing so nothing gets lost.

- If you can't keep up, make the theme smaller or the card lighter. Even if you slow down, keep the one-card-a-day shape.

## Available connectors

- GitHub, for reading code files and raw file contents from a repository.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [GitHub](https://github.com/) for reading raw files. Open the raw file URL with `browser.open` and take the total line count and the referenced range from the same fetch.

## Alternatives for better results

- If you want to grasp the overall shape of the code first, make one map card before starting a theme. Going into details without a map makes the relationships hard to see.

- If you want to learn how something changes, combine this with reading the diff between Before and After. Look at the code before the change, predict what will happen yourself, then compare it with the code after the change.

- If you want the AI to explain things to you, this skill is not a fit. Learning by listening to explanations is a different thing from learning by explaining in your own words.
