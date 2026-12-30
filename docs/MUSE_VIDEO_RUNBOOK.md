# Muse Video 2 runbook

Use this guide to generate a clip with native sound, check what Muse actually
produced and decide what to change on the next take. The examples focus on
natural speech and handheld footage. The same review loop applies to other
styles. The timing and audio measurements below come from individual takes.
Use them as starting points.

## Reuse the approach from an approved edit

The reviewer approved a 34-second cut after revisions to two shots. We
removed an artificial shadow from a lit screen, replaced a listener’s
reaction and used a single take for a swipe on a touchscreen.
The decoded audio matched the previous edit exactly. Use this approach
when the conversation already sounds right and only the picture needs work.

1. **Keep the soundtrack and mark the exact gaps.** Listen for who is
   speaking and when the result of the action needs to be visible. Pick
   the first replacement frame before the hand starts moving. Save it
   without captions so you can keep the existing subtitle timing.
2. **Choose references for the job.** For a [listener](#give-the-listener-a-separate-take),
   use a front-facing still and describe the closed mouth, gaze and blink.
   For a [moving shot](#follow-a-gesture-without-speeding-up-or-freezing),
   use an opening still and a second view *beyond* the intended cut.
   Describe which foreground object passes the background, where the
   fingertip lands and what remains still after the gesture.
3. **Leave room to trim.** In this cut, 4.5 seconds of a six-second
   take carried the reach, drag and release. The remaining 1.5 seconds
   let us cut while the camera was still moving. We also selected 32
   consecutive frames from a four-second reaction at 24 fps. Both edits
   used native playback speed.
4. **Check the join in motion.** Play from half a second before the
   splice through half a second after it. Follow one background edge and
   the hand. A matching still can hide a sudden change in speed. Then
   mute the finished scene and identify the speaker by mouth movement
   alone. Listen once more with sound to confirm the timing.

For planning, the two selected takes required ten generated seconds.
The two rejected gesture attempts added another ten. Count every attempt
in the budget. The reviewer approved the finished sequence as a whole.
The comparisons below record where the individual attempts differed.

## Generate one take

1. Decide what the viewer should see, hear and understand by the last frame.
   Pick a visible test for the hardest part. For example, can you see the
   speaker recognize someone before they say the person's name?
2. Choose the **generated duration** and **aspect ratio**. Reserve extra time
   in the final edit for any title or closing frame. Tested examples include
   a five-second 9:16 selfie and a 16-second 16:9 conversation.
3. Start in a new working folder. Check the account and usage allowance.
   The commands below use a signed-in Muse Code subscription on macOS.
   Unsetting the key variables for this command keeps the subscription
   session separate from API billing.

```sh
mkdir take-01 && cd take-01
env -u META_API_KEY -u MUSE_API_KEY ~/.local/bin/muse usage
env -u META_API_KEY -u MUSE_API_KEY ~/.local/bin/muse --disable-shell --approval-mode untrusted --approval-judge off --contributor-mode off
```

4. Give Muse Code a tool instruction followed by the creative prompt. Replace
   the brackets. Check the proposed operation and approve one generation.

> Generate exactly one clip using only the built-in video_generation tool,
> operation generate, duration [seconds], ratio [aspect ratio], Muse Video 2
> with native audio. Use the following prompt verbatim. Preserve the quoted
> words and shot order. Wait for this job and report the saved MP4 path.
> On failure, report the error and stop. Do not retry.

5. Check the saved file and run `muse usage` again. If a job already exists,
   check that job before submitting another. A rate-limit response alone
   does not establish which duration will work. Changing duration and
   waiting longer at the same time makes the cause hard to isolate.
6. To verify the prompt, run the following command in that take's folder.
   Find the `video_generation` call and compare `args.prompt`, `duration`,
   `ratio` and any reference inputs to the request. Record the actual
   arguments. Keep the export, credentials and media out of the runbook.

```sh
~/.local/bin/muse export --last --redacted --out session.json
```

**If the create request times out, pause before resubmitting.** In one
test the tool returned `create_uncertain` without a job ID or MP4. The
allowance looked almost unchanged at first. It moved substantially on
a later check about two minutes after the error. A meter change cannot
tell you which job ran or whether it finished. Keep the original session,
submission time and prompt. Check the export for a job ID. If present,
ask Muse Code to check that ID and download the output. The browser
playground history we saw listed only videos made in that browser.
An empty history there says nothing about a command-line submission.

**Recover a missing ID before spending more allowance.** We recovered
the timed-out job from the same account using Meta's read-only
[List videos](https://dev.meta.ai/docs/api-reference/videos/list-videos)
operation. Where an authorized client has access to the same project,
list recent jobs, then match submission time, duration, size and prompt.
Check the status and use [Download video content](https://dev.meta.ai/docs/api-reference/videos/download-video-content)
for the completed match. Check the first shot and dialogue locally. A
different project's empty list is inconclusive. The recovered 18-second
file had all 432 frames and native sound. No second render was needed.

See Meta's [video generation guide](https://dev.meta.ai/docs/muse-code/video-generation),
[sign-in guide](https://dev.meta.ai/docs/muse-code/auth) and
[subscription allowances](https://dev.meta.ai/docs/muse-code/subscriptions).

### When a take fails before generation

Save the prompt, duration, aspect ratio and reference order before leaving
the page. In one Playground session the failed shot appeared in History,
but a reload cleared the entry and reset the duration from 16 to 10 seconds.
Check the actual settings again before using **Send**.

| What you see | What to do |
| --- | --- |
| Input video too short | Check the **reference** duration separately from the requested output. Muse rejected a 3.2-second reference and specified a four-second minimum. A 4.25-second version of the same movement passed for a ten-second output. |
| Subscription rate limit | Check the current window and the weekly allowance with `muse usage`. If the service reports exhausted quota, record the reset time in that response. A percentage left on the meter does not guarantee another job will fit. |
| Playground says **Queued** | Follow that shot until it succeeds or fails. One request moved from Queued to a billing error in seconds. A queue entry alone does not confirm generation. |
| **Try again** appears | Read the error on the shot and check History. If the outcome is unclear, check for an existing job or output before resubmitting. |
| Billing verification fails | Check the account banner as well as the saved method and spend limit. In a test, the method saved successfully while a temporary hold still failed. Changing the prompt cannot resolve that failure. |

**Check whether generation even started.** In one test the dashboard
still showed a small weekly balance and ample room in the shorter
window. Muse Code returned a 429 with the weekly reset time before
it called the video tool. A retry got the same result. Save the inputs
for that reset. Record this as a rejected request and exclude it from
prompt comparisons. If a creation attempt timed out instead, follow
the missing job procedure above before considering a retry.

Treat a switch to pay-as-you-go as a separate spending decision. Check the
[current video rates](https://dev.meta.ai/docs/pricing-rate-limits#muse-video-pricing),
including input video when used. Multiply by the number of takes. For a
text-only test, 16 seconds at $0.08 per second came to $1.28 for one take.
That figure was an estimate. Keep failed requests separate from completed
takes when comparing quality or usage.

Check **Payment activity** again if a verification error coincides with a
pending card entry. In one test the ledger initially appeared empty. It
later showed a temporary authorization larger than the monthly usage cap
while metered spend remained zero. The receipt named the billing reason
and supplied a reference number. Check those fields before interpreting
a pending amount as the cost of a take. Keep account details private.

At the start of a fresh window, the CLI once returned
`server_sent_no_usage` before the first job. This left the allowance
unknown. Check the account, the previous reset and outstanding jobs.
If the reset has passed and no job is pending, submit one planned take
and check usage again. An explicit rate limit still means wait.

### Compare several creative options across usage windows

1. Lock the common visual test. Keep the format, runtime, key action and
   closing frame consistent. Give each option its own cast, problem and
   visible outcome. Write down the last action before drafting the lines.
2. Give each option a separate folder. Save the request before submission.
   Record the job state and any output there. After a reset, check for
   unfinished work and existing media before starting a new take.
3. Review the generated picture and sound before editing. Note the first
   frame on which someone can understand the outcome, then watch the
   ending without captions. Capture the viewer's response separately.
4. If several variables changed, compare which story reads best. To
   isolate a prompting technique, keep the cast and action fixed and
   vary only that instruction in a later test.

## Prompt a natural conversation

A reviewer rated both picture and audio highly on a 16-second, 16:9
text-only take. Muse generated the performance, voice and room sound
together. No face reference, voice sample or dubbing was used. These are
the reusable phrases from that take, in prompt order. Several choices
changed together, so their individual effects remain open questions.

| Direction | Wording to try | Playback check |
| --- | --- | --- |
| Observer | “A single unbroken 16-second ordinary handheld phone recording, landscape” followed by who holds the phone, where they sit and why they save the moment. | Is the viewpoint plausible throughout? |
| Speaker | “Sincere, quiet. Only the woman sitting beside us speaks.” Give the listener a visible response. | Can you tell who is speaking without captions? |
| Framing | “three-quarter view from an arm's length away, both eyes and lips visible” | Can you see the eyes shift and the lips close on M, B or P? |
| Light and depth | “Soft uneven afternoon light across her face from a window on her left, natural shine on her nose, fine creases under her eyes, real shadow beneath her chin.” Name objects that remain visible behind her. | As the head turns, look for moving highlights, cheek shadow and movement relative to the background. |
| Camera | “Ordinary phone lens, subtle hand drift, a little motion blur, automatic exposure adjusting as she leans forward. No portrait blur, retouching, studio lighting, smooth camera moves or color grade.” | Does the background stay legible? Are skin and hair detailed in motion? |
| Voice | “her own low, slightly grainy, conversational American voice, the little intake of breath and movement of her cheeks, throat and lips in sync with each word” | Does the breath match the visible effort? Does the voice change with the smile? |
| Sound | “Clean, close voice, one paper rustle. Complete silence between phrases.” Then the sounds to omit. See [keep the background silent](#keep-the-background-silent). | Are the gaps between words silent? Does the voice remain at a believable distance as the phone moves? |

### Keep the background silent

**Never ask Muse for background sound.** A reviewer heard “so much
background white noise” in a take whose prompt asked for “live stereo
sound” and “quiet office air”. Earlier versions of this guide suggested
that kind of wording. It has been removed. The sample prompts below were
tested with their original sound wording, so check the sound again when
you use them.

- **Leave these out of every prompt:** room tone, room sound, live sound,
  ambience, office air, distant traffic, street noise, phone mic.
- **Name only the sounds you want:** the voice and, at most, one or two
  short ones such as a tap or a rustle.
- **A list of “no hiss, no hum, no room tone” did not work.** The next
  take named a collar microphone, a silent carpeted room and complete
  silence between phrases. Its gaps measured −35 dB, against −44 dB
  before. Several words changed at once, so the cause is unknown.
- **Measure every take before showing it.** Check the level between
  phrases as well as the voice. Both of these takes sat only 25 to
  29 dB below the voice, which is easy to hear.
- **Remove steady noise from the clip's own sound.** Learn the noise from
  the gaps, then reduce it across the whole clip and copy the picture
  untouched. Here the gaps fell from −36 to −69 dB, loud speech
  changed by at most 0.7 dB and the transcript stayed the same. This is
  different from blurring or filtering the voice, which is not allowed.
  Listen for watery or clipped words afterwards.

### Choose who is speaking

- **A narrator needs closed lips on screen.** In one take an off-camera
  woman narrated while a woman in the picture smiled with parted lips.
  The reviewer took it for bad lip sync. Say that nobody in the picture
  speaks and that lips stay closed. Give the person something silent to
  do, such as waving hello. A narrator of a different gender also helps.
- **Do not use someone reading sentences aloud as the voice sample.** The
  reviewer called the result robotic and flat. Attach natural conversation
  or no sample at all.
- **Give the narrator a place and a reason to talk.** “He stands behind
  her shoulder and tells a friend beside him what she is doing” replaced
  “clear, full-quality studio voice”. Put each vocal cue beside its phrase.
- **Do not ask a narrator to sound amused, or for “a smile you can hear”.**
  That produced a short laugh before the line, and the reviewer asked for
  it to be removed. Use “warm and relaxed” and list only the quoted words.
  Check the half second before each phrase for a laugh or loud breath. One
  that ends before the first consonant can be cut without a new take.

### Match app screens in a room

- **Attach one screenshot per state and name its screen.** “The tablet
  shows exactly @Image1. Just after the tap it changes to exactly
  @Image2.” Three takes in a row kept the layouts recognizable, and the
  finger reached the button as the voice named it.
- **Say what a screen must not show.** Muse added call buttons and a clock
  to a video call until the prompt said “clean video, with no buttons,
  icons, clock or text”.
- **Place a webcam in full.** “Clipped to its top edge” once came back
  under the monitor. “Sits on top of the monitor, above the picture. The
  bottom edge is plain” fixed it.
- **Tie the small self-view to the same instant.** “In the small picture
  she makes the same wave at the same time” worked in both takes.

### A reusable 16-second structure

Keep the physical directions beside the words they affect. Choose one
thing the speaker is already doing with their hands. Give them a reason
to stop. Use the interruption to motivate the change in expression.

- **0–3 s** — Start mid-action. The speaker looks up and asks a short question.
- **3–6 s** — Let them lean closer, recognize something and respond quietly.
- **6–10 s** — Let the person release the prop between thoughts. Use
  one audible breath here only if the action calls for it. Listen for
  repeated breaths when several clips play in sequence.
  In one take the model allowed nearly two seconds of silence before the
  decisive line. The first ten seconds carried 18 spoken words.
- **10–16 s** — Use four or five words while the observer turns toward the
  listener. Give the listener one readable action. Let the last few seconds
  play without speech. Specify what should still be visible at the end.

This is an adaptable example. Substitute the setting, speaker, gesture and
dialogue together so they make sense in the new scene.

> A single unbroken 16-second handheld phone recording,
> landscape. A friend is sitting beside an adult potter after the first
> firing in a shared studio. Only the potter speaks.
>
> Open at arm's length in three-quarter view. Both eyes and lips visible.
> Uneven window light skims one cheek. Dust on her sleeve, shelves of clay
> bowls behind her in focus. Ordinary phone lens, a little hand drift.
>
> 0–10 seconds. She's rubbing clay off her thumb. She spots something on
> the bench. In her own quiet, slightly raspy voice, “Wait. Is that the one
> that cracked?” She leans closer. “You kept it.” A tiny breath. Her hand
> goes still. “I thought we lost it.”
>
> 10–16 seconds. As she whispers “Look at that blue,” the same phone turns
> toward her friend lifting a repaired blue bowl into the sunlight. Hold on
> the glaze catching the light. Clean, close voice, a sleeve brushing the
> bench, complete silence otherwise. No other speech, music, titles or subtitles.

### A tested five-second selfie prompt

For the original five-second, 9:16 text-only test, use the prompt below.
The fixed phone leaves the speaker free to use both hands.

> Single uninterrupted casual front-camera phone clip, as if recorded to send a friend. An adult South Asian woman in a plain faded T-shirt sits on the edge of an unmade bed, a little off center, with a laundry basket partly visible. The phone is propped at dresser height and stays still, with ordinary phone sharpness and subtle auto-exposure, natural skin texture, a few loose hairs, and the background legible. Soft afternoon window light falls unevenly across her face. She holds one plain sock near her chest, clocks it with a quick sideways glance, then makes eye contact with the lens. She says this exact line aloud in relaxed conversational English, starting almost immediately and finishing before the cut: “Wait, these were a pair this morning. How do I always lose one?” Put a tiny natural beat between the two sentences and let the last word land with a quick, embarrassed half-smile. Keep her mouth visible and synced to the spoken syllables. Clean, close voice and one soft cloth rustle. No music, captions, graphics, cuts, beauty filter, studio lighting or ad delivery.

The speaker started around 0.42 s, glanced away during a pause from
2.24–2.75 s and finished speaking around 3.97 s. The last second held
the smile. Two transcripts disagreed about “were a pair.” Listening
resolved it. Preserve the response after the words when trimming.

## Match a speaker across new dialogue

Two eight-second, 9:16 Muse Video 2 takes used the same two lines and the
signed-in Muse Code subscription. The first used two stills. The reviewer
felt the face and voice differed from the recording.
The second added a third still, a speaking clip and a voice sample. It also
matched the original setting and clothing and gave more precise directions
for delivery. The reviewer liked the resemblance and flagged the eyes,
shoulders and arms. Several inputs changed together, so the comparison
cannot tell us which change mattered most.

### Give each reference a job

| Tool argument | Inputs in the second take | How to use them in the prompt |
| --- | --- | --- |
| `reference_image_paths` | Three stills in order | Use `@Image1` for posture, clothes and surroundings. Use `@Image2` and `@Image3` for three-quarter and front views of the face. |
| `reference_video_paths` | 4.3 s of speech, cropped to 720 × 720 at 24 fps | Use `@Video1` for the way the eyes, cheeks and lips move through a phrase and a smile. Keep the mouth visible and crop out interface text. |
| `reference_audio_paths` | 16.8 s of the same speaker, mono 44.1 kHz WAV | Use `@Audio1` for tone, vowels and cadence. Quote the new words separately. |

Check the exported tool call for all three arrays and their order. Place
the delivery cue beside the words it affects. Adapt this example to the
inflection you hear in the sample.

> She glances up from her work. Match the voice and cadence of `@Audio1`
> and the facial movement in `@Video1`. “I thought we were done.” A quick
> pickup, a lift on “thought” and a soft fall on “done.” Her hands stop.
> She smiles before asking, “One more?” Speak only the two quoted lines.

Listen to the source and the new take back to back before adding music.
In this comparison the first delivery sounded lower and flatter. The
second had more pitch movement, especially as the speaker smiled. Check
where the stress lands, how the last vowel trails off and whether breath
and lip movements agree with the sound.

### Refine a take the reviewer likes

1. **Compare the same pose.** Match camera height, head turn and arm
   position before judging proportions. The second take looked down at the
   speaker even though the prompt asked for eye level. Check the actual
   framing against the wider reference.
2. **Keep the performance.** The reviewer approved a third cut made locally
   from take two. Tracked adjustments reduced iris brightness and eyelid
   opening, rounded the shoulders slightly and tapered the upper arms.
   Compare identical frames side by side. Watch a blink, a sideways glance
   and a turn at normal speed for changes in eye color or moving edges.
3. **Verify the edit.** Both cuts kept the same 180 frames of action over
   7.5 seconds at 24 fps. A one-frame caption discrepancy appeared during a
   fade. Aligning the picture and overlay time bases before compositing
   fixed it. The two exports had identical AAC audio. To verify this on
   another edit, set `clip` to each export in turn and compare the hashes.

```sh
ffmpeg -v error -i "$clip" -map 0:a:0 -c:a copy -f hash -hash sha256 -
```

### Carry one approved clip through the remaining scenes

Tested on five more scenes made from one approved ten-second clip. All five were usable on the first try, one job each.

- Get one clip approved first. Then give every other scene the same two references from it: a clean still of the room, and six or seven seconds of the narrator with nothing else in the sound. Add that scene's own app screens.
- Say what each reference is for: the still sets the woman, room and camera position; the voice clip sets only the narrator's voice.
- Describe the voice as close and clean, with silence between phrases. Leave noise out of the prompt altogether, even as something to avoid.
- Four scenes can be made at the same time. Each 10 to 12 second clip used about 8 to 10% of the five-hour window.
- End each scene half a second after its last word. One line ended on the clip's last frame and needed extra picture added.

Look for these before joining:

- **Redrawn app screens.** At full size, compare the first screen of every clip with the screenshot. Muse twice showed a similar screen with different buttons. If the tablet does not move, the real screenshot can be placed back behind the hand without a new take.
- **A changed background.** If something is removed from the room, such as a monitor, the wall behind it is invented again in each clip. Make those scenes from one shared still.
- **A turned head.** The face can change when she turns away from the reference angle. Ask her to keep looking down at the tablet, or end the scene before the turn.

Join scenes from the same viewpoint with quarter-second dissolves. Match loudness between clips, then check the words, the sound between phrases and a frame on each side of every join.

### Make a clip that loops without a visible join

Tested on a silent clip of three coworkers talking, made to repeat for a whole call.

1. Make a ten-second take from a written description. Give each person a turn to talk and something different to do with their hands: open a palm, point with a pen, type a few words. Say “somebody is always talking, and somebody is always moving”, and that they look at each other or the table, not at the camera.
2. Do not fade the end into the start. The people were in different places, so a half-second fade showed them twice.
3. Make a five-second bridge instead. Attach a still from about six seconds in, and the first frame. Write “First frame is exactly @Image1. Last frame is exactly @Image2. They arrive naturally, still moving.”
4. Join the first six seconds to the bridge, with a four-frame blend at each end. Here the change at both joins was no larger than between two ordinary frames.
5. Check movement in every half second, so no part looks frozen.

## Intercut two groups without losing track of the cast

For a fast sequence, move the setup into physical actions. In one 14-second
landscape test, two groups of two and three stayed recognizable across
seven shots. Each lead spoke only two words near the end. The sequence
remained clear on mute. This is evidence from one generation.

### Prompt pattern

1. **State the edit.** “Full-frame landscape shots intercut with simple
   hard cuts. Never split screen.” Say which event unlocks the first line
   of dialogue. Name two or three sounds that can carry the opening.
2. **Give the model a cast list.** “Exactly five adults total, keep their
   faces and clothes the same throughout.” Then give each group a count,
   a lead with a distinctive silhouette and color, and one short cue for
   each supporting person. Anchor each location with its own light, surface
   and background. Keep the same labels in later shots.
3. **Repeat the action in a second location.** “Two matching tight
   close-ups” followed by the first person's sleeve, object and gesture.
   Repeat that sentence for the second person with their sleeve and
   surroundings. Specify the object's state before contact and after
   release. Keep one action per shot.
4. **Assign each line to a visible face.** Specify who is in the foreground,
   who faces the lens, which person speaks and what the silent listener
   does. Repeat the headcount after a reverse angle. Put the voice cue next
   to the quote. Give the second speaker a physical response before replying.

### What to verify

| Test | Result from the 14-second take | Editing decision |
| --- | --- | --- |
| Shot order | Five time ranges produced seven shots, including an extra cut during an entrance. | Treat time ranges as guidance. Find the actual cuts before changing the order. |
| Matched actions | The requested 6–8 s pair of inserts occupied 5.42–8.42 s. Contact occurred near 6.2 and 7.5 s. | Align the object in both frames. Cut on the gesture and keep the sound of contact attached to its source. |
| Speech | The spoken phrases began near 10.2 and 12.4 s. A transcript assigned the first phrase a start time of zero. | Listen to each phrase, check the mouth and confirm the onset against the waveform before captioning. |
| Continuity | Clothing and group counts held. A small accessory appeared only in a reverse angle. | Compare the same person across views, including the back of the head and reflections. |
| Typography | Lettering through glass faced away from the viewer. A small label faced the person using the object. | Check orientation from the audience's viewpoint. Add required names in the edit. |

Choose a different structure when the performance depends on a single
person's hesitation. The continuous take leaves more room for a breath.
The intercut approach makes parallel actions easier to compare.

### Make the match clear in the edit

The reviewer found the previous opening too talkative and the ending
overly sentimental. The revised brief asked for a fast visual demonstration
with a short exchange. These steps describe the edit of one 24 fps take.
They do not require another generation.

1. **Pair similar movements.** The source followed one group through its
   complete entrance before introducing the other. Cut from the first
   group's footsteps to the second group's footsteps, then pair the two
   wider shots. Keep each sound with the action that made it. Use short
   fades at audio edits to prevent clicks.
2. **Match the point of contact.** For two views of a flat surface, mark
   its four corners in the same physical order. Map both sets to the same
   destination quadrilateral with a perspective transform. Check the corners
   over the entire shot. A fixed transform worked on these nearly stationary
   surfaces. Track the corners when the camera moves. Watch for stretched
   fingertips and missing pixels at the frame edges.
3. **Check lettering at delivery size.** A label that looked credible in a
   contact sheet had a malformed letter at full size. Retype essential
   words, match the softness of the footage and mask any hand that passes in
   front. Inspect the approach, contact and release frame by frame.
4. **Separate generated behavior from compositing.** One view stopped at
   an intermediate state. For the final 11 frames of that insert, we placed
   moving footage from the following shot onto the surface. Match the
   perspective, reflections and focus. Describe reconstructed behavior as
   a simulation. Use a real recording when the video must verify behavior.
5. **Inspect reverse angles.** Eyeglasses appeared on a foreground figure
   only when viewed from behind. A small tracked mask against an out-of-focus
   background removed them. Play through the full shot to check for a
   moving seam. With a busy background, try a tighter crop or cut away.

Review the new timeline after any trim. Removing ten frames at 24 fps
moved later speech and its captions about 0.42 seconds earlier. Keep a
copy of the source timings so that editing decisions are distinguishable
from the model's timing.

### Revise a sequence after viewer feedback

**What the reviewer liked.** The first half of the 14-second test felt
convincing, especially the camera rising, panning and widening in one
move. The prompt had asked for low tracking followed by a tilt up. The
perceived zoom was an observation. We did not control the focal length.

**What fell short.** The last exchange described the characters without
moving the scene forward. The audience had little time to see a reaction.
A caption identified the location, but the audience wanted to follow
the actors to a named destination. Repeated background props looked out
of place when the viewpoint changed.

**Directions tested in the follow-up.**

| Keep or change | Prompt direction | Check on the first viewing |
| --- | --- | --- |
| Keep the camera movement | “Start low tracking their feet. Rise and pan with them as the view widens slightly. Settle as they reach the doorway.” | One continuous movement connects the detail to the room. No sudden jump or distracting zoom. |
| Establish the route | Start behind the group outside the destination. Give them a landmark to pass, then a handle to reach. Put the name on the door facing the approaching camera. | The audience can follow the walk and read the name before anyone passes through. |
| Design each view separately | Name the material behind the subject, the opposite wall seen on the reverse angle and the light source. Replace a distracting prop with a specific surface. | Both angles fit the same floor plan. Look for duplicated furnishings and stray writing. |
| Give the reply a purpose | Ask about a concrete next step. Let the answer change when or how the group can act. Reserve the last beat for a glance or gesture. | The viewer can say what changed and see someone register it before the cut. |
| Preserve a specific object | Check the approved reference for dimensions, proportions, material and visible features. Request a bare mounting surface and clearance around it if the part will be added in post. | The object retains its shape and scale when the camera moves. Record which details came from the reference. |

If an existing insert already reads well, keep its source frames and sound.
Spend the new generation on the approach and ending. Check continuity of
wardrobe, lighting and motion on either side of the reused footage.

**What happened in a 16-second take at 24 fps**

- “Use the references for faces and wardrobe only. Replace both
  backgrounds.” Both approaches changed as directed. Furniture from
  one reference returned in a reverse angle. Inspect every angle,
  including the background within any picture in the shot.
- “Follow from behind. From the hallway, let us read the name on the
  glass door at eye level.” The name was readable for about 12 frames
  as someone stepped aside. Leave a clear sight line before the turn.
- Cuts requested at 8, 11.5 and 14.5 seconds landed at 6.75, 10.13 and
  13.29. The last glance held for 65 frames. Find the actual cut and
  the first audible syllable before timing inserts or subtitles.
- “Leave the top edge bare with a strip of clear wall above.” This
  worked in both angles. To attach an object in post, track a corner
  for horizontal motion and fit a line to the brightness change along
  that edge for height and tilt. Check the contact shadow in motion.

### Make a choice visible with the sound off

In a text-only test, two objects stayed distinct across three angles.
Use one bold symbol and a different color on each. Try “Hold both at
chest height facing us. Keep the face clear. After the reply, bring the
chosen one forward. The person beside you takes the other.” Name each
object again in the action. The final movement briefly softened focus,
then the actor held the selection still. Keep that settled frame.

Check the approach as well as the close-up. A mounting surface became
visible through a doorway 22 frames before the main cut. A foreground
mask following the door frame let the added detail appear gradually.

### Let a sound lead the reply

“Raise the object to eye level. Let us see it and hear a light clink
before the first word. Hold it there through the reply.” In a text-only
take the clink and lift landed before speech. The item was small, so
the sound helped identify it. Check on a small display without captions.
Set levels for each voice separately if one sounds farther away.

Inspect both sides of every moving doorway frame by frame. One take
showed the same person still approaching and already inside. The repair
extended the moving panel across the lens with matching motion blur
until the first figure was gone. For a fresh prompt, try “Cut when the
panel covers the lens. Open the next shot inside.” This last instruction
is a proposed test.

### Test a rhythm against visible contact

Try “Strike two different bars half a second apart. One low note, then
a higher one. Start each note at contact. Let the second ring out.”
At 24 fps the two attacks were 11 frames apart. Both fell within one
frame of visible contact. The later finger gesture was less exact.
The model cut to a direct view of the action despite a request to see
it indirectly. This helped readability but changed the shot plan.

Compare the frame of contact with the start of each waveform spike.
Listen through the decay and the next line. In this take the last word
landed so late that shortening the final audio fade from about 260 ms to
110 ms preserved the ending. Choose the fade after listening.

### Separate a readable action from mechanical accuracy

One take asked for an upright object, a hand pressing down, a single
pivot rotating in profile and a flat resting position. The audience
could see the movement from start to finish. An extra pivot appeared
midway even though the color and silhouette looked plausible. Trace
each joint through contact and release. If the mechanism itself is
the claim, use verified footage for that detail.

For lettering on moving glass, inspect the clearest original frames
before changing speed. In this test optical flow doubled the letters
where a reflection moved behind them. Keeping the original frame rate
and tracking a small opaque label onto the pane preserved readability.
Match its width, angle, blur and foreground occlusion as the pane turns.

Across five 16-second takes, the first conversational cut requested
at 8 seconds landed between 6.75 and 8.29 seconds. Treat timestamps
as planning guides. Find the transition in each output before
reusing inserts.

### Extend an approved opening into a working conversation

A viewer liked the staging but heard the short answer as robotic.
The revision kept the successful footage and gave the speakers a
problem they could solve together. In a 16-second source, six alternating
turns fit after a 2.75-second moving detail. All six survived. The last
word finished at the boundary, so leave extra quiet time in future takes.

1. Use an object still for the insert and one frame from the approved
   footage for each group. Bind each reference to its own shot. Try
   “Start on the surface texture. Glide past the highlight. Pull back
   until the whole object and its support are visible.” State what
   belongs directly above and below it. Check those relationships in
   the wide views too.
2. Record the exchange in one generation. Try “One person is setting
   down a page as they answer. Their eyes stop on a detail. The other
   person glances down, fixes it, then looks up for confirmation.
   Quick handoffs, words run together, neither voice projects.” Give a
   speaker something specific to notice in place of a line of praise.
3. Request clean, full-frame views of the people. In the edit, let
   their picture shrink into a corner as the work comes into view.
   Keep one timeline for the editable detail across every angle. Show
   the mistake before the listener names it, change it on the audible
   action, then hold the corrected state through the reply. Verify the
   change is legible on mute and clear of foreground shoulders.
4. Listen to the quiet spaces on headphones. A loop that sounded like
   room tone in isolation repeated a breath under the ending. Replace
   it with a clean section and overlap the fades. Cut directly between
   two text-heavy frames if a dissolve makes the words collide.

The moving detail and voices came from Muse. The change of view, legible
graphics, cursor, confirmation and short tones were added in post. The
30-second edit also reused earlier footage. Keep these contributions
separate when assessing the model.

### Match one swipe across two screens

A viewer wanted to see the work happen on both screens. In one
16-second take, Muse produced a clear single swipe and two usable
teal surfaces. It also tilted up and cropped the far screen despite
the request for a still camera and four visible corners.

The first test used this arrangement.

> A landscape tablet sits below a larger display. Leave a strip of
> wall between them. Both screens have a solid flat teal display for
> later compositing. One index fingertip touches the bottom third of
> the tablet glass, drags up in one deliberate smooth swipe to the
> upper third, lifts off and withdraws. One upward swipe.

1. Check the entire hand path before designing the graphics. Inspect
   the top of the far screen, the near bezel and the knuckles at full
   reach. The edit needed a wider view and an extension above the
   source frame. The viewer found the resulting perspective awkward,
   even though the two pages moved together.
2. Measure the fingertip relative to the moving glass. In this source
   at 24 fps, the drag started around frame 142 and slowed near 164.
   In the edit the page coasted to a stop at 178. Recheck the timing
   on each take. A fixed delay from the cut can make a page move
   before contact.
3. Render the page once per frame. Map that same image to both screen
   planes, then restore the hand over the near copy. Match brightness
   and focus separately. Pause mid-swipe and compare the same line
   against both top edges. Check again as the hand lifts.
4. Show what the other person sees. Let them ask for one specific
   change. Time the visible edit to the key taps, then hold the result
   long enough to read on mute before cutting to the reply.

The gesture, speech and key taps came from Muse. The synchronized
pages and visible revision were made in the edit. For voice continuity
we supplied a short clip of the previous exchange, identified the two
voices in order and asked for “cadence and timbre only.” All four new
lines survived in this test. Listen across the splice to judge the match.

#### Follow-up test with a fixed viewpoint

For a more natural perspective, give the viewer a seat in the room.
Keep the two surfaces in different parts of the frame. This wording
worked in the next take.

> Steady, level over-the-shoulder view. A soft shoulder frames the
> far left edge. The near screen sits on an angled stand at lower left.
> The far screen is at upper right. Both fully in shot, straight
> vertical sides, natural perspective, 45 mm lens. Both surfaces
> solid flat dark teal. One deliberate upward swipe. Still camera,
> no zoom.

Both screens stayed in the same shot for 74 frames at 24 fps. Each
held still enough for a single perspective transform. The finger
entered well before it started dragging. The page moved from frame
121 to 137 in this edit, with most of its travel over eight frames.
Check the matte against a bright page. A dark sleeve close to the
key color caused speckling. Sampling the green and red channels
together and closing small holes in the mask kept the sleeve in front.

- **Depth.** Give each distance a detail. A glass catching light in
  front, a pad beside the hand and blinds across the room gave the
  eye a sense of scale. For a connecting line, specify both endpoints
  and what hides the far end. Inspect the moving close-up at full
  size. One line still ended a few pixels early and needed an edit.
- **Performance.** The viewer preferred the earlier voices and found
  the final acknowledgment artificial. Feed the approved exchange
  back in speaker order. Try “One person asks while looking up from
  their notes. The other answers while still working. Return to the
  first person silently underlining a word.” The new take gave a
  quieter reply and a silent closing action. The speaker looked toward
  a nearby colleague, so specify an exact eyeline if that matters.
- **Sound.** Listen to each speaker's two lines back to back. The
  later lines sounded darker here. Level the phrases separately and
  compare the consonants before adjusting EQ. Preserve an approved
  opening sound independently of interface cues. This edit kept the
  reveal, removed touch tones, brought music in with the walk and
  lowered it under speech. The music and screen content were added
  after generation.

#### Keep the speaker recognizable through a change of angle

The fixed view solved the perspective problem. The reviewer still
thought the hand belonged to someone else. A matching sleeve alone
did little to establish who was acting. When identity matters, start
on the face and show the turn into the action in one continuous shot.

We adapted the [speaker reference workflow](#match-a-speaker-across-new-dialogue)
to two people. The inputs for one 16-second landscape take were four
stills, a 5.4-second speaking video and 5.3 seconds of clean mono audio.
Each pair of stills showed a wider view and a detail of one speaker.
The video and audio put the speakers in the same order. We named each
person's references explicitly and gave each a different delivery cue.

> Two continuous shots. Exactly one cut, at nine seconds. Start at
> seated eye height with both eyes and lips visible. Her eyes lift from
> the page. A quick pickup, a little weight on the key noun, then let
> the last syllable fall. Without cutting, glide past her left cheek
> to just behind her left shoulder. Keep her profile, then the back of
> her head, on the left. Follow her sleeve down to her hand. Settle
> before the swipe. In the second shot, his pencil stops as he reads.
> He glances up just above the lens. Lift the word that changes the
> meaning of the question. Stay on him while he listens.

**What held up.** The face, profile, shoulder and hand remained in one
shot. The source had one cut, at 8.33 seconds. The second speaker looked
up from his notes and addressed the call. Both screens needed moving
corner tracks. Render one page for both and adjust the blur as focus
moves from the near hand to the far wall. In this take the drag began
around frame 144, well after the fingertip appeared.

**What needed work.** The first word came out twice. We trimmed the
first utterance with its matching picture. The object on the far wall
grew too wide and needed a tracked replacement. The near display slipped
partly out of frame as the camera tilted up. Keep the hand and the part
of the page that moves visible through contact. Exact cut times and
faithful object proportions still need checking.

**Edit for continuity.** The reviewer liked the early sound cue but
found the flare and rapid alternation distracting. We reduced the rays
around the moving highlight, kept the sound, let each entrance play
through and showed one tap. Starting the reply over the listener's
reaction saved a separate close-up. The same 32.5-second runtime went
from 14 cuts to eight. The reviewer liked the result overall and
singled out the remaining cut before contact, a fast push toward the
speaker and a close-up that made the display look unusually wide.

### Follow one person from a walk to a precise action

Decide which movement must play without a cut. In one ten-second
landscape test, four stills established the opening detail, doorway,
group and lead. A silent video supplied the approach. The most useful
part of the prompt described where to move as the person sat down.

> It's only two steps to his chair. As he lowers himself, arc around
> his right side. Keep his shoulder in the foreground. Tilt down
> along his forearm to the upright tablet. Keep all four corners and
> a margin of desk in view. Settle before contact. At about eight
> seconds, he taps the center once and withdraws his hand. Hold
> another beat. The glass stays a flat dark teal throughout.

**Check continuity twice.** The approach looked smooth, but stepping
through frame 109 at 24 fps revealed a jump from the doorway to the
chair. The sit, reach, tap and withdrawal stayed together. We hid the
earlier angle change behind a passing door frame in the edit. If the
whole shot must be unbroken in the source, try starting two steps
from the chair and leaving the hallway out of the prompt.

**Keep the device in proportion.** Track the four inner edges of the
bezel and project a single interface onto their intersections. Keep
the finger in front using the color of the blank glass. Use uniform
scaling for the whole picture. At contact the visible screen measured
roughly 1.44 times as wide as tall, down from nearly twice as wide.
Time the pressed state to contact and the confirmation to release.

**Watch the background during a turn.** In the first 45 frames of
one reply, the speaker's head nearly doubled in width. A reframe
reduced that growth to about 45% and kept the dialogue in sync, but
stretching the margins made the wall ripple. The reviewer caught
it during playback. Watch the edge of a window and the pattern on
the wall for a full pass, then check the face. Discard a correction
that distorts the room, even if the subject looks right in stills.

### Direct a sideways move in two rooms

The reviewer wanted a clear view of a speaker starting an action, a
sideways move that reveals the result and a second speaker reacting
in profile. We tested a single 16-second landscape generation with
native sound. The references were two stills per speaker, a short
video of both speakers in sequence and a mono voice sample in the
same order. Both rooms needed distinct backgrounds.

**Prompt the path and the framing together.** This condensed excerpt
captures the camera instructions we tested.

> Exactly one cut at nine seconds. Start two meters to the side of
> the seated speaker at shoulder height. She faces right in profile.
> Keep waist, elbows, hands and tabletop in view. The display is
> nearly edge-on. She glances down and taps twice. Now walk sideways
> in a wide curve around her chair, always two meters away. Fixed
> 35 mm lens. Keep her seated at left and reveal both displays.
> In the next room, begin at the side of the second speaker. During
> his question, glide from profile to a three-quarter rear view.
> Keep his cheek at far left and the large display at right.

| Check | What the source actually did | How to use the finding |
| --- | --- | --- |
| Shot boundary | One cut at frame 218 of 384, about 9.08 seconds. | Check the actual boundary before timing a reply. A previous request for nine seconds cut at 8.33. |
| First speaker | Started wide and held both arms in view. The lateral move began during the line. The head still grew slightly. | Preserve the original motion. Use a visible landmark such as both elbows in frame to judge distance. |
| Finger contact | The glass was already partly visible on approach. A reach and a short flick read more clearly than two distinct taps. | Ask for a lift between contacts if the count matters. Prepare content for the first visible sliver of glass. |
| Second speaker | Started nearly head-on, matching the group still. The useful side angle arrived about two seconds into this shot. | Check the last angle before keeping the whole move. In review, the viewer preferred starting behind one shoulder and staying there. |
| Room identity | Distinct seating areas gave way to very similar pale walls as both cameras turned. | Specify what the camera will discover at the end of each move, including materials, light direction and one fixed object. |

**What the edit supplied.** The reviewer had found the pause after a
button press too long. Starting speech about a third of a second after
the state change let the action finish under the first words. We used
one moving feed across two displays, drew controls on the smaller one
and kept them there when the shared content changed. The backgrounds,
screen graphics and timing adjustments were separate editing work.
The viewer caught a second problem at playback speed. The display
showed the group that had just touched it. The correct destination
was the people at the other end. A continuous feed can still give
the wrong impression about who is looking at whom.

**Check changes in content separately from cuts.** In the 24 fps edit,
the smaller display changed state on frame 303. The voice began around
frame 311. The view changed on frame 332, continuing the same feed.
Scene detection flagged both 303 and 332. Only the second was a cut.
Pause one frame on either side and check the hand, bezel and desk.

**When a room needs a revision**, save the approved performance and
map the shots where the room appears, including small remote views.
Here, one wall needed shelves and dark paneling, the other pale slats.
We tracked the rear wall to the four corners of the fixed display
and kept foreground people and furniture on a separate layer. A
foreground shoulder briefly hid the second speaker during the arc.
The reviewer wanted the view from behind one side of the speaker
from the start. If the point is to read the result, a shoulder at
the edge of the frame can establish the viewer's position immediately.

**Next controlled test.** A front-facing reference may have influenced
the second starting angle. To test this, keep duration, words, sound,
other references and reference order fixed. Replace just the second
speaker's group still with a side view of the same people. Compare
the first frame, the first spoken syllable and the first clear profile.
Record the delay in frames and check that the voice and identity held.
Repeat the comparison before generalizing from one pair of takes.

### Check a tap, the remote view and the next action together

In a 24 fps edit assembled from multiple Muse Video 2 takes, a viewer
flagged the aim and depth of a tap, an unexplained screen change,
moving outlines around people and repeated mouth sounds. These were
different problems. Compare the untouched take with the edit before
deciding what belongs in the next prompt.

**Find contact in the coordinates of the glass.** Track the four
corners, map the fingertip back onto a flat copy of the screen and
mark its position through approach, contact and withdrawal. In this
take the finger pad reached about 49% across and 43% down the screen.
The button was centered 53% down. Its pressed state started on source
frame 196, four frames after the clearest contact, about 167 ms late.
The revision centered the button 45% down, showed pressure at 192
and changed the view as the finger lifted. Verify with the controls
hidden first. The apparent top of a finger moving toward the camera
can move past a button even when the pad is still over it. These
measurements describe one take. Recompute them on the next.

**An accurate target can still look too far away.** The viewer still
found the depth awkward after the timing change. The finger paused
over the target and dipped a second time. During a later masking test
it also looked transparent where it crossed the bezel. We kept the wider view,
steadied the pad relative to the glass during contact and shortened
the extra dip. Check the silhouette on a white screen, over a dark
control and at the bezel. Letters showing through skin or a dark rim
around the fingertip can spoil an otherwise well-timed touch. Play
through the release at normal speed before judging the fix.

**Name the two sides before building the screens.** Write down who
touches the glass, who appears in the main view and who acts next.
Check the opening detail, the small live view and the wide shot
against the same room reference. For a move through a screen, enlarge
just the remote picture's four corners toward the frame edges. Let the
controls travel out of view with the bezel. Sample the full-resolution
remote footage throughout the move. Enlarging the finished tablet
image makes faces soft. Check that the same person keeps moving as
the picture fills the frame. In review, the viewer preferred a direct
cut to the other room. Let the same sentence continue across the cut
so the listener knows whose voice they are hearing.

Two checks caught problems that a single still missed. A side view
of both listeners reached full frame smoothly, but the next angle
made a laptop disappear. A front view of one listener lowering a
sheet of paper and looking up provided a reason to cut to her reply.
Later, an inset pulled five frames from the wrong side of a source
cut. Step through the first and last frames of every inset, including
any handles used for retiming. A full-frame scene detector can miss
a change confined to a small corner.

**Draw a sightline from each mounted camera.** A viewer caught a
side angle inside a call inset even though the correct people and
background were present. When people face a display and the camera
sits under it, remote viewers should see them from the front. A
profile can work in the surrounding scene. Check the live view, the
small inset and the reply against one front-facing reference, even
when the main camera moves. Record enough listening time on either
side of the exact reply. Retiming a different phrase for a small inset
can approximate the rhythm but cannot guarantee lip sync.

**Show the second action before its result.** In the source the hand
reached across reflective glass. The edit originally dissolved into a
new page without a clear press. A large separate button made the
action obvious but the reviewer found it oversized. We moved the
action into the bottom row, matched its neighbors' dimensions and
changed its color briefly on contact. The page appeared four frames
later. Watch muted at normal speed. Can someone name the control,
say who used it and point to the result?

**Check what the finger moves.** In a later review both screens
scrolled together, yet the viewer saw the page moving on its own.
The fingertip traveled mostly sideways while the text rose and
continued moving as the hand withdrew. The viewer also saw the tap
miss its target. Check the press and the drag separately.

1. Hide the graphics and straighten the glass using its four corners.
   Mark the center of the finger pad at contact. Restore the toolbar
   and check the mark against the button through the press and lift.
   Give the finger time to leave the control before touching the page.
2. Pick a word beside the pad when the drag starts. On the straightened
   screen the word should stay beside it through the stroke. Compare
   direction and distance. Scale travel by the height of the visible
   page, excluding the toolbar. Here a 720-pixel image filled 695 pixels
   of the tablet layout, so a 584-pixel scroll moved the finger target
   about 564 pixels (584 × 695 / 720).
3. In this edit we isolated the moving hand and sleeve and adjusted
   their path. One motion curve drove the finger and both copies of
   the page over 13 frame intervals at 24 fps, about 0.54 seconds.
   We held the page still on release. Check the cuff, fingertip and
   bezel at full size, then play the gesture at normal speed on mute.

**Watch for a second press after release.** In the next review the pad
still appeared to hover. In one source sequence the tip moved from
about 678 to 582 and back to 705 on a 900-unit screen. The return
toward the control read as a bounce. The editor moved the tip onto
the control for four frames, used one withdrawal and kept the same
corrected hand in the foreground mask. Restoring the uncorrected
hand over the replacement screen had undone the adjustment.

For the drag we shortened the page travel to 512 pixels over 16 frame
intervals. That put the finger's travel at about 494 units on the
same tablet and left space before the top bar. A short contact shadow
met the pad on the glass. Check the shadow as the finger lifts, then
check the gesture at playback size. This was an edit to an existing
take. A more convincing result in the edit cannot establish whether
the next prompt will produce physical contact.

**Check a revised design in every view.** Use one reference for the
close-up, distant views and final frame. Compare the silhouette,
position of small details and cable exit against it. Scrub through
entrances and camera moves for brief glimpses of the earlier design.
In this edit we projected the supplied artwork into existing footage
and copied the approved audio unchanged.

**Keep the shot when the object changes.** A reviewer preferred the
first close-up. A replacement showed the right design, but the room
looked flatter and the camera backed away too quickly. Compare both
shots at the start, at first sight of the whole object and at rest.
Track the center and size of one fixed detail, the angle of the
top edge and the frame where the background comes into focus. In
this example the detail was still about half its starting width
after eleven frames. The replacement passed that size by frame four.

For the revision we kept the original moving background, reflections
and long cast shadow. We mapped the supplied picture onto its matching
3D model and rendered it along the measured camera path. Check straight
lines behind the object, the contact shadow and small attachments as
the view widens. The reviewer still perceived a straight pullback.
Matching the apparent size of a detail left the change in angle too
small to read.

**Make the rotation visible.** Pick one edge that disappears and a
second edge that becomes visible. Give the still and the motion clip
different jobs. Try “Match the shape in @Image1. Follow the camera
path in @Video1. Start close on the texture. The lens enters from
frame right. Arc back and right past the fixed object. Its left end
disappears as we cross straight in front. Settle with the right side
visible.” Check the change in the outline, the highlights on the
glass and the moving background with the sound off. Keep the object
still relative to its mount.

In the local 66-frame edit, a camera moved from about 41 degrees left
to 33 degrees right. The left side was visible by frame 16, the view
was nearly square at frame 31 and the right side was clear by frame
48. Projecting the original room onto separate planes for the wall
and foreground preserved the lighting. The connecting lead initially
passed in front of the foreground edge. Give that surface priority
when hiding the end of the lead. These observations concern the 3D edit.

**Measure how closely Muse followed the guide.** The recovered take
used a separate five-second camera guide at 24 fps. We tracked the
center of a dark circle in the 1280 × 720 guide and result. Frame
numbers start at zero.

| Frame | Guide center in pixels | Muse center in pixels |
| --- | --- | --- |
| 0 | (1022, 339) | Outside the frame |
| 12 | (879, 338) | (1080, 342) |
| 36 | (589, 338) | (595, 338) |
| 60 | (571, 341) | (571, 341) |
| 84 | (588, 352) | (589, 351) |
| 119 | (649, 368) | (649, 368) |

The prompt asked for the detail to enter from the right, although the
guide already showed it at the start. Muse gave us that entrance, then
followed the guide closely. Both ends of the housing appeared in the
intended order. The generated wall also resembled the guide. Put the
intended surfaces, shadows and exact starting frame in a motion guide.
If a new design arrives after rendering, preserve the approved movement
and replace the geometry in each view, including the final frame.

**Start tracking glass before it shows a picture.** A viewer caught
flicker at the bottom of a pan. A bright reflection hid part of the
screen as it entered, and a color mask darkened patches of the desk
from frame to frame. Track the outside rim separately from the lit
area. Anchor the desk treatment to the paper and table edges, keep
the hand in front and soften the reflection across the glass. Review
the lower strip of every frame starting just before the rim appears.

**Inspect moving edges twice.** A bright line along a jaw was already
in the source. A separate hand defect appeared as the replacement
background crossed a moving sleeve. Compare three consecutive frames
with the new wall disabled, then enabled. If the edge only breaks in
the edit, keep the hand and glass out of the wall mask. Follow the
gesture until its effect is clear on both screens. Then it is safe
to reframe on the result before a problematic head turn.

**Listen to the joined dialogue.** Breaths that sounded natural in
isolation accumulated between turns. Mark the first consonant of
each line and lower the close microphone sound in the gaps. Leave
the gaps silent, or run music underneath. Listen once on headphones
for repeated clicks and once on speakers for clipped word beginnings.

**Keep a short reference for the delivery, too.** A viewer preferred
the voice in two earlier edits. Comparing the source tracks showed
that both edits used the same performance. An expressive acknowledgment
and a change of pitch preceded the task in that take. The later take
went straight into an instruction. The difference was audible before
cleanup. Compare unprocessed dialogue at matched levels, then listen
with music. Preserve the parts already working. Here,
two matching phrases from earlier takes fit around a new line. Check
the first consonant at each join and leave space for the answer.

**Audition both halves of an exchange together.** We tried a longer
voice sample with several reactions per speaker, a speaking clip and
three stills. Muse rate-limited the request before generation, so this
test tells us nothing about reference length. In the local edit, a
bright acknowledgment spliced onto a quiet reply sounded like two
different people. A continuous answer from an earlier performance
kept the change in pitch within one breath. We timed the visible
change to the quieter words. Compare the question, reply and next
action in sequence before adding music or committing to captions.

**Keep the strongest full sentence as a reference.** A reviewer heard
both voices as robotic but singled out one quiet answer. Save that
whole answer with its soft ending. Keep the actual recording at its
place in the edit if exact delivery matters. Label a separate question
and reply as timing references. A speaking video can show gaze and
mouth movement. Mute it if its sound would compete with the voice
reference. Audition each file alone and verify the order in the call.

The key directions in this test were “She speaks in the low, close
voice of @Audio1. Use @Audio2 for the timing of her reply. He glances
back at the page and hesitates briefly before the last part of his
question. Use the spacing and pitch changes of @Audio3 for rhythm
only. Give each actor their own voice. Speak only the quoted lines.”
Compare the new answer to the saved sentence at equal volume. Listen
for a natural change of emphasis across the turn and for a change of
speaker at any splice.

**Test the whole exchange against the image cut.** The recovered
18-second take used four stills, the five-second motion guide, a muted
5.42-second speaking example and three separate audio clips of 4.10,
6.42 and 7.89 seconds. We asked for a five-second opening and six
lines in the remaining time. All six came back with the intended
speakers and words. We heard a softer reply and a hesitation in the
second question. The pause fell after the opening two words, earlier
than requested. This take changed several inputs at once, so it
cannot isolate which reference influenced the performances.

The picture cut at frame 120, exactly five seconds in. The first
consonant arrived around 4.45 seconds. Listen across the boundary
before trimming audio, or the first word can disappear. The first
question also had a half-second gap before a rushed ending. We edited
the opening word and the rest of the question separately, shortened
the gap and slowed the rest to about 89% of recorded speed. We kept
the original favorite sentence at its existing position. Compare the
full exchange with and without the score, including the final short
reply, then check lips and captions against the final mix.

These changes were made in post with existing footage. The following
are separate prompt tests for future generations. Try one change at a
time with the same references, words and duration.

| Variable | Wording to try | Pass condition |
| --- | --- | --- |
| Touch | “Her index finger approaches the lower center of the glass, rests against it for a beat, then lifts clear. The wrist stays in view.” | A viewer can pick one contact frame before any graphics are added. |
| Swipe after a tap | “Lift your finger clear after the press. Touch the page just above the controls and slide straight toward the top edge. Lift before reaching the rim. Keep the wrist and both screens in view.” | With the graphics hidden, a viewer can identify two separate contacts and trace an upward stroke on the glass. |
| Remote camera | “Fixed camera just below the center of the display, facing both people across the table. Both look just above the lens. Listen for two beats, say the quoted reply once, then return to the paper.” | Both faces remain visible from the same position before, during and after the reply. |
| Delivery | “She recognizes what he means. A short, bright acknowledgment while looking at him, then an easier, quieter phrase as she looks down.” | Compare the first response with the reference. Does the pitch change coincide with the glance, and is the acknowledgment spoken only once? |
| Starting angle | “First frame already behind his right shoulder. His ear and shoulder stay at the far left. Hold that angle as he speaks. The entire display stays in view.” | The first syllable and the last share the same view. Nobody passes between the camera and the display. |
| Vocal detail | “Room-distance conversation. One small inhale before the first answer. Quiet pauses after that. Let the listeners react with their eyes.” | Play the whole exchange. The pauses sound varied and each first consonant is intact. |

### Check the speaker and the result through the last cut

A reviewer heard a mechanical final line and spotted a still jaw in
an over-the-shoulder shot. Listen to the last answer together with
the preceding question. Then mute the clip and try to tell who spoke.
Check the silhouette under the ear, the mouths in small call windows
and the first visible reaction after the reply.

In this revision a local speech model used short, transcribed samples
from the existing fictional cast. We tested a bare closing sentence
and several versions with a brief acknowledgment. The selected reading
rose on the acknowledgment and settled on the action. We kept a
preferred phrase from a previous recording by joining it after a
separately recorded first word. Compare both sides of the splice for
changes in room sound, intensity and pitch. Keep the full sentence
if the join draws attention.

For the close we found a shot of the same performer already saying
the key words. We aligned the first open vowel, the pause, the final
stressed word and the turn away. We estimated movement in the rear
view and small inset from the voice track. These are approximate
edits. A fresh native performance is a useful comparison when the
face fills the frame.

**Count frames after the last change.** The first export showed the
completed text for just one frame. We moved the typing and its sound
earlier to leave at least 25 frames at 24 fps for reading. For the first
camera move we tracked the display corners and held the final
composition for about 1.7 seconds. Check both at normal speed without
pausing. Ask a new viewer to repeat what changed.

Run each of these prompt tests separately on a future generation.

| Variable | Wording to try | What to check |
| --- | --- | --- |
| Visible speech | “From behind his left shoulder, keep the line of his cheek and jaw visible. He asks the question while looking at the display. His jaw settles as the other person answers.” | The jaw moves through the stressed vowels and rests while the other person speaks. |
| End of the move | “Follow the hand to the display in one smooth move. Come to rest as the page stops. Keep the four corners still through the reply and for one beat afterward.” | Review the screen edges against a fixed guide. Can the viewer read the result before the next cut? |

### Replace only the movement that failed

Start with the viewer's saved file. Check its duration and match it to
the edit you plan to reuse. Mark where the old shot starts and ends,
then look inside it for a change of angle, an object passing close to
the lens or a hidden transition. Save a still on each side of the
*unwanted movement*. Those two stills may be much closer together
than the editorial cuts.

In a 36-second source we needed two replacements. The first was the
middle of a follow shot. The second was the participant video inside
a display. We generated four and seven seconds respectively, each as
one new shot in Playground. The usage page later reported 11 seconds
and $0.88. There was no video input in either request. Check the
current rate and the usage page for each project.

**Follow shot with two stills.** We selected frames 202 and 288 at
24 fps. The first established which side of a doorway the camera was
on. The second established the final view over the person's shoulder.
The useful directions were “First frame is exactly @Image1. Last
frame is exactly @Image2.” We described what should stay on each edge,
then gave the camera operator a physical cue. “As he sits, descend
WITH his shoulder and tilt gently down.” We requested a half-second
hold before the next gesture.

The two endpoints matched closely and the camera stayed behind the
subject. Despite the explicit request for continuous movement, frame
36 jumped to a much closer view. The final 17 frames were nearly
static. Keep checking the middle even when both ends look right.
For the next generation, test a third reference at the instant the
person starts to sit. Keep the first two images, length and words
fixed except for the instruction assigning the new reference.

In post, we matched the outline of the subject's back at several
heights and continued the downward camera move over the gap. We
rejoined the moving end of the take before the hold. At 256 × 144,
the largest mean absolute difference between adjacent grayscale
frames around the jump fell from about 67 to 18 on a 0–255 scale.
That only measures abrupt change. Inspect the background, sleeves and
screen edges for stretching before calling the repair convincing.

**Call window with one still and timed audio.** A viewer spotted a
person holding a sheet of paper during an audible typing sequence.
The new reference showed the same faces and room with the paper
cropped out. We asked for a wider frame, empty hands and just one
touchscreen on the table. We specified who listens, the word on
which the speaker looks down, when her wrists settle and when she
looks back up. The listener followed her gaze a beat later. All
these inputs changed together, so this test cannot isolate the
effect of cropping the reference.

We placed the selected reply in a seven-second audio file with quiet
time on both sides. The generated recording matched the reference
closely enough to measure about 5.5 frames of delay by cross-correlation.
We kept the original mix and advanced the picture through the reply.
We then timed the finger contacts separately. Eleven visible taps
drove eleven characters and eleven quiet glass sounds. Enlarging
the inset made the hand action readable. Check both the isolated
take and the final composite at the intended viewing size.

### Repair a camera move and a performance separately

**Follow-up on the walk.** The reviewer saw a distorted zoom as the
subject sat down. The lower frame difference in the previous test hid a
problem. The background and the subject changed scale at different rates.
We removed the interpolated passage and kept the native cut between frames
35 and 36 of the four-second take. The camera stays behind the subject and
follows the descent in the second angle. Compare a straight cut with the
repair at normal speed before trying to hide a change of viewpoint.

**A smoother reveal.** We gave Muse three views of the same object in its
actual setting. They showed the opening detail, the intermediate angle and
the wider composition. We requested one four-second take.

> One continuous practical product shot on a motorized curved slider.
> First frame exactly @Image1, passing through @Image2 at 1.4 seconds
> without stopping, last frame exactly @Image3. Move backwards in one
> shallow horizontal arc, from left of center past straight on to the
> right. Slow gradually to rest in the last half second. The object is
> fixed in place. Constant exposure, soft motion blur, no focus hunting.

The camera kept moving through the middle angle. We retained the first
74 frames at 24 fps and trimmed eight nearly still frames elsewhere.
During the half-second the viewer had flagged, the center of a dark
circular detail moved from x = 701 to 634 pixels in the 1280-wide
image. It travelled in the same direction throughout. Check a second
point on the outer edge as well. A smooth center can coexist with a
changing silhouette or crawling texture.

**A new line in a familiar voice.** The reviewer preferred one short,
casual reply to the other lines by the same speaker. Keep that recording
in the edit. Use it again as an audio reference for a new shot. Attach
one tightly cropped image for the cast and another for the view at the
end of the action. In a nine-second test we used this direction, adapted
here for another conversation.

> @Image1 is casting and wardrobe. @Image2 is the view we arrive at
> after the action. Use @Audio1 for the speaker's voice identity, quiet
> conversational register and vocal texture only. Say only the new words
> below. A friend has just asked about the plan. She's already found the
> answer. A little smile in the short “yeah”, then run the next few words
> together while she works. Soft trailing consonants. At 0.3 seconds,
> “Yeah, let me check.” Eyes down. Forearm supported. One small press
> with the pad of the index finger, contact, then relax and release once.
> Hold the camera steady through the press. At 2.5 seconds arc past her
> shoulder at a fixed distance. At 3.3 seconds, “Here's the list.”
> Then, as she checks a detail, “We're still missing two names.”
> Light stress on “two”. Finish by 7.4 seconds. Silence between phrases.

The new take kept the soft opening and varied the inflection across
the next two phrases. That was the editor's assessment. Reviewers
had only endorsed the reference reply at the time of this test.
We kept the new native speech, adjusted gain and trimmed room tone
between phrases. Listen again without picture for repeated cadence,
an audible breath at a splice or a reference line repeated by mistake.

**Check the transition inside the take.** Despite the continuous-shot
direction, Muse dissolved between the face and the hand. Frames 56–67
contained a double image. Cutting directly from 55 to 68 retained the
start of the reach, the press near frame 73 and the response on frame
78. Check the hand and the screen separately. We restored the incoming
picture under the real fingertip before the change of state.

The second reference appeared near frame 132 of 216. Search the whole
take for a reference match. We lined up the hand, screen corners and
background with the saved shot, then cut from frame 131 to the matching
frame of the original. This preserved the earlier synchronized gesture
and also brought back its hand and camera defects. See the follow-up below.
Frame numbers here start at zero and apply to this take only.

**Check the composite and mix.** The reviewer also noticed a wall edge
covering the foreground subject. Restore the original soft shoulder edge
above the replacement background and keep captions on top. Check the
beginning, middle and end of the move. For the earlier typing sequence
the viewer found the taps too hard. We kept the contact times, softened
the high frequencies and reduced the peak in the typing passage by about
12 dB. Compare against the voice and score at the same playback volume.

### Follow a gesture without speeding up or freezing

The reviewer saw distortions around a finger and the left edge of a
tablet. The camera seemed to rush in and then stop completely. The
other shots felt natural. Comparing the source with the edit revealed
three changes in the problem area. We had moved the hand separately,
enlarged the picture over a short interval and repeated the last frame.
Matching a single frame had concealed the change in camera speed.

Start the replacement **before the reach**, while the hand rests and
the camera is already moving. Select a second still a little beyond
the point where you intend to cut. Borrow the physical directions
from a successful walking shot. Specify the operator's height, the
direction of travel and what passes through the frame. Keep one
native take through the contact, release and withdrawal.

| Trial | What we asked for | What we saw |
| --- | --- | --- |
| Five seconds | A lateral step and one upward swipe between two reference images | The camera continued moving, but an extra paragraph appeared between sections. |
| Five seconds, same stills and camera wording | A shorter drag and the exact order of adjacent sections | The extra paragraph disappeared. The finger rose above the bezel and the picture went nearly still by frame 97. |
| Six seconds, a farther endpoint | A low wrist, a drag to the middle of the page and a camera still moving at the cut | We kept the first 108 of 144 frames. The finger stayed inside the display during the stroke. The camera kept drifting while the result was readable. |

This is the wording to try first, adapted for a different document.
Duration, endpoint and gesture all changed in the last test. Their
individual effects are still uncertain.

> Start exactly on @Image1. A single six-second documentary tracking
> shot. Already moving when we enter, at seated height. Take small
> steady steps sideways to the right around the chair, fixed 40 mm
> lens. The near shoulder moves left faster than the shelves. Reach
> @Image2 only in the last half second, still moving at the cut.
> The speaker looks down. Wrist low, other fingers loosely curled.
> Rest the index pad on the lower half of the page. Drag it to the
> middle of the glass with light pressure for half a second. Draw
> the hand back down beside the stand. Both displays scroll together
> with that swipe. The only things below “1. Summary” are a fine rule,
> white space, then “2. Schedule” and one bullet, “Wednesday”.
> The words stay still while the operator keeps walking gently.

Check contact against the bezel at full size. Compare the first moving
line on both screens and read every intermediate line. In the selected
take the main headings stayed legible, with some softness in the smaller
type. Preserve the native hand edges when the gesture works.

Check the last half second separately. At 1280 × 720 and 24 fps we
tracked high-contrast features above the captions, excluding bright
page interiors. The largest median horizontal shift between frames
fell from about 18 pixels to 8. The final 12 frames went from zero
median movement to about 5 pixels per frame. These figures describe
this shot. Use playback to judge the pace.

### Give the listener a separate take

The reviewer spotted a participant speaking silently on a small screen.
The first part of a later reply had been reused under someone else's
question. Check the listener's mouth with sound off, then verify that
the visible speaker matches the audible voice. Muting a clip leaves
the lip movement intact.

Use a front-facing still of both listeners and request a short reaction.

> Locked room camera. Both people listen to the colleague on the monitor
> just above the lens. Both pairs of lips stay gently closed throughout.
> Her eyes settle on the monitor. She blinks once, head almost still.
> The man keeps his eyes on the same colleague. Hands at rest. Room air
> only. One uninterrupted view.

Muse supplied more than one blink in four seconds. Frames 22–53 gave
32 continuous frames with one blink and closed mouths. Use just that
interval under the other person's speech. In the same shot the reviewer
noticed a dark patch following the fingertip across a lit screen. It came
from the edit. Removing the added shadow and reflection left the button's
pressed state and the incoming picture to signal contact.

## Review before editing

Watch the full take muted, then listen with picture. Check the beginning,
the key action, the first frame after any cut and the ending. A transcript
helps find the words. It cannot establish whether the voice fits the face.

| Problem | What to inspect | One change to test |
| --- | --- | --- |
| Face looks waxy | Pause on a head turn. Look at the eyes, cheek shadow and hairline. | Replace general praise for realism with one uneven light source and visible background detail. |
| Voice sounds detached | Watch a breath, a lip closure and a change of expression. | Put the voice description and physical cue immediately before the quoted phrase. |
| Delivery feels staged | Look for people waiting to speak or reacting in unison. | Give one speaker a task and one listener a silent response. |
| Ending feels empty | Ask what changed for a particular person. | Replace the final explanation with an action that shows the consequence. |
| An object changes too early | Compare the frame before contact with the first frame after release. | Describe the starting state, contact and resulting state separately. |
| Important detail blurs in a pan | Check how long it is legible at normal speed. | Hold on it before moving or add a separate insert in the edit. |
| Last phrase sounds like a question | Listen to the final stressed syllable. | Try one complete declarative sentence in place of two fragments. |

### Local checks

These examples use FFmpeg, FFprobe and an optional local Whisper CLI.
Set the input path and speech model path for your machine. A 4 × 8 sheet
at two frames per second covers 16 seconds. Add rows for longer takes.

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

The scene filter reports candidate cut times. A fast camera move can
trigger it and a match cut can escape it. Check the frames just before
and after each candidate.

### Finish and verify

- Set caption boundaries from the recorded voice and waveform. In one test,
  transcription began at zero while speech began at 2.2 s. Place exact
  typography in the edit and check it against faces and hands.
- Measure each source. The well-received take measured −25.5 LUFS integrated
  and −12.1 dBFS true peak. The edit raised both channels 8 dB and faded
  the last 0.24 s of sound. Another source peaked at −0.9 dBFS and the
  same gain would have clipped. Listen again and remeasure the export.
- Verify duration, both streams, clean decode and the last frame. Show one
  take at a time. Record the reviewer's feedback separately from your
  observations before deciding whether to spend another generation.

## Keep a useful experiment log

Keep project-specific prompts and files with their project. In this guide,
retain only reusable observations. For each comparison, record the model,
access route, input types, duration, ratio, take count, usage change and
one variable under test. Note the observed timing, what changed in the
edit, what the reviewer said and a visible pass condition for the next
take. Repeat a result before treating it as a dependable control.
