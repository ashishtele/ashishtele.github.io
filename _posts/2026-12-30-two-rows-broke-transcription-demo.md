---
layout: single
sidebar: true
author_profile: true
title: "The two rows that broke perfect transcription demo"
excerpt: "Speech models are getting good enough to run on a laptop. What does it take to turn one into a tool you'd trust with a sensitive conversation?"
description: "Speech models are getting good enough to run on a laptop. What does it take to turn one into a tool you'd trust with a sensitive conversation?"
comments: true
tags: ["ASR", "Rust", "Windows", "TinyASR", "speech recognition", "privacy"]
published: true
comments: true
header:
  teaserlogo:
  teaser: /images_1/demo.png
  image: /images_1/demo.png
  caption: "courtesy: OpenAI"
gallery:

  - image_path: ''
    url: ''
    title: ''
---

I got a perfect score on a little experiment with an offline speech recognizer. Then I swapped two rows in a CSV file and lost a third of my points.

I didn't retrain the model. I didn't change the audio. In fact, by the time I got around to swapping the rows, the speech recognizer wasn't even running.

Here's what happened.

## A speech model and a spreadsheet walk into a meeting

One thing I find easy to miss about the pace of progress in speech recognition is how much the models are shrinking. Take [tinyasr](https://github.com/dkaraush/tinyasr/blob/fcb04d3b46fde69a6f73461a75567f94d613f0f9/README.md). Its developers squeezed a streaming recognizer for English, Russian and Ukrainian into a 31.9 MiB download, in part by representing model weights with just four bits each. I can put it inside a Windows executable and run it on a laptop CPU.

That changes what I get to build. I can bring the model to a sensitive conversation instead of sending the conversation to a model. It also leaves me responsible for everything that happens on either side of that model.

I was working on [TinyASR for Windows](https://github.com/ashishtele/TinyASRWindow), an app built around that recognizer. I wanted to see how useful it could be to a pharmaceutical representative coming out of a conversation with a healthcare professional. So I made up a physician, a product and a very boring sentence:

> Hello Doctor Mira Lendell. We discussed Velunexa at our last meeting.

I had a Windows text-to-speech voice read this into a WAV file, then fed the file to the app. Out came:

> Hello, Dr. Mairo Landel. We discussed Valenix at our last meeting.

I love this example because you can read the second sentence quite comfortably. The grammar works. The punctuation is arguably better. And if you're the person who needs to look up the physician and send the right product information, the computer has just given you two little research projects.

Imagine you're listening to that recording. You have one unfair advantage over a general-purpose speech model. You know who was on your calendar this morning.

I wanted to give the software a small piece of that advantage. Here's the entire directory I used for the experiment:

```csv
kind,name,aliases
drug,Velunexa,
physician,Dr. Mira Lendell,
physician,Dr. Mara Lendell,
```

The last column is empty on purpose. If I put `Valenix` in there as a known alias for `Velunexa`, I can make an impressive demo that solves exactly yesterday's problem.

I generated six recordings of the same sentence using two Windows voices, David and Zira, each at three speaking rates. David produced `Valenix` and `Volunix`. Zira gave me `Valuniga` and `Valunigza`. On one recording the physician's entire name came back as `Mairolandell`, one word.

Now I had a small, very specific question. Given just the text the recognizer produced and those three rows, could I get the intended spelling onto the screen?

The local name matcher returned the intended spelling as its first candidate for **12 out of 12 mentions**. That's six mentions each of the same physician and the same product. I could have stopped there.

Instead I put Mara above Mira and ran the matcher on the *same six transcripts*. This time the intended name came first **8 out of 12** times.

In four recordings, the two physicians had tied. With no shortlist to break the tie, the program used directory order to display them consistently. My first CSV happened to put the answer key first.

Here's the part I find interesting: the intended answer was still *somewhere in the list* all 12 times. If I'd written an autocorrect feature, the order of a spreadsheet would have decided which physician was in the meeting. In the actual review screen, neither name is preselected when there are multiple candidates.

The recognizer had made a spelling error. A few lines of UI code would have turned it into a claim about who attended the meeting.

## What if the next model is ten times better?

Here's a little thought experiment. These are made-up numbers, not TinyASR benchmarks.

Suppose a speech model gets 100 names wrong out of 1,000. I write a checker that flags 90% of the mistakes. It also bothers me about 1% of the names the model got right.

That's 90 useful warnings and 9 false alarms. I'd pay attention to that checker.

Now somebody ships a much better model. It gets only 10 names wrong out of 1,000. I drop it into the app and leave my checker alone.

I now get 9 useful warnings and about 10 false alarms. **The transcript got better, and most of my warnings are now wrong.**

I'd love to have that problem. But I'd want to discover it before asking a thousand people to click through those warnings. Every time I upgrade the model, I need to rerun the experiment on the whole product. Maybe I should tighten the matching rules. Maybe I can delete half of them.

## What the matcher actually does

The general problem is called *contextual biasing*. You give a speech system some vocabulary that's likely to matter here, today. There are several places to do this. [Li and colleagues' CB-Whisper paper](https://aclanthology.org/2024.lrec-main.262/) describes looking for candidate keywords in the audio before decoding. [Google's speech adaptation documentation](https://docs.cloud.google.com/speech-to-text/docs/adaptation-model) describes an important trade-off: boosting a phrase can help the recognizer find it, but can also make it appear when nobody said it.

TinyASR takes a cheaper route. The embedded recognizer produces text. A separate piece of Rust code takes that text and looks for plausible matches in a local directory. It never gets to hear the recording.

Let's trace `Valenix` through one part of it. Here's how the matcher represents the two spellings:

```text
Valenix    →  v a l e n i k s
Velunexa   →  v e l u n e k s a
```

That's a crude spelling-based approximation of sound, not a pronunciation dictionary. For a first pass, drop the internal vowels and allow a final `ks` to match a `k`. Both strings land in the same lookup bucket: `vlnk`.

Throwing away that much information is great for finding possibilities and terrible for deciding between them. So the program keeps the longer forms too. It compares them using a weighted edit distance. Substituting one vowel for another costs less than substituting a consonant. Spaces can disappear, which helps with `Mairolandell`. If more than 32 entries crowd into a sound bucket, the phonetic lookup declines to rank them.

Listed aliases and close spelling matches get priority. A shortlist of expected names can break a tie. And the program protects words like `not` and quantities like `20 mg` from being swallowed by an enthusiastic name correction.

You can read the [sound encoder and scoring function](https://github.com/ashishtele/TinyASRWindow/blob/v0.2.0/src/phonetic.rs) in a couple of minutes. My favorite thing about this implementation is how easy it is to find a counterexample.

I added one more fictional product to the directory:

```csv
drug,Valenix,
```

The suggestion for `Valenix` disappeared. On the two recordings where the transcript said `Volunix`, the new product jumped ahead of `Velunexa`.

That's deliberate. The matcher protects an exact directory spelling. But in my recording the intended word was still `Velunexa`. **Adding correct information to the directory made the system miss an error.**

This is a real limit of working from text. Two different spoken names can collapse into the same string. Once that happens, a perfect list of valid spellings can't tell you which one the person said. The [World Health Organization's work on look-alike and sound-alike medication names](https://www.who.int/publications/m/item/patient-safety-solution-look-alike-sound-alike-medication-names) is a useful reminder that people have trouble with this distinction too.

## Why put the whole thing on a laptop?

Consider what I just did. I changed the directory twice, reran a piece of the pipeline, and learned something about the original conversation without sending the audio, transcript or directory to a transcription service.

Now replace my silly three-row file with a real territory list. Even before the first word of audio, the context you want to give the model may be information you'd prefer not to distribute. The shortlist alone says something about who you expect to meet and which products you expect to discuss.

TinyASR accepts a local CSV or a read-only SQLite snapshot. You don't have to give a desktop utility credentials to a live customer database. The trade-off is equally concrete: if somebody corrects a name in the source system this afternoon, yesterday's snapshot will still be wrong. You have to refresh it.

The Windows x64 release is about **37.8 MB**, including the speech and voice activity models. It runs on the CPU. There's no account to provision, model download on first use, or per-minute transcription API bill. The laptop supplies the compute, memory and battery. An imported recording can be transcribed with the network disconnected. A Teams call, of course, still needs Teams.

There was a fun little systems problem here too. I wanted one executable, which meant packing the model into the binary. But then every launch begins with the computer unpacking a fairly large blob. The [build script](https://github.com/ashishtele/TinyASRWindow/blob/v0.2.0/build.rs) now divides the speech weights into four independently compressed pieces. At startup, workers unpack them into different slices of the same buffer. A test checks the result byte for byte against the original model.

The other speed trick is doing less work. Build the name index once when you import the file, then look up a handful of candidates per phrase. In one run of the [repository benchmark](https://github.com/ashishtele/TinyASRWindow/blob/v0.2.0/src/grounding.rs), indexing 10,004 fictional entries took about 24 milliseconds. Fifty repetitions of the same prefix search and sentence lookup together took less than a millisecond. That's a warm, repeated lookup, not the time to transcribe a call. It's enough to tell me I don't need a database round trip every time somebody finishes a sentence.

## The most important button might be Discard

Suppose a physician asks a question, mentions a particular patient in passing, and then asks for a paper. The thing the rep needs to take away may be one sentence long. Why should keeping that sentence require keeping the other 25 minutes?

In **Private HCP conversation**, TinyASR holds the working transcript in memory. It doesn't write a recording. You can review names, edit lines, redact them, and pick which excerpts belong in a report. You can save the report without saving the full transcript. You can also close the conversation and keep neither.

Here's a small detail I care about. Suppose I preview a report, go back, and remove a patient's name. Which version does the Save button write? The [export code](https://github.com/ashishtele/TinyASRWindow/blob/v0.2.0/src/conversation.rs) rebuilds the report from the current review and compares it with the preview. If they differ, it refuses to write the file. I want that check to work even if the speech model gets every word right.

That last option has a cost. If the app closes unexpectedly, there's no private autosave to rescue you. And because live audio isn't retained, a timestamp points to a line in the transcript, not a recording you can replay. If a name matters and you're unsure, the best time to ask for the spelling is while the other person is still there.

This is also why I'd distinguish *local* from *private*. The ordinary **Start meeting** command runs locally too, but saves text as people speak. In private mode, anything you explicitly export is still a plain-text file. Endpoint security, backups, access controls and retention policies still matter.

For some teams, centrally managed transcription is exactly what they want. Microsoft [documents how Teams stores recordings and transcripts in OneDrive or SharePoint](https://learn.microsoft.com/en-us/microsoftteams/tmr-meeting-recording-change). An organization that needs centralized permissions and retention may prefer that arrangement. The local design is useful when policy allows it and the person doing the work needs to decide what to retain *before* creating a file.

## A microphone is a surprisingly complicated permission

On Windows, you can ask for the audio playing through the default output device. This is convenient until another app starts playing a video halfway through your call.

Windows also lets you [capture audio from a process and its children](https://learn.microsoft.com/en-us/samples/microsoft/windows-classic-samples/applicationloopbackaudio-sample/). TinyASR uses that option for desktop Teams. If it can't identify a single Teams process tree, it reports an error. Switching to all desktop audio would make the demo more reliable by quietly changing what the user had agreed to capture.

There are limits. This is the whole app, including its notification sounds, not a particular meeting. It doesn't isolate a Teams tab in a browser. The **Teams + mic** option opens the microphone independently, so **muting yourself in Teams does not mute TinyASR**. And the app doesn't notify participants. Get permission first and follow your organization's rules. Don't use local capture to get around a meeting policy.

I tested process selection, failure handling and audio routing with simulations. I haven't validated isolation on a live Teams call. That distinction matters enough to put here, next to the feature.

## The word I worry about most has three letters

> The patient did **not** experience dizziness.

Remove one word and you have a perfectly fluent sentence with the opposite meaning.

The English review rules flag both the symptom wording and the negation. They don't decide that an adverse event occurred. And here's the uncomfortable bit: if the recognizer *deletes* `not`, a rule looking for `not` has nothing to find. You might still get a prompt to check `dizziness`, but a green check mark can't reconstruct missing speech.

There's a useful historical data point here. [Zhou and colleagues](https://jamanetwork.com/journals/jamanetworkopen/fullarticle/2687052) studied 217 clinical notes dictated in 2016 at two healthcare organizations. They reported a mean error rate of 7.4% in the initial speech recognition output, 0.4% after professional transcriptionist review and 0.3% in the signed notes. Even then, 17 signed notes contained at least one clinically significant error.

Those were dictated clinical documents, not rep conversations, and a different generation of software. I wouldn't use those numbers to estimate TinyASR's accuracy. What stuck with me was the difference between asking *how many words were wrong?* and *how many documents still contained an error that mattered?*

For the same reason, the call report is deliberately literal. Here's an excerpt from a synthetic recording in the test suite:

```text
[00:00:04] WAV (follow-up): I will follow up on Friday.
```

There's a useful next step in there. There's also a missing fact: who is "I"? The audio source was a WAV file. Labeling that person "the rep" would be a guess. The report keeps the quote and the timestamp.

Lines flagged for possible identifiers are excluded from the report, but they can still appear in the full transcript if you don't edit or redact them. The rules can miss identifiers too. Review both outputs. The app doesn't make a clinical assessment or file a safety report. Follow the applicable reporting process regardless of what the software flags.

## What I'd measure next

I reran the [name-matching tests](https://github.com/ashishtele/TinyASRWindow/blob/v0.2.0/src/grounding/evaluation.rs) while writing this. On 32 deliberately misspelled name mentions in hand-written dialogue, the matcher put the intended name first with the right text boundaries 27 times. One miss was `merry dose ex are` for the fictional `Meridose XR`. You can see why I hesitate to make the matcher more aggressive around the word `dose`.

On 2,160 mechanically generated variants it got 2,095 right. The larger test looks better. It's also the one I'd trust less as a forecast of real use. It contains only positive examples, generated from regular patterns. Both sets were available during development. Neither measures what happens when two people interrupt each other over a bad connection.

For the next experiment, I'd ask volunteers to record mock conversations with fictional details, then have independent reviewers annotate them. I'd include a range of accents, background noise, overlapping speech and products deliberately missing from the directory. Each recording would go to two different reviewers, one with suggestions and one without. Nobody would see the same conversation twice.

I'd measure how many important errors survive review, how many correct words people change into wrong ones, and how long it takes to produce a usable note. I'd count false alarms per minute, too. A tool that asks you to verify every other sentence eventually teaches you to click through it.

I keep coming back to a question: **If tomorrow's model transcribed every word perfectly, which parts of this app would I throw away?**

I'd happily delete the code that tries to turn `Valunigza` back into `Velunexa`. I'd keep the code that stops capture when Teams exits. I'd keep the choice to save one sentence and discard the rest. And I'd keep the check that the file I'm about to write is the one you just approved.

That's how I'd like this project to age. Less code compensating for what a model gets wrong, and very explicit rules about what the computer is allowed to do when it gets things right.

In the meantime, I'm shuffling the CSV.

---

**Try it without recording anyone:** [Download TinyASR v0.2.0 for Windows x64](https://github.com/ashishtele/TinyASRWindow/releases/tag/v0.2.0). The executable is unsigned. From the tray menu, choose **Private HCP conversation → Try fictional demo**. Look at the two Lendells before you choose one.

**Experiment notes:** I used Microsoft David Desktop and Microsoft Zira Desktop through Windows `System.Speech`, at rates `-2`, `0` and `+2`. I ran each WAV through `TinyASR.exe --transcribe input.wav output.txt en`, then passed the recognized text to the v0.2.0 [directory matcher](https://github.com/ashishtele/TinyASRWindow/blob/v0.2.0/src/grounding.rs) with the CSV above and an empty shortlist. For the second pass I swapped only the physician rows. For the third I restored the original order and added `drug,Valenix,`. All names and products in these tests are fictional. The six recordings are variations of one sentence, not six independent conversations.
