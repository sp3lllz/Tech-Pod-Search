---
episode: 15
title: 14: It's Just Math
date: 2019-12-22
guests: none
duration: 59:37
---

[00:00] SPEAKER: Wait for the bell to stop. We got a minute. Do you think somebody actually pulls the thing?
[00:04] SPEAKER: I don't know. It's very timely. It's every hour.
[00:07] SPEAKER: Have you ever done that? Have you ever gotten to pull a bell tower?
[00:10] SPEAKER: No.
[00:11] SPEAKER: When I was at the Washington Cathedral as a kid, as like a 12-year-old,
[00:15] SPEAKER: they would let the kids jump on the bell ropes and pull them.
[00:18] SPEAKER: Do you have to literally jump on it and like follow your weight?
[00:20] SPEAKER: It's like a rope. You know those velvet ropes that are like barricading entrances to things?
[00:27] SPEAKER: It's like one of those.
[00:28] SPEAKER: Why is it so lush?
[00:30] SPEAKER: Because you have to grab onto it with both hands and jump up and your whole body weight.
[00:35] SPEAKER: So I watched all the little kids mess up. And then when I said, "Anybody else want to try?" I was like,
[00:40] SPEAKER: raised my hand. And I was like six feet tall at the time, 12 years old. I jumped as high as I
[00:46] SPEAKER: could, grabbed it and yanked with my arms. And the woman giving the tour just flinched. She was like,
[00:51] SPEAKER: "Okay, you're done."
[00:52] SPEAKER: I was going to say, the next thing you know, the bell goes tumbling down the bell tower.
[00:55] SPEAKER: Well, no, no. They just didn't want it to ring.
[00:58] SPEAKER: The point was you have to have a certain amount of mass to make it ring.
[01:01] SPEAKER: Once it starts, there's probably no stopping it, right?
[01:03] SPEAKER: Once it gets going, yeah, it's going to go.
[01:04] SPEAKER: You're going to hear it until it's gone.
[01:06] SPEAKER: It's going to ring the number of times that gravity and Newton intended.
[01:28] SPEAKER: Hey, Brad.
[01:29] SPEAKER: Hi, Will.
[01:30] SPEAKER: I think we should made a tech pod.
[01:32] SPEAKER: I'm sorry.
[01:33] SPEAKER: Brad and Will made it. Welcome to Brad and Will Made a Tech Pod. I'm Will.
[01:35] SPEAKER: Are we in the present or the future?
[01:37] SPEAKER: Well, it's the past for them.
[01:39] SPEAKER: Okay.
[01:40] SPEAKER: But we're in the present.
[01:41] SPEAKER: How does linear time work?
[01:43] SPEAKER: Well, look, I have a pretty good understanding of this. I've completed Outer Wilds.
[01:46] SPEAKER: Okay.
[01:47] SPEAKER: And I feel like I understand.
[01:49] SPEAKER: Good handle on cause and effect.
[01:50] SPEAKER: I can see through time. At the end of the day, nothing we do is ever going to matter because
[01:57] SPEAKER: it's all just going to, you know, heat death of the universe, man. It's inevitable.
[02:00] SPEAKER: You've met yourself now.
[02:01] SPEAKER: I know me. So I might've been the first person who did that.
[02:04] SPEAKER: Really nothing else to do. You've done everything there is.
[02:07] SPEAKER: Uh-huh. I've seen it all.
[02:08] SPEAKER: Except for how rate tracing works.
[02:11] SPEAKER: I've seen that too.
[02:12] SPEAKER: That's the one thing that we're trying to demystify here.
[02:14] SPEAKER: Remember in the nineties, when you went and saw...
[02:18] SPEAKER: I was alive then.
[02:19] SPEAKER: When you saw Toy Story and...
[02:21] SPEAKER: I don't think I actually ever went to see that movie. I think I saw it like years later.
[02:24] SPEAKER: Okay.
[02:25] SPEAKER: I don't know. Yes. I remember the cultural zeitgeist.
[02:28] SPEAKER: Yeah. And people were like, Oh my God, computer graphics. This is the future.
[02:32] SPEAKER: And then you would like the video game people two years later or whatever,
[02:36] SPEAKER: rolled out the 3d effects and you were like, Oh my God, I can get this on my computer at home.
[02:40] SPEAKER: And then they came along a few years ago later and promised real-time Toy Story.
[02:45] SPEAKER: And then it didn't quite get out.
[02:46] SPEAKER: Well, I mean, there was a Toy Story game and it ran in real time, but it did not look like Toy
[02:49] SPEAKER: Story. But at the same time, like the Pixar nerds and the computer graphics nerds were like, yeah,
[02:56] SPEAKER: this ray tracing thing. You're never going to see this. It's never going to happen live.
[02:59] SPEAKER: Well, do I have a story for you?
[03:01] SPEAKER: Oh, they were wrong.
[03:03] SPEAKER: You could buy a video card today for somewhere between 500 or $300 and a thousand dollars that
[03:07] SPEAKER: will rate or $2,500. You want to get the fancy fancy that will ray trace for you live.
[03:12] SPEAKER: Yeah. It's wild.
[03:14] SPEAKER: We've all seen it.
[03:14] SPEAKER: That's what we're here to talk about. It's crazy.
[03:17] SPEAKER: We're talking about real-time ray tracing today.
[03:18] SPEAKER: Yes. Yes.
[03:19] SPEAKER: I realized last week that we didn't ever say what we were talking about.
[03:21] SPEAKER: Yeah.
[03:22] SPEAKER: It was led lights and home automation.
[03:24] SPEAKER: Yeah.
[03:24] SPEAKER: Christmas tree lights.
[03:25] SPEAKER: That was the topic.
[03:25] SPEAKER: Yeah. That was the topic.
[03:26] SPEAKER: Lights, photons.
[03:28] SPEAKER: Yeah. So I had a friend. Yeah. Okay. So yes, I was, I was deep in the quake scene.
[03:33] SPEAKER: Yeah. Who, who did your favorite plan pile back in the day?
[03:37] SPEAKER: Probably Carmack. I mean, so I, I mean, real-time graphics were sort of my
[03:44] SPEAKER: first love besides actually playing games. Like at some point I thought,
[03:47] SPEAKER: Oh man, I want to be a graphics programmer. That sounds amazing. And then I realized I
[03:51] SPEAKER: had a little aptitude for math and I hated the subject. So that didn't last, but I find the
[03:57] SPEAKER: subject fascinating. And as much as I was into playing quake, I was also into all the developments
[04:01] SPEAKER: with 3d accelerators and stuff. But on top of that, cause yeah, like you didn't really hear,
[04:06] SPEAKER: you certainly did not hear the phrase ray tracing associated with games back then.
[04:10] SPEAKER: Well, I mean, you kind of did because the way they used light maps to generate quakes,
[04:15] SPEAKER: was basically ray tracing. It just wasn't real-time they would run, but as a,
[04:18] SPEAKER: as a practical real-time application, it didn't exist. And the thing I was going to say was I
[04:22] SPEAKER: have a friend who was pretty big into visual effects back then. And I heard from him numerous
[04:29] SPEAKER: times because he was in that world that if we ever got to the point of real-time, real-time
[04:35] SPEAKER: ray tracing, that was the Holy grail. Like that was kind of the thing that congratulations,
[04:40] SPEAKER: like there was currently no expectation that it would happen. Yes. But if it did exist,
[04:44] SPEAKER: like that would be it. That would be the final, obviously it could be improved.
[04:48] SPEAKER: We're definitely at the carpenter's cup version of the Holy grail then.
[04:51] SPEAKER: Right. Right. Yes. It's like, well, so it's nascent right now, but, but it is a,
[04:56] SPEAKER: it is a massive, I don't know how this phrase sounds, but paradigm shift in the way graphics
[05:01] SPEAKER: are done. It's, it's, it's, it's been a weird thing watching these first RTX cards come out
[05:07] SPEAKER: because the problem for me, like basically watching a bunch of people look at it and go like,
[05:12] SPEAKER: oh, well, I guess that looks good. I guess it's a little bit shinier, but I don't really get the
[05:15] SPEAKER: big deal because the fakery had gotten so good. That's it exactly.
[05:20] SPEAKER: Like all, all of the, all the ways that people have fudged and approximated what ray tracing
[05:25] SPEAKER: just does for real have gotten so effective at simulating those effects. But now that we
[05:29] SPEAKER: have this very rudimentary version of the real thing, like it's almost indistinguishable.
[05:33] SPEAKER: Well, and, and just to be clear, ray tracing is just one part of what make made like Toy
[05:39] SPEAKER: Story look like Toy Story, right? They also like Toy Story doesn't use textures to make,
[05:43] SPEAKER: to give things surface. They use math to define what the surface should look like,
[05:46] SPEAKER: what the volumes should look like. And then they would run, they would adjust the numbers on the,
[05:50] SPEAKER: on the, on each material until it, it had the characteristics that they wanted. So like,
[05:56] SPEAKER: so that Woody's nose has the appropriate whorls and stuff like that on his wood.
[05:59] SPEAKER: Yeah. And like primitive versions of some of those
[06:02] SPEAKER: concepts have also been coming about in real time games in the last few years too.
[06:06] SPEAKER: Yeah. And like demo, like if you look at demo scene stuff, which is always a good place to
[06:09] SPEAKER: see what people can do with current hardware, like they've been doing like those, those,
[06:14] SPEAKER: you know, those little things you download, it's like a 60 kilobyte executable.
[06:17] SPEAKER: Oh yeah. You have a 64 K scene or 4K even. Yeah. Like the demo scene is some crazy shit.
[06:23] SPEAKER: Well, you download those and then you run that little tiny program. That program generates all
[06:27] SPEAKER: of the textures and all of the math and all of the descriptions of all the things that you're
[06:29] SPEAKER: then going to see. Doing everything algorithmically instead of with giant asset files.
[06:33] SPEAKER: Exactly. So, so yeah, like we've been moving toward that for a while, but we're not
[06:37] SPEAKER: like, just to be clear with an RTS card, you can probably show like something that looks
[06:42] SPEAKER: like a toy story scene and render it and it'll look, it'll look close, but it's still not,
[06:47] SPEAKER: it's still not like running render man, Pixar's custom material stuff and all the,
[06:50] SPEAKER: all the ray tracing stuff that they do on a giant compute cluster, even in 1996 or 95 or
[06:55] SPEAKER: whatever that is. It was a very early first attempt at bringing this tech about.
[06:59] SPEAKER: Well, the thing you said is it's like, so part of the reason you use like a materials
[07:05] SPEAKER: engine to render what surfaces look like is, is we've generated a lot of techniques to fix
[07:11] SPEAKER: skewed texture rendering over the years. Like, like if you think about bilinear, trilinear,
[07:16] SPEAKER: and isotropic filtering for textures, all of those things are designed to fix the errors that
[07:22] SPEAKER: are caused by not, not just defining the material mathematically. Right. So, you know, it's all
[07:31] SPEAKER: part of applying a 2D image and making that the, what a 3D object looks like.
[07:38] SPEAKER: You get a lot of artifacts by, by workarounds, by using workarounds and trickery.
[07:44] SPEAKER: Well, and over the years we've gone, so we use, most games use what's called a rasterization
[07:48] SPEAKER: pipeline, which basically means they break down a series of polygons into the smallest possible
[07:52] SPEAKER: triangles. And then they apply textures and then they maybe do more rendering passes on top of
[07:57] SPEAKER: there that apply like things like a shininess and reflections and lighting and shadows and
[08:04] SPEAKER: ambient occlusion, which is just another way. It's like a way of saying how the light bounces around,
[08:09] SPEAKER: how the ambient light of the room bounces around and makes some dark spots like under your coffee
[08:13] SPEAKER: table or a brighter spot on top of the table and how that stuff all works.
[08:18] SPEAKER: Yeah. It's been fun following the stuff from kind of the beginning.
[08:20] SPEAKER: Yeah.
[08:21] SPEAKER: Because you saw the evolution and I, you know, I only have a layman's understanding of most
[08:25] SPEAKER: of the stuff, but like lighting, for example, went from being applied on a per face basis,
[08:30] SPEAKER: on a per surface. Well, that wasn't, that was after that. Right. Wasn't vertex level.
[08:34] SPEAKER: Oh, I guess the like Garron lighting and all that stuff and TIE fighter and stuff like that.
[08:37] SPEAKER: That's basically like flat shading. Right. More or less. And then, yeah. And then lighting began
[08:42] SPEAKER: to exist on a per vertex level. Well, you started with no lighting. Wolfenstein has no lighting.
[08:46] SPEAKER: There's just like a circle. That's a black circle on the ground underneath the dudes.
[08:49] SPEAKER: Right. Right. But then you got, you got flat shading and then you got vertex.
[08:52] SPEAKER: Yeah. And then I think it was per pixel after that.
[08:55] SPEAKER: There's some per pixel, like you can do some dynamic per pixel lighting. That stuff started,
[08:58] SPEAKER: I feel like Doom 3 was maybe the first time I saw that for real where the lighting, the lights were
[09:03] SPEAKER: like, if you think about like a Splinter Cell game where you could shoot light bulbs out and
[09:11] SPEAKER: that part of the map would go dark. Right.
[09:12] SPEAKER: I don't know how they did that, but my guess is they had like light maps that were tied to
[09:15] SPEAKER: individual objects in the world. When you'd shoot the light out, then that light map would just turn
[09:19] SPEAKER: off or change. Whereas with Doom, Doom 3, you could shoot at a light and the light would start
[09:27] SPEAKER: moving and the shadows and stuff would move dynamically. And that was bonkers.
[09:30] SPEAKER: It was mind blowing at the time. Like it was completely bananas. Now it's like super commonplace.
[09:35] SPEAKER: It's not super commonplace, but I mean, it's more like I played, what was it? It's Antichamber,
[09:43] SPEAKER: maybe. I feel like they did stuff with like, Control does a ton of stuff with lights.
[09:45] SPEAKER: Yes. Yes.
[09:46] SPEAKER: So Control is one of the ray tracing games. The thing that surprised me about these RTX cards is
[09:50] SPEAKER: usually in the, okay, let's take one step even further back than that.
[09:56] SPEAKER: This is a big topic.
[09:57] SPEAKER: There's a lot here. In the old days, when people would make a graphics accelerator,
[10:02] SPEAKER: they would accelerate like one thing. They would like accelerate trilinear filtering,
[10:05] SPEAKER: which is a way of making the skew of the textures look right when you're looking at them at weird
[10:10] SPEAKER: angles. And they'd put a little piece of Silicon in there that accelerates that, like the rendering
[10:14] SPEAKER: of those, the different layers of the trilinear filter texture. And each of those features that
[10:21] SPEAKER: they would add would be like a hard coded thing that you could do.
[10:25] SPEAKER: And again, that existed in the chip design.
[10:27] SPEAKER: In the chip design and in the API. So like you, if you wanted to do trilinear filtering,
[10:31] SPEAKER: you would call this API call as a developer and you would provide these art assets and it would
[10:35] SPEAKER: just render them at the right stage of the filter.
[10:38] SPEAKER: But what I mean is if you wanted to use a different filtering technique.
[10:41] SPEAKER: You're probably fucked.
[10:41] SPEAKER: You were not going to get hardware acceleration. You would have to develop it in software. And
[10:44] SPEAKER: that was insane or not possible.
[10:46] SPEAKER: Or you could write, like there were, there there's always hacks. So like you could
[10:50] SPEAKER: change the way the trilinear filter texture was stored. So there was something weird you could
[10:53] SPEAKER: do. I'm sure developers got super creative with it. What I mean is you were not, I mean,
[10:57] SPEAKER: what I guess what I'm building up to is this was pre sort of programmable shader.
[11:01] SPEAKER: It was a fixed function pipeline.
[11:02] SPEAKER: Yes.
[11:02] SPEAKER: So basically like you would do everything on the CPU and then you'd hand off the scene.
[11:07] SPEAKER: You'd hand off the scene and then the GPU would break down, break that down into triangles.
[11:14] SPEAKER: Right.
[11:14] SPEAKER: And then it would apply the lighting pass and the, and the shadow pass and the, you know,
[11:18] SPEAKER: whatever ambient world effects and all that stuff to that.
[11:21] SPEAKER: And so that, I guess that's where the first, the Geforce 256 came in, right? Because it moved the.
[11:26] SPEAKER: It had hardware transform and lighting.
[11:27] SPEAKER: It moved the geometry and lighting calculations from the CPU onto the GPU.
[11:30] SPEAKER: Yeah. And that was a, that's a big deal.
[11:31] SPEAKER: That was, I mean, that to me is probably somewhat analogous to where we're at with ray tracing now.
[11:37] SPEAKER: Right. Like it's a, it's a very, I mean, not quite the same thing, but in terms of it being like a
[11:42] SPEAKER: significant leap forward that is going to take a little time to fully reach fruition.
[11:47] SPEAKER: Well, it, so it took a, it took a computationally expensive thing
[11:51] SPEAKER: for the CPU and made it essentially free.
[11:53] SPEAKER: Right.
[11:53] SPEAKER: Right. For the, for, on the GPU. And, and if you look at the history of GPUs,
[11:57] SPEAKER: that's what's happened over and over again.
[11:58] SPEAKER: Yeah.
[11:59] SPEAKER: Right. Like in, in the, through the 3D of X made texture mapping really cheap.
[12:02] SPEAKER: Okay. You know, and it, and, and the hardware transform hardware set up the, the, the triangle
[12:09] SPEAKER: set up for the scene is what the GeForce 256, when you came, when you get to like later on,
[12:14] SPEAKER: when they started adding programmable shaders with, I guess the GeForce three was the first
[12:19] SPEAKER: thing that had to kind of rudimentary version of that.
[12:21] SPEAKER: Direct X three, I think.
[12:22] SPEAKER: No direct. It was direct. That would have been direct X seven or four.
[12:25] SPEAKER: Oh God. You're right. I think a DX eight actually.
[12:27] SPEAKER: It was DX eight was with the 5,800, the one after the GeForce four.
[12:31] SPEAKER: Okay.
[12:31] SPEAKER: So GeForce three and four are essentially the same hardware. There was no GeForce five. I think
[12:35] SPEAKER: that's when they went to the 5,800, 5,700 series, which was, they were terrible, bad cards.
[12:40] SPEAKER: And I think it's a version of the GeForce three in the original Xbox.
[12:43] SPEAKER: Like that's the era we're talking about.
[12:45] SPEAKER: It's like a GeForce two chip set with a GeForce, a modified GeForce three GPU.
[12:50] SPEAKER: Yeah.
[12:52] SPEAKER: Or like a, yeah.
[12:53] SPEAKER: Yeah. But around that era is when the first programmable shader stuff started happening,
[12:58] SPEAKER: right?
[12:58] SPEAKER: Well, in that first programmable shader stuff was mostly good for things like normal maps and
[13:02] SPEAKER: for like adding rather than adding like a 2d texture to a surface, adding 3d textures to
[13:07] SPEAKER: surfaces and stuff like that. You could do a little bit of reflections. I feel like you
[13:11] SPEAKER: could do that in the N64 because that SGI chip had some weird memory access stuff. So like the
[13:17] SPEAKER: metal map Mario and stuff like that was probably shaders that were rudimentary by today's standards.
[13:23] SPEAKER: But that's the distinction I was trying to draw before. Am I right? Like assuming,
[13:28] SPEAKER: like you were talking about earlier, you've got rigid functions that are accelerated in hardware,
[13:31] SPEAKER: but have to be used more or less as intended by the hardware and API developers.
[13:36] SPEAKER: And then the move to this was now you can start kind of implementing your own functionality and
[13:41] SPEAKER: have the hardware accelerated. You can write little programs that run on a per pixel or
[13:44] SPEAKER: per vertex basis. So that's what a shader is. So that was another major leap forward.
[13:49] SPEAKER: That was the last kind of big leap forward.
[13:51] SPEAKER: Right. And that's been 15 plus years.
[13:53] SPEAKER: So everything passed the launch of the first programmable shader cards, which kind of 5800,
[13:59] SPEAKER: kind of the original Radeon. At that time, the Radeon was, I think, the better card.
[14:04] SPEAKER: The next steps there were getting the APIs to the point that the languages that wrote
[14:08] SPEAKER: those little programs were more capable. And then just putting boatloads of those processes on,
[14:13] SPEAKER: because if you're running any program per pixel, then that means the amount of compute you require
[14:18] SPEAKER: goes up with the number of pixels that you have on the screen. So as resolutions went from playing
[14:23] SPEAKER: games at 800 by 600 to 2160 by 1920, which is what 4K games play at, you're looking at...
[14:33] SPEAKER: Is that right?
[14:34] SPEAKER: I think that's right. Those numbers are like in the thousands on GPUs now, right?
[14:38] SPEAKER: Yeah. Yeah.
[14:39] SPEAKER: So what is the common terminology? Compute units?
[14:42] SPEAKER: Everybody calls them something different.
[14:43] SPEAKER: Shader units, stream processors. I've seen a lot of names.
[14:46] SPEAKER: Stream processors is what they call them in one of the consoles, I think, right?
[14:49] SPEAKER: Or maybe AMD calls them that.
[14:50] SPEAKER: One of the GeForce generation. I forget.
[14:53] SPEAKER: Nvidia calls them shader modules now, and there's boatloads of them.
[14:59] SPEAKER: When you buy a cheap video card, like a 2060, it's not a cheap video card,
[15:02] SPEAKER: but the low end video card versus an RTX Titan, the big difference is our clock speed,
[15:09] SPEAKER: a mountain speed of memory, and then the number of shader units that you have accessible.
[15:14] SPEAKER: So the thing that's happened is between those two things happening,
[15:19] SPEAKER: there weren't... It wasn't like when Microsoft would say, "Hey, we have god rays with this new...
[15:25] SPEAKER: You can do god rays with this new video card, this new version of DirectX."
[15:28] SPEAKER: It wasn't that they added a god ray accelerator to the card.
[15:33] SPEAKER: Suddenly the cards were capable of doing enough math fast enough that you could do this effect
[15:38] SPEAKER: that was previously not capable or not available with the older versions of the API.
[15:42] SPEAKER: Because if you had to implement physical transistors on the GPU to enable every
[15:46] SPEAKER: single effect under the sun, the GPU would be a mile wide, right?
[15:49] SPEAKER: - Yeah. - It'd be impossible.
[15:50] SPEAKER: - What has happened is the GPU went from being a really specific fixed function processor to
[15:56] SPEAKER: a really specific massively parallel general purpose processor, which is why it's good for
[16:01] SPEAKER: doing things like mining Bitcoin and doing neural networks and stuff like that.
[16:04] SPEAKER: - Because it can be made to do a lot of different types of math.
[16:06] SPEAKER: - It's just math. It's just doing a lot of parallel math at the same time.
[16:11] SPEAKER: So in the old days, we broke things up into triangles, we applied some lighting passes,
[16:16] SPEAKER: we applied some shadows, and then we moved on.
[16:18] SPEAKER: - That's what's called rasterization. - That's rasterization.
[16:20] SPEAKER: - Basically taking a 3D scene, turning it into a 2D image.
[16:23] SPEAKER: - A bunch of triangles. - And it's done by layers, right?
[16:25] SPEAKER: - It depends. - I'm sure different pipelines
[16:29] SPEAKER: handle it differently. But essentially you're arranging and processing the geometry first,
[16:34] SPEAKER: then you're applying one pass of effects. You're layering images on top of images until you get
[16:39] SPEAKER: the final scene or the final frame, right? - Well, the classic example is first you
[16:43] SPEAKER: determine where the viewpoint is, right? You determine where your camera is,
[16:46] SPEAKER: and then you send out a bunch of rays from there to see what stuff is visible, or
[16:51] SPEAKER: you can draw from the front back. If I'm drawing the scene that we're sitting at,
[16:58] SPEAKER: I'm looking at you, you're sitting across the table from me, there's a computer in front of me.
[17:01] SPEAKER: I'm going to draw the computer and my water bottle first, and then anything that's obscured
[17:06] SPEAKER: behind the computer doesn't get drawn. So you save that time. There's a bazillion ways to do this.
[17:14] SPEAKER: Some people do tiles and they do math inside specific tiles. That's how a lot of mobile
[17:18] SPEAKER: processing works now. - That's funny because
[17:22] SPEAKER: tiled rendering was one of the very first techniques from--
[17:25] SPEAKER: - Yeah, PowerVR. - Yeah, I think
[17:27] SPEAKER: the Rendition Verite used tiled rendering as well. Anyway, like the early, I'd swear, like VQuake,
[17:34] SPEAKER: like some of the early accelerated versions of Quake used tiled based rendering.
[17:38] SPEAKER: - It was the other specific one. It was the power architecture, which actually ended up in
[17:42] SPEAKER: ARM GPUs. So that old-ass PC video card, every phone, they've sold way more of those now than
[17:50] SPEAKER: anything else. - Okay. Anyway, I digress.
[17:52] SPEAKER: - Yeah. So ray tracing is not, like the ray tracing we're usually seeing in games today,
[17:58] SPEAKER: in things like Metro and Control and Tomb Raider, Shadow of the Tomb Raider, or whatever the last
[18:02] SPEAKER: one was, isn't, it's still a rasterization pipeline. The thing is we're just doing a ray
[18:07] SPEAKER: tracing pass along with all the other passes for whatever effects the developers wanted to flip on.
[18:12] SPEAKER: So Control is the game that I probably played the most that had ray tracing, and I think it had the
[18:17] SPEAKER: best implementation because they use ray tracing for reflection, they use it for ambient occlusion
[18:21] SPEAKER: in the space. So like if you're playing Control and you walk up to a glass window in a dark room,
[18:27] SPEAKER: you'll see Jesse kind of fade in and out in a way that looks real, because it's mimicking the way
[18:35] SPEAKER: light works in the real world, reflections work in the real world. But those are just layers that
[18:40] SPEAKER: run on top of the rest of the rasterization pipeline. Have we talked about, have we explained
[18:46] SPEAKER: what ray tracing actually is yet? - Not really. I think we kind of hinted around it. It's probably
[18:53] SPEAKER: useful to talk about how light works physically. - Yeah, that's a good, that's good. - You know,
[18:57] SPEAKER: if a photon strikes a surface and it's either absorbed or reflected or both to some degree,
[19:03] SPEAKER: or if it's a translucent surface, it is refracted in some way, you know, light bounces around.
[19:07] SPEAKER: - How do your eyes work, Brad? - The rods and cones? - Yeah, the rods and the cones collect
[19:12] SPEAKER: the photons that bounce off of objects into them. So we're surrounded by an infinity of photons at
[19:17] SPEAKER: any given moment. - Right. And like, you know, if a photon strikes a quote unquote red object,
[19:23] SPEAKER: like it's going to, like that affects the wavelength of the photon, right? - It absorbs
[19:27] SPEAKER: everything but the red wavelength. - Right, so it reflects a red wavelength into your eye and
[19:31] SPEAKER: that's why you see red. - That's exactly right. So with ray tracing in a video game or a movie
[19:36] SPEAKER: or whatever, what it does is it kind of goes the other direction and it looks at all the
[19:41] SPEAKER: pixels that are visible. The game looks at all the, evaluates all the pixels that are visible,
[19:45] SPEAKER: and then it calculates the bounce from all the light sources in the world on each of those
[19:50] SPEAKER: pixels. And that is an incredibly computationally expensive thing. - It sounds like it would just,
[19:56] SPEAKER: the amount of horsepower would just increase exponentially. - Well, it's not too bad for a
[20:00] SPEAKER: first order when you're just talking about the light that's going from the light source to the
[20:05] SPEAKER: object. - Well, no, no, no reflections. So when you're not doing, when you're not doing reflections
[20:09] SPEAKER: of the, you know, like if you think about it, I'm putting my hand here above this black thing
[20:13] SPEAKER: and I can see my hand in the black thing because the black thing is reflecting the light that comes
[20:18] SPEAKER: in from the window, hits my hand and bounces onto the black thing. - From your hand. - Reflects into
[20:23] SPEAKER: my eye. - That's a little dimmer switch, which is, which is glossy. It has a glossy finish. We
[20:27] SPEAKER: should point out. - It's a glossy black finish. - If it was more of a matte finish, you probably
[20:30] SPEAKER: would not see your hand in it because it doesn't reflect as much. - You know what though? I'm
[20:34] SPEAKER: holding my hand over my matte finish laptop and I can see the white reflection of my hand
[20:39] SPEAKER: right here as just, as a much less distinct object. - This is, I mean, this is a little,
[20:42] SPEAKER: A, this is not a video podcast, but B, I love that this is the world's most basic DIY ray tracing
[20:48] SPEAKER: tech demo. - But it's perfect. I mean, you can do this at home. - You can do it at home. - Yeah.
[20:51] SPEAKER: So like you see that reflection and what's happening is the light's coming from the sun,
[20:56] SPEAKER: going through the atmosphere. It's being refracted through the atmosphere. It's coming through your
[21:00] SPEAKER: shears and your blinds. It's hitting my hand. It's bouncing off of my hand onto the laptop,
[21:06] SPEAKER: the matte surface of the laptop, and then a tiny percentage of those photons are then bouncing up
[21:11] SPEAKER: into my eyeballs where they're interacting with the rods. - And like, honestly, like in all
[21:14] SPEAKER: seriousness, everything you're describing right now is why I loved computer graphics so much going
[21:19] SPEAKER: all the way back to the nineties. It was always just in pursuit of recreating in a video game,
[21:24] SPEAKER: how light works in the real world. That's why I was so blown away by Doom 3 when it came out,
[21:28] SPEAKER: because it was the first thing that really looked to me like it was even getting close
[21:32] SPEAKER: to that stuff. And it just felt like magic. - One of my all-time favorite John Carmack tweets,
[21:38] SPEAKER: and I'm not going to be able to find it because it's impossible to search for 20 or 10 year old
[21:41] SPEAKER: tweets, was when he was, it seemed like he had gotten out of the shower and he had a screen,
[21:49] SPEAKER: the window in his shower has screen and like a pebble texture on it. And he was looking at it,
[21:55] SPEAKER: he was like, the light that comes out of this thing, we're never going to recreate with computers
[21:59] SPEAKER: because it's impossible. Then he described why, because of the reflect, the screen door,
[22:03] SPEAKER: the refractivity and the reflectivity of the glass. I was like, this is amazing.
[22:07] SPEAKER: - It's just so many different layers of computation though that have to happen to
[22:10] SPEAKER: simulate all of those things. - And so for example, this is why
[22:15] SPEAKER: all of the lighting and stuff we've done for real-time lighting over the last 20 years has
[22:18] SPEAKER: been fake. It's why like when you have a character that holds his arm up against the sun and you look
[22:24] SPEAKER: down at your body, usually you don't even show the body because it's impossible to do self-shadowed
[22:29] SPEAKER: characters. It's not impossible. It's computationally expensive to do self-shadowed
[22:33] SPEAKER: characters. And that means that things like the shading on the side of our nose, when the lights
[22:38] SPEAKER: on one side that helps people with only one eye who are monocular see depth still, all that stuff
[22:44] SPEAKER: is gone in video games. - Sitting here in front of this
[22:47] SPEAKER: window right now to our side, like the window word side of your face is lit up and the side that's
[22:53] SPEAKER: away is in shadow for the most part. - And when you close one eye, you can still
[22:57] SPEAKER: tell depth because your brain can interpret those shadows as the result of your nose having depth.
[23:03] SPEAKER: And video games don't do that until ray tracing. - And you get a lot of, and I hope I'm not talking
[23:09] SPEAKER: on my depth here, but you get a lot of situations with like reflections and water and any kind of
[23:14] SPEAKER: reflective surfaces where you're not actually reflecting the actual, the real geometry above
[23:18] SPEAKER: it. You're projecting like some kind of cube map of the environment or something like that onto it.
[23:21] SPEAKER: - That's another great example of fakery, you know? So that's why, again, this was another one of
[23:28] SPEAKER: those examples I feel like of people kind of looking at ray tracing in a cursory way and
[23:31] SPEAKER: dismissing it. Like a lot of those earlier like reflectivity demos they put out at a super quick
[23:36] SPEAKER: glance, like they don't look that different from the stuff that's been out there until you really
[23:40] SPEAKER: eyeball it. And you're like, wait a minute, every single thing happening in the scene above this
[23:43] SPEAKER: pool of water is showing up in that pool of water as opposed to like, look at a game from two,
[23:48] SPEAKER: three years ago. It's like, even 10 years ago, most of the details from the scene are in that
[23:52] SPEAKER: water, but if you really look at it, it's like, oh, the character's not there or X, Y, and Z
[23:56] SPEAKER: dynamic thing that's moving around in the 3D scene doesn't show up in the water because it's not,
[24:00] SPEAKER: it's faking it. - Well, the perfect example is a car game. So if you think about like racing games,
[24:06] SPEAKER: like Need for Speed Porsche Unleashed, which came out in 1998 or 99, had reflective, the car is
[24:12] SPEAKER: reflected, you know, it was one of the first 3D accelerated car games that was like a high budget
[24:17] SPEAKER: one. And they just put an environment map on the whole world that each map had its own environment
[24:24] SPEAKER: map, but it wasn't specific to the area. It just had like some trees and some, whatever color the
[24:28] SPEAKER: sky was and whatever color the ground was. - It was generated outside the game as a static map,
[24:32] SPEAKER: static image or volume. - It was a game of lies. - Right, that they just, yeah, mapped. The same
[24:37] SPEAKER: thing every time. Like it was not dynamic, not real, quote unquote. - It's good enough.
[24:41] SPEAKER: - Yeah. And that's the history of computer graphics is good enough.
[24:44] SPEAKER: - Yeah, mimicking light in real time has always been about good enough. And to be perfectly frank,
[24:49] SPEAKER: still about good enough. Like we're not doing 300 samples per pixel to get the right distribution
[24:56] SPEAKER: of light and all that and mimic just the lightest glow of my hands reflection in the matte surface
[25:03] SPEAKER: of my laptop. What we're doing, what Nvidia is doing, what AMD are doing with their real-time
[25:08] SPEAKER: ray tracing stuff now is doing a little bit of ray tracing and then they're using a bunch of
[25:14] SPEAKER: really smart tricks to make that data look good. - Can you give a little more context
[25:18] SPEAKER: to what you mean by sample? - Yeah. So when you, when I'm talking about sampling,
[25:23] SPEAKER: so like in terms of anti-aliasing, this is an easier one to understand maybe.
[25:26] SPEAKER: You know, anti-aliasing takes an edge, like a straight edge usually in a game and it calculates,
[25:34] SPEAKER: basically, aliasing happens in a game because putting a triangle on a square grid is going to
[25:40] SPEAKER: give you a series of stair steps, right? - Square grid being the layout.
[25:44] SPEAKER: - The layout of the pixels on the screen. And when you have those stair steps, it looks jaggy
[25:51] SPEAKER: and it looks bad. When they move, you notice them and they catch your eye.
[25:53] SPEAKER: - Because you have a very hard contrast between pixels that are one color and pixels that are the
[25:57] SPEAKER: other. - So what anti-aliasing does is it takes a group of four, eight or 16 or whatever pixels
[26:04] SPEAKER: around those edges or across the entire screen in some cases. And it takes the value of each of
[26:09] SPEAKER: those four pixels and then it averages them together and puts that average into the affected
[26:15] SPEAKER: area. And it does like a rolling average across all the pixels on the screen, or it just renders
[26:21] SPEAKER: the screen four times higher and then smooths it all out by, you know, squinting it down,
[26:27] SPEAKER: combining each set of four pixels into one pixel number. That's simple math.
[26:32] SPEAKER: - So in that example, the number of samples is just subsequent iterative
[26:36] SPEAKER: continued averaging to continue reaching a more ideal result, right?
[26:40] SPEAKER: - So with ray tracing...
[26:41] SPEAKER: - I guess what constitutes a sample? Like, is it a cast ray in ray tracing? Is it a bounce or is it...
[26:47] SPEAKER: - I would guess it's probably a cast ray, yeah. I don't know.
[26:50] SPEAKER: - That's what I was really wondering.
[26:51] SPEAKER: - That's a metaphysical question, kind of.
[26:53] SPEAKER: - Well, I don't know if we're getting ahead of ourselves here, but like I've seen enough examples
[26:58] SPEAKER: of like a research ray tracing work out there that looks super noisy. It's got almost like a
[27:03] SPEAKER: pointillistic sort of look to it, you know, where it's a bunch of dots around the environment.
[27:06] SPEAKER: - You can see this in control. You can see it in Quake RTX.
[27:09] SPEAKER: - And yeah, you do get some of the noisy artifacting in shipping games. And so that's
[27:13] SPEAKER: kind of what I was getting at was like how increasing samples eliminates that problem,
[27:17] SPEAKER: or where that problem comes from in the first place.
[27:18] SPEAKER: - So basically what they're doing is, I'm going to get down to the right place so I don't mess
[27:23] SPEAKER: this up. What real-time ray tracing does now is uses a limited number of rays and then denoises
[27:27] SPEAKER: the result of those rays. So those denoising algorithms are easy to accelerate. Your
[27:33] SPEAKER: phone camera uses them. CMOS sensors are inherently noisy, but you can look at the information around
[27:39] SPEAKER: a pixel on an image and it can denoise that area. They're doing the same thing with the
[27:43] SPEAKER: shadow map results that come out of ray tracing. So shadow map's not the right term there also.
[27:48] SPEAKER: - We're probably fudging a few things here and there.
[27:52] SPEAKER: - Look, we could probably do five episodes on this. I guess as we'll continue talking
[27:57] SPEAKER: about this as the more details come out about the new consoles, because really we know nothing about
[28:01] SPEAKER: their ray tracing implementation except for AMD is making them right now. The upshot is - I think
[28:06] SPEAKER: it's the first time I've said the upshot by the way today - that each ray is going to produce one
[28:11] SPEAKER: sample. And generally, they work back from the pixels on the real-time ray tracing. It's my
[28:18] SPEAKER: understanding. I could be getting this wrong because it's not well documented at all. But
[28:22] SPEAKER: my understanding is that the real-time ray tracing looks at the pixels. Instead of bouncing the rays
[28:26] SPEAKER: from the light sources to your eyes, that results in a ton of waste that you have to calculate a
[28:30] SPEAKER: bunch of rays that your eyes never see. Anything that hits behind my computer screen, as I'm seeing
[28:35] SPEAKER: on the desk looking at you, isn't going to make it to my eyes. - Is this another example of saving
[28:39] SPEAKER: by only processing what's in the viewport? - Only what you can see. It runs the rays
[28:44] SPEAKER: out backwards and then sees what hits a light source. It's one of the cost savings that I
[28:50] SPEAKER: understand. Again, there's a lot of ambiguity. People talk about path tracing, which is a subset
[28:56] SPEAKER: of ray tracing that uses randomness to generate a controlled amount of - it's called a Monte Carlo
[29:06] SPEAKER: algorithm. It uses an algorithm with a known amount of incorrect answers, a low percentage
[29:13] SPEAKER: of incorrect answers, to generate a lot of right answers and correct information. It's one of the
[29:18] SPEAKER: more accurate rays you can do rendering. We don't really do that in games right now. Maybe Minecraft
[29:23] SPEAKER: is going to use some path tracing. That part's unclear to me, the RTX Minecraft implementation,
[29:29] SPEAKER: because they use voxels and voxels have weird properties. We don't need to get into that.
[29:35] SPEAKER: The upshot is you're sampling pixels to see what the light and reflectivity of the other
[29:42] SPEAKER: light sources are on them. Even with the real-time stuff we're doing now, we're probably doing maybe
[29:46] SPEAKER: one or two bounces. - I was just going to ask,
[29:48] SPEAKER: does every subsequent bounce add that much more necessary horsepower?
[29:52] SPEAKER: - Yeah, the more bounces, as I understand it, goes up exponentially.
[29:56] SPEAKER: - I was going to say, there's no economy of scale to bounces? The more bounces, the more compute?
[30:01] SPEAKER: - The more bounces, the worse it gets. - So you have to cut it off at some point?
[30:05] SPEAKER: - Yeah. The neat thing is, these same bounces work for audio stuff too. If you design your
[30:12] SPEAKER: materials engine in your game to tell how reflective the audio is and how much audio
[30:18] SPEAKER: the objects, the surfaces absorb, you can do the same kind of work and produce really amazing sound
[30:25] SPEAKER: that's hardware accelerated. - Right. The thing that comes
[30:28] SPEAKER: to mind for that is, I don't know if you found, you probably did that recording room in control,
[30:33] SPEAKER: where you can go in there and play a Poets of the Fall song and it's just a random little side room.
[30:37] SPEAKER: But that room is baffled. It's covered in audio baffling. And that seems like a good
[30:41] SPEAKER: extreme example of how that tech could work. - Do they do it?
[30:43] SPEAKER: - I don't know if they do. I mean, maybe? - I'll have to go check that out.
[30:47] SPEAKER: - I don't know that they do in that case, but what I mean is that design-wise,
[30:51] SPEAKER: that is a good example of where tech like that would be very prominently noticeable.
[30:55] SPEAKER: - PUBG is a great example. If you think about a game where a lot of your information comes in
[31:00] SPEAKER: the audio form, you're playing first person PUBG or any battle royale for that matter. It's what
[31:05] SPEAKER: killed the COD battle royale is that their audio engine was terrible last year. So you're playing
[31:10] SPEAKER: a game where mostly you have to not look and just tell where people are coming by the sounds around
[31:14] SPEAKER: you. Being able to tell that they're above or below you. Having the sound muffled properly on
[31:19] SPEAKER: rugs. Having it bounce off of the buildings across the street so that you can hear,
[31:24] SPEAKER: so that there's confusion about where a shot came from. All is incredibly useful.
[31:28] SPEAKER: - And this seems like another case just like with the graphics that they've been faking stuff like
[31:33] SPEAKER: this for a while by hand. But if you just have a good generalized audio engine that can simulate
[31:37] SPEAKER: all this stuff. There's a lot of cases where extreme echo or sound absorption or something
[31:42] SPEAKER: like that would really change the character of the audio. - Well, so the audio is simple enough
[31:46] SPEAKER: usually that you can fake it, or you can run on a CPU. - That was my guess that they had gotten
[31:50] SPEAKER: close to that already. - There have been companies like Ariel in the late 90s, early 2000s made a
[31:58] SPEAKER: headset that hardware accelerated the HRTFs, which is their head related transfer functions. The idea
[32:05] SPEAKER: is that it does the math to make your two speakers on your headphones produce directional audio.
[32:13] SPEAKER: - 3D sound. I've heard of that stuff and I've mentioned it before on previous podcasts and
[32:19] SPEAKER: had people roll their eyes at me like they didn't think it was possible, but it totally is.
[32:23] SPEAKER: - So when it works, it's really good. PUBG uses a piece of middleware that does that. What happened
[32:31] SPEAKER: to them is the CPUs became capable if you didn't need to have dedicated hardware. But the ray
[32:35] SPEAKER: tracing stuff adds another level of complexity that's neat. Being able to accelerate is...
[32:40] SPEAKER: Anyway, with ray tracing right now, we do a limited number of rays and we use denoising to
[32:48] SPEAKER: take them down. If you're playing control, if you're playing Quake RTX on an RTX board,
[32:53] SPEAKER: you can actually see that happen. So if you play Quake, you take your hands off the controls,
[32:56] SPEAKER: it fills in the shadows the longer you stay static on the screen because it's just running more rays
[33:01] SPEAKER: in the background. It's not unlike a normal raster pipeline where you know you make a frame every 6
[33:09] SPEAKER: milliseconds or every 10 milliseconds or every 14 milliseconds. With the ray tracing stuff,
[33:13] SPEAKER: it's just always going on whatever you can see in the viewport. And depending on the implementation,
[33:18] SPEAKER: the longer you let it sit, the better it gets. I feel like you can even pause it on Quake RTX
[33:23] SPEAKER: and it'll just keep filling in indefinitely until it looks like a photograph. Yeah, it's pretty cool.
[33:27] SPEAKER: - How do you feel about that Quake 2 thing? It's been funny watching that thing come out and having
[33:33] SPEAKER: a bunch of people go like, "Man, Quake 2 is boring." Or it's like, "Who wants to play this
[33:36] SPEAKER: old-ass game?" But to me, it seems like an almost ideal test bed for something that looks very
[33:42] SPEAKER: relatively primitive by today's standards so that the modern effects that they're working on really
[33:46] SPEAKER: stand out. - Well, yeah, so it's Quake RTX. So I played the whole thing. Nvidia sent me a 2080 Ti.
[33:53] SPEAKER: Just full disclosure, Nvidia sent me a card, so I would play Quake RTX on stream.
[33:56] SPEAKER: - I would also play Quake RTX on stream. - I don't think they're interested in that
[33:59] SPEAKER: right now, but maybe later. Do you know why car games and fighting games used to be the thing that
[34:04] SPEAKER: they launched consoles with? It's because they could put all of their hardware budget into one
[34:09] SPEAKER: or two characters. - Right, like a fighting game is two characters and a fixed camera angle.
[34:13] SPEAKER: - You can spend a lot of polygons. You can put all of your polygons into a fighting game character,
[34:20] SPEAKER: or half of them, because you only need to have one on screen or two on screen at a time. Same thing
[34:24] SPEAKER: for cars. You're rendering one really complicated thing in a scenery that moves very quickly,
[34:29] SPEAKER: so you can't really see a lot of it. You can blur the details out. - Let's say you could make the
[34:33] SPEAKER: crowd look like a bunch of cardboard cutouts and people probably wouldn't notice. - As long as they
[34:36] SPEAKER: don't stop. The moment they slow down, woof. - Should put that photo mode in there. - Who did
[34:42] SPEAKER: that? - It was one of the forces, I think, at a certain point you were able to really see what
[34:46] SPEAKER: they were doing there. - Oops. But yeah, so this is the opposite. Quake 2 RTX is a 1997 or 98 game.
[34:59] SPEAKER: The characters are like 300 or 400 polys. There's a lot of colored lights because we just had the
[35:04] SPEAKER: ability to do colored lights, but the environments are really, really simple. So you don't have to
[35:08] SPEAKER: worry about the math to do the bounces and all that stuff is a lot simpler on there and you can
[35:13] SPEAKER: do much more complicated things than you could do in a game like Control that has a modern poly
[35:18] SPEAKER: budget and normal mapping and all that stuff. - Yeah, it's cool that they're doing stuff like
[35:22] SPEAKER: that. I mean, I guess they need to. They need to have some way to show people what the tech
[35:26] SPEAKER: actually is. - Yeah, I mean, compared to other new hardware initiatives where there were new APIs and
[35:32] SPEAKER: stuff that you'd buy a video card and you wouldn't see anything that used it for two years, another
[35:38] SPEAKER: generation, basically. They've done a really good job. Like Control is a really lovely showcase of
[35:44] SPEAKER: what the hardware can do. - You're right. I actually hadn't thought about that because the
[35:47] SPEAKER: public narrative about the RTX stuff is there are no games that use it. I mean, Control changed that
[35:51] SPEAKER: somewhat, but that was only three months ago or something like that. Because the cards have been
[35:54] SPEAKER: out for like a year and a half. - About a year now, yeah. - Or a little over a year. But Metro,
[35:59] SPEAKER: the Metro Exodus game didn't use shadows really well. Like a lot of games used one or two pieces
[36:05] SPEAKER: of the pipeline. So they'd use ray tracing to make shadows look good or they use ray tracing
[36:09] SPEAKER: to make reflections look good. - The thing I was going to say is, as much as the narrative has been
[36:14] SPEAKER: about RTX, that there are no games that use it, you reminded me, I thought back to like when the
[36:18] SPEAKER: GeForce 256 came out, there was nothing but the tech demos that shipped with the card. - Nothing
[36:23] SPEAKER: used hardware T and L. - There was nothing except for like this demo of like a ferry flying around
[36:29] SPEAKER: in a forest glade so you can see all the lighting bouncing and stuff. Like you basically bought the
[36:34] SPEAKER: card and played with the tech demos and then went back to playing the games you had. It took a while
[36:38] SPEAKER: for that stuff to really start becoming implemented. - Well it worked. It also was faster than the last
[36:42] SPEAKER: generation of cards. They put that hardware on there and it was good in that it was forward
[36:51] SPEAKER: looking. - It also made your old games run faster. - Your old games were way faster. - But there was
[36:55] SPEAKER: not a slew of games that used hardware T and L immediately on the market when the first GeForce
[37:00] SPEAKER: came out. - It took a long time. - So if anything, I think the RTX stuff might be more widely used
[37:06] SPEAKER: at this point. - I mean, they released Quake maybe six or eight months after the boards came out,
[37:10] SPEAKER: maybe it was a year. The control stuff, the Metro, Shadows of the Tomb Raider was pretty early,
[37:17] SPEAKER: the patch for that. I was pleasantly surprised by how much stuff there was to try. But control for
[37:24] SPEAKER: me is the showcase. The stuff they do with the red lights, like the red lights in the areas that are
[37:30] SPEAKER: infected with the bad guys is gorgeous. The reflections, the ambient occlusion stuff,
[37:37] SPEAKER: all of the world lighting, I think isn't ray traced, but a lot of the incident lights are.
[37:45] SPEAKER: And all those projectors are, which is amazing. You can knock the projectors over and then they
[37:50] SPEAKER: display the screen projects in the right way, which is pretty straightforward. But then the
[37:56] SPEAKER: reflections off of the screen still look good. And it's pretty rad. I don't think it's a thousand
[38:01] SPEAKER: dollar video card rad, but you know, new consoles just around the corner. - That's true. - Both
[38:06] SPEAKER: going to support ray tracing. I don't really know how. - Yeah. Where do you want to go with this
[38:10] SPEAKER: next? There's new consoles that are going to use some form of AMD based ray tracing. There are
[38:14] SPEAKER: multiple APIs on the PC we could talk about. I feel like this is a big topic. - I feel like the
[38:18] SPEAKER: API is like, there's, I was really confused about the APIs until I started digging in a little bit.
[38:23] SPEAKER: - I also, I still am. And I would love to get an answer on some of that stuff because there's DXR,
[38:27] SPEAKER: which is the DirectX standard. There's RTX, which is Nvidia's specific proprietary stuff.
[38:33] SPEAKER: - AMD typically only does open stuff and metal or Vulcan. I guess their Vulcan metal is Apple,
[38:40] SPEAKER: I believe. - Yeah. Didn't they hand that off? - I feel like maybe. That doesn't matter. Metal
[38:44] SPEAKER: doesn't apply here because there's no RTX metal hardware that I'm aware of. But Vulcan... - Vulcan
[38:47] SPEAKER: has an implementation. - There's a Vulcan ray tracing implementation that's either in the works
[38:53] SPEAKER: or done by now. - Is it, as an aside, is it, is it accurate to just think of Vulcan as modern OpenGL,
[39:00] SPEAKER: or is there, is there more of a distinction there? - Vulcan's lower level. So the idea,
[39:05] SPEAKER: the idea with both Vulcan and metal is that they're APIs that are closer to the hardware.
[39:09] SPEAKER: - Okay. I meant more that it's like OpenGL in that it's an open standard,
[39:14] SPEAKER: subject to... - Is it an open standard? - I thought it was, because OpenGL was generated
[39:19] SPEAKER: by a consortium, you know, by a kind of a board back in the day. - Whereas DirectX was led by
[39:23] SPEAKER: Microsoft. - Yeah, that's what I'm trying to say. DirectX is controlled basically by Microsoft
[39:28] SPEAKER: versus... - But it's not. - Well, I'm sure the vendors, the hardware vendors have quite a bit
[39:32] SPEAKER: of say. - The people who are making the hardware tell them what they're making, and then they make
[39:36] SPEAKER: the standard around that. And Microsoft acts as a mediator so they can move a little bit faster than
[39:40] SPEAKER: the open, the open thing. I don't know. I don't know anything about the politics of Vulcan. I've
[39:44] SPEAKER: never even looked at it actually. So yeah, there is a real-time ray tracing Vulcan API now, and it
[39:53] SPEAKER: works on all the same hardware you'd expect. So there's, let's see, there were a couple of things
[39:57] SPEAKER: I didn't know about. There's OptiX, which is NVIDIA's, it's kind of their pro API for people
[40:03] SPEAKER: who want like pixel correct ray tracing versus they don't care about running in real time
[40:08] SPEAKER: necessarily. - Does NVIDIA still sell like five figure graphics cards for professionals or are
[40:13] SPEAKER: they still in that market, right? - They still make about 50,000, but like Titan RTX is a
[40:20] SPEAKER: workstation card. They still make Quadro cards. - Right. Yeah, the Quadro is the classic example
[40:24] SPEAKER: of that. - There are Quadro equivalents of everything up to the 2080 Ti. And then you move
[40:30] SPEAKER: over to Titan, I think. Like I think the lines emerge at Titan. Yeah. So OptiX is the pro thing
[40:36] SPEAKER: for like doing preview renders. - Professional graphics work. - Yeah. If you're making 3D models
[40:41] SPEAKER: or whatever. DXR is Microsoft's API, presumably built with both AMD and NVIDIA's and maybe even
[40:49] SPEAKER: Intel's. - Oh gosh, that's a whole separate topic. - Well, we're not going to talk about Larrabee,
[40:55] SPEAKER: but. - Is that Intel's thing? - Well, Intel. - Like maybe it's not super germane to this
[41:00] SPEAKER: specific episode, but like whether Intel is going to matter in the GPU market or not is something
[41:04] SPEAKER: I've been curious about for a while. - Intel is always going to matter in the GPU market because
[41:07] SPEAKER: they make most of the integrated graphics. - I'm talking about the high-end market. Haven't they
[41:13] SPEAKER: been making noise for like years now about how they were trying to get into the high-end? - There
[41:16] SPEAKER: have been conversations about Intel coming back into high-end graphics, which they basically
[41:22] SPEAKER: bailed out of with like. - I didn't know they were ever in it. - So Intel made really compelling
[41:27] SPEAKER: graphics cards in like the late 90s, early early 2000s. The 952 and those cards were comparable to
[41:37] SPEAKER: rendition 3D effects, probably better than a Riva 128 back in the day. The pre GeForce NVIDIA card.
[41:45] SPEAKER: Their integrated graphics have gotten consistently better about a generation and a half behind
[41:50] SPEAKER: discrete graphics over the last 15 years. - They're great for laptops. - They're fine for laptops. I
[41:54] SPEAKER: don't know if I'd say great. - Well, what I mean is they're great for people who can't afford it.
[41:59] SPEAKER: It's better than nothing. - It's nice that they can run some games. - It's nice that there's
[42:02] SPEAKER: something in that CPU that'll make your monitor work. - Well, yes. Yes, that's for sure. Absolutely
[42:07] SPEAKER: says somebody who runs a headless server not having to put a graphics card in that thing
[42:11] SPEAKER: when they need monitor on it is pretty nice. That stuff's cool, but I mean, they do run some games.
[42:15] SPEAKER: It's nice for people who can't afford a GPU at the moment, so still be able to play something. - Your
[42:19] SPEAKER: 2D stuff, I played Pyre on an integrated laptop. So anyway, but you're not going to do VR stuff.
[42:27] SPEAKER: You're definitely not going to do ray tracing. - I'm talking about Intel getting back into the
[42:31] SPEAKER: discrete GPU. - So the last time they talked about that was this thing called Layer B,
[42:35] SPEAKER: which was basically a lot of really low power x86 cores running in parallel to do the programmable
[42:41] SPEAKER: shader part with presumably a hardware transformer lighting and all the stuff that you do to render
[42:46] SPEAKER: the actual frame at the end of the pipeline. They killed that, I think, probably before I even
[42:51] SPEAKER: started testing. This was 2008, 2009, maybe 2010. - Oh, I could have sworn there were rumors.
[42:56] SPEAKER: - And then the rumors around something that sounds a lot like a modernized version of Layer B had
[43:02] SPEAKER: been ramping up over the last year. - Okay, that's the stuff I had seen then. - Yeah. So that would
[43:06] SPEAKER: be a massively parallel, low power, general purpose compute engine for graphics machine
[43:12] SPEAKER: learning, cryptocurrency, stuff like that. Whether they actually released it or not, who knows. Intel,
[43:17] SPEAKER: I feel like Intel spends a billion dollars on developing new technology all the time,
[43:21] SPEAKER: only to kill it right after they announce it or just before they would have announced it.
[43:25] SPEAKER: - Sure. I only ask because it would be great to see more competition in that space.
[43:30] SPEAKER: Specifically, what has happened to pricing for both CPUs and GPUs as Intel and Nvidia
[43:35] SPEAKER: respectively have kind of been the only game in town for a number of years has been horrendous.
[43:40] SPEAKER: So this recent resurgence of AMD on both fronts has been amazing to see. - Yeah,
[43:45] SPEAKER: their multi-core CPUs are rad. - Super competitive in the CPU space again, and it seems like the
[43:50] SPEAKER: radions are maybe not quite where the G4 stuff is right now, but it's maybe getting better? I know
[43:57] SPEAKER: the newest, was it a Navi release, whatever the last thing they put out? - Yeah, it's okay. - Was
[44:01] SPEAKER: okay. - It's good in the mid range and bad at the high end. - Yeah, that was a little disappointing,
[44:06] SPEAKER: but still, they seem to be doing better than they were kind of off the rails. - AMD has traditionally
[44:10] SPEAKER: targeted the fat part of the curve, of the sales curve, not necessarily the high end or the very
[44:15] SPEAKER: low end. I think the big advantage that Nvidia has, honestly, their hardware is always good,
[44:21] SPEAKER: or usually good. They spend a ton of money on developer relations, and the amount of money
[44:27] SPEAKER: that they sunk into control. I have to imagine they put a ton of money into games like Control
[44:31] SPEAKER: and Metro, and they developed the Quake 2 RTX thing in-house. I know they're working with
[44:36] SPEAKER: Microsoft on Minecraft. That work pays off in the fact that Call of Duty Modern Warfare has
[44:42] SPEAKER: ray tracing this year for shadows. In the old days, Activision wasn't going to support anything
[44:47] SPEAKER: that would have any risk of impacting the fat part of the curve, of the sales curve,
[44:51] SPEAKER: the PCs that 90% of the audience has. The fact that they're spending enough money to get them
[44:56] SPEAKER: to do that is good for people who buy Nvidia cards. - Yeah, they should do that. They need to,
[45:01] SPEAKER: for sure. - Let's see, Vulkan is cross-platform. My guess is that the PS5 will use Vulkan or a
[45:08] SPEAKER: fork of Vulkan that Sony or AMD build for that hardware. - Sure, I would believe that. I know
[45:15] SPEAKER: the PS4 uses its own proprietary library called GNM. - But it may be based on, I don't know if
[45:23] SPEAKER: it's got OpenGL underpinnings or what. - It's almost certainly based on something, right?
[45:28] SPEAKER: The benefit of keeping things cross-platform in that regard is that the porting stuff is a lot
[45:33] SPEAKER: easier, so you don't have to rewrite all your shader code and all your ray tracing code.
[45:37] SPEAKER: Whether Sony cares about that in what appears to be a Europe-led regime leading up to the PS5 launch
[45:44] SPEAKER: remains to be seen. Let's see, there's some other machine learning specific APIs we don't need to
[45:50] SPEAKER: talk about. It seems like the RTX libraries that Nvidia does are probably only being written by the
[45:57] SPEAKER: people who Nvidia is paying to add RTX support to their games. My guess is if you're Joe Bob and
[46:04] SPEAKER: you're making a game that you want to support ray tracing on and you want to potentially sell it on
[46:08] SPEAKER: the PS5 and on the Xbox Series X, worst fucking name ever. - Not a fan. I'm mixed. - Remember
[46:20] SPEAKER: when Nintendo released the Wii U and everybody thought you could just buy the thing to plug into
[46:24] SPEAKER: your Wii? - Oh yeah, no, I certainly get the potential for brand confusion. - They did that
[46:26] SPEAKER: again. - Absolutely. - I think you target Vulkan, probably, or DXR. And often, even in the old
[46:34] SPEAKER: programmable shaders, I haven't looked at the dev docs to see what the APIs look like. Even in the
[46:40] SPEAKER: shader language days, the difference between the OpenGL shader language and the DirectX shader
[46:44] SPEAKER: language is pretty minimal. It wasn't like you have to completely rewrite stuff, it's just you
[46:49] SPEAKER: change syntax a little bit. - Yeah, I guess it's in everybody's best interest not to try to reinvent
[46:53] SPEAKER: the wheel, right? - It's math. Those shader programs are just straight, "Here, we're going
[46:57] SPEAKER: to do some math on pixels." - They're my personal syntax that needs to change and stuff. - Ray
[47:01] SPEAKER: tracing. It's here. - Yeah, it's the future. But it might take a little while to get there. - Have
[47:07] SPEAKER: you looked to see what AMD has with ray tracing? - I don't think... Do they have anything public?
[47:12] SPEAKER: - Not yet. - I didn't think so. I've looked around, I didn't see anything. There is no AMD
[47:16] SPEAKER: equivalent of RTX yet. - Which is interesting, since they're providing the hardware for both
[47:19] SPEAKER: of the next-gen consoles, which is in support of ray tracing. - I think I saw some message board
[47:24] SPEAKER: comments to the effect of the next-gen Navi stuff that's not out yet, we'll have it. - That's what
[47:28] SPEAKER: I've heard. - Which is, I guess, what those consoles are based on, I would assume? - It'll
[47:33] SPEAKER: be somewhere on that spectrum, yeah. - Maybe an early or modified version? - Could be a later,
[47:38] SPEAKER: even. The interesting thing about the console GPUs is usually that they take more or less the
[47:43] SPEAKER: existing pipelines and then they do something weird to it to push a bottleneck around. On the
[47:50] SPEAKER: Xbox 360, they would pair the CPU and GPU with really, really super fast memory so that they
[47:57] SPEAKER: could talk to each other faster than they could across a PCI Express bus or an AGP bus or whatever
[48:01] SPEAKER: it was back then. PCI Express back then. - I think so. God, AGP. Heard that in a while. - Accelerated
[48:06] SPEAKER: graphic support. It's the future, man. - It was. - That was a lot about ray tracing. - I guess the
[48:14] SPEAKER: open question of what the consoles are going to do is probably the biggest or the most interesting
[48:18] SPEAKER: question to me. If nothing else, then because development trends will largely trickle down from
[48:23] SPEAKER: those decisions, right? - Well, there's two things that happen when major new technologies hit on
[48:29] SPEAKER: graphics pipelines. One is that it's an opportunity for a new market leader to take place. Nvidia has,
[48:35] SPEAKER: despite a stumble with the launch of the programmable shader generation with the
[48:39] SPEAKER: 5800s, 5,000 series 12, 15 years ago. - The dust buster. - The dust buster.
[48:45] SPEAKER: Sounds like a chainsaw, man. You saw that video, right? - No. - Oh, Nvidia's marketing. I'll see
[48:50] SPEAKER: if I can dig up a copy and put it in the show notes. Nvidia's marketing team, when they realized
[48:55] SPEAKER: that they had a problem with the amount of noise that that thing made, they made a video where
[48:59] SPEAKER: they're like, "People love..." And it was a joke. They knew they were joking. They knew it was a
[49:04] SPEAKER: joke. It was at a time when you could be self-aware and honest in a way that probably wouldn't happen.
[49:09] SPEAKER: - I was going to say, I can respect a self-deprecating marketing department,
[49:12] SPEAKER: because that's not something you see often. - Brian Burke and Dan Bivley and those guys
[49:16] SPEAKER: were sitting around there like, "This sounds really cool, man. It sounds like a Harley."
[49:20] SPEAKER: - I was going to say, it's like you're revving your hog here.
[49:22] SPEAKER: - Yeah, crank this thing up, man. Let's see what she can do. Just to be clear, the real problems
[49:28] SPEAKER: with that were that it was a bad implementation of the early, I guess, DirectX 8 programmable
[49:35] SPEAKER: shader stuff. It just wasn't capable. The thing that they've learned from is that it seems like
[49:40] SPEAKER: they're not rolling the stuff out until it is actually capable, because you can do a little
[49:44] SPEAKER: bit of ray tracing on a previous generation, a 10,000, GTX 10,000.
[49:49] SPEAKER: - Yeah, they ended up putting drivers out after a while that enabled it on the,
[49:52] SPEAKER: was it Pascal? Is that that architecture? - Pascal, I believe.
[49:54] SPEAKER: - The 1080 generation. - The current one is Turing, I think.
[49:56] SPEAKER: - But not fast, not quickly, not in a way you would actually want to play a game.
[50:00] SPEAKER: - But you can take a look. - Yeah, I downloaded a lot of
[50:02] SPEAKER: their ray tracing demos and ran them on my 1080. - Yeah. Then the other thing that happens when
[50:08] SPEAKER: there's a new generation is you see a little bit of a rollout, and then when it crosses a
[50:16] SPEAKER: certain threshold. In the old days, that was when three generations of video cards were on the
[50:20] SPEAKER: market. Now it's when the next generation of consoles hits. All of the games will land,
[50:26] SPEAKER: and we'll start seeing ray tracing, a little bit of ray tracing in a lot more games.
[50:29] SPEAKER: - That's when NVIDIA won't have to send engineers to game studios anymore.
[50:32] SPEAKER: - AMD and Microsoft and Sony will do it then. - Well, obviously, for a while. But what I mean
[50:36] SPEAKER: is, eventually, we'll get to the point where everybody is just doing it, because that's the
[50:38] SPEAKER: thing to do now. - Well, yeah, and the middleware,
[50:41] SPEAKER: the game engines will support it better. - Unreal and Unity will get that stuff in there.
[50:44] SPEAKER: - Yeah, and Frostbite, all the other weird engines that are out there. Presumably,
[50:49] SPEAKER: at some point, there will be a Bethesda game with ray tracing. I'm not holding my breath.
[50:52] SPEAKER: - Maybe, maybe. - But the groundwork has been laid.
[50:55] SPEAKER: - Yeah. - We're gonna get there.
[50:57] SPEAKER: - Yeah. - Do you think, qualitatively,
[50:59] SPEAKER: just looking at a game, are you confident? Like, okay, let's say we take control now.
[51:03] SPEAKER: - Okay. - You look at it, you see the tech,
[51:06] SPEAKER: you see the difference, right? It's cool. - Yeah.
[51:08] SPEAKER: - But it's not like, it's iteratively cool, you know, the reflections look better and stuff.
[51:14] SPEAKER: You think we're gonna get to a point in, say, three, four, five years where the games of then,
[51:19] SPEAKER: the games of the future, compared to the games of now, you're gonna be able to look back and forth
[51:23] SPEAKER: and see, okay, this is the point where now they look so radically different. Is the average person
[51:27] SPEAKER: gonna get to the point where they see a ray tracing game and go, holy shit, now I get why
[51:30] SPEAKER: this tech matters? - So I think in first person games, probably not for a while. I think in third
[51:35] SPEAKER: person, like, if you go back and look at like, what was at the time, a really good looking third
[51:39] SPEAKER: person game, like Enslaved, right? - Oh, that was a great game.
[51:43] SPEAKER: - It's one of my favorites. - Yeah.
[51:45] SPEAKER: - That game looked amazing, it had a really lovely color palette,
[51:49] SPEAKER: but its lighting model was, you know, bog standard for the time.
[51:52] SPEAKER: - Pretty flat. - Yeah, yeah. There were
[51:55] SPEAKER: minimal reflections, the water was like noisy, muddy, crappy looking water. And if you compare
[52:00] SPEAKER: that to say, there's a reason that control took place in brutalist architecture with the ray
[52:05] SPEAKER: tracing stuff. - A lot of hard edges.
[52:06] SPEAKER: - A lot of hard edges, a lot of matte surfaces, a lot of predictably shiny surfaces,
[52:11] SPEAKER: not a lot of outside. - Yes, a lot of occlusions.
[52:13] SPEAKER: - Nature is messy. - Yeah.
[52:14] SPEAKER: - And I think when we see nature scenes that have that level, like it's gonna be a while before we
[52:23] SPEAKER: do a jungle game that uses a lot of ray tracing, because all of those lights have to be translucent
[52:27] SPEAKER: and that means they're gonna refract and filter the light and those rays are gonna get real
[52:33] SPEAKER: expensive. - Like a scene with tens of thousands
[52:35] SPEAKER: of leaves in it that all have to be accounted for.
[52:37] SPEAKER: - But, I mean, at least there's not as much reflection on the leaf scenes, right? So it's
[52:43] SPEAKER: not like you're going into like a venture capitalist office, it's all chrome and glass.
[52:47] SPEAKER: That's the living nightmare for a ray tracer. - It's exciting stuff.
[52:50] SPEAKER: - It's the first time I've been excited about graphics in a really long time.
[52:54] SPEAKER: - Yeah, same. Like when the stuff came about, I was like, oh my God, this is like, again,
[52:57] SPEAKER: this is the thing my friend told me about in the 90s that he was sure we would never have.
[53:00] SPEAKER: - Well, yeah. We went from like major pipeline changes every generation to people writing
[53:06] SPEAKER: increasingly clever code, which is much less exciting.
[53:09] SPEAKER: - Yes, it slowed down. It became much more iterative for a long time. So this is the
[53:11] SPEAKER: first big leap again in a very long time. - Yeah. And like, if you go back, I mean,
[53:16] SPEAKER: it's why all these HD 4K remakes or whatever are working for everything from like the kind of the
[53:23] SPEAKER: original Xbox generation, but really the 360 PS3 generation. Like those games scale up really well
[53:28] SPEAKER: and look really nice if you put a modern lighting model and up-res the assets a little bit.
[53:33] SPEAKER: - So that's the exciting thing to me. And I mean, you tell me if this is, I've got this right as
[53:37] SPEAKER: like a good use case for ray tracing, but if you've got a fully generalized lighting model,
[53:41] SPEAKER: if you're really using it for the whole scene, you know, globally affect everything. I mean,
[53:45] SPEAKER: you could essentially get like, say an outdoor scene or an indoor outdoor scene where like the
[53:50] SPEAKER: sun could be your only light source, right? And if you're actually calculating the bounces,
[53:54] SPEAKER: the idea of, I would love to hear from developers on this, but it's like the idea of artists not
[53:59] SPEAKER: having to spend countless hours hand placing different types of light sources in different
[54:04] SPEAKER: places to get the look they want. - I mean, you still need that.
[54:06] SPEAKER: - Well, you will, obviously art direction still matters. But the idea that like, you know, like
[54:11] SPEAKER: you go outside right now, like the sun is the only light source there and it's lighting and
[54:14] SPEAKER: it's creating every bit of lighting and shadow that you see. The idea that you could take a
[54:18] SPEAKER: video game scene and just put one giant light source above it and get like a nice looking,
[54:22] SPEAKER: yeah, a realistic, nice looking scene. And then the amount of time that would free up for them
[54:27] SPEAKER: to then go in and tweak and do stuff. - I think it's more generally when we
[54:32] SPEAKER: increase graphics fidelity in games, it increases exponentially the amount of art that has to be
[54:36] SPEAKER: created to make that gradual increase happen. - Right. Yeah. Like it's possible I'm thinking
[54:40] SPEAKER: about this backwards. - I think you might be
[54:42] SPEAKER: backwards on this one. - It's just going to create more.
[54:44] SPEAKER: - I think it's because it's like somebody has to write the materials, the shader code for each of
[54:48] SPEAKER: the materials so that we know how they bounce. - It creates a different to-do list, right?
[54:52] SPEAKER: - Yeah. I think it just shifts the work from one thing to another. The thing that I'm honestly most
[54:57] SPEAKER: excited about is I was working at Maximum PC and didn't play a lot of like PS1 era games. And a lot
[55:04] SPEAKER: of them are going to be ripe for ray traced remakes. Like, can you imagine playing an old
[55:11] SPEAKER: Wipeout with a full dynamic lighting model and what a fucking awesome cyberpunk nightmare that
[55:16] SPEAKER: would be? - That sounds cool as hell.
[55:17] SPEAKER: - Yeah. So all of those old games, I think a lot of those old games will breathe new life into them
[55:22] SPEAKER: and make them maybe more accessible and give us an opportunity to go back and let's play some ray
[55:28] SPEAKER: traced Majora's Mask or ray traced Ocarina of Time or whatever weird shit is out there from those
[55:36] SPEAKER: long ago days. - Yeah. That Patreon funded path tracing mod for Minecraft that came out before
[55:41] SPEAKER: Microsoft actually released their legit. - Have they released it yet?
[55:45] SPEAKER: I think it still works. - They announced it and showed videos.
[55:49] SPEAKER: But there's a developer working through a Patreon who put a usable mod out before that.
[55:53] SPEAKER: - You guys did it on a UPF or something. - I don't think we ever messed with that one.
[55:57] SPEAKER: - Okay. - But just the idea that there are
[55:59] SPEAKER: homebrew developers out there starting to tinker with the stuff and put it in the games in
[56:02] SPEAKER: unexpected places is pretty exciting. - It's really cool. It's cool tech. And also,
[56:06] SPEAKER: we're in that phase early on where probably when Nvidia came to Remedy and these other developers
[56:12] SPEAKER: and was like, "Hey, we have this tech we want you to put in. Here's a check. Do you think it's cool?
[56:17] SPEAKER: If yes, here's a check." We won't be at the point where people design game mechanics around the
[56:25] SPEAKER: lighting until the consoles hit. Until you can be reasonably sure that there's a few million people
[56:31] SPEAKER: that are going to be able to buy your game. And when we start seeing things like... I finished
[56:36] SPEAKER: Superliminal a few weeks ago. Then there's a bunch of perspective puzzles, but there's no reason a
[56:41] SPEAKER: lot of those perspective puzzles couldn't have also been light puzzles. And we'll see games like
[56:47] SPEAKER: that and like Antichamber and where Control used the red light for decoration to signal to the
[56:54] SPEAKER: player that something weird was about to happen. There's no reason you can't use light as more of
[57:01] SPEAKER: a game mechanic. So yeah, I'm stoked about it. I think it's really cool.
[57:05] SPEAKER: Yeah, so I'm very happy to be excited about something new in graphics again.
[57:08] SPEAKER: I did not think that we were going to see this while I was still in a position to be playing.
[57:12] SPEAKER: I thought this would be something that happened at the end of my life.
[57:14] SPEAKER: Wow. Geez, that's a pretty profound statement.
[57:18] SPEAKER: So here we are. Congratulations. I made it.
[57:21] SPEAKER: We're here.
[57:23] SPEAKER: I guess that does it for us.
[57:24] SPEAKER: Yeah, that's it.
[57:24] SPEAKER: We're due for a questions episode probably not next week, but the week after maybe.
[57:29] SPEAKER: So send your questions to techpod@content.town.
[57:31] SPEAKER: Yes, we'll do our best.
[57:33] SPEAKER: That's it for me.
[57:34] SPEAKER: Yep.
[57:34] SPEAKER: Is this the last episode before Christmas?
[57:36] SPEAKER: I think so. Oh, man, I hope everybody had a happy Hanukkah, which is now over, I suppose.
[57:42] SPEAKER: Yes, happy holidays to all.
[57:43] SPEAKER: Yeah, and we'll see you all next decade.
[57:46] SPEAKER: No, we got one more.
[57:48] SPEAKER: One more.
[57:48] SPEAKER: Is there one more Sunday before?
[57:50] SPEAKER: We got one more Sunday before the decades.
[57:51] SPEAKER: I didn't look at the calendar.
[57:52] SPEAKER: We could do a New Year's episode.
[57:54] SPEAKER: Yes, we should.
[57:55] SPEAKER: Get some Prosecco in here and just get it crunked. Talk about tech.
[57:58] SPEAKER: Yes, a couple of 40 something sweatpants nerds.
[58:03] SPEAKER: Yeah, since I love booze, since I don't really drink anymore.
[58:06] SPEAKER: I had two glasses of wine a few nights ago and woke up feeling like garbage the next morning.
[58:12] SPEAKER: I want to talk about password managers.
[58:14] SPEAKER: Free me from this vessel of meat.
[58:16] SPEAKER: I promised to talk about putting my parents on password managers.
[58:19] SPEAKER: I'm just going to say it went bad and we'll talk about it again. It's okay in the future.
[58:24] SPEAKER: I don't know if we have the chops, but if we want to do an InfoSec episode, I'll give it a shot.
[58:28] SPEAKER: I think we have to get an expert in for that.
[58:30] SPEAKER: I find it interesting.
[58:30] SPEAKER: You're more into that than I am.
[58:31] SPEAKER: Kind of. Well, I'm just very paranoid.
[58:33] SPEAKER: Yeah, that helps.
[58:34] SPEAKER: Yeah.
[58:34] SPEAKER: Yeah, I just assume everybody knows everything about me all the time.
[58:38] SPEAKER: I changed my SSID a little while back because I was worried somebody might figure out who...
[58:43] SPEAKER: I changed mine because I wasn't sure what all I had connected to the Wi-Fi.
[58:48] SPEAKER: I wanted to find out what stopped working.
[58:50] SPEAKER: Turns out a lot of stuff stopped working.
[58:52] SPEAKER: I just changed it back.
[58:53] SPEAKER: I would believe that.
[58:54] SPEAKER: Yeah.
[58:54] SPEAKER: All right.
[58:55] SPEAKER: Okay, I'm Will Smith. You can find me @WillSmith on Twitter.
[58:58] SPEAKER: @BradSchumacher.
[58:59] SPEAKER: We'll be back next week. Have a happy holiday, everybody.
[59:01] SPEAKER: Yeah, definitely. Thanks for listening.
[59:03] SPEAKER: Yeah.
[59:03] SPEAKER: Yeah.
[59:05] SPEAKER: Hey, post reviews on iTunes. That's what you guys could get us for Christmas if you wanted,
[59:08] SPEAKER: because we love to see... It's nice to get the feedback. We don't have comments.
[59:11] SPEAKER: Yes. Yes.
[59:12] SPEAKER: And it turns out that's a good way that iTunes knows that they should promote our bullshit.
[59:16] SPEAKER: So, yeah. Thanks for listening.
[59:18] SPEAKER: Yep.
[59:19] SPEAKER: Bye, everybody.
[59:25] SPEAKER: Bye.
