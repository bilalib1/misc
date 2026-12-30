# Muse Video 2 runbook

How to make a believable clip with Muse Video 2, check it and fix it. Rules
marked **tested** come from takes a reviewer watched. Rules marked **not
tested yet** are our best next guess. Most findings come from one or two
takes, so treat numbers as starting points.

The longer case notes behind the camera, touch and editing sections are in
this file's history at commit `b12017a`.

## The short version

1. Keep the brief short: what the room looks like, what each screen shows,
   who does what, and the exact words.
2. Fix the framing in a still image first. Muse copies the still.
3. Never attach pictures or video made by another AI. Real footage and
   Muse's own earlier takes are fine.
4. For a voice, attach a recording of a real person talking if you can. Do
   not describe the voice.
5. Give every spoken line a reason: who asked, or what the speaker just saw.
6. Never ask for background sound, blur, phone-quality sound or a laugh.
7. Get one hard clip approved before making the rest.
8. Check words, voice, noise, screens and stillness on every take before
   showing it to anyone.

## Do not ask for these

Each one was in a prompt, or in an earlier version of this guide, and gave a
result the reviewer rejected.

| Leave out | What it did |
| --- | --- |
| Room tone, room sound, live sound, office air, distant traffic, phone mic | “So much background white noise.” |
| A list of noises to avoid (“no hiss, no hum”) | The next take was noisier. Name only the sounds you want. |
| Motion blur, compression, automatic exposure hunting, a phone-call sound | It looked and sounded like a bad connection. Soft focus behind a person is fine. |
| “Warm and relaxed”, “easy cadence” or any other voice description on top of a voice sample | A flat, robotic voice. |
| “Amused”, “a smile you can hear” | A laugh before the line. |
| A flat piece of Muse narration as the voice sample | Every scene made from it sounded robotic. |
| Notes about head bobs, small nods or jaw movement | The reviewer asked us to drop them. Say where she looks and let Muse move her. |
| Moving a prop slightly (“tilts the tablet, then lets go”) | The tablet slid back by itself. Say it never moves. |
| Pictures or video made by any other AI, or your own drawn or rendered scenes | Muse copies their style. See [what you can attach](#what-you-can-attach). |

## What you can attach

**Never give Muse a frame made by any AI other than Muse.** That covers
stills, video and backgrounds from other image or video models. Muse picks up
their look.

| Reference | Fine to use | Never use |
| --- | --- | --- |
| Pictures and video | Real photos and footage, real app screenshots, and Muse's own earlier takes | Anything from another AI model, or your own drawn or rendered scenes |
| Voices | First choice: real recordings of real people talking. Second choice: a line from an earlier Muse take that a person rated as natural | Computer voices from any other tool, and Muse lines nobody has rated or that sounded flat |

- Prefer the real recording when you have both. Muse's own audio can also
  work. The best line in our ad used a short exchange from an earlier take.
  A flat piece of Muse narration gave us flat scenes.
- A sample carries its delivery with it. Pick one where the person is
  answering or reacting, not presenting.
- If a still from a Muse take needs a change, crop or edit that still, or put
  a real screenshot into it. Do not fill the gaps with another AI tool.

## Generate one take

1. Choose the length and shape. Clips of 4 to 18 seconds have worked, in
   16:9 and 9:16. Leave half a second after the last word.
2. Work in a new folder for each take. Check the account and allowance.
   Unsetting the keys keeps the subscription session apart from API billing.

```sh
mkdir take-01 && cd take-01
env -u META_API_KEY -u MUSE_API_KEY ~/.local/bin/muse usage
env -u META_API_KEY -u MUSE_API_KEY ~/.local/bin/muse --disable-shell --approval-mode untrusted --approval-judge off --contributor-mode off
```

3. Send a tool instruction, then the prompt. Approve one generation.

> Generate exactly one clip using only the built-in video_generation tool,
> operation generate, duration [seconds], ratio [ratio], Muse Video 2 with
> native audio. reference_image_paths: [files in order].
> reference_audio_paths: [files in order]. Use the following prompt
> verbatim. Wait for this job and report the saved MP4 path. On failure,
> report the error and stop. Do not retry.

4. Check what was really sent. Export the session, find the
   `video_generation` call and compare its prompt, duration, ratio and
   reference order with your request. Keep exports, credentials and media
   out of this guide.

```sh
~/.local/bin/muse export --last --redacted --out session.json
```

### Usage

- A 10 to 12 second clip used about 8 to 10% of the five-hour window.
- Four clips can be made at the same time.
- Percentage left does not mean another job will fit. A four-second clip was
  refused with 4% left and again with 2% left. Each refusal still used about
  2%. Stop at about 10% and wait for the reset.
- `muse usage` shows both the window and the weekly allowance, with reset
  times.
- Muse Code has no audio-only tool. Its `voice` command turns speech into
  text. To test a voice, make a real scene, so a good take can be used.
- Paying per second is a separate spending decision. Check
  [current rates](https://dev.meta.ai/docs/pricing-rate-limits#muse-video-pricing)
  and ask first.

### When a request fails

| What you see | What to do |
| --- | --- |
| `rate_limited`, “Nothing was created” | Wait for the reset time shown. Do not retry before it. |
| `create_uncertain`, or a timeout with no job ID | A job may still be running. Look for its ID in the export, then use Meta's read-only [List videos](https://dev.meta.ai/docs/api-reference/videos/list-videos) and [Download video content](https://dev.meta.ai/docs/api-reference/videos/download-video-content). We recovered a finished 18-second clip this way. |
| `server_sent_no_usage` just after a reset | If no job is pending, submit one planned take and check again. |
| Input video too short | Reference videos need at least four seconds. |
| Queued, or **Try again** in Playground | Follow that shot to the end before sending another. Playground history does not list command-line jobs. |
| Billing check fails | Changing the prompt cannot fix it. Read the account banner and payment activity. |

Never resubmit until you know the first job did not run. See Meta's
[video](https://dev.meta.ai/docs/muse-code/video-generation),
[sign-in](https://dev.meta.ai/docs/muse-code/auth) and
[subscription](https://dev.meta.ai/docs/muse-code/subscriptions) guides.

## Make voices sound human

This is where most of our takes failed.

### What the good lines had in common

The reviewer rated single lines from one finished ad, then a narrated video
made later. The ad's better lines and the narrated video differ in these ways.
Several things changed at once, so we cannot say which mattered most.

| | Lines rated good or amazing | Narration rated robotic |
| --- | --- | --- |
| Voice sample | A real person chatting for one line. For the best line, a five-second exchange from an earlier Muse take | Narration cut from an earlier Muse take |
| Voice description | “Easy and unhurried”, or “softly in the familiar second voice” | “Warm and relaxed, talking, not reading”, with “easy conversational cadence” |
| Why it is said | Answers a question or starts a task | Explains to nobody in particular |
| What the speaker is doing | Typing, sharing a screen, looking at someone | Nothing |
| Speaker | On screen, talking to someone we also see | Off camera |
| Length | One short sentence | Two or three long ones in a row |

- **Best line:** she is asked for something, looks down, types, and answers
  softly while still typing. Her tone fitted what she was saying. Copying her
  intonation onto another line would not do that.
- **Worst line:** a closing remark after the problem was solved. Nobody had
  asked, and nothing happened next. It used the same voice sample as a good
  line, so a good sample is not enough.

### How to write it

- Write `Sam says in the voice of @Audio1: "Exact words."` Put what he is
  looking at or reacting to just before the line.
- Use about ten seconds of one real person talking casually, not reading. Use
  a voice you have permission to use, such as a donated one with an open
  licence. Do not imitate an identifiable person.
- With no sample attached, a short voice description is needed. “Her own
  low, slightly grainy, conversational voice” worked in a well-rated
  text-only take.
- Give long lines a place to breathe. Split them where the speaker looks at
  something new.
- Spell names the way they sound. A short name came out with the wrong vowel
  until we planned a respelling. **Not tested yet.**

### A narrator nobody sees

- Say that nobody in the picture speaks and that their lips stay closed. An
  off-camera woman narrating over a smiling woman looked like bad lip sync.
  A narrator who sounds clearly different from the person on screen helps.
  Give that person something silent to do, such as a wave. **Tested.**
- Place him in the room and give him a listener. **Not tested yet:**

> Ben and a colleague are beside her, behind the camera, so we hear Ben and
> never see either of them. The colleague has asked how this works, and Ben is
> answering while he watches her. He is not presenting to anyone. Ben glances
> at the tablet and says in the voice of @Audio1: “…” He looks over at the
> monitor and explains, “…”
>
> Each line is spoken once, and nobody else speaks. Sound: his voice close by,
> and a soft tap when a finger touches the glass. No music, titles or captions.

- Use the same sample for every scene, so the narrator does not change.

### Measure it, then listen

A score can reject a take. It cannot choose the best one. A person has to
listen.

- **Shaky pitch.** Track pitch every 10 ms, remove octave errors and average
  the size of the steps, in hundredths of a semitone. Score each line by
  itself. Real recordings scored 4 to 20. Four liked lines scored 10 to 20
  and one scored 35. The worst line scored 34. All twelve lines of a narration
  the reviewer called robotic scored 32 to 44. One other robotic take scored
  18, so a low score proves nothing. The check was built on some of these
  clips, so it may do worse on new ones. Some unevenness is human. Do not try
  to remove it all, and do not mention it in the prompt.
- **TorchAudio's SQUIM subjective model did not help.** It put liked ad lines
  above the robotic narration in 67% of pairs, where chance is 50%. The pitch
  check managed 96% on the same clips. The model's three top scores included
  two robotic lines, and its score moved by up to 1.7 points out of 5 when only
  the reference voice changed. Do not use it to pick a voice.
- **Other automatic judges failed too.** On eight rated clips, NISQA-TTS put
  the good line above the bad one in 0 of 16 pairs and Audiobox enjoyment in
  2 of 16. A small online audio model got 15 of 16, then 8 of 16 once the
  same clips were cut by 0.06 seconds and made 4 dB quieter. It also took a
  computer voice for a real person.
- **Test any new judge first.** Use clips a person has already rated, plus one
  computer voice. Trim the clips slightly and ask again. For “which sounds more
  real”, swap the order. If the answers change, do not use it.
- **Words.** Transcribe every take. Check names by ear, because a
  transcriber spells them its own way.
- **Unwanted breaths and laughs.** Check the half second before each phrase.
  One that ends before the first consonant can be cut.

### Keep the background silent

- Name only the voice and one or two short sounds, such as a tap.
- Measure the level between phrases. Two takes sat only 25 to 29 dB below
  the voice, which is easy to hear.
- Steady noise can be removed from the clip's own sound. Learn it from the
  gaps, reduce it across the clip and copy the picture untouched. In one take
  the gaps fell from −36 to −69 dB and loud speech changed by at most 0.7 dB.
  Listen for watery or clipped words afterwards. Do not filter the voice in
  any other way.

## Set up the picture

### Fix the framing before spending a take

- Make a still of the exact shot, with every object at its final size, and
  get it approved. Attach it as `@Image1` and write “@Image1 is the exact
  camera position, light, desk, room and people.” Matching a still from an
  approved take worked in five scenes out of five. **Tested.**
- Give the space to what matters. Measure how much of the picture each screen
  takes. If the reviewer asks for a bigger screen, move the camera closer and
  cut empty wall, desk and shoulder. Enlarging one object can hide another.
- Stills edited together from an approved take, for a new camera distance,
  are **not tested yet**.
- For a view over someone's shoulder: “Steady, level over-the-shoulder view.
  A soft shoulder frames the far left edge. Both screens fully in shot.
  45 mm lens. Still camera, no zoom.” **Tested.**
- Say “Real footage, natural skin and fabric”, name one uneven light source
  and name what stays visible behind the person. General praise for realism
  does less.

### App screens

- Attach one real screenshot per state and name each one. “The tablet shows
  exactly @Image2. Just after the tap it changes to exactly @Image3.”
- Use the real screen for a real step. A sign-in shown with a made-up page
  was noticed.
- Say what a screen must not show. Muse added call buttons and a clock until
  the prompt said “clean video, with no buttons, icons, clock or text”.
- Compare every screen with its screenshot at full size. Muse twice drew a
  similar screen with different buttons. If the tablet is still, the real
  screenshot can be put back behind the hand.
- Say “the tablet never moves on its stand” and that she touches only the
  glass.
- Place a webcam in full: “sits on top of the monitor, above the picture. The
  bottom edge is plain.” “Clipped to its top edge” once put it underneath.
- Tie a small self-view to the same moment: “In the small picture she makes
  the same wave at the same time.”

### People

- Attach two or three stills for a face, a clip of at least four seconds for
  how it moves, and a voice sample. Say what each is for. Check their order in
  the export.
- Say what listeners do: “Both pairs of lips stay gently closed. She blinks
  once.” Check muted. If you can't tell who is talking, neither can a viewer.
- People on a sample video must look busy. Smiling and nodding looked fake.
  See [loops](#make-a-loop-with-no-visible-join).
- For a group, give a headcount, one clear colour or shape per person and one
  short cue each. Repeat the headcount after a reverse angle.

### Hands and gestures

- Ask for one action per shot. “Her index fingertip touches the lower middle
  of the glass, rests for a beat, then lifts clear.”
- For a tap then a swipe, ask her to lift clear, touch again and slide.
- Find the frame of contact before adding graphics. Change the screen on
  contact or as the finger lifts, never before.
- When you add a page in the edit, one movement curve should drive the
  finger and every copy of the page. Keep the native hand edges.

### Camera moves

- Start already moving and end still moving, then trim. A move that begins
  and stops inside the clip looks mechanical.
- Give a first and last still, and a middle one for a curve: “First frame
  exactly @Image1, passing through @Image2, last frame exactly @Image3.”
- Say which object passes in front and which edge disappears. That makes a
  turn visible.
- Requested cut times are approximate. A cut asked for at 8 seconds landed
  between 6.75 and 8.29 in five takes. Find the real frame before timing
  anything to it.
- Even with matching ends, check the middle for jumps and dissolves.

## Make a longer video

1. **Agree the story first.** Show the script and stills. Read the script
   aloud as one talk. Cut repeated words and anything the picture does not
   show.
2. **Make the hardest scene first**, at 10 to 12 seconds, and get it approved.
3. **Reuse the same inputs for every scene:** the approved still, the same
   real voice sample and that scene's own screenshots.
4. **Make up to four scenes at once.** Keep enough allowance for all of them
   before spending it on samples.
5. **Join** scenes from the same viewpoint with quarter-second dissolves.
   Match loudness. Check a frame on each side of every join.

Watch for a changed wall where something was removed from the room, and for a
face that changes when a person turns. Use one shared still for those scenes,
and keep her looking down or end before the turn.

To compare ideas, keep the length, action and ending the same. To compare
prompts, change one thing and keep everything else.

### Make a loop with no visible join

Tested on a silent clip of three coworkers talking, made to repeat in a call.

1. Make a ten-second take. Give each person a turn to talk and something
   different to do with their hands. Say “somebody is always talking, and
   somebody is always moving”, and that they look at each other or the table.
2. Do not fade the end into the start. People appear twice.
3. Make a five-second bridge. Attach a still from about six seconds in, and
   the first frame. “First frame is exactly @Image1. Last frame is exactly
   @Image2. They arrive naturally, still moving.”
4. Join the first six seconds to the bridge with a four-frame blend at each
   end.
5. Check movement in every half second.

### Fix one part of an approved video

- Keep what the reviewer liked, including the sound, and replace only the
  part that failed.
- Start the replacement before the action begins. Use a first still and a
  second one just past the cut. Leave a second or more to trim.
- Use the footage at its own speed. Slowing, freezing the last frame or
  enlarging it for a moment all showed.
- Do not reuse a talking face under someone else's line, even muted. Make a
  separate four-second listening shot.
- Play from half a second before the join to half a second after it. A
  matching still can hide a jump in speed.
- Copy the approved sound without re-encoding, and compare hashes:

```sh
ffmpeg -v error -i "$clip" -map 0:a:0 -c:a copy -f hash -hash sha256 -
```

## Check every take

Watch once muted, then once with sound. Then run these checks.

| Check | Pass |
| --- | --- |
| Words | Every line once, right words, names said right |
| Voice | Sounds like someone talking to a person in the room |
| Gaps | Silent, no hiss, laugh or loud breath |
| Lips | Only the speaker's mouth moves |
| Screens | Match the real screenshots at full size |
| Still things | Tablet, monitor and webcam do not drift |
| Framing | Same size and place as the approved still |
| End | At least half a second after the last word |

```sh
clip=take.mp4
ffprobe -v error -show_entries stream=codec_type,width,height,duration,r_frame_rate,sample_rate,channels -of compact "$clip"
ffmpeg -v error -xerror -i "$clip" -f null -
ffmpeg -v error -i "$clip" -vf 'fps=2,scale=320:-2,tile=4x8:padding=2' -frames:v 1 overview.jpg
ffmpeg -hide_banner -i "$clip" -vf "select='gt(scene,0.22)',showinfo" -an -f null - 2>&1 | tr '\r' '\n' | grep 'pts_time:'
ffmpeg -hide_banner -i "$clip" -af 'ebur128=peak=true' -f null - 2>&1 | tail -14
ffmpeg -v error -i "$clip" -vn -ac 1 -ar 16000 speech.wav
whisper-cli -m "$HOME/.cache/whisper/ggml-small.en.bin" -l en -ml 27 -sow -ojf speech.wav
```

The scene filter only suggests cuts. A fast move can trigger it and a matched
cut can escape it.

To finish: keep Muse's picture, sound and frame rate. Raise the level only as
far as the peaks allow. Time captions to the recorded voice, not to the
transcript's first timestamp. Check length, both streams, a clean decode and
the last frame.

## Keep this guide current

- Rewrite the rule when a result changes it. Do not add a second rule that
  disagrees with the first.
- When a rejected take followed this guide, remove that advice and add it to
  [Do not ask for these](#do-not-ask-for-these).
- Say whether a rule was tested, and keep the reviewer's words apart from
  your own opinion.
- Keep project names, prompts, files and people in the project. Only reusable
  findings belong here.
