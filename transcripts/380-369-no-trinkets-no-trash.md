---
episode: 380
title: 369: No Trinkets, No Trash
date: 2026-12-13
guests: none
duration: 1:17:16
---

[00:00] SPEAKER: - Brad, I think I'm FFmpeg pilled now.
[00:02] SPEAKER: - Oh, you don't say.
[00:04] SPEAKER: - So.
[00:05] SPEAKER: - Go on.
[00:06] SPEAKER: - I wrote a script the other day to pull,
[00:10] SPEAKER: well, okay, so on Linux,
[00:12] SPEAKER: the patent encumbered video codecs
[00:18] SPEAKER: are a problem when you're editing in Resolve, right?
[00:20] SPEAKER: Like if you wanna do H.264, H.265 video in Resolve,
[00:23] SPEAKER: you have to convert it to something else first
[00:25] SPEAKER: that's not encumbered
[00:26] SPEAKER: 'cause they don't ship with those codecs.
[00:27] SPEAKER: - Even H.264?
[00:29] SPEAKER: - Even H.264, you still pay for H.264, yeah.
[00:32] SPEAKER: - Wow, that's the free version of Resolve,
[00:34] SPEAKER: that's DaVinci Resolve, we should be clear.
[00:36] SPEAKER: - Yeah, so if I was using the $300 version of Resolve,
[00:39] SPEAKER: I'd be fine,
[00:40] SPEAKER: which I should probably just pony up and pay for.
[00:42] SPEAKER: But on the free version,
[00:43] SPEAKER: which they don't wanna have to pay for every free user of,
[00:46] SPEAKER: they don't include those codecs.
[00:48] SPEAKER: And they typically expect your distro to just handle it,
[00:51] SPEAKER: but my distro does not.
[00:53] SPEAKER: And so the solution, I mean, there's a couple of solutions.
[00:57] SPEAKER: There's an FFmpeg plugin that'll kind of do this for you,
[01:00] SPEAKER: but I tried it and it was a little jankier than I'd like.
[01:04] SPEAKER: Mainly in that it held you back from updates occasionally,
[01:06] SPEAKER: like you have to wait until it's updated
[01:08] SPEAKER: before you can update your DaVinci,
[01:10] SPEAKER: which is, since I'm updating from repos, it's a pain.
[01:14] SPEAKER: But the other solution I saw was somebody on Reddit
[01:16] SPEAKER: was like, "Yo, just write a FFmpeg script
[01:18] SPEAKER: "that converts your stuff to AV1 right out the gate."
[01:21] SPEAKER: And I was like, "Oh, yeah, I know how to do that."
[01:23] SPEAKER: So I did that, and now I just run an FFmpeg script
[01:26] SPEAKER: when I need footage off my action camera
[01:29] SPEAKER: and I'm good to go, it's amazing.
[01:30] SPEAKER: It takes like 10 minutes and it uses the GPU and everything.
[01:34] SPEAKER: It's really nice.
[01:35] SPEAKER: - The magic of automation.
[01:36] SPEAKER: I thought, hmm, I thought x264
[01:39] SPEAKER: was a free implementation of h.264.
[01:42] SPEAKER: I mean, that's in FFmpeg, that's what they use for that.
[01:44] SPEAKER: I don't know what the, whoever thought putting patents
[01:47] SPEAKER: on video codecs was a bad person.
[01:50] SPEAKER: - Look, it's free.
[01:52] SPEAKER: - Granted, they did a lot of work to develop those codecs.
[01:54] SPEAKER: I will grant that, but.
[01:56] SPEAKER: - Yeah, and the x264 one is free,
[01:58] SPEAKER: but I think they still, because of the relationships
[02:00] SPEAKER: they have with the owners of that codec,
[02:04] SPEAKER: probably would still have to pay if they include it,
[02:05] SPEAKER: would be my guess.
[02:06] SPEAKER: - I guess the spec is what's patented.
[02:08] SPEAKER: It's not any specific implementation of the spec.
[02:10] SPEAKER: It's like the very definition of the codec itself
[02:13] SPEAKER: is the thing you're paying for.
[02:14] SPEAKER: - Look, this is probably a place where contracts
[02:16] SPEAKER: and patents are colliding in a way that is bad for users.
[02:19] SPEAKER: - Oh yeah, oh yeah.
[02:20] SPEAKER: We don't need to get into it, really.
[02:22] SPEAKER: This could be a whole episode,
[02:23] SPEAKER: but we would definitely need like a legal expert on it.
[02:25] SPEAKER: But like, you know, I use ZFS in Linux.
[02:29] SPEAKER: - It's fraught.
[02:30] SPEAKER: - ZFS came out of Sun a million years ago,
[02:33] SPEAKER: but Oracle owns Sun now.
[02:34] SPEAKER: And I think if there's anybody that Linus Torvalds
[02:37] SPEAKER: maybe hates more than Nvidia, it's Oracle.
[02:40] SPEAKER: - Larry Ellison, yeah.
[02:41] SPEAKER: - And my understanding is the weird license
[02:44] SPEAKER: that is on ZFS is shaped around the fact
[02:47] SPEAKER: that Oracle still owns some patents
[02:49] SPEAKER: to the innards of ZFS is not just a copyright thing.
[02:53] SPEAKER: It's literal patent stuff.
[02:54] SPEAKER: - Wait, does that mean that Batman can use ZFS,
[02:57] SPEAKER: but you can't?
[02:57] SPEAKER: - Maybe, I don't know.
[02:59] SPEAKER: How does he factor into this?
[03:01] SPEAKER: - Well, 'cause Larry Ellison's kid owns Skydance,
[03:03] SPEAKER: which owns Paramount and Warner Brothers
[03:05] SPEAKER: and all that stuff now.
[03:06] SPEAKER: - Fuck, I hate everything about the modern world.
[03:10] SPEAKER: But anyway, the point is from what I've read,
[03:14] SPEAKER: because the core of ZFS is patented,
[03:15] SPEAKER: even the people who are making the open source version now
[03:18] SPEAKER: can't touch those parts.
[03:19] SPEAKER: - Oh my God.
[03:20] SPEAKER: - So they have to write a lot of like shim code
[03:22] SPEAKER: around the parts they can't change
[03:24] SPEAKER: because the license confers on you a patent grant
[03:27] SPEAKER: to use the software, but not to modify or change
[03:30] SPEAKER: or re-implement the concepts of the software,
[03:33] SPEAKER: even in the clean room setting.
[03:35] SPEAKER: - I'm gonna go and tell you, Butter FS, pretty good.
[03:37] SPEAKER: I realize it doesn't do a lot of the things that ZFS does.
[03:40] SPEAKER: - I don't know, man.
[03:41] SPEAKER: - It's good enough.
[03:42] SPEAKER: - But so we're in a weird situation now
[03:44] SPEAKER: where that file system came out just about 20 years ago
[03:47] SPEAKER: and isn't 20 years about where a lot of patents?
[03:49] SPEAKER: - 25 is patents.
[03:50] SPEAKER: - 25, yeah, so I don't know.
[03:52] SPEAKER: Anyway, software should just be free for everybody maybe.
[03:57] SPEAKER: I don't know, that's a hard problem to solve.
[03:59] SPEAKER: - Well, that thus concludes Brad's hippie software hour.
[04:02] SPEAKER: Now let's start a show.
[04:04] SPEAKER: (upbeat music)
[04:22] SPEAKER: (upbeat music continues)
[04:32] SPEAKER: - Welcome to "Brad and Will Made a Tech Pod."
[04:34] SPEAKER: I'm Will.
[04:35] SPEAKER: - I'm Brad.
[04:36] SPEAKER: - Just to be clear, I think that that kind of software
[04:37] SPEAKER: should be free as well, but that's a different situation,
[04:40] SPEAKER: or at least in a reasonable period of time.
[04:42] SPEAKER: Like I think a reasonable period of time
[04:44] SPEAKER: is the gate for that in my mind.
[04:47] SPEAKER: - Yeah, it's been a year seems like a good round number
[04:49] SPEAKER: to me.
[04:50] SPEAKER: I mean, look, 20 years ago we were barely using Windows 95.
[04:54] SPEAKER: - Wait, hang on.
[04:55] SPEAKER: Is this that thing where a long time ago
[04:58] SPEAKER: is always perpetually 20 years ago to most people?
[05:01] SPEAKER: Windows 95 came out 31 years ago.
[05:05] SPEAKER: - Oh, right.
[05:06] SPEAKER: Yeah, that would be Windows 2005.
[05:08] SPEAKER: I think that doesn't exist.
[05:09] SPEAKER: - But you see that all the time.
[05:10] SPEAKER: Like that's a common meme on Twitter of somebody saying like,
[05:13] SPEAKER: "What do you mean?
[05:14] SPEAKER: "The '80s was 20 years ago, right?"
[05:15] SPEAKER: - Look, man, somebody posted that Echo
[05:17] SPEAKER: came out 25 years ago or some 30 years ago
[05:21] SPEAKER: or something the other day.
[05:22] SPEAKER: - Echo for the PlayStation?
[05:23] SPEAKER: - For the PlayStation.
[05:24] SPEAKER: - No, that's also way older than that.
[05:26] SPEAKER: - It came out in '96.
[05:28] SPEAKER: - I'm sorry, actually 2001.
[05:31] SPEAKER: Well, that's 25 years ago.
[05:32] SPEAKER: - 25 years, yeah.
[05:33] SPEAKER: So, and I was like, "That's not possible."
[05:35] SPEAKER: That came out in 2001.
[05:36] SPEAKER: And then I was like, "Oh, right.
[05:37] SPEAKER: "Oh, here we are."
[05:38] SPEAKER: - By the way, that was, yes.
[05:40] SPEAKER: - Yeah, mm-hmm.
[05:42] SPEAKER: Speaking of things that came out 25 years ago,
[05:44] SPEAKER: we're celebrating the holidays here,
[05:46] SPEAKER: and we thought we'd do something new.
[05:47] SPEAKER: We've threatened to do this in the past.
[05:49] SPEAKER: - Yeah.
[05:51] SPEAKER: - But, so coming, I don't know if you guys did this
[05:54] SPEAKER: at GameSpot, but coming from magazines,
[05:56] SPEAKER: I have kind of a, I have a mixed relationship
[06:00] SPEAKER: with the gift guide, the holiday gift guide.
[06:03] SPEAKER: - Yeah, I know that was common magazine fodder.
[06:05] SPEAKER: I think we maybe did some gift guide stuff,
[06:08] SPEAKER: but there was always like a real derisive sneer
[06:12] SPEAKER: at the dads and grads kind of thing around the office
[06:15] SPEAKER: of like, you know, the standard like marketing-driven
[06:18] SPEAKER: gift guide, like there's probably some--
[06:19] SPEAKER: - You mean the summer festival?
[06:21] SPEAKER: - Yes, there was probably some like marketing
[06:24] SPEAKER: or ad spend against it.
[06:25] SPEAKER: The editorial then had to go put a thing together.
[06:28] SPEAKER: - The number of times I said no to the ad team
[06:30] SPEAKER: for a dads and grads guide in the magazine
[06:32] SPEAKER: was every single time that it came up.
[06:34] SPEAKER: I also, like, so gift guides are fun,
[06:38] SPEAKER: but they're not, the kind of gift guides
[06:41] SPEAKER: that most magazines did weren't particularly
[06:42] SPEAKER: in service of the reader.
[06:43] SPEAKER: It was often just, hey, let's call in a bunch of shit
[06:46] SPEAKER: that we think is interesting and then we'll fuck around
[06:49] SPEAKER: with it for a little bit and then we'll send it back
[06:51] SPEAKER: or dispose of it however things get disposed of
[06:54] SPEAKER: in whatever publication you work at.
[06:56] SPEAKER: - Yeah.
[06:57] SPEAKER: - And they weren't particularly, they never met
[06:58] SPEAKER: the standard of reader service that I liked, right?
[07:01] SPEAKER: - In terms of like testing rigor?
[07:03] SPEAKER: - Well, not even that, in terms of like,
[07:05] SPEAKER: hey, you know, do you really think,
[07:08] SPEAKER: do you think that if somebody gets as a gift
[07:10] SPEAKER: one of those cannons that shoots the bubble of air
[07:12] SPEAKER: across the room, is that gonna be a thing
[07:15] SPEAKER: that they're gonna enjoy for more than about 45 seconds?
[07:18] SPEAKER: - Sure, yeah.
[07:20] SPEAKER: - And like, I will say I definitely enjoyed
[07:22] SPEAKER: having that floating around the office for several years
[07:24] SPEAKER: 'cause I could sit and pop Nathan Edwards
[07:26] SPEAKER: in the back of the head with it.
[07:27] SPEAKER: It made him jump and kind of make a little scream
[07:28] SPEAKER: every single time, which was funny, right?
[07:32] SPEAKER: But are you gonna put that in a normal,
[07:34] SPEAKER: in a normal kind of human house
[07:36] SPEAKER: and it's gonna be a good experience
[07:37] SPEAKER: for the people who have it?
[07:38] SPEAKER: No, absolutely not, no.
[07:40] SPEAKER: - Like that's gonna be, that's gonna be forgotten
[07:41] SPEAKER: by the time they get together
[07:43] SPEAKER: at which the gift was given is over.
[07:46] SPEAKER: - Or at least it's not gonna come out
[07:48] SPEAKER: the next time people come over
[07:50] SPEAKER: and you're not gonna like fire it across the room
[07:52] SPEAKER: at somebody to surprise them
[07:53] SPEAKER: when they're not expecting it, right?
[07:55] SPEAKER: It's like, it's a novelty.
[07:56] SPEAKER: So like, my rule was always no novelties
[07:59] SPEAKER: and no like trinkets and trash, right?
[08:02] SPEAKER: It had to be stuff that was actually usable.
[08:03] SPEAKER: It had to be stuff that was somewhat related
[08:06] SPEAKER: to the topic of the magazine, which was computer stuff.
[08:09] SPEAKER: - No trinkets, no trash, that's a maximum for life.
[08:14] SPEAKER: - Yeah, so look, I was living my minimalist life
[08:17] SPEAKER: even then, clearly.
[08:20] SPEAKER: But we were talking about doing a gift guide this year,
[08:23] SPEAKER: something kind of, yeah.
[08:26] SPEAKER: - You've written here in the doc a reverse gift guide
[08:29] SPEAKER: or reverse buying guide.
[08:30] SPEAKER: - Yes, so, 'cause the problem with the gift guide
[08:33] SPEAKER: in a computer magazine for people who read that magazine
[08:36] SPEAKER: is that they're not the ones
[08:37] SPEAKER: that are buying gifts for themselves.
[08:38] SPEAKER: So what you need to do is make something
[08:40] SPEAKER: that you can hand off to your loved ones
[08:42] SPEAKER: who may not know what kind of stuff you're really into,
[08:44] SPEAKER: as well as like, say Brad and I would, right?
[08:47] SPEAKER: So what we're gonna do is we're making this episode
[08:50] SPEAKER: and we're gonna say, you should send this to your spouses,
[08:52] SPEAKER: to your loved ones, to your kids,
[08:54] SPEAKER: to your uncles and aunts and grandparents.
[08:56] SPEAKER: Maybe just tell them to skip past the part
[08:58] SPEAKER: where I dropped a couple of F bombs
[08:59] SPEAKER: in the first three minutes there.
[09:00] SPEAKER: And yeah, and we're gonna give them some good ideas
[09:05] SPEAKER: of stuff that you might not have thought of.
[09:07] SPEAKER: - Yeah, or you could just use it as your own personal filter.
[09:09] SPEAKER: You can listen to it yourself and derive some of the ideas
[09:12] SPEAKER: we've come up with here and maybe pass those along
[09:15] SPEAKER: that pass your personal filter.
[09:17] SPEAKER: 'Cause some of these, we might be making
[09:18] SPEAKER: some big assumptions about various aspects of your life.
[09:23] SPEAKER: - Well, but I think the filter for me on this
[09:25] SPEAKER: was all stuff that I either have gotten in the past
[09:28] SPEAKER: or would get and be stoked to get, right?
[09:31] SPEAKER: - Yeah, I'm mostly biased towards stuff
[09:33] SPEAKER: I don't have already but would like to get
[09:35] SPEAKER: or might buy myself at some point.
[09:38] SPEAKER: - I have some of that, I also have some stuff on here
[09:40] SPEAKER: that was impactful personally to me earlier this year.
[09:43] SPEAKER: - Yeah, there's a handful of things on here
[09:45] SPEAKER: that I also have already but are good enough
[09:47] SPEAKER: that it's like, oh, other people should get these
[09:48] SPEAKER: and might not have thought of them.
[09:50] SPEAKER: - Yeah, so--
[09:51] SPEAKER: - I think we should say, just to be clear,
[09:54] SPEAKER: I don't wanna be presumptuous enough
[09:56] SPEAKER: to assume anybody's even thinking about this,
[09:58] SPEAKER: but just in case, this is not like a low key suggestion
[10:01] SPEAKER: for people to send us this stuff or anything.
[10:03] SPEAKER: - No.
[10:04] SPEAKER: - At all, I promise, this is entirely earnest.
[10:07] SPEAKER: - We don't have a way to get that even,
[10:08] SPEAKER: we don't have a mailbox, so don't try sending stuff, please.
[10:11] SPEAKER: - That's a good point.
[10:12] SPEAKER: But also if that notion did strike you,
[10:14] SPEAKER: please donate that amount of money
[10:16] SPEAKER: to the charitable organization of your choice instead.
[10:22] SPEAKER: - Or yeah, exactly.
[10:24] SPEAKER: So anyway, so let's just get started.
[10:26] SPEAKER: We're gonna kind of bounce back and forth here.
[10:28] SPEAKER: - Yeah, we've cobbled together a big old list of stuff
[10:30] SPEAKER: that seems cool.
[10:31] SPEAKER: - Yeah, I'll kick off.
[10:34] SPEAKER: I started with the, I've gotten really excited.
[10:36] SPEAKER: Now this is, I'm lagging behind people in the Discord
[10:39] SPEAKER: 'cause some of the folks in the Discord
[10:40] SPEAKER: have been excited about this stuff for a long time now.
[10:42] SPEAKER: But I've been really enjoying futzing around
[10:45] SPEAKER: with the ESP32 stuff.
[10:47] SPEAKER: - Yeah, do you have any already?
[10:48] SPEAKER: - I have a couple of little dev boards
[10:50] SPEAKER: and I have a handful of sensors and inputs and stuff,
[10:53] SPEAKER: but I'm looking at some other stuff that's maybe,
[10:56] SPEAKER: the nice thing about the ESP32
[10:57] SPEAKER: is that the boards are really inexpensive.
[10:59] SPEAKER: I think I bought a box of three boards for $15.
[11:02] SPEAKER: - Yeah, that's kind of hilarious to me.
[11:04] SPEAKER: 'Cause I mean, it's not a full computer,
[11:06] SPEAKER: but it's like pretty close.
[11:07] SPEAKER: I mean, it's like a microcontroller
[11:09] SPEAKER: with Wi-Fi and Bluetooth basically, but.
[11:11] SPEAKER: - It's like a souped up Arduino with Bluetooth and Wi-Fi.
[11:14] SPEAKER: Yeah, so like, Arduinos, at least in the early days,
[11:16] SPEAKER: were kind of underpowered and couldn't do things
[11:18] SPEAKER: like run a network stack and like do the thing
[11:21] SPEAKER: you wanted them to do at the same time.
[11:24] SPEAKER: These have more oomph than that.
[11:26] SPEAKER: - I mentioned on a recent episode
[11:28] SPEAKER: that I think some people have gotten Linux running
[11:30] SPEAKER: on these things, but they're not made for that.
[11:31] SPEAKER: Like just to be clear to try to kind of draw a line
[11:34] SPEAKER: between this and something like a Raspberry Pi.
[11:36] SPEAKER: My understanding was they had to like really
[11:39] SPEAKER: make some compromises on the Linux side to make that work.
[11:43] SPEAKER: So these are not full computers,
[11:44] SPEAKER: but they are small little embedded devices
[11:47] SPEAKER: with wireless connectivity that you can make do stuff.
[11:49] SPEAKER: - Well, they're beefy enough that you can do things like,
[11:53] SPEAKER: you can have a little light web server that serves a page
[11:56] SPEAKER: that lets you connect it to Wi-Fi and stuff like that.
[11:58] SPEAKER: Like it lets you do the Wi-Fi setup on board
[12:01] SPEAKER: rather than having to flash it into like a text file
[12:03] SPEAKER: on the firmware when you flash the board and stuff like that.
[12:07] SPEAKER: - Yeah, the classic thing I've seen them used for,
[12:09] SPEAKER: I mean, they can be used for a bajillion things,
[12:11] SPEAKER: but the use case I've always had in mind
[12:13] SPEAKER: and have never quite gotten around to
[12:14] SPEAKER: is those big giant LED light strips you can get
[12:17] SPEAKER: by like by the foot.
[12:19] SPEAKER: You know, you can buy like a hundred feet of LED light strip
[12:22] SPEAKER: that can then be cut to size.
[12:24] SPEAKER: And at the snip points on the light strip,
[12:26] SPEAKER: you can wire any SP32 into that end of it
[12:29] SPEAKER: and use that wirelessly and hook that into something
[12:32] SPEAKER: like home assistant and program it.
[12:33] SPEAKER: You can even write little scripts or whatever
[12:35] SPEAKER: to make the lights do cool stuff or cycle colors or whatever.
[12:39] SPEAKER: - Make your wall look like Knight Rider's
[12:40] SPEAKER: little red light on the front, whatever you want.
[12:43] SPEAKER: - Yeah.
[12:44] SPEAKER: - So one of the things that I've noticed that's happened
[12:46] SPEAKER: is the ecosystem of sensors and stuff you can plug in.
[12:49] SPEAKER: So like if you want to build an inexpensive CO2 sensor
[12:51] SPEAKER: for your office, you can do that, right?
[12:53] SPEAKER: If you want to, there's people that are making knobs
[12:57] SPEAKER: with round LCDs and it's like an articulated knob,
[13:00] SPEAKER: like an old Nest thermostat or something like that.
[13:03] SPEAKER: Those are all compatible with the, or not all of them,
[13:05] SPEAKER: but a lot of them are compatible with the SP32.
[13:06] SPEAKER: So you can use it as like a kind of universal input
[13:10] SPEAKER: for whatever you want to hook it up to.
[13:12] SPEAKER: So you can hook up to your home assistant or whatever.
[13:14] SPEAKER: And while the coding for that stuff is a little bit beyond
[13:17] SPEAKER: me with a little bit of local LLM help,
[13:19] SPEAKER: I've been able to do some projects, so.
[13:22] SPEAKER: - Yeah, I can't even imagine like the range
[13:25] SPEAKER: of different projects, rather, that make use of these
[13:29] SPEAKER: that are out there.
[13:30] SPEAKER: It's probably endless.
[13:31] SPEAKER: - There are, when I searched for ESP32 on GitHub
[13:34] SPEAKER: the other day, I got like 92,000 projects.
[13:37] SPEAKER: - Yeah, that sounds about right.
[13:39] SPEAKER: - There's a lot.
[13:40] SPEAKER: And like, it's all like, it's the usual ratio
[13:43] SPEAKER: where like 1% of the stuff is probably really cool
[13:45] SPEAKER: and the rest of it's varying levels of jank.
[13:48] SPEAKER: - Like I just Googled ESP32 projects to see what would
[13:51] SPEAKER: come up and on circuit design, or I'm not sorry,
[13:53] SPEAKER: not circuit, it's circuitdigest.com.
[13:56] SPEAKER: Very first, I mean, they've got a giant list here.
[13:58] SPEAKER: Very first thing, build a low cost micro ESP32
[14:02] SPEAKER: quadcopter drone.
[14:04] SPEAKER: So you can build your own drone controlled
[14:06] SPEAKER: by one of these things.
[14:07] SPEAKER: There's a millimeter wave presence sensor,
[14:12] SPEAKER: a smart sedentary reminder.
[14:14] SPEAKER: - That means stand up, Brad?
[14:16] SPEAKER: - Yes.
[14:16] SPEAKER: - I can just yell at you if you want that to happen.
[14:18] SPEAKER: - Oh, yeah, well gosh, there's all kinds of stuff on here.
[14:21] SPEAKER: - There's all sorts of like panels for your,
[14:25] SPEAKER: yeah, doorbell, there's stuff for your,
[14:27] SPEAKER: there's like smart home controllers.
[14:28] SPEAKER: You can have a screen that has like your varying
[14:31] SPEAKER: room stuff on it.
[14:32] SPEAKER: You can do beacons so that your smart home stuff
[14:35] SPEAKER: knows where people are based on their Bluetooth devices.
[14:37] SPEAKER: So like if you have your phone in your pocket,
[14:39] SPEAKER: your phone will know that you're in the dining room
[14:41] SPEAKER: and you want it to be a certain level of brighten there
[14:43] SPEAKER: when you're in there.
[14:44] SPEAKER: And like, if your partner wants the lights dimmer
[14:46] SPEAKER: or brighter, then it'll brighten up when they come in
[14:48] SPEAKER: or darken up when they come in.
[14:49] SPEAKER: It's like, you can do all sorts of really nifty stuff.
[14:52] SPEAKER: - Would you, could you be interested in building
[14:54] SPEAKER: a smart contactless water level monitoring system?
[14:57] SPEAKER: - I don't have a place that I need to know the water level
[15:00] SPEAKER: that much, it turns out.
[15:02] SPEAKER: - How about a smart cooker whistle?
[15:04] SPEAKER: - Yeah, that one I'm like, look, I thought about building
[15:06] SPEAKER: a thing to put on my smoker that lets me turn a fan
[15:09] SPEAKER: on and off to control the temperature more effectively.
[15:10] SPEAKER: - Yeah, see, that's a cool idea.
[15:12] SPEAKER: I actually, I don't know if an ESP32 would be involved
[15:15] SPEAKER: in this and it's also probably a stupid idea,
[15:17] SPEAKER: but I Googled the phrase open source sous vide the other day
[15:21] SPEAKER: 'cause we have that old ANOVA that doesn't work anymore
[15:24] SPEAKER: 'cause they just killed the app.
[15:26] SPEAKER: And I know there's like a half completed Python library
[15:29] SPEAKER: that will apparently still drive that sous vide thing.
[15:32] SPEAKER: But instead I was like, is there such a thing
[15:34] SPEAKER: as just a fully open one?
[15:35] SPEAKER: And I bet you could probably do something like that
[15:36] SPEAKER: with one of these.
[15:37] SPEAKER: - I bet you could take it apart and swap the guts out
[15:40] SPEAKER: and put a different board in.
[15:42] SPEAKER: - Actually, that's an interesting idea even.
[15:44] SPEAKER: I think in a world, the thing that makes me excited
[15:48] SPEAKER: about the ESP32 stuff is it's kind of like the positive side
[15:51] SPEAKER: of the William Gibson cyberpunk future where you're doing
[15:55] SPEAKER: a little bit of dumpster diving, you're taking some stuff
[15:57] SPEAKER: that other people thought were trash and you're reusing it
[15:59] SPEAKER: and these little boards enable a lot of that kind of stuff.
[16:02] SPEAKER: So it's cool stuff.
[16:04] SPEAKER: - Yeah, that's a neat idea.
[16:06] SPEAKER: - What do you got?
[16:07] SPEAKER: - I would be stoked to get the gift of Wi-Fi 7.
[16:10] SPEAKER: - Oh yeah, that's the gift that keeps on giving
[16:12] SPEAKER: the whole year round.
[16:13] SPEAKER: - Yeah, is where I am at at this point.
[16:15] SPEAKER: I mean, this is a tough one to make a specific
[16:19] SPEAKER: target product recommendation on 'cause everybody's
[16:21] SPEAKER: got different needs, whether it's like they might need
[16:23] SPEAKER: some kind of mesh set up 'cause they have a big space
[16:24] SPEAKER: to cover or they prefer an all-in-one router,
[16:29] SPEAKER: Wi-Fi access point situation,
[16:31] SPEAKER: the kind of more traditional consumer end.
[16:32] SPEAKER: I mean, we are big advocates of splitting your Wi-Fi out
[16:36] SPEAKER: separately from your router around here because Wi-Fi
[16:39] SPEAKER: tends to evolve a lot faster than routers.
[16:42] SPEAKER: - Yep. - And you know, it's nice to,
[16:44] SPEAKER: it's also less set up for you once you do it, you know,
[16:46] SPEAKER: you set up the router once and unless you get a way faster
[16:49] SPEAKER: internet speed upgrade, you kind of just keep that router
[16:51] SPEAKER: forever, assuming it doesn't go out of support,
[16:54] SPEAKER: but, and then you just change the Wi-Fi out as needed.
[16:57] SPEAKER: Anyway, I've been pretty interested in the TP-LINK OMADA
[17:00] SPEAKER: access points for a while and that's,
[17:02] SPEAKER: if I ever get around to getting a new access point,
[17:05] SPEAKER: that's probably what I'm gonna get.
[17:06] SPEAKER: It's the EAP 772.
[17:09] SPEAKER: - Oh yeah, yeah, the 772, it's a great model.
[17:11] SPEAKER: - It's a great vintage.
[17:12] SPEAKER: I think that looks like the sweet spot to me because it is
[17:15] SPEAKER: the cheapest model they have that offers six gigahertz.
[17:17] SPEAKER: And that really feels like,
[17:19] SPEAKER: I think Wi-Fi 6E had six gigahertz as well, right?
[17:22] SPEAKER: - It can, yeah.
[17:23] SPEAKER: - Yeah, so it's not entirely exclusive to Wi-Fi 7,
[17:26] SPEAKER: but it was just kind of the tail end of 6E devices,
[17:29] SPEAKER: I think that had it, so it's pretty new.
[17:31] SPEAKER: - Reduces congestion, right, is the main thing.
[17:34] SPEAKER: - Yeah, especially in a dense urban environment like me,
[17:37] SPEAKER: that's gonna be super handy for limiting
[17:41] SPEAKER: kind of spectrum pollution from your neighbors.
[17:43] SPEAKER: - Yeah, and if you don't know which brand to buy,
[17:45] SPEAKER: you can walk around and see what other stuff is in the house
[17:48] SPEAKER: like if you have UniFi access points,
[17:49] SPEAKER: you wanna buy the UniFi one.
[17:51] SPEAKER: If you have TP-Link, you wanna buy that.
[17:53] SPEAKER: If you have D-Link or Netgear or something like that,
[17:55] SPEAKER: you probably wanna buy one of those.
[17:56] SPEAKER: - Yeah, a lot of people like the Ubiquiti stuff.
[17:58] SPEAKER: I've kind of moved away from them
[17:59] SPEAKER: for a wide variety of reasons.
[18:01] SPEAKER: But the other thing with that particular Amata is the,
[18:06] SPEAKER: it's the cheapest one with six gigahertz
[18:08] SPEAKER: and it has a 2.5 gigabit network port on it.
[18:11] SPEAKER: - Oh, nice.
[18:12] SPEAKER: - They make higher-end models
[18:13] SPEAKER: that have 10 gigabit ports on them,
[18:15] SPEAKER: but I'm not quite sure that that's warranted
[18:17] SPEAKER: given the speed limitations of the Wi-Fi itself.
[18:20] SPEAKER: - Yeah, I think you cap out around point,
[18:24] SPEAKER: like between one and two gigabits on most Wi-Fi,
[18:27] SPEAKER: realistically 'cause it's shared.
[18:28] SPEAKER: - Yeah, I really don't see the need for a 10 gigabit port
[18:31] SPEAKER: on your Wi-Fi access point at this point.
[18:33] SPEAKER: The other thing I like about the Amata stuff,
[18:35] SPEAKER: and this is something coming from UniFi
[18:37] SPEAKER: that annoyed me is that they have management software
[18:42] SPEAKER: that runs on the device.
[18:44] SPEAKER: So out of the box, if you have one access point,
[18:46] SPEAKER: that's something I really want in my next access point
[18:48] SPEAKER: is to not have to futz with running an external controller
[18:51] SPEAKER: to be able to admin the access point.
[18:55] SPEAKER: And so you can do, my understanding is you can do basic admin
[18:58] SPEAKER: or like relatively kind of intermediate admin
[19:01] SPEAKER: on the web interface that runs on the device,
[19:04] SPEAKER: but they also have an external controller.
[19:06] SPEAKER: If you have like multiple access points
[19:07] SPEAKER: and need to provision all of them at the same time
[19:10] SPEAKER: or something like that,
[19:12] SPEAKER: but something that just like can like slap on the wall
[19:15] SPEAKER: and just connect to in a web interface and do stuff on
[19:18] SPEAKER: and not have to think about like, am I running,
[19:21] SPEAKER: am I still running that controller container
[19:22] SPEAKER: on my, on a Raspberry Pi or where is that?
[19:25] SPEAKER: Like, you know, simplifying the management end
[19:28] SPEAKER: is very desirable to me.
[19:29] SPEAKER: - I will say I started getting an error.
[19:31] SPEAKER: I'm like, it could be, it's like,
[19:32] SPEAKER: hey, we're moving to a new version of this platform
[19:35] SPEAKER: the other day and I was like, here we go.
[19:38] SPEAKER: - It's like the third time they've done that
[19:40] SPEAKER: since I got a UniFi access point.
[19:41] SPEAKER: That's one of the many reasons
[19:43] SPEAKER: I want to get away from them.
[19:44] SPEAKER: I think the new one is UniFi OS server
[19:46] SPEAKER: is what they're calling it.
[19:48] SPEAKER: - Yeah, it's easier to run as the kind of TLDR.
[19:51] SPEAKER: - They say that it's easier to run
[19:53] SPEAKER: if you're willing to devote an entire device to it,
[19:55] SPEAKER: which is what they want, which is not what I want.
[19:57] SPEAKER: - I like it running in a Docker container.
[19:59] SPEAKER: That works fine for me.
[19:59] SPEAKER: - Yes, yes.
[20:00] SPEAKER: So I don't believe you can do that with this new interface,
[20:03] SPEAKER: but whatever.
[20:04] SPEAKER: Anyway, the gift of Wi-Fi is a great gift to give.
[20:07] SPEAKER: - Yeah, I also slapped on here.
[20:09] SPEAKER: I talked about this, I think on the patron episode recently,
[20:11] SPEAKER: but I think it's time to move to a 2.5 gigabit network.
[20:16] SPEAKER: - You want a back haul that's 2.5 gigabits
[20:17] SPEAKER: inside your house?
[20:18] SPEAKER: - Yeah, hardline, network switches.
[20:23] SPEAKER: This is maybe less crucial
[20:24] SPEAKER: for people that have slower internet,
[20:26] SPEAKER: but especially if you're on gigabit WAN,
[20:31] SPEAKER: which I think a lot of people,
[20:31] SPEAKER: in fact, a lot of people are on way more
[20:33] SPEAKER: than one gigabit at this point.
[20:34] SPEAKER: I see people talking about being on like two, three, five
[20:37] SPEAKER: all the time now.
[20:38] SPEAKER: - I think I can get five where I am,
[20:39] SPEAKER: but it's kind of expensive.
[20:41] SPEAKER: - Yeah, we've talked about it before.
[20:43] SPEAKER: My ISP offers 10 for the same price
[20:45] SPEAKER: that they charge for one, but only if you're eligible,
[20:49] SPEAKER: which I'm not at the moment.
[20:50] SPEAKER: - I would do horrible things to get 10 on good internet
[20:53] SPEAKER: at the same price I'm paying right now.
[20:55] SPEAKER: - It's come up on the show before.
[20:56] SPEAKER: For the longest time, I thought I was eligible for the 10.
[20:59] SPEAKER: We've talked about it and I still didn't bother
[21:02] SPEAKER: to sign up for it when I thought I could,
[21:04] SPEAKER: 'cause I just didn't feel like it was gonna be worth
[21:06] SPEAKER: having to upgrade every piece of gear in the house.
[21:08] SPEAKER: But the 2.5 gigabit switches are getting real cheap now.
[21:12] SPEAKER: - Yeah, even managed ones aren't too expensive these days.
[21:16] SPEAKER: And like, if you have a NAS with a good amount of memory
[21:19] SPEAKER: and cache and like an SSD cache and stuff on it,
[21:21] SPEAKER: you'll actually saturate that pretty easily.
[21:24] SPEAKER: - So, again, if you've got one gigabit internet
[21:27] SPEAKER: coming into the house,
[21:28] SPEAKER: like if you're downloading from Steam or something,
[21:30] SPEAKER: you might saturate.
[21:31] SPEAKER: You can saturate not just the internet connection
[21:33] SPEAKER: coming into the house,
[21:34] SPEAKER: but also the network port on the switch you're plugged into
[21:37] SPEAKER: if you're pulling pretty much close to line speed.
[21:40] SPEAKER: - Yep.
[21:41] SPEAKER: - And so it's nice to,
[21:42] SPEAKER: and like just about every modern computer
[21:45] SPEAKER: seems to be shipping with 2.5 at this point.
[21:47] SPEAKER: - Well, I was gonna say the other thing is
[21:49] SPEAKER: like my daughter's PC is plugged into the same switch
[21:51] SPEAKER: that I'm plugged into.
[21:52] SPEAKER: If we had a 2.5 gigabit,
[21:54] SPEAKER: if we had 2.5 gigabit,
[21:56] SPEAKER: when she's pulling a game off of my computer,
[21:58] SPEAKER: I'm pulling a game off of her computer,
[22:00] SPEAKER: it would go a ton faster.
[22:02] SPEAKER: - That's exactly.
[22:03] SPEAKER: - Is it necessary?
[22:04] SPEAKER: - No.
[22:05] SPEAKER: - But is it nice?
[22:06] SPEAKER: - Yeah.
[22:07] SPEAKER: - In some cases, I mean, like I said,
[22:08] SPEAKER: I've gotten to the point where I'm having to cap,
[22:09] SPEAKER: I shave like five, 10 megabytes a second
[22:12] SPEAKER: off of like the battle net and Steam clients
[22:14] SPEAKER: just to give myself a little bit of buffer or headroom
[22:16] SPEAKER: so that other traffic doesn't get super congested.
[22:19] SPEAKER: So it's more about doing multiple things at once
[22:21] SPEAKER: than it is about one thing going faster in this case.
[22:26] SPEAKER: - Don't tell anybody, but I throttled her Steam.
[22:29] SPEAKER: - Whoa.
[22:30] SPEAKER: - 'Cause it was jacking up voice calls for me
[22:32] SPEAKER: when she was like downloading an update or something.
[22:34] SPEAKER: - That's exactly it, that's the reason why.
[22:39] SPEAKER: - So a friend gave me an Osmo Pocket 3 earlier this year.
[22:43] SPEAKER: This is one of those DJI, it's like a gimbal camera,
[22:46] SPEAKER: like an action camera with a little gimbal on it.
[22:48] SPEAKER: It's basically the same camera
[22:49] SPEAKER: they hang off of their consumer drone.
[22:51] SPEAKER: So it's like a decent 4K, like in between,
[22:55] SPEAKER: like better than a webcam sensor,
[22:57] SPEAKER: not as good as like an SLR sensor.
[23:00] SPEAKER: And I've been using it to just shoot,
[23:02] SPEAKER: like it's really a fun little camera.
[23:05] SPEAKER: I 3D printed a couple of mounts for it.
[23:07] SPEAKER: One goes on like my backpack
[23:09] SPEAKER: when I'm out walking the dog or something.
[23:11] SPEAKER: So I just have like, I don't know,
[23:14] SPEAKER: my wife calls it my walking around the neighborhood dash cam,
[23:17] SPEAKER: but it's like when we go on hikes, it's kind of fun
[23:20] SPEAKER: and I can shoot a time lapse or something.
[23:21] SPEAKER: So it shows like the whole 45 minutes walk
[23:24] SPEAKER: or hour long walk,
[23:25] SPEAKER: and then you get like a 45 second clip out of that.
[23:28] SPEAKER: And it's, you know, goofy, but fun.
[23:31] SPEAKER: The place that I was really blown away with it though,
[23:33] SPEAKER: was my daughter does theater stuff.
[23:35] SPEAKER: And I took a clamp on like one of those clamp on mounts
[23:41] SPEAKER: with the bendy, the kind of, I don't know,
[23:44] SPEAKER: I don't know what they're called.
[23:44] SPEAKER: We used to use them for like tripods
[23:48] SPEAKER: at like Joby Gorillapod style tripods.
[23:51] SPEAKER: But I have one with like a squeezy clamp on the end.
[23:54] SPEAKER: And I asked at the theater if I could just hang it
[23:56] SPEAKER: from the rack where all the lighting
[23:59] SPEAKER: and the microphones and stuff are.
[24:01] SPEAKER: They're like, yeah, sure.
[24:02] SPEAKER: As long as you don't block any lights or microphones,
[24:04] SPEAKER: go nuts.
[24:05] SPEAKER: So I clamped it up there and kind of used the gimbal
[24:08] SPEAKER: to aim it to cover the whole stage.
[24:10] SPEAKER: And I got a really usable video of the entire show
[24:15] SPEAKER: out of this like $300, $250 camera
[24:20] SPEAKER: that was better than I could do with the phone.
[24:21] SPEAKER: It did a better job at handling like lighting changes
[24:24] SPEAKER: and dark and light and all that stuff
[24:26] SPEAKER: and producing a usable video out of that.
[24:28] SPEAKER: And I was really blown away by it.
[24:29] SPEAKER: It was a really nice job before,
[24:33] SPEAKER: like I said, like essentially a gimbal action cam deal.
[24:36] SPEAKER: - Yeah, I guess a dedicated camera
[24:38] SPEAKER: is always going to be capable of being better
[24:40] SPEAKER: than what's on your phone just by virtue of it being bigger,
[24:43] SPEAKER: having bigger optical apparatus and so forth.
[24:46] SPEAKER: - I think part of it is that the software is designed,
[24:49] SPEAKER: like they wanna, they're being maybe more conservative
[24:52] SPEAKER: than the phone camera is in terms of how it handles
[24:54] SPEAKER: like lighting changes and stuff like that.
[24:57] SPEAKER: Like the iPhone camera especially is really gnarly
[25:01] SPEAKER: when like the lighting changes from blue to red
[25:04] SPEAKER: or something like that.
[25:05] SPEAKER: It overexposes everybody's faces
[25:06] SPEAKER: and it has a really hard time
[25:08] SPEAKER: making those kinds of quick adjustments.
[25:10] SPEAKER: And I don't, like I'm sure it's a software choice,
[25:13] SPEAKER: but whatever the reason, whatever the DJI folks have done
[25:17] SPEAKER: with this camera has been really good.
[25:19] SPEAKER: We used these at PC World a lot.
[25:21] SPEAKER: Like if we were going someplace
[25:23] SPEAKER: that we weren't shooting a ton of video,
[25:25] SPEAKER: but we wanted to have the option to shoot something,
[25:28] SPEAKER: we would grab one of those.
[25:29] SPEAKER: And they also have an ecosystem of mics that use a,
[25:33] SPEAKER: I can't remember what spectrum it is,
[25:34] SPEAKER: but they're like, the receiver's built into the cameras.
[25:38] SPEAKER: So you see them on YouTube videos a lot.
[25:41] SPEAKER: I think MKBHD and a lot of those guys use these,
[25:44] SPEAKER: but it's basically like a little rectangular microphone
[25:46] SPEAKER: that magnets onto your shirt.
[25:48] SPEAKER: And the audio quality out of those is fabulous too.
[25:50] SPEAKER: So it's like a really nice pairing, especially for folks
[25:55] SPEAKER: in my line of work.
[25:56] SPEAKER: But even if you're just doing,
[25:57] SPEAKER: if you just want to have a nice way to shoot video
[25:58] SPEAKER: and not fill up your phone with a bunch of 4K video,
[26:01] SPEAKER: it's really good.
[26:02] SPEAKER: - Yeah, on the camera, or sorry, on the phone camera front,
[26:05] SPEAKER: I mean, there have to be software choices being made there.
[26:08] SPEAKER: I mean, have you seen this kind of cottage industry
[26:10] SPEAKER: that's emerged of alternative camera apps for the iPhone?
[26:13] SPEAKER: - Well, that's been the case since the very beginning,
[26:15] SPEAKER: like starting with Halide a hundred years ago.
[26:17] SPEAKER: - Oh, I know, I know.
[26:18] SPEAKER: Like, I mean, we're at the point now where Ryan Johnson
[26:20] SPEAKER: put out a camera app, did you see that?
[26:22] SPEAKER: Like maker of motion pictures.
[26:26] SPEAKER: - Yeah, brick and glass onion and yeah,
[26:29] SPEAKER: knives out and Star Wars, the last Jedi,
[26:32] SPEAKER: the only good one in the, in the post schools.
[26:34] SPEAKER: - I think he worked with somebody on his team.
[26:37] SPEAKER: Like, or maybe it was his frequent DP,
[26:39] SPEAKER: his frequent cinematographer who only somebody, you know,
[26:42] SPEAKER: he works with who knows cameras extremely well.
[26:45] SPEAKER: Like they designed,
[26:46] SPEAKER: they might even use like the same whatever settings,
[26:49] SPEAKER: like color timings or algorithms or whatever it is
[26:52] SPEAKER: they're using on a lot of their film work, like in this.
[26:55] SPEAKER: Yeah, so anyway.
[26:56] SPEAKER: - That's cool.
[26:57] SPEAKER: - Yeah.
[26:58] SPEAKER: - That's really cool.
[26:59] SPEAKER: Do you want to talk about OLED gaming monitors, Brad?
[27:01] SPEAKER: - Yes, I wrote that on here.
[27:03] SPEAKER: The pricing on those things is commoditizing rapidly.
[27:07] SPEAKER: - I think we raced to write this one on there
[27:08] SPEAKER: for the record, but yes.
[27:10] SPEAKER: - I thought it was a kind of a Black Friday phenomenon.
[27:13] SPEAKER: First of all, I should say,
[27:15] SPEAKER: how lucky are we that at least the gigantic AI rack things
[27:22] SPEAKER: that are going in data centers don't need displays.
[27:24] SPEAKER: Those are basically all headless.
[27:26] SPEAKER: - And those people are hurting
[27:27] SPEAKER: because nobody's buying anything like computer space.
[27:29] SPEAKER: So we got deals, baby.
[27:30] SPEAKER: - Yeah, so at least there is one category
[27:33] SPEAKER: of computer hardware that still has not been affected
[27:35] SPEAKER: by the AI build out because monitors continue
[27:39] SPEAKER: to seem to race to the bottom on price.
[27:41] SPEAKER: - Yeah, it seems like 27 inch 1440p OLED displays
[27:45] SPEAKER: that are like gaming refresh rates.
[27:46] SPEAKER: So like I would say 120, 144 Hertz and up.
[27:50] SPEAKER: - Yeah.
[27:51] SPEAKER: - Or like I'm seeing them bottom out
[27:52] SPEAKER: around 375 bucks, which is incredible.
[27:54] SPEAKER: - More than that.
[27:55] SPEAKER: I mean, here's an MSI Mag OLED at those specs,
[27:58] SPEAKER: but at 240 Hertz for 369.
[28:01] SPEAKER: - Yeah, that's incredible.
[28:02] SPEAKER: - I'm looking at B&H right now.
[28:06] SPEAKER: And again, I thought this was a Black Friday phenomenon
[28:09] SPEAKER: when I saw some of these prices a couple of weeks ago,
[28:11] SPEAKER: but we're two weeks out from that and still like,
[28:15] SPEAKER: it is mostly 27 inch 1440p to be fair.
[28:18] SPEAKER: I think if you want bigger and especially 4K,
[28:21] SPEAKER: you're probably gonna be paying.
[28:23] SPEAKER: - 4K is closer to 600 bucks usually coming down
[28:26] SPEAKER: to maybe 500 is my experience.
[28:28] SPEAKER: - So on some level, I feel lucky that I'm happy with 1440p,
[28:33] SPEAKER: but I really don't wanna deal with OS GUI like scaling.
[28:37] SPEAKER: - Yeah.
[28:38] SPEAKER: - Is the main thing.
[28:38] SPEAKER: That's why I have landed at this size and resolutions
[28:42] SPEAKER: 'cause it's kind of the smallest and highest resolution
[28:46] SPEAKER: that I can deal with without having to deal with scaling.
[28:48] SPEAKER: - Yeah, that's exactly it.
[28:50] SPEAKER: So I realized that I have a 4K monitor on my desk
[28:53] SPEAKER: for reasons mostly to do with video editing
[28:55] SPEAKER: and capturing video of games when I was at PC world.
[28:59] SPEAKER: And, but I scale it to 1440p effectively, right?
[29:02] SPEAKER: I do a 1.5 scale on it
[29:04] SPEAKER: and the pixels are the same as a 1440p panel would.
[29:07] SPEAKER: I just have more pixels when I'm playing games
[29:09] SPEAKER: and stuff like that.
[29:09] SPEAKER: - And scaling is fine when it works to be clear.
[29:12] SPEAKER: I'm not against it inherently.
[29:14] SPEAKER: It's just that there's always gonna be edge cases
[29:16] SPEAKER: that don't respect it correctly.
[29:18] SPEAKER: Or, you know, like I'm sure like the Steam client,
[29:20] SPEAKER: for example, seems, I don't know why that comes to mind
[29:22] SPEAKER: as one that is a likely offender on like the UI,
[29:26] SPEAKER: maybe not knowing how to handle resolution scaling well.
[29:29] SPEAKER: - I think they've fixed that mostly now.
[29:31] SPEAKER: It's really much jankier on Windows
[29:33] SPEAKER: than that is on Linux, weirdly enough.
[29:35] SPEAKER: - Yeah.
[29:36] SPEAKER: - So the big thing for me is that when I,
[29:40] SPEAKER: so I tested out an OLED, a 4K OLED for work
[29:43] SPEAKER: late last year, early this year for a month or two.
[29:46] SPEAKER: And anytime somebody walked into my office
[29:48] SPEAKER: when I had a game going,
[29:49] SPEAKER: my daughter and wife were both like, holy crap,
[29:52] SPEAKER: what is that?
[29:53] SPEAKER: - Yeah.
[29:53] SPEAKER: - Like it is a stunning,
[29:55] SPEAKER: like the image quality improvement from the OLED is so good.
[30:00] SPEAKER: It's worth the sacrifice of the occasional like,
[30:05] SPEAKER: hey, we got to do some D burn-in stuff
[30:09] SPEAKER: that runs every like 18 hours of use, something like that.
[30:13] SPEAKER: - You know what really got me thinking about it,
[30:14] SPEAKER: I don't know why this is the case,
[30:16] SPEAKER: but it was playing World of Warcraft forever.
[30:18] SPEAKER: - Yeah.
[30:19] SPEAKER: - And it was specifically like running around in Ironforge.
[30:22] SPEAKER: - Is that really bright colors?
[30:24] SPEAKER: - There's bright spots.
[30:25] SPEAKER: Wait, you know Ironforge, don't you?
[30:27] SPEAKER: - I'm a horde guy, man.
[30:29] SPEAKER: We've talked about this before.
[30:30] SPEAKER: - Oh, that's right, that's right.
[30:31] SPEAKER: - I only went to Ironforge to kill, baby.
[30:33] SPEAKER: - Man, wait, you actually made it past the guards?
[30:35] SPEAKER: - We raided Ironforge once on my server.
[30:37] SPEAKER: - That's awesome.
[30:38] SPEAKER: - It was a disaster.
[30:39] SPEAKER: - That's awesome, that's great.
[30:41] SPEAKER: - Real bad.
[30:41] SPEAKER: - That's great, yeah.
[30:43] SPEAKER: There's a lot of lava in there.
[30:45] SPEAKER: There are some bright spots for example, or for sure,
[30:47] SPEAKER: but I mean, it's an underground city,
[30:48] SPEAKER: so there's a lot of like shadow,
[30:50] SPEAKER: especially in corners and up high around the ceiling
[30:53] SPEAKER: and stuff like that.
[30:55] SPEAKER: But it just hit me playing forever that I was like,
[30:57] SPEAKER: man, I've played WoW off and on since 2004.
[31:01] SPEAKER: And it's always been on shitty crap,
[31:04] SPEAKER: like very bad backlight LCD.
[31:07] SPEAKER: What I've got now is better than what I had in 2004.
[31:09] SPEAKER: Actually, in 2004, I was on a CRT still.
[31:11] SPEAKER: - 2004, I was on a CRT for sure.
[31:13] SPEAKER: - To be fair, I didn't get my first LCD
[31:15] SPEAKER: until a little bit past that.
[31:16] SPEAKER: But like, you know, still seeing modern Ironforge,
[31:21] SPEAKER: seeing that art without the really crushed detail you get
[31:24] SPEAKER: with crappy LCD backlights would be really cool.
[31:29] SPEAKER: I think it would primarily be for games.
[31:31] SPEAKER: Like I think, although sometimes I look at my terminal window
[31:36] SPEAKER: 'cause I've got a terminal open all day long
[31:37] SPEAKER: and think like, man, what if the black background
[31:41] SPEAKER: of this terminal was truly all the way?
[31:43] SPEAKER: - Yeah, there you go.
[31:45] SPEAKER: - So that's kind of cool.
[31:46] SPEAKER: But anyway, I don't know if I'm quite ready
[31:48] SPEAKER: to take the plunge or I need to do
[31:49] SPEAKER: a little more homework first.
[31:50] SPEAKER: But like in that three to 400 range,
[31:54] SPEAKER: it's like MSI, Acer, Viewsonic, Samsung, LG.
[31:59] SPEAKER: - Yeah, it's like it's kind of every major monitor maker
[32:02] SPEAKER: I know of.
[32:02] SPEAKER: So like they're all just kind of getting
[32:04] SPEAKER: into that really competitive commodity territory.
[32:09] SPEAKER: - And if you're buying those,
[32:11] SPEAKER: the things you want to look for are,
[32:13] SPEAKER: like the panels are all probably the same panel, frankly,
[32:17] SPEAKER: from the same manufacturer inside them at one resolution.
[32:20] SPEAKER: The thing you want to look for is the refresh rates.
[32:22] SPEAKER: So higher refresh rates, better having G-Sync
[32:25] SPEAKER: or FreeSync is better than having just VRR.
[32:31] SPEAKER: Probably in that order, if the person you're buying
[32:35] SPEAKER: for has an Nvidia video card, G-Sync is better
[32:37] SPEAKER: than FreeSync, although they're pretty equivalent
[32:39] SPEAKER: at this point.
[32:40] SPEAKER: And then plain VRR is less desirable than those.
[32:44] SPEAKER: But yeah, 375 bucks, it's an incredible upgrade
[32:48] SPEAKER: for somebody who plays games.
[32:51] SPEAKER: Let's see, I just put Lego kit on here
[32:53] SPEAKER: 'cause I've never ever gotten a Lego kit as a gift
[32:56] SPEAKER: that I wasn't stoked to get.
[32:58] SPEAKER: Brad's looking behind him right now, he's vamping.
[33:00] SPEAKER: But there's a couple of really cool Star Wars sets right now
[33:04] SPEAKER: if you're a Star Wars fan, the AT-ST is dope.
[33:08] SPEAKER: Oh, that's the PlayStation Lego.
[33:09] SPEAKER: I don't have that one.
[33:11] SPEAKER: I have the Atari and the NES, but not the PlayStation.
[33:14] SPEAKER: - I need to open that thing and put it together.
[33:17] SPEAKER: It was sent to me by Sony to be fair,
[33:19] SPEAKER: but yes, it is my first Lego set actually.
[33:23] SPEAKER: At least, I mean, I had some Lego as a child,
[33:26] SPEAKER: but in the modern era, the modern phenomenon
[33:29] SPEAKER: of like Lego kits that are made to look like things,
[33:33] SPEAKER: you know, I've never done one of those before.
[33:35] SPEAKER: - This is welcome to your AFOL era, Brad.
[33:37] SPEAKER: Adult fan of Lego.
[33:39] SPEAKER: - Should I save the box?
[33:40] SPEAKER: - Yes, absolutely save the box.
[33:41] SPEAKER: Do not throw the box away, good God, man.
[33:44] SPEAKER: - I had a feeling that the way Lego collecting goes
[33:47] SPEAKER: that I should probably save everything that came with this.
[33:49] SPEAKER: - Lego appreciates, like it actually appreciates,
[33:52] SPEAKER: which is wild for something that like,
[33:54] SPEAKER: we don't talk about anything that appreciates
[33:55] SPEAKER: except for maybe GPUs right now.
[33:57] SPEAKER: - Sure.
[33:58] SPEAKER: - And yeah, but the thing about Lego is it's a fun,
[34:03] SPEAKER: it's fun in the same way that like building a model was
[34:06] SPEAKER: when we were kids, right?
[34:07] SPEAKER: Like you'd buy a tank model or an airplane model
[34:09] SPEAKER: or car model or something, glue all this stuff together.
[34:11] SPEAKER: - Yeah, or even like, I mean, I started to say maybe
[34:14] SPEAKER: kind of like doing a jigsaw puzzle.
[34:15] SPEAKER: It's not quite the same,
[34:16] SPEAKER: but at least in the sort of social sense,
[34:19] SPEAKER: like the social setting in which you do it,
[34:21] SPEAKER: I assume you could like plop down
[34:23] SPEAKER: with your significant other on the floor
[34:25] SPEAKER: or around the coffee table and chill out
[34:28] SPEAKER: and drink some eggnog and put some Lego together, right?
[34:31] SPEAKER: - So some kits are definitely better at that than others.
[34:34] SPEAKER: - Yeah, I'm sure some of them actually
[34:35] SPEAKER: do get pretty technical.
[34:38] SPEAKER: - What I will say is that the,
[34:40] SPEAKER: well, no, it's not even that they're technical.
[34:41] SPEAKER: Some of them just split up into different pieces
[34:43] SPEAKER: easier than others.
[34:44] SPEAKER: - I see.
[34:45] SPEAKER: - So for example, like a lot of the horticulture ones,
[34:51] SPEAKER: like the plant and like the bird ones and stuff like that,
[34:56] SPEAKER: you'll buy a kit that has three birds
[34:58] SPEAKER: and one person can do each bird, right?
[35:00] SPEAKER: So you can all work together at the same time.
[35:01] SPEAKER: Or like sometimes one person will work on one part of a,
[35:04] SPEAKER: one side of a building and one person will work on the other
[35:06] SPEAKER: and then you'll join them together at the end,
[35:08] SPEAKER: stuff like that.
[35:09] SPEAKER: Some kits like that, that place you should get
[35:11] SPEAKER: probably is a solo job for the most part.
[35:14] SPEAKER: But the thing that we do,
[35:15] SPEAKER: like we have a bunch of Christmas,
[35:18] SPEAKER: like Christmasy decoration-y kind of Lego.
[35:21] SPEAKER: And like we have a little winter village
[35:24] SPEAKER: that's like a bunch of little snow covered cottages
[35:26] SPEAKER: and like toy workshops and stuff like that,
[35:28] SPEAKER: that we put together.
[35:29] SPEAKER: And it's just like, there's always a Lego kit
[35:31] SPEAKER: on the dining room table at this time of year.
[35:33] SPEAKER: And when you have a few minutes,
[35:34] SPEAKER: you sit down and you open the book,
[35:36] SPEAKER: you pick up where the last person left off.
[35:39] SPEAKER: And then when you get tired of doing it,
[35:40] SPEAKER: you go do something else and you leave it there
[35:41] SPEAKER: and the next person picks it up.
[35:42] SPEAKER: And it's quite fun when we're building together
[35:46] SPEAKER: or when we're building individually.
[35:47] SPEAKER: And there's a wide, like the nice thing about Lego
[35:50] SPEAKER: is that there's awesome $20 kits,
[35:52] SPEAKER: there's awesome $300 kits, there's awesome $1,000 kits.
[35:54] SPEAKER: So you can price something exactly the way you want.
[35:57] SPEAKER: And they have a wide variety of,
[35:59] SPEAKER: like they have comic stuff, they have Star Wars stuff,
[36:03] SPEAKER: they have animals and plants and buildings
[36:06] SPEAKER: and famous buildings and art
[36:08] SPEAKER: and all sorts of different stuff now.
[36:09] SPEAKER: So there's a lot of variety there.
[36:12] SPEAKER: - I've got on here, and you may have thoughts on this.
[36:16] SPEAKER: In fact, I think you have multiple thoughts on this
[36:18] SPEAKER: based on some discussion before we started.
[36:20] SPEAKER: Mechanical keyboard with magnetic switches.
[36:22] SPEAKER: - First off, that's a magnetic keyboard,
[36:23] SPEAKER: not a mechanical keyboard.
[36:25] SPEAKER: - So I was not aware that, I mean, I guess,
[36:26] SPEAKER: is it because there's no mechanical actuation in there?
[36:29] SPEAKER: - Well, there's mechanical actuation,
[36:31] SPEAKER: but there's not mechanical,
[36:32] SPEAKER: like the contact's not mechanical.
[36:33] SPEAKER: Like on a mechanical keyboard,
[36:34] SPEAKER: there's two pieces of wire that when you push down,
[36:37] SPEAKER: it pushes the wire into the other piece of wire.
[36:39] SPEAKER: - That's interesting.
[36:40] SPEAKER: I didn't, I never assumed the term mechanical
[36:43] SPEAKER: was referring to the contacts making mechanical contact.
[36:45] SPEAKER: I thought it was more of the action
[36:47] SPEAKER: of the kind of clicky or linear sort of response,
[36:51] SPEAKER: like tactile response.
[36:52] SPEAKER: I thought that was the part
[36:53] SPEAKER: that they were calling mechanical.
[36:54] SPEAKER: - Well, those things were all related, right?
[36:56] SPEAKER: - Yeah, sure.
[36:57] SPEAKER: - Like how the switch works is,
[36:58] SPEAKER: look, we don't need to get into that.
[37:00] SPEAKER: But anyway, magnetic switches, we talked about,
[37:02] SPEAKER: we did a whole episode about this earlier this year,
[37:04] SPEAKER: but magnetic switches, basically,
[37:06] SPEAKER: you have a little tiny magnet in this,
[37:07] SPEAKER: embedded in the switch someplace.
[37:10] SPEAKER: And when it gets close to a sensor on the keyboard,
[37:13] SPEAKER: it triggers the press.
[37:15] SPEAKER: And the neat thing about it
[37:16] SPEAKER: is that you can do variable height and all that stuff.
[37:18] SPEAKER: And they're insulated from some other things
[37:20] SPEAKER: that are problematic with mechanical,
[37:22] SPEAKER: or can be problematic with some mechanical keyboard.
[37:25] SPEAKER: - Yeah, I mean, whatever,
[37:26] SPEAKER: maybe I'm kind of an edge case here,
[37:28] SPEAKER: but my issues with this keyboard bouncing,
[37:32] SPEAKER: meaning picking up multiple key presses are ongoing.
[37:35] SPEAKER: - You also type insanely fast.
[37:37] SPEAKER: - Well, yeah, but so I figured out exactly what it is.
[37:40] SPEAKER: - Oh, okay.
[37:41] SPEAKER: - Which is that I have a pretty,
[37:43] SPEAKER: let's not say strict regimen for cleaning my desk,
[37:46] SPEAKER: but I have a process, you know, I like to dust.
[37:49] SPEAKER: I like pull everything off the desk and dust.
[37:50] SPEAKER: Like I used to do it once a week that got kind of onerous.
[37:53] SPEAKER: It's more like every two weeks if I'm lucky these days.
[37:57] SPEAKER: But part of that is keyboards get kind of grody.
[38:03] SPEAKER: - Yeah.
[38:04] SPEAKER: - Granted, if you just never look under the key caps,
[38:06] SPEAKER: then I guess what you don't know can't hurt you.
[38:08] SPEAKER: - Well, I have my little brush, you know.
[38:11] SPEAKER: - Yeah, but as part of my desk cleaning regimen,
[38:13] SPEAKER: I, you know, it takes five minutes,
[38:15] SPEAKER: but I like to pull all the key caps off
[38:16] SPEAKER: and just kind of brush all the crud.
[38:18] SPEAKER: - You do that every week?
[38:20] SPEAKER: - No, like I said, every, well, these lately,
[38:22] SPEAKER: it's more like every three weeks, maybe, or four.
[38:26] SPEAKER: Again, it takes five minutes.
[38:30] SPEAKER: - It takes longer than five minutes.
[38:32] SPEAKER: - Absolutely not.
[38:33] SPEAKER: - We don't need to talk about the last time
[38:34] SPEAKER: I took my key caps off.
[38:36] SPEAKER: - Not if you're methodical about it.
[38:37] SPEAKER: - Do you take them all off and then put them all back on,
[38:39] SPEAKER: or do you take one off at a time and clean under it,
[38:41] SPEAKER: and then put them, like?
[38:42] SPEAKER: - I mean, I'm listening to a podcast
[38:44] SPEAKER: the whole time I'm doing this,
[38:45] SPEAKER: so I'm kind of zoning out and not even really thinking
[38:47] SPEAKER: about what I'm doing. - Oh, okay, okay.
[38:48] SPEAKER: - I take the keyboard, plop down on the couch
[38:50] SPEAKER: in front of the coffee table, pull the keys off,
[38:52] SPEAKER: and just, if you lay them out in the same arrangement
[38:54] SPEAKER: that they go on the keyboard as you're pulling them off,
[38:57] SPEAKER: it's very fast to put them back on.
[38:59] SPEAKER: - You and I are extremely different people.
[39:01] SPEAKER: - I'm serious, it takes like five minutes.
[39:03] SPEAKER: - I've done this before many times,
[39:05] SPEAKER: but like, I do not do it every three weeks.
[39:06] SPEAKER: I do it, this is like a three times a year thing
[39:08] SPEAKER: for me, probably.
[39:09] SPEAKER: It's when I dust the desk, basically,
[39:11] SPEAKER: which, again, is a bit variable.
[39:13] SPEAKER: Anyway, the whole reason I bring that up
[39:14] SPEAKER: is that I have finally figured out now
[39:16] SPEAKER: that the weird sort of traveling problem
[39:20] SPEAKER: with multiple key presses,
[39:21] SPEAKER: because like I've said before,
[39:23] SPEAKER: it's never confined to any one key,
[39:26] SPEAKER: it always happens after I clean the keyboard.
[39:28] SPEAKER: - Wow, so there's an easy solution for this.
[39:31] SPEAKER: - Uh-huh, yeah, sure, look, that's no solution at all.
[39:34] SPEAKER: - Is it 'cause the keys,
[39:35] SPEAKER: you're not getting the caps back on all the way or something?
[39:37] SPEAKER: - No, no, the key, like, I press them down pretty firmly,
[39:39] SPEAKER: like I do like a final pass
[39:41] SPEAKER: to just kind of make sure they're all seated well,
[39:42] SPEAKER: but I still think maybe these switches are cheap
[39:46] SPEAKER: or something, but the act of pulling the key caps off
[39:49] SPEAKER: and then putting them back on is enough
[39:50] SPEAKER: to like just kind of mess with the connections enough that,
[39:54] SPEAKER: like, it always goes away.
[39:55] SPEAKER: Like I've said before, you know,
[39:57] SPEAKER: it's this like phantom problem that comes and goes,
[40:00] SPEAKER: and sure enough, and also reseating the switches
[40:03] SPEAKER: will also typically make it go away.
[40:05] SPEAKER: - I wonder if this is a low profile switch problem too.
[40:08] SPEAKER: - I've never had this before
[40:09] SPEAKER: and I have taken my keyboards apart fairly many times.
[40:12] SPEAKER: - Yeah, so I do, this is a low profile,
[40:14] SPEAKER: so I don't know if that has anything to do with it or not,
[40:16] SPEAKER: but still, like, it's very reliable
[40:18] SPEAKER: that every time I clean the keyboard for a few days,
[40:21] SPEAKER: I'm gonna get some double inputs that are very annoying
[40:23] SPEAKER: and then they'll just slowly work themselves out again,
[40:25] SPEAKER: but what if I had a keyboard
[40:27] SPEAKER: that just didn't rely on metal touching other metal?
[40:31] SPEAKER: - I mean, it's an interesting thought.
[40:33] SPEAKER: Having used one of those magnetic keyboards for a while,
[40:35] SPEAKER: I've been using a SUSE Falcata for a fairly long time now,
[40:39] SPEAKER: most of this year.
[40:41] SPEAKER: There are other problems
[40:43] SPEAKER: that come with the Hall Effect keyboards,
[40:44] SPEAKER: namely, like, when I got the Steam controller
[40:49] SPEAKER: and it has a little magnet in there
[40:50] SPEAKER: so that like the charging dongle can magnet
[40:52] SPEAKER: onto the bottom of the controller.
[40:55] SPEAKER: If I put it too close to the edge of the keyboard,
[40:57] SPEAKER: I get random key presses and stuff like that.
[40:59] SPEAKER: - So, you know, that just sounds fun.
[41:01] SPEAKER: - It's not.
[41:02] SPEAKER: - That sounds like mad science.
[41:03] SPEAKER: That just sounds like a science experiment.
[41:05] SPEAKER: - Every time it happens,
[41:06] SPEAKER: I'm like, what the hell's going on with this keyboard?
[41:08] SPEAKER: This sucks.
[41:09] SPEAKER: And then I realized that I just have some,
[41:11] SPEAKER: I found a new magnet in something, basically.
[41:13] SPEAKER: - So can you take that thing
[41:14] SPEAKER: and just wave it over the keyboard
[41:15] SPEAKER: and watch a bunch of different inputs fire on the screen?
[41:18] SPEAKER: - I don't know.
[41:19] SPEAKER: I'm gonna open up our Discord. - Can you do it in the dock?
[41:21] SPEAKER: - I'm gonna do it right now.
[41:23] SPEAKER: - I put the cursor in a safe place in our Google Doc.
[41:25] SPEAKER: Can you just do it?
[41:26] SPEAKER: - No, it's not gonna, this magnet's not strong enough.
[41:29] SPEAKER: I probably have one in the garage that's strong enough.
[41:31] SPEAKER: - Okay, it's fine.
[41:32] SPEAKER: Gotta harvest some of the magnets out of old hard drives
[41:35] SPEAKER: for this purpose.
[41:37] SPEAKER: - Look, I use, so this is something
[41:39] SPEAKER: that should be on the list, actually,
[41:40] SPEAKER: 'cause I have their inch circle neodymium magnets
[41:45] SPEAKER: that I use to hold stuff down,
[41:46] SPEAKER: like paper down on the laser cutter when I'm lasering.
[41:49] SPEAKER: Those are the most useful things in the world.
[41:50] SPEAKER: I have to keep buying them
[41:51] SPEAKER: 'cause Gina and the kiddo keep stealing them
[41:53] SPEAKER: for their projects 'cause they're super duper strong,
[41:56] SPEAKER: but relatively small.
[41:59] SPEAKER: So anyway, yeah.
[42:02] SPEAKER: But yeah, I think, look,
[42:04] SPEAKER: I think magnetic keyboards are great.
[42:06] SPEAKER: I think they're really, really cool.
[42:07] SPEAKER: I think the benefits you get,
[42:09] SPEAKER: especially, like I assume you're as fast as you type,
[42:12] SPEAKER: you don't bottom out when you type.
[42:14] SPEAKER: - I don't know.
[42:15] SPEAKER: Actually, that's a good question.
[42:16] SPEAKER: It's kind of hard to know just from touch, but maybe.
[42:20] SPEAKER: - I don't think you're gonna find a low profile magnetic.
[42:22] SPEAKER: I could be wrong.
[42:23] SPEAKER: I think you're gonna have to go to a full travel.
[42:25] SPEAKER: And I wonder if the full travel is gonna,
[42:28] SPEAKER: like if going to a full travel mechanical
[42:30] SPEAKER: would solve your problem in a less pain in the butt way.
[42:32] SPEAKER: - That's possible, yeah.
[42:34] SPEAKER: The other, I don't know.
[42:35] SPEAKER: I have mixed feelings about this low profile.
[42:37] SPEAKER: I love it, but it also is limited on some other categories.
[42:42] SPEAKER: Like for example, key caps, there are basically none.
[42:45] SPEAKER: - Yeah, that's the downside of screwy format.
[42:48] SPEAKER: - I've bought like most of,
[42:51] SPEAKER: I bought basically all the good kind of color ways
[42:53] SPEAKER: that Keychron themselves make for this thing
[42:55] SPEAKER: and nobody else makes key caps
[42:57] SPEAKER: that fit low profile basically.
[42:58] SPEAKER: So I've kind of, that's it.
[43:01] SPEAKER: - Yeah.
[43:02] SPEAKER: - I don't know.
[43:03] SPEAKER: My next keyboard, if there is a next keyboard,
[43:05] SPEAKER: we'll probably make some different decisions.
[43:08] SPEAKER: - Okay, well stay tuned on that one.
[43:11] SPEAKER: - Magnetic seems pretty interesting to me.
[43:13] SPEAKER: - On the other tidying your desk front,
[43:18] SPEAKER: things that I think you might like
[43:19] SPEAKER: is under my tree this year is a Hoto.
[43:22] SPEAKER: We talked about them when I got a rotary tool
[43:24] SPEAKER: that's like a battery powered rotary tool
[43:26] SPEAKER: that just lives next to my 3D printer.
[43:28] SPEAKER: - They're the ones that have the modular tool line, right?
[43:31] SPEAKER: - So they have modular tools.
[43:32] SPEAKER: I'd hoped that all of their chargers were the same size,
[43:36] SPEAKER: but I think they have different thicknesses
[43:37] SPEAKER: so they don't all necessarily work with the same charger,
[43:40] SPEAKER: which is a bummer.
[43:41] SPEAKER: - Yeah, it's a snap block.
[43:42] SPEAKER: Isn't that the name of their modular line?
[43:44] SPEAKER: - I think that's right.
[43:46] SPEAKER: - Snap block with a Q, B-O, sorry, B-L-O-Q.
[43:50] SPEAKER: - Yeah, they have a soldering iron in that line.
[43:53] SPEAKER: The rotary tool is the same size as that.
[43:56] SPEAKER: So it's like, the vacuum cleaner, unfortunately, is not.
[43:59] SPEAKER: So I had looked at, they have a series
[44:02] SPEAKER: of battery powered small vacuum cleaners.
[44:05] SPEAKER: One is like, I think they sell it as a desk size,
[44:07] SPEAKER: but that looked like it was,
[44:09] SPEAKER: it looked like the canister was too small, frankly,
[44:11] SPEAKER: when I was looking at it the other day.
[44:13] SPEAKER: They have a car size that's a little bit bigger
[44:16] SPEAKER: that has a bunch of different brush attachments
[44:19] SPEAKER: and like flat attachments for doing upholstery
[44:21] SPEAKER: and stuff like that.
[44:22] SPEAKER: And it was like 60 bucks when it was on sale the other day.
[44:25] SPEAKER: And I'm going to put that in my office and use a desk
[44:27] SPEAKER: and then also, I guess, use it for the car occasionally.
[44:31] SPEAKER: And also with the addition of a furry Corgi in our lives.
[44:35] SPEAKER: It turns out I can't have enough vacuum cleaners these days.
[44:38] SPEAKER: So he sheds.
[44:41] SPEAKER: But yeah, I haven't tested it yet.
[44:43] SPEAKER: I got it for myself as a gift
[44:44] SPEAKER: and I'll let you know how it goes after Christmas.
[44:47] SPEAKER: But the reviews seemed quite good.
[44:49] SPEAKER: And it's like 20,000 millipascals of suction,
[44:52] SPEAKER: which was a bigger number than anybody else was advertising
[44:57] SPEAKER: in a vacuum that runs for like 15 or 20 minutes.
[45:01] SPEAKER: So just what I needed.
[45:03] SPEAKER: - Yeah, we'll talk about the PineSoul real quick.
[45:07] SPEAKER: Since we mentioned the Hodo,
[45:09] SPEAKER: the snap block soldering iron that they have,
[45:10] SPEAKER: but that's more like 80 bucks to the PineSouls,
[45:14] SPEAKER: like 27, I think.
[45:16] SPEAKER: - Yeah, we talked about the PineSoul
[45:18] SPEAKER: on the Fospod a while ago.
[45:20] SPEAKER: - Yeah, we both have these to be clear,
[45:23] SPEAKER: but they're 26 bucks, 25.99 currently on pine64.com.
[45:30] SPEAKER: It's a nice, very compact, cheap little soldering iron
[45:34] SPEAKER: to have around if you ever need one.
[45:36] SPEAKER: - Yeah, it's a great starter soldering iron.
[45:39] SPEAKER: It's also a great kind of utility soldering iron.
[45:41] SPEAKER: I've used it before places where I don't have power
[45:44] SPEAKER: with just a USB power brick.
[45:47] SPEAKER: And it's much better than a butane one
[45:51] SPEAKER: for electronic soldering.
[45:52] SPEAKER: Butane works great for plumbing and stuff like that,
[45:55] SPEAKER: but you don't have as fine a control as you want
[45:58] SPEAKER: for an electrical project,
[45:59] SPEAKER: and it's easy to torch your stuff.
[46:02] SPEAKER: But yeah, the neat thing about it
[46:05] SPEAKER: is it has variable temperatures.
[46:06] SPEAKER: So you can adjust your temperature based on the solder
[46:09] SPEAKER: you're doing, the gauge wire you're using,
[46:11] SPEAKER: all of that kind of stuff.
[46:12] SPEAKER: And I quite like it.
[46:14] SPEAKER: A friend of the show, Steve Lin,
[46:16] SPEAKER: had picked up one of those HOTO soldering irons
[46:18] SPEAKER: and said it was pretty good.
[46:20] SPEAKER: But when I talked to him about it a little bit,
[46:21] SPEAKER: I realized that at the price that is,
[46:24] SPEAKER: you're like 30 bucks away from buying
[46:26] SPEAKER: a really nice wired Hakko soldering station.
[46:30] SPEAKER: And at that point,
[46:31] SPEAKER: you're probably better off buying the wired station.
[46:35] SPEAKER: The one thing to note is that the PineSil
[46:38] SPEAKER: doesn't come with a battery.
[46:39] SPEAKER: The HOTO does come with a battery.
[46:40] SPEAKER: You have to provide your own battery for the HOTO,
[46:42] SPEAKER: for the PineSil, or plug it into a USB power source.
[46:46] SPEAKER: - Yeah, yep.
[46:48] SPEAKER: - But every nerd should have a soldering iron.
[46:51] SPEAKER: - Yeah, yeah, that's kind of where I'm at here.
[46:53] SPEAKER: And this is about as entry level as it gets.
[46:55] SPEAKER: Plus you get to run the fun exercise
[46:58] SPEAKER: of updating the firmware,
[46:59] SPEAKER: or rather the operating system on your soldering iron.
[47:04] SPEAKER: 'Cause one of those things run Iron OS,
[47:05] SPEAKER: I believe is what they run.
[47:06] SPEAKER: - I think that's it, yeah.
[47:08] SPEAKER: It's some embedded Linux or something, right?
[47:09] SPEAKER: I can't remember.
[47:10] SPEAKER: - Yeah, I don't know what operating system kernel it is.
[47:13] SPEAKER: And I believe it runs on other irons as well.
[47:16] SPEAKER: It's not just for the PineSil,
[47:17] SPEAKER: 'cause it's not a source project.
[47:19] SPEAKER: - Well, I'm sure people have knocked off
[47:20] SPEAKER: the PineSil at this point.
[47:21] SPEAKER: - Oh, that is for damn sure.
[47:25] SPEAKER: - But speaking of,
[47:26] SPEAKER: but like the thing about it is like the ESP32 projects,
[47:28] SPEAKER: a lot of those you'll end up soldering for
[47:30] SPEAKER: if you get into that.
[47:32] SPEAKER: - Yeah, and also like it's useful to have
[47:35] SPEAKER: if you don't have a soldering iron at all,
[47:36] SPEAKER: it's useful to have in places
[47:37] SPEAKER: that you might use some less robust method
[47:41] SPEAKER: to fix something than a soldering iron.
[47:43] SPEAKER: Like branded, you can like splice wire
[47:45] SPEAKER: and electrical tape it just fine.
[47:46] SPEAKER: Like that typically works.
[47:48] SPEAKER: But if you've got a cheap little iron sitting there,
[47:51] SPEAKER: you can solder the wiring instead, for example,
[47:54] SPEAKER: and still wrap it in tape.
[47:56] SPEAKER: - Yeah, speaking of projects
[47:58] SPEAKER: that would use a soldering iron,
[47:59] SPEAKER: I put the Pimoroni Galactic Unicorn,
[48:01] SPEAKER: which unfortunately when I looked at their shop
[48:04] SPEAKER: as we were getting ready to record this,
[48:06] SPEAKER: they're out of stock right now.
[48:07] SPEAKER: But they do have the other two sizes.
[48:09] SPEAKER: So Pimoroni is an electronics shop,
[48:11] SPEAKER: kind of like an Adafruit or something like that.
[48:13] SPEAKER: And they have these really cool RGB LED grids
[48:18] SPEAKER: that are hooked up to a microcontroller
[48:20] SPEAKER: and you can program to display whatever you want.
[48:23] SPEAKER: So they have wifi and you can connect to them
[48:26] SPEAKER: and use them to show,
[48:29] SPEAKER: I guess you could do a stock ticker if you were boring,
[48:31] SPEAKER: but you can show like your air quality inside your room
[48:33] SPEAKER: if you have a CO2 sensor there.
[48:35] SPEAKER: They have a bunch of headers
[48:36] SPEAKER: so you can hook sensors up to the thing
[48:38] SPEAKER: and then you can build a little case for it,
[48:40] SPEAKER: put it on your wall someplace.
[48:41] SPEAKER: I think they even have battery headers
[48:43] SPEAKER: so you can plug a cheap lithium ion battery into it
[48:47] SPEAKER: and run it for a fairly long time.
[48:48] SPEAKER: So they're really neat.
[48:51] SPEAKER: I've futzed around with the one I bought
[48:54] SPEAKER: quite a bit this year
[48:55] SPEAKER: and haven't decided what I want to commit it to yet.
[48:57] SPEAKER: I kind of have like repotential projects for it
[49:00] SPEAKER: and I can't decide which one I'm gonna put on it, so.
[49:02] SPEAKER: - Yeah.
[49:05] SPEAKER: This doesn't quite fit the category
[49:07] SPEAKER: that I'm about to mention here,
[49:08] SPEAKER: but these kinds of like very low resolution quasi screens
[49:12] SPEAKER: are kind of all over the place.
[49:13] SPEAKER: I feel like the game frame
[49:15] SPEAKER: was sort of the prototypical version of that.
[49:17] SPEAKER: - Yeah, the Jeremy Williams's project.
[49:18] SPEAKER: - And I'm trying to remember what the name of the company is
[49:21] SPEAKER: that knocked that off.
[49:22] SPEAKER: - To fume is the company.
[49:23] SPEAKER: - Yes, to fume.
[49:25] SPEAKER: But there's another one that's come to my attention recently
[49:27] SPEAKER: called the Toonshine.
[49:28] SPEAKER: Have you seen that?
[49:29] SPEAKER: - I haven't seen that one.
[49:31] SPEAKER: - They bill it as explicitly for displaying your album art
[49:34] SPEAKER: of whatever you're listening to.
[49:35] SPEAKER: - Oh, I don't like that.
[49:36] SPEAKER: - But I think like I'm looking at their site.
[49:39] SPEAKER: I mean, they've got like customizable clocks
[49:40] SPEAKER: you can install on it and stuff like that.
[49:42] SPEAKER: So I think it's for more than just that.
[49:43] SPEAKER: Although I am looking at a low resolution point a list photo
[49:48] SPEAKER: of Phil Collins on this like floating screen.
[49:52] SPEAKER: And I say floating cause there's no frame on it.
[49:54] SPEAKER: Like if you look at it head on,
[49:56] SPEAKER: then you can't see any kind of frame around it.
[49:58] SPEAKER: - Is it just like a piece of Lucite looks like or something?
[50:00] SPEAKER: - Well, the edges look like some kind of veneer,
[50:02] SPEAKER: like fake wood or something,
[50:04] SPEAKER: but it's kind of recessed behind the screen.
[50:06] SPEAKER: So it just sort of looks like the,
[50:07] SPEAKER: I assume you could put other stuff on this
[50:09] SPEAKER: besides like just your iTunes artwork or whatever.
[50:12] SPEAKER: - Well, then the other thing is there's a whole host
[50:14] SPEAKER: of projects that do like kind of dashboards for your house
[50:18] SPEAKER: that have like family calendar and weather
[50:20] SPEAKER: and stuff like that.
[50:22] SPEAKER: There's a really neat one called Terminal TRMNL
[50:26] SPEAKER: that you can turn old,
[50:28] SPEAKER: like they have a finished product you can buy.
[50:30] SPEAKER: It's a couple of hundred bucks.
[50:31] SPEAKER: You can plug it into your wifi or whatever,
[50:33] SPEAKER: but then they also will let you run it
[50:35] SPEAKER: on pretty much anything with an oldie ink screen.
[50:37] SPEAKER: So you can either build something yourself
[50:38] SPEAKER: with like an ESP 32 and a screen of your choice,
[50:42] SPEAKER: or you can route an old Kindle or Kobo
[50:45] SPEAKER: or something like that and replace the firmware on that
[50:47] SPEAKER: and put their software on it
[50:48] SPEAKER: and have access to the same exact thing,
[50:50] SPEAKER: which I think is really, really cool.
[50:53] SPEAKER: Especially since those are already touch screens
[50:55] SPEAKER: for the most part.
[50:56] SPEAKER: - Yes, yes, indeed.
[50:58] SPEAKER: - Do you want to talk about better chargers?
[50:59] SPEAKER: I think you and I both have some ideas here, but.
[51:01] SPEAKER: - Yeah, I finally, after years of putting it off,
[51:03] SPEAKER: I finally got around to buying one version of this
[51:06] SPEAKER: and now I'm in the market for more, but the thing I got,
[51:10] SPEAKER: yeah, yes, exactly.
[51:11] SPEAKER: The thing I got a couple of months ago
[51:12] SPEAKER: was just your basic multi-port USB charger,
[51:16] SPEAKER: like wall plug for travel, you know, with folding plug.
[51:19] SPEAKER: And it's just an Anker, Anker, Anker, I still never know.
[51:23] SPEAKER: - Anker is what-
[51:24] SPEAKER: - You're an Anker guy,
[51:26] SPEAKER: but I've heard a lot of people say Anker too,
[51:27] SPEAKER: and I always hem and haw about it.
[51:29] SPEAKER: No one should ever ask me how to pronounce something.
[51:31] SPEAKER: We've established this.
[51:32] SPEAKER: - Fair, that is yes, that is known.
[51:34] SPEAKER: - My daughter gave me grief for that the other day.
[51:36] SPEAKER: - What?
[51:37] SPEAKER: - It came up on her YouTube feed and she saw the clip.
[51:39] SPEAKER: - She wasn't even alive when that happened, was she?
[51:41] SPEAKER: - No, she was far, well,
[51:43] SPEAKER: no, she would have been negative two,
[51:44] SPEAKER: I think at that point, but yeah.
[51:47] SPEAKER: Yeah, she was like, she was like,
[51:48] SPEAKER: I said, I said executable someplace and she was like,
[51:51] SPEAKER: don't you mean the other?
[51:52] SPEAKER: I was like, how do you know this?
[51:53] SPEAKER: - Wow.
[51:54] SPEAKER: - She was like, mom told me,
[51:54] SPEAKER: and then it came up on her YouTube.
[51:56] SPEAKER: - That's some deep dad lore.
[51:58] SPEAKER: - It was, yeah.
[52:00] SPEAKER: - Anyway.
[52:01] SPEAKER: - Anyway, yeah.
[52:02] SPEAKER: - Yeah, so I can, I could see it, but yeah.
[52:03] SPEAKER: So I bought, it's just a,
[52:05] SPEAKER: mine is just a basic little like 70 watt.
[52:07] SPEAKER: I think it's two USB-C and one USB-A.
[52:10] SPEAKER: It's not super fancy.
[52:11] SPEAKER: - Okay.
[52:12] SPEAKER: - You can get way bigger ones that do like,
[52:15] SPEAKER: I think they used to cap out at 200 Watts,
[52:18] SPEAKER: but I think they go up way past that even now.
[52:20] SPEAKER: - Do gaming laptops on now is my understanding.
[52:22] SPEAKER: - Yeah, and then you want a gallium nitride,
[52:24] SPEAKER: one of those which runs cooler and is smaller.
[52:27] SPEAKER: - More efficient, yeah.
[52:28] SPEAKER: - So I got that travel one.
[52:30] SPEAKER: - Okay.
[52:31] SPEAKER: - And it was such a nice improvement when I travel
[52:33] SPEAKER: to be able to just plug everything into one brick.
[52:35] SPEAKER: This is not quite the same use case,
[52:36] SPEAKER: but kind of the same vein.
[52:38] SPEAKER: I now want a desktop charger,
[52:40] SPEAKER: which is another one I've kind of been putting off
[52:42] SPEAKER: for two or three years of thinking like,
[52:43] SPEAKER: ah, it'd be nice to have one of those,
[52:45] SPEAKER: but then I just keep using this MacBook charger anyway.
[52:47] SPEAKER: - Yeah.
[52:48] SPEAKER: - But that only has one port on it.
[52:50] SPEAKER: - Yeah.
[52:51] SPEAKER: - And so being able to charge like four to six,
[52:53] SPEAKER: I mean, how often do you need to actually charge
[52:55] SPEAKER: six things at once?
[52:56] SPEAKER: - Maybe not very, but they make, again,
[53:02] SPEAKER: desktop chargers that go up to 200 or way more watts
[53:05] SPEAKER: at this point.
[53:06] SPEAKER: And you can get like four USB-C, two A or whatever,
[53:10] SPEAKER: and you can run like a MacBook or you can run a laptop.
[53:13] SPEAKER: And if you have one, like in my case,
[53:15] SPEAKER: I have wireless keyboard and mouse.
[53:16] SPEAKER: So I could like run a laptop, charge my input devices,
[53:20] SPEAKER: charge, I don't know, this play date
[53:22] SPEAKER: that I've got sitting here on my desk
[53:23] SPEAKER: that I kind of use mostly as a desk clock.
[53:25] SPEAKER: You can charge a lot of stuff at one time.
[53:28] SPEAKER: - Well, the thing that I've found,
[53:30] SPEAKER: so I go the other way and I tend,
[53:32] SPEAKER: most of my stuff with the exception of my laptop
[53:34] SPEAKER: will work fine on a 45 watt charger.
[53:36] SPEAKER: So I have kind of started putting those all over.
[53:40] SPEAKER: Like I have one beside my bed that I can plug in
[53:42] SPEAKER: the Steam Deck or laptop or whatever when I'm sitting there
[53:45] SPEAKER: and I like, sometimes I like to lay in bed and work.
[53:49] SPEAKER: I have one that is behind the couch that I have snaked up
[53:52] SPEAKER: through the gap between the bottom and the top of the couch.
[53:55] SPEAKER: So there's the cord just between the two couch cushions
[53:58] SPEAKER: when I wanna plug something in, which is a little gauche.
[54:01] SPEAKER: And I think maybe my wife's not the biggest fan
[54:03] SPEAKER: except for I see her using it sometimes.
[54:04] SPEAKER: I'm like, yeah, this is convenient.
[54:08] SPEAKER: - And just to reiterate,
[54:11] SPEAKER: you said between the couch cushions?
[54:13] SPEAKER: - So, you know how the couch is like two pieces,
[54:15] SPEAKER: there's like a back and then the bottom
[54:17] SPEAKER: and there's a little bit of a gap between those two.
[54:20] SPEAKER: So it goes up the crack under behind the sofa
[54:24] SPEAKER: and then the wire is between the two couch cushions.
[54:26] SPEAKER: You just jam your finger down there
[54:27] SPEAKER: and grab the wire and plug it in.
[54:29] SPEAKER: - I was picturing the end of the cable
[54:31] SPEAKER: sticking out all the time.
[54:32] SPEAKER: - No, no, no, it's just out.
[54:33] SPEAKER: Look, we keep it hidden when we don't need it.
[54:36] SPEAKER: - That's fair.
[54:38] SPEAKER: I think there is furniture with USB charging
[54:40] SPEAKER: built into it these days as well, but yeah, that's yeah.
[54:43] SPEAKER: - I don't think that would pass muster.
[54:46] SPEAKER: I love a good nightstand charger.
[54:51] SPEAKER: I pared down the things that are on my nightstand usually
[54:53] SPEAKER: to a phone, a pair of AirPods and a watch.
[54:57] SPEAKER: And I bought an Anker MagGo 3-in-1 Chi2 charger last year.
[55:03] SPEAKER: - Say that three times fast.
[55:05] SPEAKER: - Anker MagGo 3-in-1 Chi2, Anker MagGo 3-in-1 Chi2.
[55:09] SPEAKER: - They're not paying for this.
[55:10] SPEAKER: - Oh yeah, that's right.
[55:12] SPEAKER: But anyway, I bought that.
[55:13] SPEAKER: It's not like the fastest charger.
[55:15] SPEAKER: They have a whole line that's fancier than that
[55:17] SPEAKER: that does like temperature control on your charging
[55:19] SPEAKER: so that your stuff doesn't get too hot.
[55:20] SPEAKER: - Oh wow, see that might actually get me back on board
[55:23] SPEAKER: with wireless charging again,
[55:24] SPEAKER: which I have mostly moved away from.
[55:26] SPEAKER: - The phone should do that, man.
[55:27] SPEAKER: Anyway. - You're not wrong.
[55:29] SPEAKER: You're definitely not wrong.
[55:30] SPEAKER: I do have some concerns about that.
[55:32] SPEAKER: Even wired charging, I wonder if they are subjecting
[55:34] SPEAKER: themselves to much heat.
[55:35] SPEAKER: - They are, yes.
[55:37] SPEAKER: But also the price difference on the charger
[55:41] SPEAKER: versus the price of replacing the battery,
[55:44] SPEAKER: it doesn't make sense to pay for the extra 150 bucks
[55:46] SPEAKER: for the charger that does the temperature sensor, anyway.
[55:49] SPEAKER: - Theoretically, you could use the charger
[55:50] SPEAKER: across multiple devices, but anyway.
[55:52] SPEAKER: - But also by the time you pay that off,
[55:55] SPEAKER: they're gonna have upgraded the Qi charging standard.
[55:58] SPEAKER: It'll be faster and that thing will be obsolete.
[55:59] SPEAKER: Anyway, it doesn't matter.
[56:00] SPEAKER: - Yeah, to be clear, you're talking about
[56:02] SPEAKER: one of these little like podium chargers
[56:04] SPEAKER: that will take like your earbud case,
[56:07] SPEAKER: your watch and your phone kind of all on one thing.
[56:09] SPEAKER: - And importantly, it includes the dongle for the watch
[56:13] SPEAKER: 'cause a lot of the cheap ones
[56:15] SPEAKER: have like a wired pass-through thing
[56:16] SPEAKER: that you have to like snake your existing charger through.
[56:19] SPEAKER: I didn't wanna deal with that.
[56:21] SPEAKER: So this one's small enough that if I'm going someplace
[56:23] SPEAKER: for more than like a night or two,
[56:25] SPEAKER: I'll chuck it in the bag 'cause it's actually not that big.
[56:27] SPEAKER: And it means you only need one plug to charge it,
[56:30] SPEAKER: which is nice.
[56:31] SPEAKER: It does everything off of a like 25 watt charger, I think.
[56:35] SPEAKER: And it was 60 bucks, which is the right price to me
[56:38] SPEAKER: for something like that.
[56:38] SPEAKER: 60 or 70 bucks is where it is.
[56:40] SPEAKER: - That seems like that's in the range
[56:42] SPEAKER: for a convenience thing.
[56:44] SPEAKER: - Yeah, and it means that there's not like three wires
[56:47] SPEAKER: on my nightstand, it's just one thing that sits there
[56:50] SPEAKER: and it's much easier.
[56:52] SPEAKER: - It's right next to my glasses nose.
[56:53] SPEAKER: - Yeah, yep.
[56:55] SPEAKER: I put a book on here.
[56:57] SPEAKER: - Ooh, I like reading.
[56:58] SPEAKER: - Which is, I mean, this is one of those things
[56:59] SPEAKER: where it's very subject to taste, of course.
[57:02] SPEAKER: But it is a book I have in my queue at some point,
[57:05] SPEAKER: which is "Steve Jobs in Exile."
[57:07] SPEAKER: - Ooh.
[57:08] SPEAKER: - Which have I talked about that on here before?
[57:09] SPEAKER: I have not read it yet.
[57:10] SPEAKER: I can't endorse it, but it's certainly-
[57:11] SPEAKER: - Is this about the next days?
[57:12] SPEAKER: - Yes, this is about him after he got fired from Apple
[57:16] SPEAKER: and before he got brought back to Apple, basically.
[57:18] SPEAKER: It is-
[57:19] SPEAKER: - Okay, that's an interesting time.
[57:20] SPEAKER: - Yeah, we talk a lot about the old,
[57:22] SPEAKER: like a big iron Unix companies
[57:24] SPEAKER: and how formative that era of computing was.
[57:27] SPEAKER: And that feels like, out of all of those,
[57:29] SPEAKER: I mean, there's SGI, there's Sun,
[57:31] SPEAKER: there's, I mean, there's a bunch of others,
[57:32] SPEAKER: Hewlett Packard and stuff.
[57:33] SPEAKER: But like, I feel like Next has not necessarily gotten
[57:37] SPEAKER: as much of the deep dive investigative reporting
[57:39] SPEAKER: as you would hope.
[57:40] SPEAKER: Or maybe the bigger thing is that Jobs
[57:42] SPEAKER: is such a big figure, like a larger than life figure
[57:44] SPEAKER: and Apple is like, sucks all the air out of the room
[57:47] SPEAKER: or, you know, dominates the conversation.
[57:50] SPEAKER: - Yeah, Next wasn't successful, right?
[57:51] SPEAKER: Except that they sold to Apple.
[57:53] SPEAKER: - Yeah, I mean, yeah, yeah.
[57:56] SPEAKER: Considering that they were required by Apple
[57:58] SPEAKER: and that they, like the people that drove Next
[58:00] SPEAKER: kind of went on to take over Apple
[58:02] SPEAKER: and to find everything Apple did from there on out.
[58:04] SPEAKER: I mean, you could say they were successful in that respect,
[58:05] SPEAKER: but they were not financially successful, no.
[58:08] SPEAKER: - They didn't sell a lot of computers, I guess.
[58:10] SPEAKER: - Not remotely, no.
[58:12] SPEAKER: Like they made really amazingly capable, beautiful computers
[58:15] SPEAKER: that almost nobody bought.
[58:16] SPEAKER: - Yeah, 'cause, yeah.
[58:17] SPEAKER: - But a large number of the few people
[58:19] SPEAKER: who did buy the computers
[58:20] SPEAKER: made some pretty damn important stuff,
[58:22] SPEAKER: such as the World Wide Web.
[58:24] SPEAKER: - Yeah.
[58:25] SPEAKER: - Or Quake.
[58:26] SPEAKER: - Quake, yeah.
[58:26] SPEAKER: - Doom and Quake developed on the, yeah, like, so.
[58:29] SPEAKER: Anyway, like the Next hardware is fascinating to me
[58:32] SPEAKER: and like, I don't know a ton about this
[58:34] SPEAKER: and I don't know how much the book gets into this.
[58:36] SPEAKER: I don't know how much they get into like software development
[58:37] SPEAKER: versus if this is more about business and personality,
[58:40] SPEAKER: but like the, like object oriented stuff
[58:43] SPEAKER: that Next was doing on the software side
[58:45] SPEAKER: and the way they were handling networking
[58:46] SPEAKER: and a lot of the stuff about Next Step, their operating system
[58:49] SPEAKER: was like way ahead of its time as well.
[58:52] SPEAKER: It's just a period of computing history
[58:54] SPEAKER: that I think is a bit underexplored
[58:57] SPEAKER: that I'm super interested to find out more about.
[59:00] SPEAKER: - I'll definitely put that in my Libby queue.
[59:01] SPEAKER: That sounds great.
[59:02] SPEAKER: - Yeah, and the author, I missed it, of course,
[59:04] SPEAKER: but the author did a talk at the Computer History Museum
[59:07] SPEAKER: back in, I think this book came out in May, roughly.
[59:11] SPEAKER: And he did like a, he did a talk there
[59:12] SPEAKER: with some Next luminaries were in attendance.
[59:16] SPEAKER: So I think it's probably like endorsed by,
[59:19] SPEAKER: I recognize some of the names that showed up
[59:21] SPEAKER: to be on the panel without having to look them up.
[59:24] SPEAKER: They were that prominent.
[59:26] SPEAKER: - Is that recorded someplace?
[59:27] SPEAKER: - I think it might be out there somewhere now.
[59:30] SPEAKER: - Oh, cool, I would watch that, that sounds great.
[59:32] SPEAKER: - Yeah, but I need to make time to read that book
[59:34] SPEAKER: and hopefully some other people might enjoy it too.
[59:36] SPEAKER: - Next is fascinating, even if, you know,
[59:39] SPEAKER: even if their success was becoming OS 10, right?
[59:41] SPEAKER: - Yeah, yes.
[59:44] SPEAKER: - I have this MVAVE synth, the FM1, it's, this is--
[59:49] SPEAKER: - Can you spell that?
[59:50] SPEAKER: That sounds weird coming out of the mouth.
[59:52] SPEAKER: - It's M dash V-A-V-E space FM1.
[59:57] SPEAKER: - Yes, MVAVE.
[59:58] SPEAKER: - MVAVE.
[59:59] SPEAKER: You can buy it at Walmart now, it's the thing in the US.
[1:00:02] SPEAKER: You don't have to buy it from AliExpress anymore.
[1:00:03] SPEAKER: - Oh, really?
[1:00:05] SPEAKER: So I had not even heard of these.
[1:00:06] SPEAKER: - So this has been sweeping YouTube electronic music channels
[1:00:12] SPEAKER: and it's started to break containment.
[1:00:13] SPEAKER: It's a, basically it's a little user programmable synthesizer
[1:00:18] SPEAKER: but somebody wrote open source firmware for it early on,
[1:00:21] SPEAKER: a couple people did, that let you do other things with it
[1:00:25] SPEAKER: than the default firmware.
[1:00:26] SPEAKER: So there's like, if you go to the FirmwareHub.com,
[1:00:29] SPEAKER: there's a bazillion different firmwares for the thing
[1:00:31] SPEAKER: that do everything from like turn it into a jam box
[1:00:35] SPEAKER: to you can hook a microphone up to it and make it a sampler.
[1:00:39] SPEAKER: You can use it as a MIDI controller for your PC.
[1:00:41] SPEAKER: I mean, I think you could do that
[1:00:42] SPEAKER: with the default firmware in fairness.
[1:00:44] SPEAKER: But then people have also modeled other classic synthesizers.
[1:00:48] SPEAKER: You can like, there's one that sounds like a Moog.
[1:00:50] SPEAKER: There's one that sounds like whatever Vangelis used
[1:00:52] SPEAKER: to make the Blade Runner soundtrack.
[1:00:54] SPEAKER: There's Daft Punk stuff.
[1:00:55] SPEAKER: There's like, and like, and it's all USB HID programmable.
[1:01:00] SPEAKER: - Oh, that's cool.
[1:01:01] SPEAKER: - So you just plug it into you,
[1:01:03] SPEAKER: like you load that website up in Chrome,
[1:01:05] SPEAKER: you plug it in, you can dump a new firmware down
[1:01:06] SPEAKER: in like 45 seconds.
[1:01:08] SPEAKER: - I have scrolled down.
[1:01:09] SPEAKER: I'm looking at the available firmwares.
[1:01:11] SPEAKER: I have made it to Fart Machine One.
[1:01:13] SPEAKER: - I downloaded the Fart Machine One.
[1:01:14] SPEAKER: It's pretty good.
[1:01:15] SPEAKER: There's a lot of, it's, look, whoever did that
[1:01:17] SPEAKER: had done some dietary crimes to sample those sounds.
[1:01:22] SPEAKER: But it's like, it's 65 bucks is the other thing.
[1:01:28] SPEAKER: - All right, that's definitely in like sort of,
[1:01:31] SPEAKER: I don't want to say gag gift territory exactly,
[1:01:33] SPEAKER: but it's a novelty, it's like novelty gift territory.
[1:01:35] SPEAKER: - Yeah, like if I had a $50 white elephant gift
[1:01:38] SPEAKER: for a $50 Secret Santa gift for my workplace.
[1:01:42] SPEAKER: Actually at Walmart right now, it's 50 bucks, 48.99.
[1:01:46] SPEAKER: So you could get under a $50 Secret Santa gift for this.
[1:01:52] SPEAKER: It comes in a bunch of different colors.
[1:01:54] SPEAKER: People are buying like four or five of them,
[1:01:55] SPEAKER: putting different firmwares on them
[1:01:56] SPEAKER: and hooking them into their tool chain.
[1:01:58] SPEAKER: - Wow, that's also a good idea.
[1:02:00] SPEAKER: There are so many firmwares for this thing.
[1:02:02] SPEAKER: It is like dizzying.
[1:02:04] SPEAKER: - It's kind of, it's software eating a hardware space
[1:02:07] SPEAKER: that hardware has typically not done before.
[1:02:11] SPEAKER: - Okay.
[1:02:12] SPEAKER: - And there's like five new firmwares
[1:02:13] SPEAKER: coming out every day for it right now
[1:02:14] SPEAKER: 'cause it's relatively easy to work.
[1:02:16] SPEAKER: And I think that a lot of them are vibe coded,
[1:02:18] SPEAKER: but it seems fine in this context.
[1:02:20] SPEAKER: So maybe not, I don't know.
[1:02:23] SPEAKER: It seems like it's really relatively straightforward
[1:02:25] SPEAKER: to make a new firmware for it though.
[1:02:27] SPEAKER: It's very cool.
[1:02:28] SPEAKER: It's fun noodling with, I asked a composer friend
[1:02:31] SPEAKER: if he had messed with it yet and he was like, no,
[1:02:33] SPEAKER: but I'm in a group chat with a bunch of other dads,
[1:02:35] SPEAKER: including some mutual friends of ours
[1:02:37] SPEAKER: that we didn't realize were mutuals.
[1:02:38] SPEAKER: And they were like, yeah, they're all,
[1:02:40] SPEAKER: everybody's getting into it.
[1:02:43] SPEAKER: I think it fits under the,
[1:02:46] SPEAKER: hey, you can get this delivered by drone from Walmart size
[1:02:49] SPEAKER: if you're in one of the covered areas.
[1:02:51] SPEAKER: - I see.
[1:02:52] SPEAKER: - Yeah.
[1:02:52] SPEAKER: - Yeah, this is fascinating.
[1:02:53] SPEAKER: I had no idea this even existed.
[1:02:55] SPEAKER: That's really neat.
[1:02:56] SPEAKER: - Well, if you search for it on YouTube,
[1:02:58] SPEAKER: it's going to dominate your YouTube feed for a little bit.
[1:03:00] SPEAKER: So be wary.
[1:03:01] SPEAKER: - I would believe that.
[1:03:04] SPEAKER: I wrote down a nicer microphone and this is obviously,
[1:03:06] SPEAKER: I mean, we record podcasts for a living.
[1:03:08] SPEAKER: So we have good microphones.
[1:03:10] SPEAKER: This is not something we need,
[1:03:11] SPEAKER: but it is something we have experience with.
[1:03:13] SPEAKER: - It's really nice to spend time,
[1:03:15] SPEAKER: whether it's a video call or playing games
[1:03:19] SPEAKER: or something like that with a friend
[1:03:20] SPEAKER: who has a nice microphone,
[1:03:21] SPEAKER: it's a gift from you for the rest of them.
[1:03:23] SPEAKER: - Yes, the first bullet point I wrote here is
[1:03:25] SPEAKER: be the envy of their friends that you play games with.
[1:03:27] SPEAKER: And obviously, if you spend a lot of time playing games
[1:03:30] SPEAKER: with people you know, or do a lot of calls for work or both,
[1:03:34] SPEAKER: like I probably have lost count of the number of times
[1:03:39] SPEAKER: that I've gotten on such scenarios,
[1:03:41] SPEAKER: such calls with my work hardware
[1:03:44] SPEAKER: and had people like kind of go, whoa,
[1:03:46] SPEAKER: either from the look of the microphone
[1:03:47] SPEAKER: or the sound of it or both.
[1:03:49] SPEAKER: - Yeah.
[1:03:50] SPEAKER: - And you don't have to spend the money
[1:03:51] SPEAKER: that we've spent on these XLR setups
[1:03:53] SPEAKER: to have really good sound these days.
[1:03:55] SPEAKER: Like when I was, in fact,
[1:03:56] SPEAKER: when my Yeti died a couple months ago when I was back home
[1:03:59] SPEAKER: and I had to buy a new mic pretty quickly,
[1:04:01] SPEAKER: I looked around at a fair number of recommendations
[1:04:04] SPEAKER: and like the Rode PodMic is one that came up quite a bit.
[1:04:08] SPEAKER: - Mm-hmm.
[1:04:09] SPEAKER: - I think unless you're going to become
[1:04:11] SPEAKER: a professional singer or podcaster or something,
[1:04:14] SPEAKER: you probably don't need like XLR
[1:04:16] SPEAKER: with a separate interface or whatever.
[1:04:17] SPEAKER: You should probably just get a USB mic.
[1:04:19] SPEAKER: - Well-
[1:04:20] SPEAKER: - But the PodMic is a USB mic for under 200 bucks
[1:04:22] SPEAKER: that seems like it is quite highly recommended
[1:04:26] SPEAKER: in a lot of places that I looked.
[1:04:27] SPEAKER: - So yeah, we, PC World had a couple of kits
[1:04:30] SPEAKER: that they sent to their contributors
[1:04:32] SPEAKER: and one of them had a PodMic, a couple of them
[1:04:34] SPEAKER: have Shure MV7 pluses.
[1:04:35] SPEAKER: - Yeah, there's definitely other companies
[1:04:38] SPEAKER: that make good USB mics
[1:04:39] SPEAKER: in the kind of $200 range these days or even less.
[1:04:42] SPEAKER: I see some like budget picks out there
[1:04:44] SPEAKER: for like under a hundred bucks
[1:04:45] SPEAKER: that are kind of like dark horse contenders as well.
[1:04:48] SPEAKER: - Yeah, so the Rode PodMic's 200 bucks, it's fantastic.
[1:04:51] SPEAKER: The Shure MV7+ was the,
[1:04:53] SPEAKER: I think that's what you ended up getting, right?
[1:04:55] SPEAKER: - That's what I got back home, yeah.
[1:04:56] SPEAKER: - It's 255 usually and it's fantastic.
[1:04:59] SPEAKER: And I think it also has XLR and USB, so you can change, right?
[1:05:03] SPEAKER: - That's why I got that one,
[1:05:04] SPEAKER: was that I can use it with an interface later if I want.
[1:05:07] SPEAKER: - So like most of these mics,
[1:05:08] SPEAKER: if you want to have an upgrade path, you're kind of hosed.
[1:05:11] SPEAKER: The reason you want to use XLR,
[1:05:13] SPEAKER: like if you're a musician,
[1:05:13] SPEAKER: you probably want to think about XLR
[1:05:15] SPEAKER: because it's nice to be able to record the instrument
[1:05:17] SPEAKER: and the voice at the same time on the same interface
[1:05:19] SPEAKER: so everything stays in time.
[1:05:20] SPEAKER: If you're doing like one on a USB microphone
[1:05:22] SPEAKER: and one on a USB interface,
[1:05:24] SPEAKER: then that sometimes can cause problems.
[1:05:27] SPEAKER: Wirecutter recommends a microphone I haven't actually used,
[1:05:30] SPEAKER: but it's the MAONO, M-A-O-N-O-P-D 200W,
[1:05:34] SPEAKER: which is about a hundred bucks.
[1:05:35] SPEAKER: - Yeah, I've never heard of that company before.
[1:05:37] SPEAKER: - Neither have I, but the review was convincing
[1:05:40] SPEAKER: and the person who wrote the review,
[1:05:41] SPEAKER: somebody whose work I've followed and trust for a long time.
[1:05:44] SPEAKER: - Yeah, I mean, there are like a lot of these companies
[1:05:45] SPEAKER: have sprung up, it feels like.
[1:05:47] SPEAKER: There are a lot of options, I guess I should say.
[1:05:49] SPEAKER: Kind of like the OLED monitor thing,
[1:05:50] SPEAKER: like microphones also got cheap and good.
[1:05:53] SPEAKER: - Yeah, it's remarkable.
[1:05:54] SPEAKER: Like when we started out in 2010
[1:05:57] SPEAKER: and I bought my first mic for home,
[1:05:59] SPEAKER: I bought an AT2030, I think, or 2020,
[1:06:02] SPEAKER: which was like $135 at the time
[1:06:05] SPEAKER: and then another hundred bucks for an XLR interface
[1:06:07] SPEAKER: and all that stuff.
[1:06:08] SPEAKER: And now for less than what I paid for my MOTU M4
[1:06:12] SPEAKER: USB to XLR kind of interface,
[1:06:14] SPEAKER: you can get a really nice USB mic.
[1:06:16] SPEAKER: And it also kind of, like a lot of them have stuff built in
[1:06:19] SPEAKER: that kind of smooths the rough edges off of audio.
[1:06:23] SPEAKER: So they'll like if the limiter is built in
[1:06:24] SPEAKER: or compressor is built in when you're using it,
[1:06:26] SPEAKER: which is what the Rode does.
[1:06:28] SPEAKER: - Yeah, I mean, the value of that stuff
[1:06:30] SPEAKER: cannot be overstated if you don't like no audio processing
[1:06:34] SPEAKER: or don't want to mess with it yourself.
[1:06:35] SPEAKER: - It's definitely easier to get your feet wet there
[1:06:38] SPEAKER: than it is to jump in the deep end with a big XLR setup.
[1:06:42] SPEAKER: It's going to cost you 500 or $1,000.
[1:06:44] SPEAKER: - Yeah, yeah.
[1:06:45] SPEAKER: And a great YouTube channel for microphone reviews
[1:06:48] SPEAKER: is EposVox.
[1:06:49] SPEAKER: - Oh yeah, they're fantastic.
[1:06:50] SPEAKER: - EposVox, although I'm not sure
[1:06:54] SPEAKER: they're still doing reviews as much as they used to,
[1:06:56] SPEAKER: but they have a ton of archived reviews
[1:06:58] SPEAKER: of different recent models.
[1:07:00] SPEAKER: - The nice thing about microphones
[1:07:02] SPEAKER: is that they don't change all that often.
[1:07:05] SPEAKER: - Yeah.
[1:07:06] SPEAKER: - The microphone that we use has been around
[1:07:07] SPEAKER: for 50 or 60 years at this point
[1:07:09] SPEAKER: and is essentially unchanged.
[1:07:10] SPEAKER: So like-
[1:07:11] SPEAKER: - Yes, this Elektra voice that I use
[1:07:13] SPEAKER: was around in the 60s and is basically identical now.
[1:07:17] SPEAKER: - On the audio tip, I love a wireless headset.
[1:07:20] SPEAKER: It's a real upgrade in terms of comfort
[1:07:22] SPEAKER: and kind of convenience over a wired headset
[1:07:27] SPEAKER: if you're used to a wired headset.
[1:07:29] SPEAKER: - So what connectivity do you use?
[1:07:30] SPEAKER: 'Cause I've had headsets that are nice on the headset end,
[1:07:35] SPEAKER: like the sound of them, the fit,
[1:07:37] SPEAKER: kind of the whole fit and finish of them,
[1:07:39] SPEAKER: but they use Bluetooth.
[1:07:41] SPEAKER: And so you're always at the mercy
[1:07:43] SPEAKER: of the shittiness of Bluetooth.
[1:07:44] SPEAKER: Are you using like 2.4 gigahertz
[1:07:46] SPEAKER: with a dongle or something?
[1:07:48] SPEAKER: - So yeah, this one has a box
[1:07:49] SPEAKER: and it uses a proprietary radio to talk to the headset.
[1:07:53] SPEAKER: - That sounds way better.
[1:07:54] SPEAKER: - And so there's multiple different ways you could do this.
[1:07:57] SPEAKER: Some of them are just like a little USB dongle
[1:07:59] SPEAKER: that you plug in and then that'll beam the stuff
[1:08:02] SPEAKER: over whatever frequency they chose.
[1:08:04] SPEAKER: The one that I picked,
[1:08:06] SPEAKER: which is the SteelSeries Arctis Nova Pro,
[1:08:10] SPEAKER: has two batteries you can hotswap.
[1:08:12] SPEAKER: I just did that a minute ago while Brad was talking.
[1:08:15] SPEAKER: And it drops for like eight seconds
[1:08:16] SPEAKER: and then picks back up basically
[1:08:18] SPEAKER: when you unplug the battery.
[1:08:20] SPEAKER: It also has analog in.
[1:08:22] SPEAKER: So you can plug it in via USB if you wanna use USB mode,
[1:08:25] SPEAKER: but I just have the line out for my mixer coming into it.
[1:08:28] SPEAKER: So I get, you get a tiny bit more latency
[1:08:33] SPEAKER: than you would get with a non wireless.
[1:08:34] SPEAKER: - That was my question.
[1:08:35] SPEAKER: - But not so much that it sounds reverby or weird
[1:08:38] SPEAKER: when you hear your voice in your head
[1:08:40] SPEAKER: and in the headphones at the same time.
[1:08:41] SPEAKER: Like it was a little bit of,
[1:08:45] SPEAKER: it took a little bit of getting used to.
[1:08:46] SPEAKER: So it's like, you may or may not do that
[1:08:48] SPEAKER: if you have a more complicated audio setup.
[1:08:50] SPEAKER: But if you just mostly play games over USB with one PC,
[1:08:54] SPEAKER: it's the USB part worked fine.
[1:08:56] SPEAKER: The battery, like the little dock has a place
[1:08:59] SPEAKER: for the battery to slide in and out and charge.
[1:09:01] SPEAKER: So one can be charging while you have the other
[1:09:02] SPEAKER: in your headset.
[1:09:03] SPEAKER: And it has a USB-C wired mode
[1:09:06] SPEAKER: if you wanna just use that instead of the wireless mode.
[1:09:10] SPEAKER: The one knock against them is
[1:09:12] SPEAKER: that they're a little delicate.
[1:09:13] SPEAKER: You wanna be, if you do get this for someone,
[1:09:15] SPEAKER: you wanna recommend that they be careful with them
[1:09:17] SPEAKER: 'cause they tend to break at the place that the headphones,
[1:09:20] SPEAKER: the ear cups touch the headband.
[1:09:24] SPEAKER: But it's like, I think when I bought this, it was 300 bucks.
[1:09:27] SPEAKER: Now they're down to 230 is what I saw it at
[1:09:29] SPEAKER: when I was looking at prices.
[1:09:30] SPEAKER: And it's an enormous, enormous upgrade.
[1:09:33] SPEAKER: There are also, if you don't need the audio in,
[1:09:36] SPEAKER: there are much less expensive options.
[1:09:37] SPEAKER: You get basically the same headset with a USB,
[1:09:41] SPEAKER: with just the USB dongle and not have the second battery
[1:09:43] SPEAKER: and all that stuff for like closer to 100, 100 bucks.
[1:09:48] SPEAKER: - Just whatever you do, for God's sake,
[1:09:49] SPEAKER: don't buy somebody a Bluetooth headset.
[1:09:52] SPEAKER: - No, if you're playing games, don't use Bluetooth for that.
[1:09:55] SPEAKER: If you're just listening to music, it's fine, right?
[1:09:56] SPEAKER: I really don't have a problem with it,
[1:09:58] SPEAKER: but playing games, you want the lower latency.
[1:10:01] SPEAKER: - Yeah. - And that's important.
[1:10:02] SPEAKER: - Yep, I think that concludes the regular stuff we've got.
[1:10:06] SPEAKER: - Okay.
[1:10:07] SPEAKER: - I did write one other thing.
[1:10:08] SPEAKER: - You have a stretch goal here.
[1:10:09] SPEAKER: I didn't think we were doing stretch goals.
[1:10:11] SPEAKER: - I wrote down a stretch goal.
[1:10:12] SPEAKER: This is entirely for me.
[1:10:14] SPEAKER: - Okay.
[1:10:15] SPEAKER: - Nobody else should buy this for a loved one.
[1:10:17] SPEAKER: In fact, I don't think you can buy this.
[1:10:20] SPEAKER: I can't buy it.
[1:10:22] SPEAKER: The BioStar B-I-W-C-L dash P-A-T.
[1:10:26] SPEAKER: - I didn't click on this just so I could see what it was
[1:10:28] SPEAKER: when we were doing it.
[1:10:29] SPEAKER: But wow, that is a 90s ass motherboard right there.
[1:10:32] SPEAKER: - So you might note that we are on BioStar Industrial.
[1:10:37] SPEAKER: This is their industrial PC site.
[1:10:40] SPEAKER: - Okay.
[1:10:42] SPEAKER: This is my router.
[1:10:44] SPEAKER: - Oh.
[1:10:45] SPEAKER: - I mean, it's not, 'cause I can't buy it,
[1:10:46] SPEAKER: 'cause you can't buy it.
[1:10:48] SPEAKER: This is for volume purchasing for companies to buy
[1:10:51] SPEAKER: and make their own enclosures for and resell.
[1:10:53] SPEAKER: - Their website's pretty good.
[1:10:54] SPEAKER: It says power the edge.
[1:10:56] SPEAKER: - Yeah, so this is a Wildcat Lake based little,
[1:11:00] SPEAKER: I guess you'd call it an SBC.
[1:11:01] SPEAKER: I don't actually have a good sense of...
[1:11:03] SPEAKER: Again, I just want to reiterate for the nth time here.
[1:11:07] SPEAKER: - Not a real thing.
[1:11:08] SPEAKER: - Not a serious recommendation.
[1:11:09] SPEAKER: This is what I want for Christmas.
[1:11:10] SPEAKER: But again, I can't just like...
[1:11:13] SPEAKER: There's no buy link here.
[1:11:14] SPEAKER: There's an inquiry button.
[1:11:15] SPEAKER: It's that kind of thing.
[1:11:16] SPEAKER: It's like you have to inquire with their sales department
[1:11:18] SPEAKER: about how many hundreds of these you're willing to buy
[1:11:21] SPEAKER: as a business.
[1:11:22] SPEAKER: - Like the, hey, where would you want to put this in?
[1:11:25] SPEAKER: It has like an industrial looking machine
[1:11:27] SPEAKER: and then it's a cutaway view of it.
[1:11:29] SPEAKER: And there's like, oh look, here's our little computer.
[1:11:31] SPEAKER: It's 148 millimeters by 102 millimeters.
[1:11:34] SPEAKER: It'll hardly take up any space
[1:11:35] SPEAKER: inside your industrial equipment.
[1:11:37] SPEAKER: - It's everything I want for a Linux router.
[1:11:40] SPEAKER: It's literally everything.
[1:11:41] SPEAKER: Like I am the kind of lunatic who imagines what I want
[1:11:46] SPEAKER: and then goes and looks for it
[1:11:48] SPEAKER: as opposed to like going and seeing what's available
[1:11:50] SPEAKER: and choosing from the actual options.
[1:11:53] SPEAKER: So like I knew, like for example,
[1:11:55] SPEAKER: this is a Wildcat Lake based thing.
[1:11:57] SPEAKER: You can just turn the podcast off
[1:11:59] SPEAKER: if this is too out there for you at this point.
[1:12:01] SPEAKER: - Don't turn the podcast off.
[1:12:03] SPEAKER: - I don't want a core 304,
[1:12:05] SPEAKER: which is what most of the Wildcat Lakes are out there
[1:12:07] SPEAKER: in various boxes because that has an NPU in it
[1:12:10] SPEAKER: and only one performance core.
[1:12:12] SPEAKER: No use for a performer,
[1:12:13] SPEAKER: I'm sorry, for an NPU in a router.
[1:12:15] SPEAKER: - You're not gonna neural net your routing, why not?
[1:12:19] SPEAKER: - I don't need tops in a router.
[1:12:20] SPEAKER: I need two PCORs rather than one.
[1:12:22] SPEAKER: So this thing offers the option of a 305,
[1:12:24] SPEAKER: which has two PCORs and no NPU.
[1:12:28] SPEAKER: It has four comport headers.
[1:12:30] SPEAKER: - Brad, let me tell you- - I only need one.
[1:12:32] SPEAKER: I only need one, but yes.
[1:12:34] SPEAKER: - What you need to do,
[1:12:36] SPEAKER: hey, welcome to Shuko Industrial Supply.
[1:12:40] SPEAKER: We're working on a laser cutter.
[1:12:42] SPEAKER: We need a real computer inside this thing.
[1:12:44] SPEAKER: Can we get a sample?
[1:12:45] SPEAKER: Can I buy a sample?
[1:12:46] SPEAKER: - I've considered it.
[1:12:47] SPEAKER: I have considered it.
[1:12:48] SPEAKER: And we know, we probably know people
[1:12:51] SPEAKER: that might have contacts at Biostar.
[1:12:53] SPEAKER: I've thought about trying to reach out.
[1:12:55] SPEAKER: - Am I LinkedIn right now?
[1:12:56] SPEAKER: I bet I, yeah.
[1:12:58] SPEAKER: - Yeah, most of the mini PC options out there
[1:13:01] SPEAKER: don't have comports on them, right?
[1:13:03] SPEAKER: - No, normal people don't need comports.
[1:13:05] SPEAKER: Basically none of them do,
[1:13:06] SPEAKER: but I do for a headless device
[1:13:08] SPEAKER: that is this critical to my house
[1:13:10] SPEAKER: or to my internet infrastructure here.
[1:13:13] SPEAKER: I need serial output out of this thing
[1:13:15] SPEAKER: that I can look at on a different machine
[1:13:17] SPEAKER: if this thing just goes completely ass over tea kettle.
[1:13:20] SPEAKER: So anyway, it's got everything I want.
[1:13:22] SPEAKER: It's got two good Intel network interfaces on it.
[1:13:26] SPEAKER: None of that real tech shit in here.
[1:13:30] SPEAKER: So, I mean, it's exactly what I want.
[1:13:31] SPEAKER: It's like, it's two good network interfaces.
[1:13:33] SPEAKER: It's got a comport.
[1:13:34] SPEAKER: It's got the CPU I want and nothing else.
[1:13:37] SPEAKER: It's got like one SODIMM slot and like one M.2.
[1:13:41] SPEAKER: It says no frills and exactly the specs I want.
[1:13:44] SPEAKER: - I never knew-
[1:13:45] SPEAKER: - As I've been dreaming about for,
[1:13:47] SPEAKER: this is what I would put my Linux router on
[1:13:49] SPEAKER: for like weeks at this point, and I found it.
[1:13:51] SPEAKER: - I never knew you were this into industrial, Brad.
[1:13:54] SPEAKER: - And dude, I thought about like,
[1:13:56] SPEAKER: if I could get my hands on one of these,
[1:13:57] SPEAKER: you could just fabricate your own case, right?
[1:13:59] SPEAKER: - I could make a case for you, yeah.
[1:14:00] SPEAKER: - Laser cutting and 3D printing are such
[1:14:02] SPEAKER: that I could probably just make my own case for it.
[1:14:05] SPEAKER: - Oh yeah, piece of cake.
[1:14:06] SPEAKER: - Anyway, this is again, this is mostly a goof.
[1:14:11] SPEAKER: Well, if anybody at Biosar- - Dare to dream, Brad.
[1:14:13] SPEAKER: - Yeah, yeah, if anybody at Biosar is listening
[1:14:15] SPEAKER: and wants to hear a podcast episode
[1:14:16] SPEAKER: about turning this industrial board into a router.
[1:14:20] SPEAKER: - The most actionable sales opportunity ever.
[1:14:25] SPEAKER: I think that'll do it.
[1:14:26] SPEAKER: I think that's it. - Yeah, yeah.
[1:14:28] SPEAKER: - This has been fun.
[1:14:28] SPEAKER: I hope you enjoyed.
[1:14:29] SPEAKER: I hope you heard something novel and new
[1:14:32] SPEAKER: that you hadn't heard of before and are interested in.
[1:14:34] SPEAKER: - Yeah, and you know, maybe if not gift ideas for you,
[1:14:37] SPEAKER: maybe this gives you gift ideas for somebody you know.
[1:14:39] SPEAKER: - Yeah, and if you actually do give this to a loved one
[1:14:42] SPEAKER: and be like, "Hey, Will and Brad have good taste,"
[1:14:45] SPEAKER: then let me know how that goes.
[1:14:46] SPEAKER: I'm really curious to hear how it goes.
[1:14:48] SPEAKER: techpod@content.town, Mel.
[1:14:52] SPEAKER: This is the part of the show where we thank the patrons.
[1:14:53] SPEAKER: So everybody, we're listener supported.
[1:14:55] SPEAKER: We wouldn't be here without you all,
[1:14:57] SPEAKER: the listeners and the patrons.
[1:14:58] SPEAKER: So thanks everybody who listens to the show
[1:15:00] SPEAKER: and thanks everybody who's on the show.
[1:15:02] SPEAKER: If you want to join the ranks of supporters,
[1:15:06] SPEAKER: you can go to patreon.com/techpod,
[1:15:09] SPEAKER: where for five bucks a month,
[1:15:11] SPEAKER: you get access to the Discord,
[1:15:12] SPEAKER: which is full of nerds who talk about stuff
[1:15:14] SPEAKER: like ESP32 controllers and projects
[1:15:16] SPEAKER: and small vacuum cleaners and pine sills
[1:15:19] SPEAKER: and audio technology and why our microphone recommendations
[1:15:24] SPEAKER: are probably bad at length.
[1:15:26] SPEAKER: We love hearing from folks in there.
[1:15:28] SPEAKER: Again, it's patreon.com/techpod.
[1:15:31] SPEAKER: And you can also get access
[1:15:32] SPEAKER: to the monthly patron exclusive episode,
[1:15:34] SPEAKER: which is only available to patrons.
[1:15:36] SPEAKER: You have to be a patron to get access to that.
[1:15:39] SPEAKER: - That's true.
[1:15:40] SPEAKER: - That's where we'll put,
[1:15:41] SPEAKER: if Brad gets his BioStar motherboard,
[1:15:43] SPEAKER: that's where we'll put that episode.
[1:15:45] SPEAKER: Only that special after dark tech pod,
[1:15:48] SPEAKER: is what I'm saying.
[1:15:49] SPEAKER: - Yeah, that might be a little too risky.
[1:15:51] SPEAKER: - Yeah.
[1:15:52] SPEAKER: - Might be a little too dangerous for public consumption.
[1:15:54] SPEAKER: - Don't want to scare the normies.
[1:15:56] SPEAKER: - Man, I'm pretty capable or I'm pretty confident
[1:16:00] SPEAKER: that I would be capable of doing it.
[1:16:02] SPEAKER: It's still a little bit scary though.
[1:16:04] SPEAKER: Like I've got the Linux router.
[1:16:07] SPEAKER: Like I've got to be real confident in my ability
[1:16:09] SPEAKER: to write NF tables, rule sets, and-
[1:16:13] SPEAKER: - Oh yeah, I wouldn't do that.
[1:16:14] SPEAKER: But I think it's a great project for you.
[1:16:17] SPEAKER: - Yeah, whatever that syntax is understandable.
[1:16:20] SPEAKER: I just need to spend a little more time staring at it.
[1:16:21] SPEAKER: I have to learn about traffic control.
[1:16:23] SPEAKER: - Yeah.
[1:16:24] SPEAKER: - Do you know what, have we talked about buffer bloat?
[1:16:27] SPEAKER: - No.
[1:16:28] SPEAKER: Oh yeah, it's what stalls out everybody's networks.
[1:16:30] SPEAKER: - And in fact, it's the thing,
[1:16:32] SPEAKER: it's exactly the thing that when your daughter
[1:16:34] SPEAKER: is downloading too much from Steam
[1:16:35] SPEAKER: and your video call starts jacking up,
[1:16:37] SPEAKER: then that's traffic control is supposed to help
[1:16:40] SPEAKER: with that kind of thing.
[1:16:41] SPEAKER: - I'm going to tell her to stop bloating my buffers.
[1:16:43] SPEAKER: - Yeah.
[1:16:45] SPEAKER: - Thanks everybody for listening.
[1:16:46] SPEAKER: Thanks for supporting this show.
[1:16:48] SPEAKER: A special thank you to our executive producer,
[1:16:50] SPEAKER: to your patrons, including In Felicitous Rips,
[1:16:53] SPEAKER: Jordan Lippett, Bunny Parenthesis Modifier,
[1:16:55] SPEAKER: David Allen and James Kamak.
[1:16:56] SPEAKER: Thank you all so, so much.
[1:16:58] SPEAKER: - Thank you.
[1:16:59] SPEAKER: - That'll do it for us this week.
[1:17:00] SPEAKER: We're going to be back next week with a special show.
[1:17:03] SPEAKER: And then I think we have a two-parter plan
[1:17:05] SPEAKER: for the time of the holiday break.
[1:17:07] SPEAKER: - Yes, we do.
[1:17:08] SPEAKER: - That we're quite excited about.
[1:17:10] SPEAKER: So as always, please consider the environment
[1:17:12] SPEAKER: before printing this podcast.
[1:17:15] SPEAKER: See y'all then.
