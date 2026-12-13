# Title slide (numbered 1)

## Top 80%

Main title: Understanding AI in Everyday Life

Subtitles:

-   Deterministic and Probabilistic Programs
-   Mike Smith, Harvard / Axim

Insert the date under the subtitles.

## Bottom 20%

Insert a brief description of how to navigate through the HTML slide deck.


# Slide: Questions

## Top 80%

1.  What is a deterministic program? What is a probabilistic program? Examples of each.
2.  What does this have to do with AI?
3.  What kinds of problems are deterministic programs good at solving? Probabilistic programs? Why?
4.  How do I know which kind of program I want to use? How will I know if I chose unwisely?
5.  Can I use deterministic and probabilistic programs together (and how)?

## Bottom 20% (Actual Text)

Have you ever wondered AIs such as Large Language Models (LLMs), which are probabilistic at their core, differ from programs like your emailer or word processor, which are deterministic in their operation? Click forward to get this and the questions above answered!


# Slide: Scenario

## Top 80%

Create the following animation:

-   On the left, place one instance of the Admin image.
-   On the right, place one instance of the AI image.
-   Have the Admin ask the AI the question, "How many students enrolled last year?". The question should appear on above an arrow going from the Admin to the AI.
-   Have the AI respond to the Admin with the answer, "1000". The response should appear as an arrow going from the AI to the Admin.
-   The animation should continually loop.

## Bottom 20% (Actual Text)

Imagine that you're a college administrator, and you're asked how many students enrolled last year at your college? You've been learning about AI chatbots, and you decide to ask one for the answer to this question. To your question (i.e., _the prompt_), it replies 1000 students.


# Slide: Surprise!

## Top 80%

Create the following animation:

-   On the left, vertically place three instances of the Admin image. The top Admin image is unchanged (possibly scaled down in size) from the previous slide. The two new Admin images each have their arms and hands in new and unique positions.
-   On the right, place one instance of the AI image.
-   Have the top Admin ask the AI the question, "How many students enrolled last year?". The question should appear on above an arrow going from an Admin to the AI.
-   Have the AI respond to this Admin with an arrow going from the AI to that Admin. The top Admin receives "1000".
-   Keeping the first interaction visible, have the next Admin down ask the same question and receive the response "986".
-   Keeping the first and second interactions visible, have the bottom Admin ask the same question and receive the response "1023".
-   The animation should continually loop.

## Bottom 20% (Actual Text)

You're not the only curious administrator at your college. Several colleagues also ask, and the AI responds with a different answer to each of them. You wonder, "What is going on?"


# Slide: AI Hallucinations?

## Top 80%

Starting with the animation used on the slide titled "Scenario", add the appearance of a thought bubble between the AI receiving the Admin's question and it responding with the number 1000. This animation should continually loop.

## Bottom 20% (Actual Text)

LLMs are trained on lots of real-world data, which includes college enrollment figures. You hypothesize, "Perhaps the AI is responding with the first enrollment number it remembers, which may be wrong." By the way, LLMs have no memory of what another user has asked it.


# Slide: Reasoning Models

## Top 80%

Starting from the animation used on the slide titled "AI Hallucinations?":

-   Add the word "plan" into the thought bubble when it appears. 
-   Insert a new step that adds a Database image to the right of the AI image.
-   Have the AI send a request to run a calculation over the Database, which can be shown with the text `len(enrollment_list)`. The list is a vertical list of names.
-   The text `len(enrollment_list)` next fades into the number 1000, which is sent back to the AI.
-   As before, the AI then returns "1000" to the Admin.
-   This animation should continually loop.

## Bottom 20% (Actual Text)

While hallucinations were common in the first LLMs, today's systems perform what's called _reasoning_. Before they answer any non-trivial question, they make a plan, which might involve what's called _tool use_. The AI's plan for our question might state that the LLM should ask a tool to calculate the length of the list of last year's enrolled students.


# Slide: Deterministic Program

## Top 80%

Create the following animation:

-   On the left, place one instance of the Admin image.
-   On the right, place one instance of the AI image.
-   Have the Admin ask the AI the question, "How many students enrolled last year?". The question should appear on above an arrow going from the Admin to the AI.
-   Have the AI respond to the Admin with the answer, "1000". The response should appear as an arrow going from the AI to the Admin.
-   The animation should continually loop.

