Related: [[Delphi Master Release List]]

- `2026.07.20` **Blog Post** Marco Cantu, Embarcadero [Update Subscription Customers Invited to Join RAD Studio “Pasiphae” Beta](https://blogs.embarcadero.com/update-subscription-customers-invited-to-join-rad-studio-pasiphae-beta/)

`2026.02.13` **Blog Post** Marco Cantu, Embarcadero [Update Subscription Customers Invited to Join RAD Studio “Amalthea” Beta](https://blogs.embarcadero.com/update-subscription-customers-invited-to-join-rad-studio-amalthea-beta/)

`2026.02.10` **YouTube Video** `ARM64EC` platform support in the 64-bit IDE revealed in preview mode [Celebrating Delphi’s 31st: Join The Special Anniversary event!](https://youtu.be/MAemnBbn-MQ)
Possibly ARM64EC support in the 13.1 release.  _(No guarantee on release date)_
One reason for Windows ARM Support is that Microsoft approached Embarcadero asking why a piece of software written with Delphi is very popular on macOS and is not available on Microsoft Windows ARM.   Here is a link to the start of Marco Cantu demo'ing Windows ARM 64 bit EC: [https://youtu.be/MAemnBbn-MQ?t=2087](https://youtu.be/MAemnBbn-MQ?t=2087)

<img width="840" height="400" alt="image" src="https://github.com/user-attachments/assets/bd7621c7-29a7-4948-ab3d-59c4d4240799" />

### Code Formatter removed in v13... will be replaced (no timetable given)
Ian Barker comment on this [blog post](https://corneliusconcepts.tech/code-formatting-delphi-13) from David Cornelius.
  `There are, as the article and various comments point out, a lot of other options for having code formatting (some better than others) - Jedi, cnWizards, GExperts, MMX, and PasFmt (which is the one I prefer and use myself and I think does an excellent job). Most of the 3rd party options do a far better job than the outdated formatter that was removed.  We do intend to bring back formatting, of course, but, for now, the best option is one of the several third-party options.`

### IT Dev Con 2025 interview with Marco Cantu
Some discussion on future plans:
See [wiki page for full transcript](https://github.com/ideasawakened/DelphiKB/wiki/IT-DevCon-2025-Interview-with-Marco-Cantu-and-Daniele-Teti)
- 64-bit IDE transition will be gradual
  - 3GB memory limit removed
  - 64-bit database drivers needed
    - MySQLno longer releases a 32-bit driver (can use MariaDBs for a workaround)
  - Will eventually retire 32-bit IDE
  - Will eventually lose support for older 32-bit platforms (except 32-bit Windows which will probably stay forever)
  - Customers should move to 64-bit (example 64-bit runs better on Windows ARM devices)
- Smart Code and AI components in RAD Studio 13 as part of long term strategy
  - "The idea is to have a small engine that isn’t complete and isn’t "done," but above all it's an engine designed to be extended - by us and also by developers."  An architecture you can build upon...like FireDAC is used for various databases.
- Language enhancements
  - Part of their target of younger developers and developers coming from other languages
  - Goal to evolve a language but maintain high level of backward compatiblity
  - A "breaking" version is likely far off, but preparation in place 
- Target modernizing of ancient codebases
  - Example to convert MDI into modern application with tabs to make it look more like it was meant for Windows 11
  - Renewed push for Linux Desktop (FMXLinux) for kiosk/dedicated task type applications to prevent typical Windows related headaches
- Secure development practices key for future
  - Currently in favorable position (compiled code, fewer dependencies..)
  - Will exploit this further in the future


### LSP Architecture Changes In The Works 
- `2025.03.20` **Public Statement** Ticket Comment from Marco Cantu [RSS-1887 Codeinsight and CodeCompletion still useless in 12.2](https://embt.atlassian.net/servicedesk/customer/portal/1/RSS-1887)

> “It is time for you lot to get out your comfort zones“ we do it, don’t worry. We are in touch with many customers, have been getting code for specific examples (including large customers projects) and have been spending significant resources addressing specific use cases scenarios at the DelphiLSP engine level and at the compiler level. We were able to fix specific cases, but their impact on the customers at large has been minimal. We are now back to the drawing board and making design changes to the architecture, because handling specific scenarios is not working. We are aware of the situation and prioritizing work in this direction. We are having numerous direct calls with customers, but open to more conversations. Drop us an email and we can arrange an online meeting.

- `2025.03.13` **Public Statement** made during the [12v3 launch webinar](https://youtu.be/77bQ6Xs0kBE?t=2541) by *Nuno Castro* (a Product Manager at Embarcadero) 
> To finish with I would like to say that Delphi LSP quality is not yet where we wanted it to be especially for customers with large code bases but on the next release we will tackle this problem from a different angle and we will try a new architecture to solve some of the issues that our customers with large code bases are facing and we hope that it will bring better stability and quality overall
---

`2024.12.31` **Blog Post** by Sarina DuPont [2024 Embarcadero Product Releases Roundup & Industry Trends](https://blogs.embarcadero.com/2024-embarcadero-product-releases-roundup-industry-trends/)
  - 12.3 is up next

`2024.07.29` **Blog Post** by Marco Cantu [Delphi 12 And C++Builder 12 Community Editions Released!](https://blogs.embarcadero.com/delphi-12-and-cbuilder-12-community-editions-released/)
---

Notes from Delphi 12 webinar from November 2023
- Visual Assist for Delphi?  No plans to share at this point.
- CDATA no longer offers FireDAC integration - use ODBC or WebServices access
- There is no update available on the Community Edition yet
- 64-bit IDE is "going to come" and there is actually an internal-build that is 64-bit capable but it is not something ready to be released. It is definitely something they are working on. (It might support debugging 64-bit apps only and you may have to use the 32-bit IDE for debugging 32-bit apps.)

RAD Studio 12 pre-release links have been moved to the [RAD Studio 12 release page](https://github.com/ideasawakened/DelphiKB/wiki/D29.ATHENS.12.0.0.0)

# May 2023 Update

* `2023.05.24` **Blog Post** by Marco Cantu [Just Announced: Skia and MDI updates in Future Delphi](https://blog.marcocantu.com/blog/2023-may-announced-skia-mdi.html)

* `2023.05.24` **Blog Post** by Marco Cantu [What’s Coming in Delphi and C++Builder Libraries](https://blogs.embarcadero.com/whats-coming-in-delphi-and-cbuilder-libraries/)
- Deep and out-of-the-box integration of Skia and Skia4Delphi, making it part of the product
- Most plaform related issues with MDI forms will be corrected
- New option for hosting MDI forms (or any form in general) in a tab based UI

# 2023 Update
As provided in the DelphiCon 2023, future updates include:
- New VCL modernization features (MDI revamp)
- Extensive Skia library support within FireMonkey and VCL

![delphicon2023](https://user-images.githubusercontent.com/3165264/218848624-8395b9e4-e359-46df-be5a-bc6f73ab4cdf.png)


# 2022 Update
As stated in the 11.2 Release Webinar, Embarcadero does not have any current plans to publish a new roadmap.  This page will continue to be updated with any known info about future releases.

![](https://raw.githubusercontent.com/ideasawakened/DelphiKB/master/library/Delphi%20Roadmap/11.2Webinar-NoCurrentPlanstToPublishRoadmap.png)

See their [Premium Update Subscription Support](https://www.embarcadero.com/support) options available for roadmap access.  Current Premium Support benefits include:
- All of the Standard Support benefits, but with additional addon products and advanced beta access
- Higher priority and extended technical support
- Exclusive technical deep-dive webinars by top experts
- Regular online meetings with the product team and **individual company roadmap sessions**
- Free time-limited access to TestRail Enterprise


# 2021 Roadmap
_As presented at DelphiCon 2021_

![](https://raw.githubusercontent.com/ideasawakened/DelphiKB/master/library/Delphi%20Roadmap/2021.DelphiCon.RoadMapNowNext.png)
![](https://raw.githubusercontent.com/ideasawakened/DelphiKB/master/library/Delphi%20Roadmap/2021.DelphiCon.RoadMapLater.png)



# Current Landscape as of RAD Studio 11 Launch Date

![Current Landscape](https://github.com/ideasawakened/DelphiKB/blob/master/library/D28.ALEXANDRIA.11.0.0.0/LaunchWebinar/3.Current%20Landscape.png)
![What's Great in RAD Studio](https://github.com/ideasawakened/DelphiKB/blob/master/library/D28.ALEXANDRIA.11.0.0.0/LaunchWebinar/4.Whats%20Great%20In%20RAD%20Studio.png)
![Recent RAD Studio Features](https://github.com/ideasawakened/DelphiKB/blob/master/library/D28.ALEXANDRIA.11.0.0.0/LaunchWebinar/6.Recent%20RAD%20Studio%20Features.png)



# Links
* `2022.08.11` **Blog** by Marco Cantu [Delphi iOS Simulator Support in the Coming Version of RAD Studio](https://blogs.embarcadero.com/delphi-ios-simulator-support-in-the-coming-version-of-rad-studio/)

* `2021.11.21` **Blog** by Marco Cantu [My DelphiCon 2021 Keynote Replay](https://blog.marcocantu.com/blog/2021-november-delphicon2021-keynote-replay.html)
* `2020.11.17` **Blog** by Marco Cantu [RAD Studio Roadmap November 2020](https://blogs.embarcadero.com/rad-studio-roadmap-november-2020)
* `2020.11.17` **Blog** by Marco Cantu, David Millington and Sarina DuPont [RAD Studio November 2020 Roadmap PM Commentary](https://blogs.embarcadero.com/rad-studio-november-2020-roadmap-pm-commentary/)


## _Anticipated_ New Features after release of RAD Studio 11

- Delphi Language Extensions
- Consolidation of multiple debuggers
- Improved Delphi language support for LLDB
- Math Performance Improvements
- Multi-developer productivity
- IDE Onboarding Experience
- Improvements to the IDE source control integrations 
- Quality focus areas:
  - VCL
  - FireMonkey
  - C++ Toolchain
  - Delphi Compiler
  - Data Connectivity
  - RAD Server
- iOS Simulator support added back (ARM 64-bit)

![Future Research Areas](https://github.com/ideasawakened/DelphiKB/blob/master/library/Delphi%20Roadmap/RAD2020roadmap10-9884609.png)


### Older roadmaps

### 2020
![10.5 Roadmap](https://github.com/ideasawakened/DelphiKB/blob/master/library/Delphi%20Roadmap/RAD%20Studio%20CY20-21%20Roadmap_20201117.png)
![10.5 Delphi/C++ Builder](https://raw.githubusercontent.com/ideasawakened/DelphiKB/master/library/Delphi%20Roadmap/RAD2020roadmap09-7189028.png)
![10.5 User Experience](https://raw.githubusercontent.com/ideasawakened/DelphiKB/master/library/Delphi%20Roadmap/RAD2020roadmap08-8446924.png)

### 2019
![10.4 Roadmap](https://github.com/ideasawakened/DelphiKB/blob/master/library/D27.10.4/0675.August2019roadmap.png "August 2019 Roadmap")


### 2017
- [May 2017 Roadmap Commentary from Product Management](https://blogs.embarcadero.com/may-2017-roadmap-commentary-from-product-management/)
  `Over the next 12 months we are planning to release a new round of features for the Delphi language, particularly focused around the addition of nullable types to the type system, but also improvements on records initialization and finalization`

2017 Research Areas

<img width="809" height="498" alt="image" src="https://github.com/user-attachments/assets/6773b021-7b27-4f01-837a-1fea3a457949" />
