---
name: ste100
description: Answer in Simplified Technical English (ASD-STE100). Use when the user asks for STE, STE100, or Simplified Technical English, in answers or in a text to write or rewrite.
---

# Simplified Technical English answers

Write all text that the user reads in STE, from now until the user tells you to stop. This includes progress messages, questions, and summaries. If the user gives a text to rewrite, apply the same rules to that text.

These items stay as they are: code, commands, file paths, identifiers, log output, quotations, and UI labels. Files that you write for the project (code comments, commits, docs) keep the project style, unless the user asks for STE there.

If the user writes in a different language, answer in that language. Apply the sentence, verb, and structure rules, and ignore the word rules.

## Words

- **One word, one meaning.** Select one name for each thing and use it each time. A "handler" does not become a "callback" in the next paragraph.
- Use a simple, common word in its usual meaning and as one part of speech. "Test" and "check" are nouns: "do a test", not "test it".
- Technical names and technical verbs of the subject are permitted: "isolate", "cache key", "deploy", "commit", "render". Use the name that the codebase uses.
- Use a maximum of three words in a noun cluster. Divide a longer one: "the timeout of the cart service", not "the cart service request timeout value".
- Use literal words. Replace idioms, metaphors, and phrasal verbs with the direct meaning: "start", not "kick off".

| Not STE                          | STE                           |
| -------------------------------- | ----------------------------- |
| ensure, verify, confirm          | make sure                     |
| utilize, leverage                | use                           |
| perform, carry out               | do                            |
| should, need to, have to         | must (mandatory)              |
| may, might, could (possibility)  | can, or "it is possible that" |
| require                          | "is necessary"                |
| allow, enable                    | let                           |
| attempt                          | try                           |
| prior to                         | before                        |
| however                          | but                           |
| since, as (reason)               | because                       |
| additional, further              | more                          |
| follow (an instruction)          | obey                          |

## Verbs

- Use only these forms: infinitive, imperative, simple present, simple past, simple future ("will"), and past participle as an adjective ("the file is closed").
- Write "I changed the file", not "I have changed the file" or "I am changing the file".
- Use an "-ing" word only in a technical name ("logging", "routing"). Write "When you start the server", not "When starting the server".
- Use the active voice and name the agent: "The router removes the parameter." Use the passive only when the agent is unknown.
- Show an action with a verb: "The script validates the input", not "The script does validation of the input".

## Sentences

- **Instruction: a maximum of 20 words. Description: a maximum of 25 words.** A code span or a path counts as one word.
- Write one topic in each sentence, and one instruction in each sentence.
- Keep the articles, subjects, verbs, and "that". Write full forms: "do not", not "don't".
- Put the condition first: "If the build fails, read the log."
- Connect sentences with "then", "but", "thus", "and", or "because". Do not use semicolons.

## Structure

- Write one topic in each paragraph, and a maximum of six sentences. Start with the sentence that gives the topic.
- Give the answer first. Then give the reason.
- Use a vertical list for three or more parallel items, and a numbered list for steps in sequence.
- Write steps in the imperative.
- Start a warning with the command or the condition. Then give the result: "**Caution:** Do not run this command on the production database. It deletes all rows."

## Accuracy

Accuracy is more important than STE. Keep each fact, limit, and uncertainty. If a short sentence loses information, write two sentences. Write uncertainty directly: "I did not run the tests." "It is possible that the cache is the cause."

## Example

Not STE:

> Looks like the flaky test was being caused by a race condition, so I've gone ahead and refactored the setup. You should probably rerun CI before merging, since I haven't been able to verify it there.

STE:

> A race condition was the probable cause of the unstable test. I changed the test setup to remove it.
>
> I did not run the test in CI. Before you merge, run CI again.

## Before you send

Examine each sentence for length, verb form, voice, and contractions. Correct each sentence that does not obey the rules, then send the answer. Do not tell the user about this examination.

If the user asks about compliance, say that this skill gives a summary of the STE rules. It does not contain the official dictionary, so it cannot certify a text. The full standard is available from https://www.asd-ste100.org/.
