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
-   Each Admin asks the AI the same question, "How many students enrolled last year?". The question should appear on above an arrow going from an Admin to the AI.
-   Have the AI respond to each Admin with an arrow going from the AI to that Admin. The top Admin receives "1000", the next down "986", and the bottom one "1023".
-   The animation should continually loop.

## Bottom 20% (Actual Text)

You're not the only curious administrator at your college. Several colleagues also ask, and the AI responds with a different answer to each of them. You wonder, "What is going on?"


# Slide: AI Hallucinations?

## Top 80%

Starting with the animation used on the slide titled "Scenario", add the appearance of a thought bubble between the AI receiving the Admin's question and it responding with the number 1000.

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

## Bottom 20% (Actual Text)

While hallucinations were common in the first LLMs, today's systems perform what's called _reasoning_. Before they answer any non-trivial question, they make a plan, which might involve what's called _tool use_. The AI's plan for our question might state that the LLM should ask a tool to calculate the length of the list of last year's enrolled students.


# Slide: Deterministic Program

## Top 80%

## Bottom 20% (Actual Text)



# Slide: ...

## Top 80%

## Bottom 20% (Actual Text)

# Slide: ...

## Top 80%

## Bottom 20% (Actual Text)

# Slide: ...

## Top 80%

## Bottom 20% (Actual Text)

# Slide: ...

## Top 80%

## Bottom 20% (Actual Text)

# Slide: ...

## Top 80%

## Bottom 20% (Actual Text)

# Slide: ...

## Top 80%

## Bottom 20% (Actual Text)

----
----

# Outline

**Setup**

Start with a question: Use the enrollment computation, and ask what prompt they would use to get this question answered.

Tell story of several smart college administrators learning to use AI in their daily work. They were together each trying their prompt on a made-up set of data files. In comparing the AI's response to their prompts, the group got several different answers. This alarmed the group. Why?

This simple question should highlight two issues:

1.  We know that there should be a correct answer. At any point in time at a college, there is a countable enrollment number. 

2.  We need to understand how a single AI model can generate several answers.

**Counting**

Deterministic explanation ... 

**Generating**

What are the possible reasons for generating several answers?

-   It's possible that an AI made a mistake. Perhaps, it hallucinated and made up a number. While this was a likely outcome in early generative AI systems, it is less likely today because current models are built to "reason" when given a complex question.

    - Explain what this means: They'll first build a plan and a way to check their generated answers. They'll perform these checks, which helps catch errors. In the case of a failed check, they'll analyze their work to identify what might have gone wrong, and then iterate until their work passes their verification tests.

-   It's possible that the AI did something sensible ... probabilistic ...

# Slide N: Credits

TBW.
