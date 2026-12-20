---
episode: 381
title: It's a Tech Pod/Take Control Holiday Crossover!
date: 2026-12-20
guests: none
duration: 1:03:34
---

[00:00] SPEAKER: Hey everybody. It's will. Hi, I'm Brad. I'm here too. Yeah. Uh,
[00:04] SPEAKER: we are in the, as we,
[00:06] SPEAKER: as we record this on the 16th of December, 2026,
[00:11] SPEAKER: we are in the midst of prepping stuff for time that we're going to be off that
[00:14] SPEAKER: we're taking a break over the holidays.
[00:16] SPEAKER: So we have something special for you today.
[00:20] SPEAKER: Something that we dug deep into my vault, my personal vault, deep in the vault.
[00:25] SPEAKER: I mean, look, it's as deep as you can get in the vault.
[00:27] SPEAKER: Pretty much kind of like lying there right on top, but it's an eight episode
[00:30] SPEAKER: vault. Okay. Maybe nine at this point.
[00:32] SPEAKER: Pretty easy to find things in there still. Yeah. But anyway, we have, um,
[00:36] SPEAKER: we have dug deep into our vault and, uh, uh,
[00:40] SPEAKER: I launched a new podcast earlier this year and some folks may have not have
[00:43] SPEAKER: heard this yet, but, uh, it's called take control of your tech.
[00:45] SPEAKER: It's kind of continuing what started with the dual boot diaries with Adam,
[00:49] SPEAKER: Patrick Murray over at PC world. And, um,
[00:52] SPEAKER: we're going to run an episode from that feed in this feed, uh, to,
[00:55] SPEAKER: to give us, you know,
[00:57] SPEAKER: one less episode to stack up for the holiday season here this year.
[01:01] SPEAKER: Yo dog, your feed and my feed, something, something.
[01:04] SPEAKER: Look, I like to think of it as like a Reese's peanut butter cup,
[01:07] SPEAKER: but not the new modern crappy Reese's peanut butter cup,
[01:09] SPEAKER: the old school good Reese's peanut butter cup,
[01:12] SPEAKER: which was two great tastes that go great together instead of, uh,
[01:16] SPEAKER: one moderately acceptable peanut butter and a kind of inadequate chocolate tech
[01:21] SPEAKER: pod is the high quality chocolate shell in this analogy.
[01:24] SPEAKER: Yeah. Yeah. And then the take control is the, is the,
[01:28] SPEAKER: is the delicious peanut butter inside.
[01:31] SPEAKER: That's right. Get ready for some lush, creamy Linux flavored peanut butter.
[01:41] SPEAKER: Hello and welcome to episode four on this week's show.
[01:44] SPEAKER: We're going to talk about the latest bazite and steam OS releases,
[01:48] SPEAKER: cashy OSS new package manager,
[01:50] SPEAKER: how to get started switching to Linux and what Umbriel has done to help
[01:55] SPEAKER: me take control of my.
[02:21] SPEAKER: [inaudible]
[02:22] SPEAKER: hello and welcome again. My name's will welcome to take control of your tech.
[02:25] SPEAKER: We've got a ton of stuff to get to today,
[02:27] SPEAKER: but first I wanted to share a couple of things that happened this weekend to me.
[02:31] SPEAKER: I went out in the world, I saw some friends,
[02:33] SPEAKER: I went to a friend's birthday party and you're never going to believe it.
[02:37] SPEAKER: But the number one topic aside from the person, you know,
[02:40] SPEAKER: the guest of honor was the Jensen Wong and video stuff. You know,
[02:45] SPEAKER: the, the, maybe he slept with a spy. Maybe she wasn't a spy.
[02:48] SPEAKER: Probably she was a spy, but he's gotten fired. And is this bad?
[02:52] SPEAKER: Is this going to hit my 401k?
[02:54] SPEAKER: All of the normal grownup conversations people have at parties,
[02:57] SPEAKER: but the I'm not going to get into that too much.
[02:59] SPEAKER: We're not going to talk about it at all.
[03:00] SPEAKER: Other than like the big question I have about that is if this is the
[03:05] SPEAKER: Franz Ferdinand moment for the AI bubble, right? Is this,
[03:10] SPEAKER: I'm not talking about the, you know,
[03:11] SPEAKER: the nineties garage banner like the early two thousands garage band I'm talking
[03:15] SPEAKER: about. I'm talking about archduke, Franz Ferdinand, who,
[03:19] SPEAKER: whose assassination in Syria,
[03:21] SPEAKER: Syria Evo is widely regarded as the proximate cause of world war one,
[03:24] SPEAKER: or at least the kickoff. I, I have a lot of questions about that.
[03:29] SPEAKER: We talked about on the tech pod this week.
[03:30] SPEAKER: We don't need to get into it too much here.
[03:32] SPEAKER: But I was really surprised by the kind of amount of vitriol
[03:37] SPEAKER: people have toward tech executives. And like, I get it.
[03:42] SPEAKER: And it was like a little bit of, Hey, billionaires suck.
[03:45] SPEAKER: And it was a little bit of, Hey tech companies are not helping us do the
[03:50] SPEAKER: things that they used to do anymore. It didn't help that it was a 90 scene party.
[03:54] SPEAKER: So there were a lot of like pictures of Walkman and floppy disks and VCRs and
[03:59] SPEAKER: TiVo's and stuff around back, you know,
[04:01] SPEAKER: technology from back in the time when it was meant to serve users needs. But,
[04:06] SPEAKER: but yeah, the, the amount of vitriol was there.
[04:08] SPEAKER: And then I kind of was walking around and I was looking at the rest of the
[04:12] SPEAKER: weekend. I was watching,
[04:13] SPEAKER: I watched a couple of basketball games and there were ads for CBS's hit show.
[04:18] SPEAKER: I don't think it's actually a hit. I don't, I don't, I don't know.
[04:19] SPEAKER: I'm being facetious Cupertino, which is a show.
[04:23] SPEAKER: It's a lawyer procedural show about lawyers in Cupertino,
[04:27] SPEAKER: California going after big tech companies. I was like, Oh,
[04:30] SPEAKER: I don't think they would have done this five or six years ago. The vibe has
[04:34] SPEAKER: changed. The mood has changed. Other places like Saturday live did,
[04:39] SPEAKER: absolutely roasted you know, the, the,
[04:43] SPEAKER: both the old and new tech execs this weekend on, on on their episode.
[04:47] SPEAKER: So like the, the vibe has changed and I think it's, you know, it's,
[04:52] SPEAKER: it's an overarching, it's the thing that we talk about here a lot, right?
[04:56] SPEAKER: It's like, we've gone from being customers to being products and it feels bad.
[05:00] SPEAKER: I miss feeling like a customer. I miss I miss the companies actively
[05:05] SPEAKER: trying to make something that I want to use that I'm excited about using.
[05:08] SPEAKER: And, and I feel like it's going to be a while before we get back there,
[05:13] SPEAKER: if we ever do. But I do get that feeling still,
[05:15] SPEAKER: I get that feeling when I use, when I try out a new Linux window manager,
[05:19] SPEAKER: which we'll talk about later on,
[05:20] SPEAKER: I get that feeling when I download an app that somebody built for themselves
[05:25] SPEAKER: and then they released it on the phone and I'm like, Oh,
[05:27] SPEAKER: that that actually serves a purpose that I need every day. That's awesome.
[05:31] SPEAKER: Thank you.
[05:32] SPEAKER: The thing that I got out of this this weekend is that it's not just people like
[05:35] SPEAKER: us. It's not just the computer nerds. It's not just the people who are working
[05:39] SPEAKER: in these spaces every day and are dealing with the impact of,
[05:42] SPEAKER: of the certification of everything. It's normal people, you know, it's,
[05:47] SPEAKER: it's,
[05:48] SPEAKER: it's HR attorneys and people who just do
[05:53] SPEAKER: like normal, like normal. Uh, I talked to social workers who were like, yeah,
[05:57] SPEAKER: I'm this Microsoft outages week is completely hosed me. I didn't,
[06:00] SPEAKER: wasn't able to do any work.
[06:02] SPEAKER: And now that had lasting impacts on the people who I usually work with. Right.
[06:06] SPEAKER: And every everybody's feeling it. It's not just us.
[06:08] SPEAKER: So I don't know that there's comfort in that,
[06:11] SPEAKER: but I took a little bit of comfort in that. And,
[06:13] SPEAKER: and then I plugged my podcast because that's what,
[06:15] SPEAKER: that's what podcasters do. I guess. Uh,
[06:17] SPEAKER: the other thing I did this weekend was my daughter broke the hinge on her
[06:20] SPEAKER: laptop last week.
[06:21] SPEAKER: And I'm making content out of that because it was interesting.
[06:24] SPEAKER: I haven't worked on, um, well, I've worked on a,
[06:27] SPEAKER: I've worked on a couple of frameworks.
[06:28] SPEAKER: I've worked on some laptops that are kind of designed to be worked in over the
[06:32] SPEAKER: last couple of years while I was doing PC world work,
[06:34] SPEAKER: but I hadn't worked on like a mass market laptop. And this is a,
[06:38] SPEAKER: I think it's a 14. It's a, it's a ThinkPad 14 from like Alder Lake air.
[06:43] SPEAKER: So it's like five, five years old at this point. So it's, it's, you know, it's,
[06:46] SPEAKER: it's up there. It's seen some use. Um, but when I took it apart,
[06:49] SPEAKER: I was surprised by how much plastic and glue is in there.
[06:52] SPEAKER: And like Lenovo did the things that you're supposed to do when you glue
[06:56] SPEAKER: something. And so, so step back,
[06:59] SPEAKER: the hinge broke on, uh, like where the,
[07:03] SPEAKER: where the hinge connects to the screen, to the, to the top on one side.
[07:07] SPEAKER: And she was like, I just closed it and it made a snapping noise.
[07:10] SPEAKER: And then I looked at it. I was like, yeah, there's plastic stress area.
[07:12] SPEAKER: Absolutely. Just snapped out of the plastic.
[07:14] SPEAKER: And the way the laptop was manufactured was there's a metal frame. The there's,
[07:18] SPEAKER: then there's a plastic frame that's glued into that metal frame that has the
[07:22] SPEAKER: attachment points for the hinge.
[07:24] SPEAKER: And then that also holds the screen in the right place and holds the camera in
[07:26] SPEAKER: the right place and all that kind of stuff. And, uh, I looked at it, I was like,
[07:30] SPEAKER: I can probably replace this. And I, I ordered the part and you know,
[07:33] SPEAKER: it was like 40 bucks and got here in a week and I took it all out.
[07:36] SPEAKER: And I realized that they'd glued the screen in place.
[07:40] SPEAKER: Like the screen wasn't held in place by the frame because the frame was just a
[07:43] SPEAKER: bunch of friction fit, snap click fits.
[07:45] SPEAKER: So they had to glue the frame in place and they did the thing that you're
[07:48] SPEAKER: supposed to do when you glue something in place like that,
[07:50] SPEAKER: which is they use that kind of, um, it's, I don't know how to describe it,
[07:53] SPEAKER: but it's almost like, it's like what I imagined Spiderman webs would be.
[07:56] SPEAKER: It's real sticky and it pulls. So like, like you can get, you,
[08:01] SPEAKER: you jam a spudger back behind it and pull a little bit out and then you just
[08:05] SPEAKER: pull the whole thing out, like a big long glue booger. And, uh,
[08:10] SPEAKER: then that side's released. But in order to get that first edge,
[08:13] SPEAKER: you have to kind of get in there and I had to use the heat gun to loosen it up a
[08:16] SPEAKER: little bit. And, uh, in the process of doing that, I messed up her screen.
[08:20] SPEAKER: So now I have to order another screen and I was looking at like the aftermarket
[08:24] SPEAKER: replacement parts and they were all like 80 bucks.
[08:26] SPEAKER: So I was like, I don't know if it's worth 80 bucks for what's probably a $500
[08:29] SPEAKER: laptop. And then I looked at what new laptops cost and I was like, Oh,
[08:31] SPEAKER: 80 bucks sounds like a great deal. And, um, and then I just,
[08:35] SPEAKER: on the off chance I went to Lenovo's site where you can buy their replacement
[08:39] SPEAKER: parts. And the first screen I saw, which wasn't for her model,
[08:42] SPEAKER: it was like $225. I was like, Oh God, this is ridiculous.
[08:45] SPEAKER: And I scrolled all the way to the end of the list and there was a $20,
[08:48] SPEAKER: like the screen that she needed was actually 20 bucks.
[08:51] SPEAKER: So it's coming in a couple of days. I'll let you know how it goes next week.
[08:53] SPEAKER: Uh, but, but re repairing the stuff feels good. So we'll,
[08:57] SPEAKER: assuming I get it working again, we'll see, uh, the, the real loss though,
[09:02] SPEAKER: as she'll be the first to tell you is that the stickers that are on the back of
[09:05] SPEAKER: the laptop are,
[09:06] SPEAKER: are going to be on the back of the old laptop forever because they're there.
[09:11] SPEAKER: You know, I can't, I can't unglue the frame and glue it into the new, anyway,
[09:14] SPEAKER: it's a, it's a mess. Um, don't, don't use glue and laptops manufacturers,
[09:19] SPEAKER: please. Just, just, you know, make it, keep it, keep it real. No glue, please.
[09:23] SPEAKER: Uh, on that note, it's probably time to hit our first, uh, section.
[09:28] SPEAKER: We're going to talk about news and I promise we're not going to talk about
[09:31] SPEAKER: Jensen anymore. So all the Jensen talk is done. Uh, I don't know about you,
[09:35] SPEAKER: but I've heard enough about Chinese spies over the last, uh,
[09:40] SPEAKER: last few days. And, uh, we're going to talk about, uh, steam OS and bizite,
[09:43] SPEAKER: which I think is pretty exciting, but first let's take a quick break.
[09:48] SPEAKER: And now the news.
[09:55] SPEAKER: So bizite a few weeks ago,
[09:57] SPEAKER: we talked about the easy anti-cheat version two for Linux train. This is, um,
[10:02] SPEAKER: this is an Epic, uh, owned, uh, anti-cheat for, uh,
[10:06] SPEAKER: for games like Fortnite, frankly. Uh,
[10:08] SPEAKER: and they've been versions of it that work on Linux over the years. They,
[10:12] SPEAKER: they launched with a version that works on Linux native games and like it,
[10:16] SPEAKER: like with the steam machines 15, 20 years ago. Um, then,
[10:20] SPEAKER: then they rolled out, uh, later when that works with proton in 2021, 2022,
[10:24] SPEAKER: around the time of the steam machine launched so that people who wanted to
[10:27] SPEAKER: support, uh, anti-cheat on Linux on steam decks could
[10:32] SPEAKER: now that one had some problems. It wasn't like a soup to nuts top to bottom,
[10:36] SPEAKER: like windows style rootkit anti-cheat that prevents you from running anything
[10:40] SPEAKER: else in a, in a higher tier memory. Um,
[10:43] SPEAKER: but apparently somebody at Epic was like, Hey, we should, we should,
[10:46] SPEAKER: Linux is getting popular. We should, we should probably figure this out.
[10:50] SPEAKER: And they sat down and we talked about it. I think two weeks ago, uh,
[10:53] SPEAKER: they sat down and they figured out like a Linux compatible stack that gives you
[10:57] SPEAKER: a equivalent kind of anti-cheat or, or,
[11:00] SPEAKER: or clean chain from boot to,
[11:04] SPEAKER: to like windows manager all the way up to running a game so that you can inject
[11:09] SPEAKER: cheats along the way. And it even can pay attention to things like hardware,
[11:12] SPEAKER: cheat devices,
[11:13] SPEAKER: like PCI express slots that you jam into your machine and give you low level
[11:16] SPEAKER: access to memory and stuff like that. Uh, so bazite, uh, bazite,
[11:21] SPEAKER: uh, we'll talk about it in a little bit more,
[11:23] SPEAKER: but bazite is one of the kind of gamer focused, uh, Linux distros.
[11:28] SPEAKER: Uh, they, they were the steam OS before valve was making steam OS available to
[11:32] SPEAKER: everyone was, was the kind of way I think about them a lot of the times, but it's,
[11:35] SPEAKER: uh, it's a fedora based distro and, and they work with all the game, you know,
[11:39] SPEAKER: all the games that work on Linux will run on bazite basically. Um,
[11:43] SPEAKER: and they are partnering with the Epic. They got one of the,
[11:45] SPEAKER: one of the site signing keys that lets them sign their bootloader and sign their
[11:49] SPEAKER: kernels and all that stuff. So that EAC V2 will work on bazite, uh, when,
[11:54] SPEAKER: when it launches later this year, um, it's pretty exciting.
[11:58] SPEAKER: It's part of the bazite 45 bazite version 45,
[12:03] SPEAKER: and I'll post the link in the show notes to the, to the full, uh, list of the,
[12:06] SPEAKER: of the updates, but it's a relatively small update other than that.
[12:09] SPEAKER: That was kind of the big deal there.
[12:11] SPEAKER: So you'll be able to play fortnight on your bazite running handhelds, uh,
[12:15] SPEAKER: in the not too distant future. Now, uh, there's an asterisk there cause it, it,
[12:20] SPEAKER: the secure boot stuff has issues on the steam deck, at least for the moment.
[12:24] SPEAKER: And according to them, they're working with valve and yeah,
[12:27] SPEAKER: Epic's working with valve and hopefully everybody will get on the train so that
[12:31] SPEAKER: we'll be able to secure boot the steam deck and get a clean, uh, clean,
[12:35] SPEAKER: clean bootloader. Now I'm not an expert on how all that stuff works, but I, I,
[12:38] SPEAKER: I have spent time learning how that works over the last year as I've been on the
[12:42] SPEAKER: switch to Linux and it looks pretty good. Like it looks clean to me.
[12:45] SPEAKER: I don't think there's any poison pills or anything in there. So, uh,
[12:48] SPEAKER: that's exciting news. Also, uh, on the steam OS run, uh,
[12:52] SPEAKER: steamos 3.1 0 preview just hit this last week. Uh,
[12:57] SPEAKER: and they're adding finally adding support for the full HDMI 2.1 feature stack.
[13:03] SPEAKER: It looks like, uh, in there. So that means they're adding things like, uh,
[13:06] SPEAKER: if you don't know this,
[13:07] SPEAKER: the HDMI consortium was holding back some of that stuff, uh,
[13:12] SPEAKER: from Linux, from Linux folks until last year when I assume valve and AMD got on
[13:16] SPEAKER: them and we're like, Hey man, we got to get,
[13:18] SPEAKER: we got to support HDMI 2.1 because the steam machine thing is going to run at 4k
[13:22] SPEAKER: and people are going to want things like variable refresh rate and,
[13:25] SPEAKER: and auto latency mode and all that stuff. So those were the things that were
[13:28] SPEAKER: added with this, with this 3.1 0 1 3.10.0 preview,
[13:34] SPEAKER: um, variable refresh rate, uh, the fixed rate link, which is like the high speed,
[13:38] SPEAKER: high data speeds for the,
[13:39] SPEAKER: for the 4k and 4k high refresh rate stuff like that.
[13:43] SPEAKER: And this is a big one auto low latency mode,
[13:47] SPEAKER: which is the one that switches your TV into game mode when you have a game
[13:50] SPEAKER: device plugged in and then switches it back to like,
[13:52] SPEAKER: I guess watching movies or TV mode when you're not in a low latency situation.
[13:57] SPEAKER: Uh, so, uh, it's pretty good. My understanding, so this is,
[14:02] SPEAKER: this is a, this preview is with the 7.3 kernel,
[14:05] SPEAKER: which is kind of the first one that has the full stack of features in AMD's
[14:10] SPEAKER: open-source driver. Um,
[14:12] SPEAKER: but my understanding is that this will be shipping on by,
[14:16] SPEAKER: so you have to flip it on. If you're, if you're running a 7.3 kernel,
[14:19] SPEAKER: you can flip this on. Um, you have to flip some boot flags and stuff like that.
[14:24] SPEAKER: And, uh, I'll, I'll see if I can think of some documentation, but I,
[14:26] SPEAKER: I did see a, uh, an article about how to turn it on. I,
[14:29] SPEAKER: I'm not on one of those monitors, so it doesn't apply to me necessarily. Um,
[14:33] SPEAKER: but my understanding is it'll be on by default in kernel 7.4,
[14:37] SPEAKER: which will come like six months after, after 7.3 ships. So that,
[14:40] SPEAKER: that's pretty good news. If you're a steam deck user,
[14:42] SPEAKER: steam machine user, or if you're running steam OS on your own hardware,
[14:46] SPEAKER: I don't know how it works with Nvidia. The Nvidia,
[14:48] SPEAKER: this has been an AMD driver problem. I think the Nvidia driver is probably okay,
[14:52] SPEAKER: but I actually don't know about that. I have to look into that.
[14:54] SPEAKER: I mean, we'll talk about that next week. Uh,
[14:56] SPEAKER: last news bit is that cache iOS is working on a new package manager.
[15:01] SPEAKER: This is a little bit of scene drama for people who care. Um,
[15:04] SPEAKER: cache iOS is my Linux distro of choice.
[15:07] SPEAKER: We'll talk about what that means in a minute, but, um, they, uh,
[15:11] SPEAKER: shifted everyone to this graphical package manager called Shelley earlier this
[15:16] SPEAKER: year, and now it seems like they're moving off of Shelley and just moving on to
[15:19] SPEAKER: their own thing. Uh,
[15:21] SPEAKER: it includes support for most of the ways you can install Linux on an arch-based
[15:25] SPEAKER: distro install Linux software on an arch-based distro. So, uh, that means, uh,
[15:29] SPEAKER: you know, from any of the arch distros,
[15:31] SPEAKER: from the cachey distros from the arch user repository, which is like the,
[15:37] SPEAKER: uh, Hey, we want to make arch packages, but we're users.
[15:40] SPEAKER: They're not necessarily approved by arch,
[15:42] SPEAKER: but they will work and they're reliable and all that stuff. You know,
[15:45] SPEAKER: you might maybe read the, read the notes when you're posting those. Um,
[15:49] SPEAKER: it doesn't support app package out of the box, which is an interesting choice.
[15:52] SPEAKER: So app package is the kind of binary binary.
[15:55] SPEAKER: It's like the exe equivalent for Linux in a lot of cases. Uh,
[15:59] SPEAKER: and then it also supports flat flat packs. Uh, so it's pretty much, it looks from,
[16:04] SPEAKER: from what I can see, it'll come out of the next major release of the next
[16:07] SPEAKER: release of cachey, which is coming soon. That was part of the teas as well. Um,
[16:11] SPEAKER: it doesn't look like it. Um, it doesn't look like, uh, it, it looks,
[16:17] SPEAKER: it looks exactly comparable to Shelley. So I'm,
[16:19] SPEAKER: I'm curious why they're doing this cause Shelley was working pretty well for me.
[16:23] SPEAKER: I typically use the command line tools, like, like, um,
[16:26] SPEAKER: either the Shelley command line tool, which is great. Or, um, PARU even,
[16:30] SPEAKER: which is the kind of, Hey,
[16:31] SPEAKER: you can get stuff from the AUR and the arch repositories, um,
[16:35] SPEAKER: and then manage flat packs independently. But it's, I mean,
[16:38] SPEAKER: new package manager manager on my favorite distros probably I felt like it was
[16:43] SPEAKER: worth talking about. So there we are.
[16:45] SPEAKER: If you have news that you think would be interesting,
[16:47] SPEAKER: you can always post it in the discord and then I'll make a news channel in the
[16:50] SPEAKER: discord so we can, we can share that stuff there. Uh,
[16:53] SPEAKER: but also you can send it to take control of content.town and I'll take a look at
[16:56] SPEAKER: that before I record every single episode. Uh,
[16:59] SPEAKER: now let's talk about how to get started switching to Linux.
[17:08] SPEAKER: [Inaudible]
[17:10] SPEAKER: The main brunt of this week's show is how to get started switching to Linux.
[17:14] SPEAKER: This is a, the eternal question, right? I get is, Hey man,
[17:19] SPEAKER: what distro should I do? Or I don't know, how do I even start using Linux?
[17:23] SPEAKER: And we talked about this a little bit in the early days of the dual boot
[17:26] SPEAKER: diaries, but really Adam and I just kind of dove right in. Uh,
[17:30] SPEAKER: and like the dual boot diaries were named dual boot diaries because the answer
[17:34] SPEAKER: is, you know, we started out by saying, Hey,
[17:36] SPEAKER: we're going to dual boot windows and Linux for a while.
[17:38] SPEAKER: And then at the end of the show,
[17:39] SPEAKER: we're going to delete one partition or the other.
[17:41] SPEAKER: And I think neither of us actually deleted. Well, that's not true.
[17:44] SPEAKER: Adam deleted the windows partition live or no, he deleted the letter.
[17:48] SPEAKER: He deleted one, deleted one of the purchases live just to see what would happen.
[17:50] SPEAKER: It was very entertaining, but, um, realistically,
[17:55] SPEAKER: most people aren't gonna be able to drop windows entirely.
[17:58] SPEAKER: And most people aren't going to be able to switch to Linux entirely.
[17:59] SPEAKER: There's going to be some stuff that you have to switch over for whether it's
[18:02] SPEAKER: games that have anti-cheat that's incompatible with Linux or, um,
[18:07] SPEAKER: or a piece of software that your work requires that you have to have on windows.
[18:10] SPEAKER: So you're going to be in a situation where you're switching back and forth at
[18:14] SPEAKER: least for a while, while you get up to speed.
[18:17] SPEAKER: And the next question you get is always, well, which district should I,
[18:21] SPEAKER: I heard about this Ubuntu thing, right? And,
[18:23] SPEAKER: and the answer is it kind of doesn't matter, um, about distro choice.
[18:27] SPEAKER: Linux is all about choices and like you can start on Ubuntu and you can,
[18:32] SPEAKER: you know, start with Ubuntu and a different window manager,
[18:35] SPEAKER: and you can switch to one of the other ones.
[18:36] SPEAKER: It's all you can make those changes in place. So you're not,
[18:39] SPEAKER: it's not like when you download Ubuntu,
[18:40] SPEAKER: you're always on Ubuntu from that point forward. You can, you can,
[18:43] SPEAKER: you can even it's hard. I wouldn't recommend it.
[18:46] SPEAKER: I would recommend just doing a reinstall,
[18:47] SPEAKER: but you can switch from Ubuntu to a,
[18:50] SPEAKER: a cashy install from inside that Linux install. It's a, it's a big process.
[18:54] SPEAKER: And like I said, it's not, not for the faint of heart,
[18:57] SPEAKER: but like you can change your window manager.
[18:59] SPEAKER: You can change how your windows are drawn. You can try a tiling window manager.
[19:03] SPEAKER: You can do all sorts of stuff.
[19:04] SPEAKER: And often you can run those things simultaneously.
[19:06] SPEAKER: So like you can have Katie and, let's talk about what all this stuff means.
[19:10] SPEAKER: So what, what's a distro is I think the first place to start,
[19:12] SPEAKER: cause it's a little paralyzing. A distro is really just a series of choices.
[19:17] SPEAKER: So people get together, they say, Hey, we want to make a new version of Linux.
[19:20] SPEAKER: They, they,
[19:21] SPEAKER: which usually starts with none of the other versions of Linux are doing exactly
[19:24] SPEAKER: what I want. Either they don't support games well enough,
[19:27] SPEAKER: or they use a different window manager, or I want to use something new,
[19:30] SPEAKER: or I don't like system D.
[19:32] SPEAKER: I don't like one of the tools that manages the backend settings for the system
[19:35] SPEAKER: and all the stuff running in the background. And then they say, okay, well,
[19:39] SPEAKER: what are the, what's the ethos of our distro. We're going to, we, we like,
[19:42] SPEAKER: we like the way this software looks and we like this software for managing the
[19:47] SPEAKER: backend invisible stuff that most users don't need to know about.
[19:50] SPEAKER: And we're going to provide these kinds of things,
[19:53] SPEAKER: and we're not going to provide these kinds of things.
[19:54] SPEAKER: And we're going to use this as the package to,
[19:56] SPEAKER: to distribute software uses this for this package manager.
[19:59] SPEAKER: We're going to support flat backs out of the box and all this stuff.
[20:03] SPEAKER: And then they put all those choices together and they make an ISO,
[20:07] SPEAKER: and then they put that up on a website someplace and then people download it or
[20:10] SPEAKER: don't. And, and next thing, you know, that's a, that's a, that's the choice.
[20:15] SPEAKER: The big things that they choose though, are the, the desktop manager,
[20:18] SPEAKER: which is like Katie or gnome or neary slash noctalia is what I use.
[20:23] SPEAKER: There's a bunch of different choices there. And there's a, they're, they're,
[20:26] SPEAKER: they're kind of no right answers for this. It's every,
[20:29] SPEAKER: everything can be a personal choice. It's,
[20:30] SPEAKER: if you're coming from a monolithic windows or Mac environment where, you know,
[20:34] SPEAKER: Microsoft and Apple give you exactly the software they make.
[20:37] SPEAKER: And if you don't like that, you can just keep using it anyway. You know, the,
[20:41] SPEAKER: the old Henry Ford,
[20:43] SPEAKER: you can have any color you want as long as it's black applies here. Right.
[20:47] SPEAKER: But on Linux, you can change all of that stuff.
[20:49] SPEAKER: You can change the way the window, you can change the way the iOS works.
[20:52] SPEAKER: You can change the way the windows look.
[20:53] SPEAKER: You can change the way you can make it more like a Mac.
[20:55] SPEAKER: You can make it look more like a windows machine.
[20:57] SPEAKER: You can make it look like something that doesn't exist on Mac or windows.
[21:01] SPEAKER: And, and you could also switch back and forth between those things on the reg.
[21:04] SPEAKER: So it's a little paralyzing when you start out,
[21:07] SPEAKER: but it's pretty easy to switch once, once you get started. So, okay.
[21:11] SPEAKER: The first thing to do, I,
[21:13] SPEAKER: the first thing I recommend is to get a USB thumb drive,
[21:17] SPEAKER: just to any like 16 or 32 gig one will work, you know, just hold it up.
[21:23] SPEAKER: Put this thing called Ventoy on it. I'll put a link in the show notes to that.
[21:26] SPEAKER: And Ventoy is a tool that's basically like a boot
[21:31] SPEAKER: loader for live ISO CDs, live bootable ISOs.
[21:35] SPEAKER: So you put Ventoy on your thumb drive,
[21:37] SPEAKER: and then you have just a normal thumb drive folder that you drag the ISOs into.
[21:42] SPEAKER: And when you plug that boot drive into your,
[21:44] SPEAKER: into your computer and boot off of it, then it says, Oh, okay.
[21:47] SPEAKER: Do you want to launch the windows installer?
[21:48] SPEAKER: Do you want to launch the cachey installer?
[21:50] SPEAKER: Do you want to launch the bazite or do you want to do this or this or this?
[21:54] SPEAKER: Makes it really, really easy to try different, different bootable distros.
[21:59] SPEAKER: Cause this is one of the other things that's weird about Linux and good about
[22:02] SPEAKER: Linux is you don't have to install Linux to try a bunch of Linux distros.
[22:05] SPEAKER: Some you do, but most of them you can install boot the installer ISO,
[22:10] SPEAKER: and it gives you just a normal Linux desktop.
[22:12] SPEAKER: It doesn't like boot into a special installer routine.
[22:14] SPEAKER: It gives you a normal Linux desktop and like on the desktop, it'll be like, Hey,
[22:18] SPEAKER: do you want to install this?
[22:19] SPEAKER: And you can click the thing and it'll run you through the installer.
[22:22] SPEAKER: But for the most part, you can kind of just poke around at it and see what you
[22:25] SPEAKER: like and see what you don't like.
[22:26] SPEAKER: See if you like the kid, the way they've styled up Katie or gnome or whatever.
[22:31] SPEAKER: And then if you like it, then you can choose to install it.
[22:33] SPEAKER: And if you don't, then you don't have to, so you can try, like, I generally
[22:37] SPEAKER: recommend people try a bunch of different things.
[22:41] SPEAKER: If it is worth mentioning, if you have secure boot on, if you've been playing
[22:44] SPEAKER: like battlefield six or call of duty or something that requires secure boot for
[22:48] SPEAKER: anti-cheat on windows, you'll probably have to turn that off to get vent toy to
[22:51] SPEAKER: work. It's not a security problem.
[22:53] SPEAKER: It's just, they it's your, your bios isn't good.
[22:56] SPEAKER: Your UEFI isn't going to know vent toy is legit and you can, you can add it
[23:01] SPEAKER: manually, but you don't have to, it's easier just to, to do the Linux install.
[23:04] SPEAKER: You're going to turn off secure boot for a minute and then turn it off anyway.
[23:07] SPEAKER: So you might as well turn it off while you're doing this testing process.
[23:09] SPEAKER: Um, I generally like, uh, depending on whether you're playing games or not, I
[23:13] SPEAKER: like, that's kind of the first question.
[23:15] SPEAKER: So if you're playing games, one of the game focused distros like cashy or
[23:19] SPEAKER: bazite are general or, or, um, uh, Nabara are generally one of my recommendations.
[23:26] SPEAKER: Um, they do things like build in the proton packages and the valve packages
[23:30] SPEAKER: that make games work easily on Linux.
[23:33] SPEAKER: And they do a lot of the configuration for you.
[23:34] SPEAKER: So you don't have to figure that stuff out, which is, it's not particularly
[23:37] SPEAKER: difficult, but it is, it can be daunting when it's like, when it's one of 300
[23:42] SPEAKER: things you have to figure out as you're starting this process, because that is,
[23:45] SPEAKER: that is the challenge is you're, you know, you're, it's like learning to
[23:48] SPEAKER: speak a new language, right?
[23:50] SPEAKER: You're everything that, you know, about windows, some of it's still
[23:52] SPEAKER: useful, like how to set up boot managers, boot, boot order, and the UEFI.
[23:57] SPEAKER: That's still the same because that lives outside the OS, but everything
[23:59] SPEAKER: else you're figuring out as you go.
[24:00] SPEAKER: And sometimes the metaphors that Linux and windows use are the
[24:04] SPEAKER: same and sometimes they're not.
[24:05] SPEAKER: So it's a, it's a little bit of a, it's a, you're having to learn a lot at
[24:09] SPEAKER: once and, and taking some of this stuff out of the list of things you
[24:13] SPEAKER: have to learn can be really helpful.
[24:16] SPEAKER: Um, I, I haven't spent a lot of time with steam OS yet, so that's the other
[24:21] SPEAKER: recommendation for, uh, for gamers, gamers, but I think the CMO stuff is
[24:27] SPEAKER: new enough, especially on non-steam hardware that I would probably stick
[24:31] SPEAKER: with bizite for now, I think that's a better alternative.
[24:33] SPEAKER: It has some other stuff going forward, which we'll talk about in a second.
[24:37] SPEAKER: Um, if you just want something that's like windows, pop OS, which is made by
[24:40] SPEAKER: the system, 76 people, uh, they, they make a Linux laptops basically is really,
[24:45] SPEAKER: really good.
[24:46] SPEAKER: Uh, I, I, it, it mimics a lot of the stuff that makes windows easy.
[24:50] SPEAKER: It has like settings panel.
[24:52] SPEAKER: That's, that's very similar to the settings panel and it's a good kind of
[24:56] SPEAKER: gentle on ramp to learning, learning Linux.
[24:59] SPEAKER: Um, now I don't think it's going to force you to learn some of
[25:02] SPEAKER: the more complicated stuff.
[25:04] SPEAKER: But it's, if you, if you want to dip your toes in and try it out,
[25:07] SPEAKER: it's a good place to start.
[25:08] SPEAKER: I think plain fedora also is quite good.
[25:11] SPEAKER: Uh, so it's, it's, um, it splits the difference between Ubuntu, which
[25:16] SPEAKER: kind of the, the bunch of people sometimes kind of do their own thing
[25:19] SPEAKER: and don't support stuff that's necessarily industry standard all the time.
[25:23] SPEAKER: Fedora kind of shoots the gap between the more corporate distros
[25:27] SPEAKER: and the more consumer distros.
[25:29] SPEAKER: It's, uh, it's got, it's got support for the common stuff like flat packs
[25:33] SPEAKER: versus Ubuntu kind of does their own thing.
[25:35] SPEAKER: And so the other distros just don't support that stuff.
[25:37] SPEAKER: If they're really, really hardcore.
[25:39] SPEAKER: Um, flat packs are, I think of them as like prepackaged, easy to use.
[25:44] SPEAKER: It's, it's basically like a, um, almost like a portable app on windows would be,
[25:49] SPEAKER: it's not exactly the right metaphor, but the idea is you don't have to install
[25:53] SPEAKER: a bunch of packages on your OS to run them at the packages are just built
[25:56] SPEAKER: into this flat pack package, uh, if they have specific requirements for software
[26:00] SPEAKER: to run, so they're convenient for things, especially if they're applications
[26:04] SPEAKER: that are kind of self-contained that don't talk to other stuff on the OS.
[26:07] SPEAKER: Like discord is a good example of a thing that often you might put in a flat back.
[26:11] SPEAKER: Uh, anyway, so yeah, that's it.
[26:13] SPEAKER: Cashy and Bizite for gamers, Pop!
[26:16] SPEAKER: OS and Fedora are good for people who are just kind of starting out.
[26:20] SPEAKER: Um, Bizite versus Cashy is another one is, is an interesting conversation.
[26:25] SPEAKER: So, uh, Cashy is Arch based in the same way that SteamOS is based on Arch.
[26:30] SPEAKER: Uh, Bizite is based on Fedora and the differences that is in the update scheme.
[26:34] SPEAKER: So one of the things that distro creators decide is how they're going to update.
[26:39] SPEAKER: And there's a couple of different approaches to this, the, the kind of ends
[26:42] SPEAKER: of the spectrum are a stable approach, which is what Debian and Ubuntu and
[26:47] SPEAKER: Fedora and those folks do, uh, and that's that they do every once in a while,
[26:52] SPEAKER: they'll do like a big update where they look at all of the packages at once and
[26:56] SPEAKER: they'll make sure that they all work together and they'll say, okay, this set
[27:00] SPEAKER: of packages is going to be this, this number of Fedora or this number of Ubuntu
[27:05] SPEAKER: or whatever, and they release that and then there's security updates in between,
[27:09] SPEAKER: but there's not really feature updates in between.
[27:11] SPEAKER: So there's not like significant updates to, uh, KDE or Gnome or whatever the,
[27:16] SPEAKER: the, the kind of the part that controls what your desktop looks like, uh, in that
[27:21] SPEAKER: interim. Uh, and, and that's great, uh, for some folks, uh, it means that like,
[27:26] SPEAKER: if a new version of OBS comes out, you might not get it for six months.
[27:29] SPEAKER: If it comes out three days after, after a Fedora release happens,
[27:33] SPEAKER: you might not get that new version of, of OBS for five or six months. Uh,
[27:37] SPEAKER: and if you like to be on the cutting edge with software,
[27:39] SPEAKER: it's not necessarily a great choice. It's that, that,
[27:41] SPEAKER: that is a great choice. If you're running like a home server, like my, my, uh,
[27:45] SPEAKER: my home server is running, uh, is running on a stable, stable distro.
[27:51] SPEAKER: So, uh, the other end of that spectrum is a rolling distro.
[27:54] SPEAKER: So arch and cashy and a lot of arch based distros are rolling distros.
[27:59] SPEAKER: And what that means is that as soon as somebody posts a new version of the
[28:02] SPEAKER: package, it just shows up as an update for your machine.
[28:04] SPEAKER: So every day I get like anywhere from a dozen to a hundred updates,
[28:09] SPEAKER: depending on how busy the people working on the packages in my computer are. Um,
[28:13] SPEAKER: and that's, that's also has some overhead.
[28:16] SPEAKER: It means that you want to occasionally things can break.
[28:18] SPEAKER: So occasionally you'll get an update and like right clicking on the steam
[28:22] SPEAKER: interface,
[28:22] SPEAKER: we'll make that menu just pop up and go away immediately and like that can be
[28:26] SPEAKER: challenging. Uh, it's a, it's a little bit of the deeper end,
[28:30] SPEAKER: but it does force you to learn some things.
[28:31] SPEAKER: And there are ways to mitigate that.
[28:32] SPEAKER: Like you can use a tool called snapper that creates a snapshots of your,
[28:36] SPEAKER: of your hard drive of your system state every time you do an update.
[28:40] SPEAKER: And then if you have an update that breaks something,
[28:41] SPEAKER: you just in the bootloader,
[28:42] SPEAKER: you choose one of the older snapshots and roll that back and wait a day or two
[28:46] SPEAKER: and then update again. And it'll, it'll be fixed usually by then. So, uh, you know,
[28:51] SPEAKER: the rolling updates aren't for everybody, but I find, I find it to be, it was,
[28:55] SPEAKER: it's been good for me, uh, is what I'll say given that I like to use kind of,
[28:59] SPEAKER: kind of cutting edge software. And I'm also playing a fair number of games. Um,
[29:03] SPEAKER: now bazite has this other thing going, which is interesting.
[29:06] SPEAKER: It's what's called an immutable distro.
[29:08] SPEAKER: So immutable distros are kind of like modern Mac iOS is the, is the,
[29:12] SPEAKER: the kind of analog or like a lot of phone OSS where you have a home folder,
[29:17] SPEAKER: that's where your user files go,
[29:18] SPEAKER: the things that you actually touch and can change and stuff like that.
[29:21] SPEAKER: But then the rest of the system basically doesn't change.
[29:25] SPEAKER: The rest of the system isn't writable.
[29:26] SPEAKER: So it only gets updated when a new image for the, for the,
[29:31] SPEAKER: for the distro comes down. And this is,
[29:32] SPEAKER: this is how steam OS works on valve hardware. So like your steam deck,
[29:36] SPEAKER: when you get a steam deck update,
[29:37] SPEAKER: it pulls down an image and it overwrites the entire system folder and then puts
[29:41] SPEAKER: everything back. And, and, uh, with the, with the new versions, uh,
[29:45] SPEAKER: it ends up making,
[29:47] SPEAKER: it means that you can't make mistakes that will break your system, right? It's,
[29:50] SPEAKER: it's very good for beginners.
[29:52] SPEAKER: It's why I generally recommend bazite for people who are just starting out.
[29:55] SPEAKER: Is because you can't,
[29:56] SPEAKER: you can't do stuff that's going to really hose your computer. Now,
[29:59] SPEAKER: it's also hard to install software, uh, that the traditional Linux way.
[30:03] SPEAKER: So you don't want to install software with your package manager.
[30:05] SPEAKER: You don't want to hit the update in the desktop, uh,
[30:08] SPEAKER: on a steam deck because anything you change there is just going to get blown
[30:12] SPEAKER: away. The next time you pull a, uh, uh, uh, an immutable package down,
[30:18] SPEAKER: the way you install software on immutable distros is by using things like flat
[30:22] SPEAKER: packs. We talked about this before, but the flat packs will,
[30:25] SPEAKER: will live inside your kind of user folder and they contain all the dependencies
[30:29] SPEAKER: that that software has inside the flat pack.
[30:31] SPEAKER: So if you need like a specific version of Python or something to make that make
[30:35] SPEAKER: an application run,
[30:36] SPEAKER: then that stuff is there and you don't have to really worry about it too much.
[30:40] SPEAKER: So, uh, it's, it's, um, you know, there's, like I said,
[30:45] SPEAKER: there's pros and cons to the whole thing, um, to, to,
[30:49] SPEAKER: to both methods, but, uh, it really depends on how
[30:54] SPEAKER: much time you want to spend learning Linux versus how much time you want to
[30:56] SPEAKER: spend using the computer. If you want to learn Linux,
[30:58] SPEAKER: cashier or one of the arch distros is a good way to do that.
[31:01] SPEAKER: If you want to use the computer,
[31:03] SPEAKER: bizite maybe is a better place to start out.
[31:05] SPEAKER: And then when you start feeling the limitations of that immutable iOS,
[31:08] SPEAKER: you can switch to another, you can look at other distros and you, you know,
[31:11] SPEAKER: it's an easy transition from bizite to fedora or, or whatever, uh, you know,
[31:15] SPEAKER: one of the other fedora based distros. So, so, uh, it's not that,
[31:18] SPEAKER: not that difficult. Um,
[31:22] SPEAKER: the next thing that matters is the kind of software stack that makes the GUI
[31:27] SPEAKER: work. So the graphical user interface for your computer, uh,
[31:30] SPEAKER: on windows is just Microsoft. They, you know, the computer boots,
[31:34] SPEAKER: it goes to a login screen. The whole thing is just windows all the way down on
[31:38] SPEAKER: Linux. There's a bunch of different software that works together, um, to, to,
[31:42] SPEAKER: to draw every window on your desktop.
[31:44] SPEAKER: And it's helpful to understand that stuff a little bit.
[31:47] SPEAKER: You don't have to know that to make the choice.
[31:48] SPEAKER: The thing that you need to know to choose a distro is, you know,
[31:52] SPEAKER: that Katie and Gnome and the tiling window managers like Hyperland and Neary
[31:57] SPEAKER: and, and, um, uh,
[31:58] SPEAKER: Umbriel and all that kind of stuff are kind of the high level choice you make.
[32:03] SPEAKER: And then typically the distro will figure the rest of that stuff out for you.
[32:07] SPEAKER: But, uh, it's worth, I think it's worth explaining this stuff,
[32:10] SPEAKER: just doing a quick overview. Uh, the, the,
[32:13] SPEAKER: the low level part of everything is the display server. So this is,
[32:16] SPEAKER: these are software. There's two main things that do this. One is called X org,
[32:20] SPEAKER: which is old and is kind of on the way out. The other one is Wayland,
[32:22] SPEAKER: which is new and often weird in a lot of cases. Um,
[32:27] SPEAKER: and software is written for them, right? So like you like steam is an X org app,
[32:31] SPEAKER: weirdly. And, uh, when you, but it runs on Wayland cause there's,
[32:35] SPEAKER: there's like translation layers that convert X or gaps into,
[32:38] SPEAKER: into Wayland apps. Basically. Um, you don't probably have to know that.
[32:42] SPEAKER: I think at this point I wouldn't do an X org distro.
[32:46] SPEAKER: I think Wayland is the way forward.
[32:47] SPEAKER: It supports things like HDR and variable refresh rate and all that kind of stuff.
[32:51] SPEAKER: X org is, is, is derived from X free 86,
[32:55] SPEAKER: which has been around for 40 years at this point or something like that. Um,
[32:58] SPEAKER: the, uh, display manager is one layer up from that.
[33:01] SPEAKER: So this is the thing that handles the login screen and it determines what
[33:05] SPEAKER: launches next. So it, you know, you get a login screen, it's a graphical prompt.
[33:09] SPEAKER: You're not logging into a console or anything like that, but it does say, Hey,
[33:13] SPEAKER: do you want to launch, which do you want to let you know?
[33:15] SPEAKER: Do you want to launch Katie? Do you want to watch neary?
[33:17] SPEAKER: Do you want to launch Umbriel? Do you want to launch game scope and steamos,
[33:20] SPEAKER: right? You can do all of those things, um, from those. And they're,
[33:25] SPEAKER: they're basically a graphical kind of handoff layer.
[33:27] SPEAKER: Now the weird thing about this is on windows, you configure your,
[33:31] SPEAKER: your display and typically that controls the login screen as well
[33:36] SPEAKER: on Linux that may or may not be depending on the,
[33:38] SPEAKER: on the choices of the distro maintainer made. So like on Katie and gnome,
[33:43] SPEAKER: often that those two things will be tied to each other.
[33:45] SPEAKER: If you use the complete stack of noctalia software, greeter,
[33:49] SPEAKER: noctalia, greeter, and Umbriel and all that, that'll work as well.
[33:53] SPEAKER: But if you're using like SDDM or some other, some other display manager,
[33:56] SPEAKER: you may have to do some separate configuration to get stuff lined up the way you
[33:59] SPEAKER: want there. That's a future down the road problem for you though. Uh,
[34:03] SPEAKER: the next layer in this stack is the window manager.
[34:05] SPEAKER: And this is the thing that controls like window placement and dragging windows
[34:08] SPEAKER: around and, and, um, how they, how they're laid out on the screen.
[34:12] SPEAKER: What happens when a windows on top of each other can windows even be on top of
[34:15] SPEAKER: each other? Uh, are you tiling or are you doing a normal,
[34:19] SPEAKER: like a more traditional layout, stuff like that.
[34:21] SPEAKER: You usually don't have to know this part unless you're a tiling window manager
[34:24] SPEAKER: person. And then you're running,
[34:26] SPEAKER: then you know that you're running hyper land or neary or Umbriel or,
[34:29] SPEAKER: or one of those, right? I three XM or whatever, there's a bunch of them.
[34:34] SPEAKER: And then the last part, and this is the one that matters.
[34:36] SPEAKER: This is the one that you're probably aware of. Uh,
[34:38] SPEAKER: this is the desktop environment and this is the collection of apps and applets
[34:42] SPEAKER: uh,
[34:43] SPEAKER: and like windows Chrome that controls what your desktop looks like.
[34:47] SPEAKER: It's what you probably think of as the, as the operating system. Uh,
[34:51] SPEAKER: so in Katie, you know, the, the,
[34:54] SPEAKER: the two main ones are Katie plasma and GNOME Katie plasma is kind of,
[34:59] SPEAKER: uh, more windows. Like it has a task bar in the bottom.
[35:02] SPEAKER: Your applications are all represented on those task bars. You know, they both,
[35:06] SPEAKER: both of them provide like system tools and control panels that let you do things
[35:11] SPEAKER: like connect to wifi and set the time and provide graphical interfaces for all
[35:15] SPEAKER: of this stuff that in Linux you can do from the command line.
[35:17] SPEAKER: But most normal people don't want to do that. Probably, uh,
[35:21] SPEAKER: GNOME is the other big one. It's more, uh, more Mac like, you know, there's a,
[35:25] SPEAKER: by default, it comes with a dock. There's a menu bar across the top.
[35:28] SPEAKER: That's universal. There's they, they do interesting overview stuff.
[35:32] SPEAKER: It's a very clean UI. I quite like it. Um, but, uh,
[35:37] SPEAKER: then there's a bunch of others. So there's things like a game scope,
[35:40] SPEAKER: which is,
[35:41] SPEAKER: which is a basically a window manager that then steam iOS runs a steam client
[35:46] SPEAKER: on top of a steam big picture client on top of,
[35:49] SPEAKER: and that's the entirety of like the full screen main steam deck and steam
[35:52] SPEAKER: machine interface, right? Uh, Neary and noctalia.
[35:56] SPEAKER: So on the Neary noctalia example, Neary is the window manager and noctalia is,
[36:02] SPEAKER: uh, um,
[36:04] SPEAKER: and Neary handles things like how the windows tile and how you move between
[36:08] SPEAKER: windows and stuff like that. And then noctalia provides all the control panels
[36:11] SPEAKER: and the things that let you connect to wifi and see your clipboard history and
[36:15] SPEAKER: change wallpapers and, and kind of stuff like that. Uh,
[36:19] SPEAKER: some distros make different, uh, installers,
[36:23] SPEAKER: like different distro installers for, uh, each desktop environment.
[36:27] SPEAKER: So like they might have a different installer for Katie plasma and a different
[36:30] SPEAKER: installer for GNOME, or they may, they may only do one or the other. Uh,
[36:34] SPEAKER: and then some like cashy just has a screen at the end of the install. It's like,
[36:37] SPEAKER: Hey, what desktop environment do you want? Do you want Neary? Do you want plasma?
[36:40] SPEAKER: Do you want, you know, it makes it very easy to try out different ones. Uh,
[36:44] SPEAKER: the thing that's important to know here is that generally speaking,
[36:46] SPEAKER: and sometimes this doesn't work, but most often it does. Um,
[36:49] SPEAKER: you can have multiples installed at once and there may be some weird downstream
[36:52] SPEAKER: consequences from that, but especially when you're in this kind of trial phase,
[36:56] SPEAKER: it's fine to put GNOME and Katie plasma on the same machine.
[37:01] SPEAKER: And then what'll happen is your,
[37:02] SPEAKER: your display manager will prompt that the login and say, Hey,
[37:06] SPEAKER: do you want to run plasma? Do you want to run and get home? What, which one,
[37:08] SPEAKER: which one are you looking for here? Um, it's, it's, uh,
[37:14] SPEAKER: it's, it sounds, I know this sounds complicated.
[37:17] SPEAKER: Like we're at a place where I've just hit you with an enormous amount of
[37:21] SPEAKER: information. Um, but the big thing to know,
[37:24] SPEAKER: like if you're coming from windows,
[37:26] SPEAKER: a good place to start is with Katie plasma and you can get the, uh,
[37:30] SPEAKER: Kabuto on, on the Ubuntu side, you can get the,
[37:33] SPEAKER: I think fedora ships with plasma out of the gate. I can't remember.
[37:36] SPEAKER: I don't actually use fedora all that often. Um, but you get, uh,
[37:41] SPEAKER: it's not as hard at like, once you get this installed and get up and running,
[37:44] SPEAKER: it's not as hard as it sounds like it is. It sounds really scary right now.
[37:48] SPEAKER: I know, but once you get going, you'll figure it out quickly. Uh,
[37:50] SPEAKER: there's a couple of other distros or desktop environments,
[37:54] SPEAKER: I guess that are probably worth talking about.
[37:56] SPEAKER: So popos ships this thing called cosmic,
[37:58] SPEAKER: which is their own home brew desktop environment. It's quite good. Uh,
[38:02] SPEAKER: it's designed to be easy for windows folks. So it has a lot of nifty features.
[38:06] SPEAKER: They also support things like tiling and some basic tiling functionality now.
[38:11] SPEAKER: So it's like, if you're trying pop, definitely try cosmic.
[38:14] SPEAKER: I think it's quite good. You can also install cosmic on a bunch of other things.
[38:18] SPEAKER: Um, there are also, uh, for, if you want to try something brand new,
[38:22] SPEAKER: I would advise spending some time in gnome or Katie first to kind of get the lay
[38:26] SPEAKER: of the land and then trying this.
[38:28] SPEAKER: But there are a ton of novel computer interfaces on Linux.
[38:31] SPEAKER: This is, this is one of the strengths of, of the,
[38:34] SPEAKER: of having choice be the kind of main main thing behind the whole platform.
[38:40] SPEAKER: Uh, tiling window managers have taken off in the last few years.
[38:43] SPEAKER: These are instead of, uh,
[38:45] SPEAKER: imagine a window manager where instead of the windows like you controlling where
[38:49] SPEAKER: the windows are and you dragging your browser on top of your word processor or
[38:52] SPEAKER: whatever, it just puts all of the,
[38:55] SPEAKER: all of the windows in a grid on your desktop.
[38:57] SPEAKER: And I'll take some screenshots of this so you can see what's going on. Um, but,
[39:01] SPEAKER: but you, you basically can set up workspaces that have, you know,
[39:05] SPEAKER: here's a workspace with my, with my software ID.
[39:08] SPEAKER: Here's a workspace with my audio editor. Here's our workspace with my chat apps.
[39:11] SPEAKER: Here's a workspace with my gaming stuff.
[39:13] SPEAKER: And then you can switch back and forth between them really well.
[39:15] SPEAKER: And the windows are all laid out in the same way every time you start your
[39:17] SPEAKER: computer.
[39:18] SPEAKER: So you can develop muscle memory for where your,
[39:22] SPEAKER: where your Slack window is or where your discord window is.
[39:24] SPEAKER: The tiling window managers are really convenient and powerful,
[39:27] SPEAKER: but it's setting them up. Uh, they often don't have the kind of, uh,
[39:31] SPEAKER: gentle onboarding that a KD or gnome has. They're,
[39:34] SPEAKER: they're all relatively new and they're getting there.
[39:37] SPEAKER: But you often like in order to configure how you switch between windows and
[39:40] SPEAKER: stuff like that, you often are going to want to load up a, um,
[39:44] SPEAKER: a text editor and change up,
[39:45] SPEAKER: change an actual flat file that it has a list of all the keyboard bindings and
[39:48] SPEAKER: stuff in it. So it can be a little bit much when you're starting out. Uh,
[39:53] SPEAKER: we'll talk a little bit more about some of these in a minute. I,
[39:55] SPEAKER: I find them to be incredibly powerful.
[39:57] SPEAKER: It's one of the things that kept me on Linux actually after I started the shift
[40:01] SPEAKER: from windows. Uh, but your mileage may vary. It's not for everyone. And,
[40:05] SPEAKER: and like I said, I wouldn't recommend anybody start out diving into this,
[40:08] SPEAKER: into the deep end of the pool,
[40:10] SPEAKER: especially if it's on a computer that you want to be able to use for work. Um,
[40:14] SPEAKER: the next thing let's talk about dual booting. So this is the last,
[40:17] SPEAKER: the last part of the, of the starter mode and, uh, the best,
[40:22] SPEAKER: we're going to talk about the best way to set up your machine to not screw
[40:24] SPEAKER: something up because you can, if you don't know what you're doing,
[40:27] SPEAKER: you can get into trouble here and you can wipe out your windows install,
[40:30] SPEAKER: which obviously is bad. So the first thing you should do is back up your drive.
[40:34] SPEAKER: There's a bunch of different ways to do that.
[40:35] SPEAKER: I'm not going to kind of get into it here.
[40:37] SPEAKER: Don't use the new windows backup tool that backs up all your crap into one
[40:40] SPEAKER: drive, uh, go in and find the old windows seven backup and restore tool. It's,
[40:45] SPEAKER: it's hidden in the, in the old school control panel under,
[40:48] SPEAKER: I think backups somewhere. Uh,
[40:51] SPEAKER: there's a bunch of other freeware apps that you can use to do this. Uh,
[40:54] SPEAKER: you can even do it using DD and, uh, your, your Linux,
[40:58] SPEAKER: one of your Linux bootable CDs. Uh, but, uh, I'll, I'll, um,
[41:02] SPEAKER: I'll see if I can find a link or two that give you some easy ways to do this,
[41:05] SPEAKER: to put in the show notes.
[41:06] SPEAKER: I'm not going to talk about it here though because it's,
[41:07] SPEAKER: it can be kind of complicated. Uh,
[41:10] SPEAKER: the next thing you're going to do is to shrink the partition,
[41:13] SPEAKER: a partition on a drive that's got a few hundred gigs free. Well,
[41:16] SPEAKER: more if you're going to do,
[41:17] SPEAKER: if you're going to play games because you need space for the games as well.
[41:20] SPEAKER: But the idea is look at one of your drives and in your computer,
[41:24] SPEAKER: look at one that has some empty space and you're going to use the windows disc
[41:27] SPEAKER: utility to just shrink that space. Uh, that's,
[41:30] SPEAKER: that's the most reliable way I've found to do this.
[41:32] SPEAKER: You can do it on the Linux side as well using G part D or the installers often
[41:36] SPEAKER: have a tool that, that, that calls G part D. Um, but I,
[41:39] SPEAKER: I find using the windows disc utility,
[41:41] SPEAKER: you're less likely to make a mistake that you regret later.
[41:44] SPEAKER: So the way you do that is you open up the disc, the windows disc utility,
[41:47] SPEAKER: and you can just hit the start button and type window disc utility. Uh,
[41:51] SPEAKER: and you pick the disc that you want to shrink.
[41:53] SPEAKER: You pick the one that has some empty space,
[41:55] SPEAKER: you right click on it and select shrink volume and then you drag the bar until
[41:58] SPEAKER: there's like, I would start at like 200 or 300 gigs. Um,
[42:03] SPEAKER: I'll put a link to the Microsoft doc that shows how to walks you through this
[42:07] SPEAKER: process as well. Um, and then, and then once that's done,
[42:10] SPEAKER: it'll take a few minutes.
[42:11] SPEAKER: Probably you reboot your computer with the,
[42:14] SPEAKER: with the vent toy thumb drive that we talked about before.
[42:16] SPEAKER: You're going to install vent toy on a thumb drive and copy a couple of ISOs over
[42:19] SPEAKER: there. And, and you're going to boot off of that ISO.
[42:22] SPEAKER: You're going to go into the UEFI on your computer,
[42:24] SPEAKER: which is usually like mash delete or hit F1 or F2 as it's booting.
[42:28] SPEAKER: And you're going to choose to boot off of that thumb drive.
[42:31] SPEAKER: And you're going to pick one of those distros and you're going to get in the
[42:34] SPEAKER: live CD and you're going to try it for a little bit and you're going to,
[42:36] SPEAKER: you know, you're going to start the installer.
[42:38] SPEAKER: And then when you get to the disc setup part,
[42:39] SPEAKER: you're going to say to use available space.
[42:43] SPEAKER: And you can just go with the defaults from there if you want.
[42:45] SPEAKER: But if you want to save yourself a little bit of a hassle in the future, uh,
[42:48] SPEAKER: make sure that that Linux boot partition is at least four, four gigabytes,
[42:52] SPEAKER: and is not the same as your windows boot partition.
[42:54] SPEAKER: So when you do the partition layout, you can hit, you know, custom,
[42:59] SPEAKER: or you can, you can choose it, choose one,
[43:01] SPEAKER: go forward and then come back and customize it. Uh, and, uh,
[43:05] SPEAKER: you want to make sure that that boot partitions four gigs, uh,
[43:08] SPEAKER: that'll give you lots of room for snap or snapshot shots and different kernel
[43:11] SPEAKER: versions and all that stuff.
[43:12] SPEAKER: You need kind of more space for a Linux boot partition than you do for a windows
[43:15] SPEAKER: boot partition. And ideally, I think Cashew does this by default. Now,
[43:19] SPEAKER: I don't know what besides doing these days,
[43:21] SPEAKER: but ideally you want your windows boot partition to be its own Island,
[43:26] SPEAKER: and then you want your Linux boot partition to be separate.
[43:28] SPEAKER: So what that does is windows has a bad habit of doing an update and just
[43:33] SPEAKER: nuking the boot partition and putting a new boot partition image on there.
[43:36] SPEAKER: When they change something about how the computer boots,
[43:39] SPEAKER: that's a huge pain in the butt for Linux users,
[43:42] SPEAKER: cause that'll wipe out all of your Linux boot partition configuration when it,
[43:45] SPEAKER: when it does that. So what in the modern era,
[43:48] SPEAKER: what you can do is have two boot partitions and the way Linux bootloaders work,
[43:52] SPEAKER: the way the Linux booting software works is it'll, it'll just say, okay,
[43:57] SPEAKER: if I'm booting Linux, we'll use this stuff in here.
[43:58] SPEAKER: And then if I'm doing windows,
[43:59] SPEAKER: I'm just going to go over to this other partition and we're not going to worry
[44:02] SPEAKER: about it anymore. I let, let, let whatever's there do to do its thing.
[44:08] SPEAKER: So, um,
[44:10] SPEAKER: I always recommend having a Linux boot partition. It's not the cleanest.
[44:15] SPEAKER: Like there are people who will say it's redundant to have two boot partitions,
[44:19] SPEAKER: but if you're actually using both OSS and you're doing updates on everything,
[44:23] SPEAKER: having the two OSS will save you having to reconstruct the Linux boot partition.
[44:27] SPEAKER: When Microsoft blows something away, um,
[44:30] SPEAKER: you may also get asked about things like bootloaders you want to install.
[44:32] SPEAKER: You might get asked about your desktop environments.
[44:34] SPEAKER: Hopefully you've looked at Katie and Gnome and some of the other options cosmic
[44:38] SPEAKER: decided what you want if you get asked about the desktop environment.
[44:41] SPEAKER: But if you get asked about the bootloader, there's several options.
[44:43] SPEAKER: They're all fine. Uh, it'll usually,
[44:46] SPEAKER: usually the installers are smart enough to look at whether your computer's
[44:49] SPEAKER: using is modern enough to use a UEFI or is using the old BIOS schemes.
[44:55] SPEAKER: If you're using a UEFI, I recommend lime mine as the bootloader.
[44:59] SPEAKER: Grub is also fine. Refined is great.
[45:03] SPEAKER: Depending on how much you want to be able to style them and make them look
[45:06] SPEAKER: fancy, you, you can choose why mine has some good options there.
[45:09] SPEAKER: Grub is pretty bare bones on that.
[45:12] SPEAKER: Refined is maybe the most styleable.
[45:14] SPEAKER: You can make your, your stuff look real fancy with refined.
[45:17] SPEAKER: I don't worry about that too much because I see this bootloader for like three
[45:20] SPEAKER: seconds every time I boot my computer, which is like once a day. But, uh,
[45:23] SPEAKER: lime mine is a good balance of kind of modern design and configurability and,
[45:28] SPEAKER: and functionality. So, uh, highly recommend, highly recommend that.
[45:34] SPEAKER: And then once your install is done,
[45:35] SPEAKER: you'll pull the thumb drive out of the computer, reboot it,
[45:37] SPEAKER: and you should see a boot menu. If you don't,
[45:39] SPEAKER: you might have to go into UEFI into the UEFI and change your boot order to point
[45:42] SPEAKER: to that Linux boot partition first,
[45:45] SPEAKER: but you should be able to switch back and forth between windows and Linux just by
[45:48] SPEAKER: rebooting. And, uh, congratulations. You're,
[45:50] SPEAKER: you're taking your first step into a bigger world.
[45:53] SPEAKER: Let's take a second and we'll talk about my Linux journey and do some questions
[45:56] SPEAKER: and then wrap up the show.
[46:04] SPEAKER: Okay. We're running kind of long here today. Uh, but I'm going to say, uh,
[46:08] SPEAKER: I'm going to, I want to talk about Umbriel a little bit. This is my,
[46:10] SPEAKER: the my Linux journey portion of the show. Uh, Umbriel,
[46:13] SPEAKER: we talked about it a couple of last week or the week before it's, uh,
[46:15] SPEAKER: noctilio's new window manager kind of replaces neary in my previous stack and it
[46:20] SPEAKER: supports multiple tiling layouts. I spent some time with it this week,
[46:23] SPEAKER: some more time with it this week. And it is absolutely rad. Um,
[46:27] SPEAKER: I went and ported my entire neary config over,
[46:30] SPEAKER: which took a couple of like an hour and a half one day. Um, but I,
[46:33] SPEAKER: I love being able to switch workspaces between the T to the traditional neary
[46:38] SPEAKER: scrolling tile layout where each window is beside all the others.
[46:41] SPEAKER: I can zing back and forth between them and the dwindle layout, which, which is,
[46:46] SPEAKER: uh, where the windows,
[46:47] SPEAKER: new windows that open on that desktop or that workspace just keep jamming into
[46:51] SPEAKER: increasingly smaller spaces. So like I use dwindle for my chat apps. Um,
[46:55] SPEAKER: like I have discord and signal and Slack and blue bubbles and a couple of other
[46:58] SPEAKER: things open all the time.
[47:00] SPEAKER: And the more important ones get slightly bigger spaces and then the other ones
[47:02] SPEAKER: get stacked up and I can move them around as needed. Uh, but it's, it's been,
[47:06] SPEAKER: it's been really good for that. There's other,
[47:09] SPEAKER: I'm still not using the stacking layout,
[47:10] SPEAKER: which is like what you would think of as like a normal windows or Mac iOS
[47:14] SPEAKER: windows on top of each other situation. Um,
[47:17] SPEAKER: I am using stacking except, except for, I guess there's an asterisk there.
[47:22] SPEAKER: I am using stacking on this thing called a scratch pad.
[47:26] SPEAKER: So scratch pads are almost like an overlay in a game or like a,
[47:29] SPEAKER: like the steam overlay in a game I hit a let's mod a super plus space and it pops
[47:35] SPEAKER: open an overlay window that has like things that I want always accessible in all
[47:41] SPEAKER: workspaces, I guess is what I'm using it for. Mostly you can,
[47:44] SPEAKER: you can have multiples of these, which is wild.
[47:46] SPEAKER: So you can have like one for your music app and one for, uh,
[47:49] SPEAKER: I saw some programmers were talking about having terminals open on one, uh,
[47:54] SPEAKER: applications that are running in the background are open on others.
[47:56] SPEAKER: So like I put my, uh, audio routing software on one of them,
[48:02] SPEAKER: uh, which is like the thing that controls,
[48:03] SPEAKER: which inputs go to which outputs and stuff like that. Uh,
[48:06] SPEAKER: I have my music app on that one as well. I do, uh, somebody,
[48:10] SPEAKER: somebody in one of the,
[48:12] SPEAKER: one of the noctalia pages was talking about putting their games on that so they
[48:16] SPEAKER: can make the games come and go really quickly. I thought that was neat. Um,
[48:20] SPEAKER: anyway, it's, it's, it's interesting to have like the separation between kind of,
[48:26] SPEAKER: I don't want to say rigid cause they're not rigid, but like more,
[48:29] SPEAKER: more structured window layouts on my normal desktops and workspaces.
[48:35] SPEAKER: And then the scratch pad,
[48:36] SPEAKER: which is like a dumping ground for post-it note apps or apps that you treat
[48:41] SPEAKER: almost like post-it notes. It's, it's really, really neat. Uh,
[48:44] SPEAKER: there are a couple of things I haven't gotten a chance to test out yet.
[48:47] SPEAKER: I have some to do's here, so I guess this is my homework for this week.
[48:51] SPEAKER: Some stuff is still kind of weird.
[48:53] SPEAKER: I haven't gotten their screenshot configuration working right.
[48:55] SPEAKER: I need to dip over. I've, I've gone over in the,
[48:58] SPEAKER: in the noctalia discord before and had good luck getting help from folks there.
[49:02] SPEAKER: Um, so I'll, I'll work on that this week and I want to make sure that, uh,
[49:05] SPEAKER: all of my normal launching apps that I automatically launched in Neary are
[49:10] SPEAKER: launching in noctalia because I think there's a couple of things that aren't
[49:12] SPEAKER: running in the background, which is causing me some problems. I'm having,
[49:16] SPEAKER: I'm having trouble getting OBS to work right in Unreal,
[49:18] SPEAKER: which isn't super surprising given how those things interact with each other at
[49:21] SPEAKER: a pretty low level. Uh, but I, I need to work that out.
[49:26] SPEAKER: And I need to test HDR and games cause Neary doesn't really support game tech
[49:29] SPEAKER: particularly well. So having HDR and games,
[49:33] SPEAKER: one of my favorite things about Umbriel is it lets you specify in the docs file,
[49:36] SPEAKER: which is the monitor you want to put games on.
[49:38] SPEAKER: And when I launched games on there,
[49:41] SPEAKER: they just automatically go to the right monitor, the HDR monitor,
[49:43] SPEAKER: HDR is on all that stuff. It seems like it seems very, very good. Um,
[49:50] SPEAKER: so I need to test HDR. I need to play some more games.
[49:53] SPEAKER: I need to set up the screen capture blocking for sensitive apps like password
[49:56] SPEAKER: managers. This is a, this is another Linux feature that I love.
[49:59] SPEAKER: You can just say in Neary, Hey, don't let,
[50:02] SPEAKER: don't let OBS ever capture a window from this application with this application
[50:06] SPEAKER: name. So like I can't accidentally stream my OBS pass by my one
[50:11] SPEAKER: password screen, which is, well, that's delightful.
[50:14] SPEAKER: It also means it's hard to take screenshots of that, which is,
[50:16] SPEAKER: which is also seems good. Um, but yeah, that's, that's, uh,
[50:21] SPEAKER: that's what I've been working on this week. Uh, and, uh, I'm curious, well,
[50:26] SPEAKER: we'll get to homework in a minute cause it's going to be Linux-y this week. Uh,
[50:30] SPEAKER: let's,
[50:30] SPEAKER: let's take a couple of questions from the audience and then wrap up the show.
[50:40] SPEAKER: Our first two letters are connected to each other. So, uh,
[50:44] SPEAKER: the first one's from Alex who says,
[50:46] SPEAKER: one thing I can't imagine using windows without is everything search.
[50:50] SPEAKER: It's incredible. I can get to my files and folders in a flash.
[50:53] SPEAKER: I introduced it to my coworkers and the whole office is using it now.
[50:57] SPEAKER: All the best Alex. And then he lived long and prospered, which good, good,
[51:00] SPEAKER: good emoji, Alex. Uh, Nick from Michigan here is the second one. Uh,
[51:05] SPEAKER: on my PC,
[51:06] SPEAKER: I use the void tools is amazing everything app to do my universal search.
[51:09] SPEAKER: And I always struggled finding something comparable on my Mac book whose search
[51:13] SPEAKER: was better than windows out of the box, but still worse than everything.
[51:16] SPEAKER: This week I went searching explicitly for a Mac equivalent for everything and
[51:20] SPEAKER: the solution I came up with was Cardinal.
[51:22] SPEAKER: It was intentionally built to emulate everything.
[51:24] SPEAKER: And so it was immediately easy to use and vastly improved my Mac experience.
[51:28] SPEAKER: I even installed it via the terminal and using homebrew traditionally shied away
[51:32] SPEAKER: from command line actions, preferring the easier GUI,
[51:34] SPEAKER: but take control and the tech pod have encouraged me to try things that are
[51:38] SPEAKER: uncomfortable to expand my knowledge and capabilities.
[51:40] SPEAKER: So this was the,
[51:41] SPEAKER: I struggled with including this last week because like replacing windows search
[51:45] SPEAKER: with everything is one of my favorite tips.
[51:47] SPEAKER: I felt like it's not exactly in the decrapifying the, the, the,
[51:51] SPEAKER: the taking control, but, but yeah,
[51:54] SPEAKER: so many people wrote in to remind me about everything. Thank you so much. Um,
[51:58] SPEAKER: everything is great. I highly recommend it. Uh,
[52:01] SPEAKER: it basically is full text search for documents in the, and it's insanely fast.
[52:06] SPEAKER: Uh, you can specify which folders you want it to search and which folders you
[52:09] SPEAKER: want it to not search. You can access it from, uh, from, well,
[52:14] SPEAKER: you can access it from a lot of different places,
[52:16] SPEAKER: but the most common way is to set up a keyboard shortcut that just pops up a
[52:19] SPEAKER: little, uh, a little text window you can type into,
[52:22] SPEAKER: and then it'll give you results, uh, highly recommended. It is,
[52:25] SPEAKER: it is a fabulous piece of software and I'm not, I'm not currently a Mac user,
[52:29] SPEAKER: but Cardinal got a couple of notes too. People seem to really like a Cardinal.
[52:33] SPEAKER: So thanks Nick and Alex for writing in. And yeah, if you,
[52:36] SPEAKER: if you use search on windows a lot, uh, definitely try everything. Uh,
[52:40] SPEAKER: you can even set it up to search your, your network shares,
[52:42] SPEAKER: which I find incredible. Our next question,
[52:46] SPEAKER: is from Nate in Fort Collins.
[52:50] SPEAKER: Hi, Will. This is Nate in Fort Collins. I'm out walking my dog right now,
[52:55] SPEAKER: but, uh, I had a thought. I last year bought a domain.
[53:00] SPEAKER: It happens to be the perfect domain for me.
[53:03] SPEAKER: I will not list it here for obvious reasons,
[53:06] SPEAKER: but aside from using it for my blue sky handle,
[53:08] SPEAKER: what are some other really good uses for having my own domain? Thank you.
[53:14] SPEAKER: Okay. This is, this is a complicated question,
[53:17] SPEAKER: but I like to do a fun and stupid things with my
[53:22] SPEAKER: domains. So, uh, well, okay.
[53:25] SPEAKER: There's obvious stuff like setting up a portfolio site, right? If you have work,
[53:29] SPEAKER: if you want to have a resume or portfolio or CV or whatever your professional,
[53:33] SPEAKER: uh, professional kind of link tree is for yourself, that's a fine thing to do.
[53:38] SPEAKER: I think that there's also, um,
[53:40] SPEAKER: setting up microservices on a domain is, is really convenient.
[53:43] SPEAKER: So, uh, setting up, uh, um, uh,
[53:46] SPEAKER: like a tail scale or a wire guard VPN and reverse proxying that into your house.
[53:51] SPEAKER: That's a little more complicated than I'll get into here, but,
[53:53] SPEAKER: but that's easy, relatively easy to do.
[53:55] SPEAKER: And that gives you a way for people to like,
[53:59] SPEAKER: if you want to play multiplayer games inside your house without giving out your
[54:02] SPEAKER: IP address, you can use that reverse proxy and the VPN to,
[54:06] SPEAKER: to let people in without opening up ports and stuff like that. Um,
[54:10] SPEAKER: what else there's, there's a bazillion different things. Like I, I've,
[54:14] SPEAKER: I've often, I've thought about doing a link shortener,
[54:17] SPEAKER: like my own link shortener, cause I,
[54:18] SPEAKER: it turns out I use short links kind of a lot and having a, like a,
[54:22] SPEAKER: not that Will Smith link shortener or content.town link shortener would be fun.
[54:28] SPEAKER: Um, like, look, the neat thing is once you have a domain,
[54:31] SPEAKER: you start thinking about what you're going to do with it. You,
[54:33] SPEAKER: there's a lot of, a lot of different options. Um,
[54:36] SPEAKER: I generally recommend against hosting your own email.
[54:39] SPEAKER: I think if you want to do email on your demand and set up fast mail or something
[54:42] SPEAKER: like that, don't try to host your own email server in 2026. It's a bad idea for,
[54:47] SPEAKER: I've talked about it before,
[54:48] SPEAKER: but it's really complicated to set up an email server and actually have people
[54:52] SPEAKER: on corporate and, and like commercial email services like Gmail,
[54:56] SPEAKER: see your email ever just shows up as spam for the most part. Um, but yeah,
[55:01] SPEAKER: I think that's, that's a good place to start.
[55:02] SPEAKER: I'd love to hear what people, what other people use their domains for too.
[55:06] SPEAKER: I know that there's a lot of like game servers.
[55:08] SPEAKER: I know there's a lot of, um, uh, VPNs,
[55:12] SPEAKER: but I'd love to hear some other weird things that you all have done with your
[55:14] SPEAKER: domains. And then our last question comes in from TV GM.
[55:19] SPEAKER: TV GM says, do you have a strategy for sinking dot files between computers?
[55:24] SPEAKER: I use sync thing for sinking document files,
[55:26] SPEAKER: like obsidians markdown files between my computer, home server and phone.
[55:30] SPEAKER: And it works really well,
[55:31] SPEAKER: but dot files are a bit more complicated as they're scattered around the computer
[55:35] SPEAKER: in the dot local dot config dot var folders. And there are some things I don't
[55:39] SPEAKER: want to sync like configs that contain display settings. Um,
[55:43] SPEAKER: also thank you for recommending neary and noctalia.
[55:45] SPEAKER: It's truly a game changer for interacting with a desktop environment. Uh, yeah,
[55:49] SPEAKER: thanks TV GM for sending the question. Yeah,
[55:51] SPEAKER: it is absolutely a game changer for interacting in a desktop. Um,
[55:54] SPEAKER: so I am really strategic about where I sync dot files for folks who don't know
[55:58] SPEAKER: dot files and Linux are essentially config files. So they can change,
[56:02] SPEAKER: can they like the, like the dot config slash neary slash config dot KDL file
[56:07] SPEAKER: contains your, your display settings, your key binds,
[56:11] SPEAKER: your apps that start when the, when the,
[56:14] SPEAKER: when the computer boots all sorts of different settings and some of them,
[56:19] SPEAKER: you want to separate it out. And some of them you don't.
[56:21] SPEAKER: So I think my neary files with get,
[56:24] SPEAKER: but I don't sync my entire dot files repository for a couple of reasons.
[56:28] SPEAKER: One is that I, I, my fear, I haven't actually looked at this,
[56:32] SPEAKER: but my fear is that there's stuff I don't want put on the broad internet,
[56:35] SPEAKER: even if it's in a private repository and get up or something like that. Um,
[56:39] SPEAKER: because it has like API keys or passwords or whatever private
[56:44] SPEAKER: information that shouldn't be distributed broadly. Um, so I, I,
[56:49] SPEAKER: the stuff that I share is usually stuff that I've created by hand, um,
[56:53] SPEAKER: for things like my noctalia configuration,
[56:54] SPEAKER: which is a separate Tamil file.
[56:56] SPEAKER: I think I usually do that manually because that stuff doesn't change all that
[57:00] SPEAKER: often. I'm um, I do know that people like,
[57:04] SPEAKER: one of the things you can do if you want to use the get method,
[57:09] SPEAKER: you can do a get ignore for specific files and then you have to go through the
[57:13] SPEAKER: hassle of secreting out the stuff that you want to be secrets. Um,
[57:17] SPEAKER: you can use like on the neary config and the unreal config and stuff like that,
[57:20] SPEAKER: you can do include files. So like on my neary, on my neary repo,
[57:25] SPEAKER: I, uh, let's see,
[57:27] SPEAKER: I get ignore the monitor and the
[57:32] SPEAKER: workspace settings on a per machine basis. And those are standalone files.
[57:36] SPEAKER: So I just don't, I don't sync those between computers, uh,
[57:39] SPEAKER: which means that my laptop has its own monitors file and my desktop has its own
[57:43] SPEAKER: monitors file, which works great. I think that's it for now. I,
[57:46] SPEAKER: I'm curious what other people do. I know that I know there are also tools.
[57:49] SPEAKER: If you're on more traditional window, a desktop environments,
[57:51] SPEAKER: like Katie or gnome that will, that will sync your settings,
[57:54] SPEAKER: a little like package up your settings, uh, for your desktop environment in one
[57:57] SPEAKER: file. And then you can use local send or something simple like that to move it
[58:00] SPEAKER: back and forth. I,
[58:02] SPEAKER: I don't like doing that stuff cause I do worry about leaking a private and like
[58:07] SPEAKER: stuff. I don't want public, like again, those API keys and stuff like that. So,
[58:12] SPEAKER: um, yeah, I, I would do it on a per, per, uh,
[58:16] SPEAKER: per setting basis and I would only do it for files that I manage manually.
[58:22] SPEAKER: Um, because I don't, I do worry that other,
[58:25] SPEAKER: like the automatically managed files might have things that they're not supposed
[58:28] SPEAKER: to have in them. So that'll do it for us this week on questions.
[58:31] SPEAKER: If you have a question, you can send it to take control@content.town. Again,
[58:34] SPEAKER: that's take control@content.town. Thanks to everybody who sent in questions. Uh,
[58:38] SPEAKER: I, we were low on audio questions so you can send in if, if you sent them in
[58:42] SPEAKER: before the show started and I haven't gotten to it yet,
[58:45] SPEAKER: feel free to send it in again. Uh, alter alternately,
[58:48] SPEAKER: if you have another question, you can just grab your, your voice recorder. Uh,
[58:51] SPEAKER: I think Nate said he was walking his dog when he recorded his question.
[58:53] SPEAKER: You can hold it up to your mouth, start recording, talk into the phone.
[58:57] SPEAKER: They sound really good. I'm happy to put them in. So anyway,
[59:00] SPEAKER: thanks everybody for sending in your questions.
[59:09] SPEAKER: Okay. Last step. Last thing. We're at the end of the show.
[59:11] SPEAKER: Thanks everybody for listening and hanging out. Uh, this week's,
[59:15] SPEAKER: last week's homework was to do some or all of the windows fixes above and hop in
[59:19] SPEAKER: the discord, uh, and share, share your share what you've done or blue sky or
[59:23] SPEAKER: whatever. Uh, people shared a lot of tips.
[59:26] SPEAKER: We talked a bunch about LTSC versions of windows.
[59:29] SPEAKER: Those are the ones that are designed to talk about a little bit last week,
[59:32] SPEAKER: but those are the ones that are designed for like, uh, uh,
[59:36] SPEAKER: airport screens and ATMs and information kiosks and stuff like that. Uh,
[59:41] SPEAKER: we talked a little bit about de-bloating scripts. Uh, we talked, uh,
[59:44] SPEAKER: a couple of people shared some stuff that I thought was actually pretty good.
[59:48] SPEAKER: Bug nine 29 recommended a couple of things that he had gotten from a YouTube
[59:52] SPEAKER: channel, JZ two cents, uh,
[59:54] SPEAKER: including shut up 10 plus plus, uh,
[59:59] SPEAKER: which turns off the windows nags, nagging notifications. Um,
[1:00:03] SPEAKER: I haven't, I haven't used those personally,
[1:00:05] SPEAKER: but several people did recommend that one in particular. And, uh,
[1:00:10] SPEAKER: I, I, enough people recommended it that I feel safe passing that on. So, uh,
[1:00:15] SPEAKER: it's called shut up plus plus, and I'll put a link to it in the,
[1:00:18] SPEAKER: in the show notes as well.
[1:00:19] SPEAKER: So the interesting thing is I had already done the windows tips,
[1:00:22] SPEAKER: so I didn't have any time. I didn't have any homework to do last week.
[1:00:25] SPEAKER: So I did something else. Um,
[1:00:27] SPEAKER: one of the things that you do if you're a podcaster these days is you create a
[1:00:30] SPEAKER: bunch of vertical clips that go into like a YouTube shorts and Tik TOK and
[1:00:35] SPEAKER: Instagram reels and stuff like that. And I,
[1:00:39] SPEAKER: I hate doing that because it takes a really long time.
[1:00:42] SPEAKER: Typically I spend a couple of hours editing the show after it's done,
[1:00:46] SPEAKER: and then another three or four hours pulling out the clips and putting on the
[1:00:48] SPEAKER: captions and doing all the stuff that you're supposed to do for those.
[1:00:51] SPEAKER: And so I loaded up a local LLM on my computer and I
[1:00:56] SPEAKER: had it generate a script that would ingest the video
[1:01:01] SPEAKER: from the podcast and, um,
[1:01:04] SPEAKER: like analyze the transcript that it generates and kind of identify things
[1:01:09] SPEAKER: that it thought might be interesting to people on social media.
[1:01:13] SPEAKER: Again, using a local model and then spit out a list of those.
[1:01:17] SPEAKER: And then I built a,
[1:01:18] SPEAKER: then I had to build a web GUI or a GUI around that and do a bunch of other
[1:01:21] SPEAKER: stuff and put the captions on and let me write the clip titles and the copy
[1:01:27] SPEAKER: and then post them into the, into the channels automatically.
[1:01:31] SPEAKER: So that took me like three or four hours with the, with the local model. Um,
[1:01:35] SPEAKER: and the code was generally quite clean.
[1:01:37] SPEAKER: Like I didn't have to fix a whole lot manually. So I was,
[1:01:39] SPEAKER: I was pretty impressed with it. Um, but it turned a task that I spent three,
[1:01:43] SPEAKER: four hours on every episode into like 30 minutes into a task that now takes
[1:01:48] SPEAKER: about 30 minutes. And I think the results are actually better.
[1:01:51] SPEAKER: So I'm curious what folks think. I'm like,
[1:01:54] SPEAKER: I think everybody knows how I feel about, about, um, generative AI for,
[1:01:59] SPEAKER: for art and words and music and stuff like that.
[1:02:02] SPEAKER: I feel like the code is maybe the one thing it's actually kind of good at.
[1:02:05] SPEAKER: And this kind of con this, this was a, this was a eye opening moment for me,
[1:02:10] SPEAKER: how, how easy this was to, to set up and do. Um, so anyway,
[1:02:14] SPEAKER: that that's what I did for my homework, your homework this next week,
[1:02:17] SPEAKER: all of our homework for this next week is to set up a thumb drive with Ventoy
[1:02:21] SPEAKER: and try some live CDs and then report back, uh,
[1:02:24] SPEAKER: in the comments thread or on the socials or on discord,
[1:02:27] SPEAKER: how it went for you and what you liked and what you didn't like.
[1:02:29] SPEAKER: And if you're going to try a dual boot. So, uh, do that. Uh,
[1:02:33] SPEAKER: thanks everybody for listening. Thanks everybody for supporting the show.
[1:02:36] SPEAKER: I really appreciate each and every one of you. And, uh,
[1:02:39] SPEAKER: thanks to all the patrons, all the people who are subscribed.
[1:02:41] SPEAKER: If you want to find out how to support the show,
[1:02:43] SPEAKER: you can go to take control.content.town/subscribe cost six bucks a month.
[1:02:48] SPEAKER: You get access to the full, uh, you get access to ad free, uh, audio feeds.
[1:02:53] SPEAKER: You get access to early access to episodes. As soon as I finished editing,
[1:02:57] SPEAKER: I posted up for the, for the subscribers.
[1:02:59] SPEAKER: And then also you get access to the discord where people are already like, it's,
[1:03:03] SPEAKER: we're, we're four,
[1:03:04] SPEAKER: we're less than a month into this and people are already helping each other with
[1:03:06] SPEAKER: their Linux problems, which is like, I absolutely love that. So, uh,
[1:03:11] SPEAKER: again, it's take control.content.town/subscribe.
[1:03:14] SPEAKER: I appreciate everybody who's, who's subscribed. There's options.
[1:03:17] SPEAKER: There's an option to tip. If you want to do, don't want to do an ongoing thing.
[1:03:20] SPEAKER: A couple of people have taken advantage of that. They don't,
[1:03:22] SPEAKER: they don't like recurring subs, uh, which I get. Uh, so anyway,
[1:03:26] SPEAKER: thanks everybody. Uh,
[1:03:27] SPEAKER: we will see you all next week on the show and I hope you have a good week.
[1:03:33] SPEAKER: Bye.
