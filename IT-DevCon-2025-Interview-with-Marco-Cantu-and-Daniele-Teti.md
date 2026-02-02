- [See Also - Future Release Page](https://github.com/ideasawakened/DelphiKB/wiki/Future-Releases-for-RAD-Studio-and-Delphi)
- [Marco Cantu's Blog Post](https://blog.marcocantu.com/blog/2026-january-interview-itdevcon.html)
- [YouTube Video](https://youtu.be/QwH5VE-5eIA)

## English transcript
00:10 Hi everyone, we’re at TDFC 2025, here.
00:12 Next to me is Marco Cantù, a very well-known figure to Delphi developers worldwide, product manager of RAD Studio. So Marco, good evening and welcome. Today you talked to us about RAD Studio 13, which is a key release with, among other things, the 64-bit IDE and AI integration. In your talk you explored some of the strategic vision and the new opportunities opened up by these innovations. For example, in your opinion, what long-term vision drove the move to 64-bit?

00:43 Well—long term, all software has to move to 64-bit, and even more so development tools. There were also immediate needs that guided us. One was being able to have a lot of memory available to the compiler, because when you have a large project, at a certain point the memory—those 3 GB available on Windows (already stretched to reach the third gig)—runs out. So having practically unlimited address space changes things quite a lot. Another factor is that more and more there are database tools and other external tools/libraries that you need to integrate into an application, and for which a 32-bit version simply no longer exists.

01:21 A classic example is MySQL. MySQL no longer releases a 32-bit Windows driver. Yes, you can use MariaDB’s, so there’s a bit of a workaround, but we’ve reached a point where even the software we must integrate with is 64-bit only—so the direction is basically forced. Forced because it’s useful for users, and forced because the industry is moving that way.

01:49 The fundamental piece was having a working IDE, having all the functionality for those developing for Windows 64-bit, and then little by little we’ll integrate all the other targets, the other platforms. And at a certain point we’ll say goodbye to the good old 32-bit IDE and close it down—in the sense that once everything you can’t do with one you can do with the other, you won’t need it anymore.

02:12 Of course, during the transition we may also lose support for some older platforms, because we still support a lot of things in the 32-bit IDE. Clearly the Apple platforms—because those no longer exist (in 32-bit). Linux, no, because when we started it no longer made sense. Android yes, but I don’t know for how long. Windows will probably keep—forever—the ability to generate 32-bit applications, because in the Windows world people are a bit slower to move. But it’s clear that the trend and direction is to optimize the 64-bit development experience, with a 64-bit development environment.

02:55 That’s the direction. We won’t do it overnight; we’ll do it gradually. We already have many third-party component vendors supporting their components in the 64-bit IDE. Many times it’s enough to recompile and it works, but it still takes effort. So it’ll take some time for all third-party components to be integrated in a complete way. And then at some point we’ll say, “Okay—old IDE: keep the older versions installed if you want to use them,” but it’ll take time. It’s not immediate.

03:27 Microsoft at a certain point decided suddenly, “Okay, next version is 64-bit only.” That’s understandable, but at the same time it put many third-party plugin vendors in difficulty, including other companies—like Visual Assist and others—who had to port everything to 64-bit in a relatively short time because they were forced to. We’ll leave more time, but the direction is clearly to go there.

04:04 Another important thing is: yes, 32-bit Windows still works, but if you have software that primarily—indeed exclusively—targets 32-bit, think about migrating, think about moving to 64-bit. There are reasons already today. One example: if you write applications and you want them to run on Windows ARM machines, they run better as 64-bit. They run also in 32-bit, but 64-bit runs better on Windows ARM devices. So there are reasons already today to say Win32 is a target you should abandon; you should move to 64-bit.

04:45 Okay—so gradually that will be the transition.
04:51 Yes. And for those who develop code: don’t wait until the application stops working to say, “Oh, I have to migrate.” Move a bit in advance.

05:01 A few days after the official release of RAD Studio 13, Smart Code and the AI components were presented. This suggests a long-term strategy. Can you tell us a bit about it?

05:12 Sure. The world overall is evolving a lot. There’s one thread we’ve already implemented and will keep investing in: providing tools for developers. But the other big question is: “Okay, but the applications our customers build—are they starting to offer integrated AI services inside the applications?” They do a whole series of activities. Many vendors have REST APIs, so you can write code yourself, or use a component that targets REST; that’s feasible. There’s also a collection of components on GitHub that have REST APIs for OpenAI—already simplified, already easier to use from Delphi.

05:52 But then the problem becomes a bit like developing an application for a database: the app is made for that database because I use that database’s components. If I want to move to another database, I rewrite everything. The idea is to try to make a very simple layer—without huge ambitions—but one that lets you completely separate the application logic (e.g., “I need to send this prompt; it should respond with text; it should respond with an image”) into a separate piece of code, versus “Okay, I have to configure access to OpenAI, Google, cloud providers, or tomorrow’s solution,” because every three months there’s something new that’s important to support.

06:35 So: separate those two pieces. Separate the “physical” connection. These components do that—more than anything they provide an infrastructure. Then you can plug in, say, the new Chinese AI of tomorrow: integrate the REST part, the JSON format calls—extend this set of components with a new provider without rewriting everything.

07:01 Same thing: you have an abstraction mechanism that lets you ask specific questions to AIs to get responses of a certain type. If you want, you can make a new component that uses any driver/any connection but adds state on top. So the idea is to have a small engine that isn’t complete and isn’t “done,” but above all it’s an engine designed to be extended—by us and also by developers.

07:25 Great—so it’s an architecture you can build on.
07:28 Exactly. And the architecture—because we think it’s done well—takes inspiration here and there from FireDAC and in general from database architecture: separating drivers from SQL. Of course, just as you can’t have a “neutral SQL” that works perfectly on all databases, in the same way you can’t have the exact same prompt that works perfectly across different models/providers.

07:52 So there isn’t complete abstraction, because the problem is the backend. In theory, you would also want a solution that can modify the prompt to adapt it to each vendor—but today there’s no technology on the market from anyone that does that. Maybe in the future there will be.

08:15 Now, about language extensions—this is something close to my heart. The new Delphi version brings a series of really interesting language enhancements. How much do you think these improvements increase Delphi’s appeal to younger generations of developers?

08:32 That’s one of the fundamental reasons for extending the language. Young programmers—and programmers coming from other languages—notice positive differences but also limits compared to other languages. So it’s certainly important that the language evolves—not necessarily by copying other languages, but in some way keeping in mind solutions and technologies that exist elsewhere.

08:58 So I’m happy we managed to make some small steps. We hoped to do more, while maximizing compatibility. We insist on that because it’s easy to extend a language by saying, “Yes, your old code doesn’t work anymore, but the language is much nicer.” But objectively I don’t think that would be very successful. So it’s more complicated to evolve a language while maintaining a very high level of backward compatibility—but it’s quite fundamental.

09:28 We have some things in the pipeline—some things that even surfaced in the betas and then didn’t make it into the final version—so there will be evolution. We’re working on the compilers, even if the next “breaking” version is far off. But we want to arrive prepared, and we’ll arrive with new things.

09:45 Now, from the point of view of RAD Studio 13—given it has a decades-long history—what do you consider its competitive advantage versus other offerings on the market for those who need to modernize legacy applications or develop quickly cross-platform?

10:04 Okay—yes, those are two interesting areas. For those with existing Windows applications: yes, unless you decide to move them to the web—but good luck, in the sense that it’s a huge investment, and sometimes for certain applications it’s not even feasible.

10:22 What we offer is the ability to take existing applications and modernize, on one hand, the user interface, but also a bit of the internal architecture, offering many different possibilities—and in a relatively low-cost way. That is, with few modifications compared to what already exists, because compatibility exists and is very high.

10:44 Of course, today you might have an application that looks like an old XP-style app and internally uses old database components that are no longer supported, or old architectures, or old code. So there’s code modernization you can do, and we offer solutions for that. There are also other libraries and things in the Delphi community that help modernize architecture.

11:11 On the other hand, modernizing the UI without rewriting everything—because you can’t just say “start from scratch.” For a large application, starting from scratch is a major investment. So the idea is to offer extreme compatibility but also a modernization path. The clearest example is the introduction of tabs that work with MDI. MDI is the oldest and most archaic, but still functional for many customers. With very little effort you can transform it into a modern application with tabs—tabs in the title like Chrome, with styles, dark background, and so on.

11:49 Sure, it’s not “two minutes,” but the investment cost compared to a rewrite isn’t even comparable, and the result is—without radically changing the application—a modern application that looks like it was made for Windows 11. And it is made for Windows 11, even if it has a long history behind it.

12:11 And on cross-platform: it’s not the only cross-platform solution, but it’s the only one with strong visual capabilities—designing the application and immediately seeing it on those devices. In some respects it has a speed and ease of use that you don’t find many equals for on the market. That’s another very interesting area, especially for those who need to build new applications—not only for Windows. It’s a solution that makes you productive in very little time.

12:43 And it then offers a whole series of features Delphi users are used to having.
12:47 Of course. The development model is similar, but not only that—also access to data, to REST, to Jasper, and everything non-visual is also largely reusable, even on Linux.

13:02 We’ve renewed the push for FMX Linux: the possibility of Linux desktop apps. You think “Linux desktop,” and who uses Linux desktop in the office? Nobody—but now Linux means kiosk applications, applications with a dedicated task where you don’t have Windows behind it starting updates while the user is working.

13:26 We have many customers who have built many kiosk applications for Linux with FireMonkey, and it’s an excellent solution compared to deploying hundreds of stations on Windows. Having Linux underneath, with a full-screen UI, maybe with a touchscreen, is optimal. Deployment costs are minimal, and it’s a great solution.

13:51 Great, great.

13:52 Now let’s try to look at tomorrow—and maybe the day after tomorrow. In your opinion, what technology area do you see as the most promising for RAD Studio in the coming years? It’s a difficult question, but at least the direction.

14:09 Yes—there are many things moving in IT in general. Many specific technologies, etc. In my view there are a couple of areas where RAD Studio could potentially provide interesting solutions for the future.

14:23 One is everything related to security, because the security world has changed how software is made over the last 2–3 years—from SolarWinds to other bugs and incidents. The impact is not marginal. What’s happening is that it’s no longer just “companies must be careful and do things properly,” but laws and regulations are starting to appear—clear and very strict requirements that must be implemented. It changes in Europe, the United States, and other countries, but this push is becoming fundamental.

15:01 Everyone realized it—including politicians—that an insecure software infrastructure is a disaster for a nation and a disaster for companies. And it’s a disaster not only for an individual business, but for the entire infrastructure. In the United States, for example, all the gas pumps on the East Coast were blocked for 15 days some years ago. That had a devastating impact directly on people. It’s not just “that company had problems”—people couldn’t get gas. All these attacks basically made security explode as a priority.

15:39 We’re in a very favorable situation because compiled code, fewer dependencies, and a series of technical characteristics—and also being considered a memory-safe language compared, for example, to C or C++. In the end Delphi, in this landscape, is in a substantially positive position. We need to exploit it better, but it becomes an asset for companies: the ability to have applications considered secure will, in the future, be quite fundamental to doing business in the software world.

16:22 So that’s something that’s changing. There are new laws, new regulations, new things coming. And I repeat: Delphi is in a position of advantage, in quotes, because of its technical characteristics that aren’t easily emulated by others.

16:40 This is an important direction and will have impact. For example, in England they were among the first countries to establish rules that make it mandatory for companies wanting to certify as “cyber secure” to use the latest versions of all the software they touch. It has cascading effects. That means if you develop software, your customers can’t say, “Ah, I have the version from 10 years ago that still works.” Nobody cares: either you’re on current versions or you’re not in a secure environment. And it’s true.

17:14 The impacts and aspects are many. There are technical aspects that are fundamental: flags on the Portable Executable—if you don’t set them correctly, you start having customers tell you, “Hey, this executable isn’t configured correctly.” And in the product and compiler there are these options. So it’s a mix of many things, but it’s a very important area.

17:43 The other undeniable area is artificial intelligence: the ability to generate applications, to be helped by intelligent agents—more or less intelligent—to do activities that otherwise a programmer would have done. This is revolutionizing and will revolutionize how software is written, whether we like it or not. There aren’t alternatives.

18:06 Some ideas being proposed are a bit exaggerated. We had a customer contact us saying, “But with your development environment, do I still have to write code?” It’s not that it generates everything automatically, but a little bit—so, yes, some people have expectations that are a bit high.

18:26 But the tools are important, they’re interesting, and it’s a fundamental area. So beyond maintaining and supporting new operating systems—the more “normal” product work—that is definitely an interesting direction.

18:42 Well, Marco, thank you very much for your time and for the vision you’ve given us both about RAD Studio and in general about what’s coming next.
18:51 Thank you, thank you—thanks a lot. Great event, and it’s always a pleasure.