## Bottom 20% (Actual Text)

AI has chosen to use a tool called `len`, which is a _deterministic program_. It follows a well-defined set of steps to calculate the number of lines in the college's enrollment list. Deterministic means that no matter how many times that `len` is run on the input list, you'll always get the same answer.


# Slide: Wrong Hypothesis

## Top 80%

Repeat the animation used on the slide titled "Surprise!". Except that:

-   The AI's thought bubble should appear between an Admin's question and the AI's response. The thought bubble should contain the word "Plan". 
-   The thought bubble should disappear before the next Admin sends its question.

The animation should continually loop.

## Bottom 20% (Actual Text)

If we're using an AI that performs reasoning isn't hallucinating a number, there must be something else happening that causes different administrators to get different answers from this AI. Let's dig deeper into how the AI works.


# Slide: Different Prompts?

## Top 80%

Repeat the animation used on the slide titled "Wrong Hypothesis". Except that the Admin questions are as follows:

-   The top Admin asks the original question, "How many students enrolled last year?"
-   The middle Admin asks, "What was last year's enrollment?"
-   The bottom Admin asks, "For last year, the enrollment was"

The AI responses are unchanged, and the animation should continually loop.

## Bottom 20% (Actual Text)

There are many ways to request last year's enrollment. Perhaps the different Admins asked slightly different questions that led to the different answers.


# Slide: Semantic Match

## Top 80%

Repeat the animation used on the slide titled "Different Prompts" except that the AI's thought bubble displays "Generate a plan to get last year's enrollment number."

## Bottom 20% (Actual Text)

Despite the different wording, AI focuses the questions meaning. Like you and I would do, the AI interprets the different questions as all asking the same thing. For each prompt, the AI generates a plan to get last year's enrollment number. Again, our hypothesis is wrong.


# Slide: An Incomplete Specification

## Top 80%

Create a table labeled "Enrollment list for last year" containing the following information:

| Student Name | Start Date | End Date |
| --- | --- | --- |
| Abe | 9/1/2025 | 3/15/2026 |
| Kenzou | 9/1/2025 | 5/31/2026 |
| Zinari | 1/1/2026 | 5/31/2026 |


## Bottom 20% (Actual Text)

While we've eliminated several hypotheses, we haven't asked whether the AI's plans are all the same. When could the _same intention_ (i.e., to compute last year's enrollment number) cause AI to generate _different plans_? When we haven't fully specified what we want the AI (or a human) to do.

Look at the enrollment list. Can you definitely say what was the college's enrollment during the academic year 2025-2026 without stating a particular date?


# Slide: Random Choice

## Top 80%

Repeat the animation used on the slide titled "Semantic Match" except that the AI's thought bubble displays the following after each Admin's question:

-   After the top Admin's question, the AI's thought bubble says "Compute enrollment on 9/1/2025."
-   After the middle Admin's question, the AI's thought bubble says "Compute enrollment on 1/1/2026."
-   After the bottom Admin's question, the AI's thought bubble says "Compute enrollment on 5/31/2026."

## Bottom 20% (Actual Text)

Recall that LLMs generate text (like a plan) by repeatedly making a random choice about the next word given the context of the proceeding words. From its training, the AI knows that you compute enrollment on a particular date, and the deterministic program needs to know that date to complete its work. So, the AI randomly picks one of the several sensible dates that it knows from its training. 

When randomness is involved, you get a _probabilistic program_. Such programs are commonly used in modeling the real world and decision-making under uncertainty. In our problem, the AI had to turn an uncertainty into a certainty to produce a single enrollment number.


# Slide: Summary

You now understand how generative AI's probabilistic nature (i.e., the use of random choice) can lead to different answers to the same question from different people (or the same person at different times).

When you want an exact answer to a computable problem, you should use a deterministic program. You can ask an AI to write that program for you, and you should review its work to verify that the program does what you think it does. This is the easiest way to catch any decisions that the AI made that you didn't explicitly state in your prompt.

When you're looking for new ideas or a general explanation to some concept, it is fine to rely solely on generative AI's probabilistic nature.


# Slide: Credits

TBW
