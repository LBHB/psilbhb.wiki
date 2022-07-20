# Overview

Free-moving, 2-alternative forced choice task where sounds are presented from 1 or 2 speakers and correct responses switch between two lick spounts.

## Hardware, low level control

* Two speakers. Continuous background stream feeds independent but synchronized sound waveforms to each speaker. The onset time of each background sound is logged with a timestamp. Queue can be updated with some minimum lag (~0.5 sec?)
  * Foreground/target sounds can be inserted in the audio queue as needed
* Two lick spouts. Inputs track beam breaks for each speaker, independent control of solenoids for reward delivery.

# Natural sound stream task

Tone detection in a continuous background of natural stimuli. Tone location can switch. Correct response is to the spout positioned in front of the speaker that produced the tone.

Targets chosen randomly among one or more tones that can vary in these parameters. This is all inherited from the current single-speaker task
* Tone frequency
* SNR (relative to background)
* Duration (typically fixed within an experiment)

Target position. Different possibilities.
* Randomly vary between locations
* Switch between locations in blocks. Eg, 30 trials left then 20 trials right.
* Bias to a location and then switch. Eg, 30 trials with 90% left/10% right, then 30 trials with 10% left/90% right. This is more complicated by would subsume the the previous two. Free parameters:
   * block length (30)
   * fraction in primary location (90%)
   * start primary location (left or right)

Background streams
* drawn from large pool of 20-sec natural sound sequences, each presented once (estimation data) interleaved with a small set of 20-sec sequences that should be presented many times (validation data)
* Feed background waveforms into queue. Logic: Choose whether presenting estimation or validation sounds. Then choose one from that category for both streams. Sometimes just present a single sound (silence in the other location). 
* Range of sound sequences.
   * Same 6 validation sounds every day. 
   * Pick a set of N estimation sounds. Ideally, work through them in order, so that when an experiment ends, you can pick up with the next sound in the sequence the following day. Unclear how to make this work while playing different sounds from each location.  Maybe define separate ranges for the two locations?
