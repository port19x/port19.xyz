+++
title = "💻 Defender Dominance and ani-cli in 2027"
date = 2026-12-12
description = "An outlook on cybersecurity and AI"
+++

<audio controls>
  <source src="narrated.mp3" type="audio/mpeg">
Your browser does not support the audio element.
</audio>

This year has been quite a roller coaster for anyone following tech news, both on the cybersecurity front as as well as with the rapid increases in AI capabilities, which of course go hand in hand.
In this post I want to give an outline of where I expect the project to head going into 2027, especially with the aforementioned backdrop.

## Security

Cybersecurity in 2026, especially the latter half, has been quite turbulent.
We've seen vulnerabilities at an impact and a scale never seen before in the history of computers.
New vulnerabilities get found seemingly every week and patched faster than they would ordinarily, thanks to the assistance of AI.
This is a good thing as an attacker, which ani-cli is at at least an attack in the broadest sense in that we access anime that the provider would rather have us watch an ad before,
because we can leverage gaps in security posture of site providers to get some easy access to the anime our users crave.

At the same time, I firmly believe that increases in AI capability, especially this area, will lead to a future where vulnerabilities are largely fixed and security issues are quickly mitigated, meaning a site provider might just throw his code into his AI of choice and harden it to an extent extent to make scraping it a big headache at best.
Currently we still have a selection of sites that are feasible to scrape, certainly by using AI tools ourselves, but we cannot predict the future.

## Maintenance

This year, our posture of AI has evolved. 
As ani-cli project lead, I have pushed certainly from the summer onwards for a greater use of it to help us increase reliability, review changes and troubleshoot fixes.
Somewhat ironically, implementing changes has been the weakest area, but debugging and code review have been useful very early.
As early as Opus 5, which was was a useful model in the release of version 4.15 and 5.0 it already gave decent reviews.
This only got better with version 5.1 and 5.2. 

With 5.2 especially, this has been a great accelerant as me and the main contributor were able to land it in just over a week, which for a major provider change is a good pace. 
In that process we used AI to do code reviews, as well as refactors of the existing code pitched as a draft by that contributor. 
And I would argue that the code that came out of it is more elegant than what I could have produced even if I worked on this full time for a week or weeks.
So suffice to say that for maintenance and site migrations we have some accelerant here.

## The Canary in the Coal Mine

If my fear comes true and AI is that ubiquitous and good that every site admin just habitually hardens their site against all sorts of attack vectors, then there is one thing that will happen probably months before ani-cli will break for good.
That is, YouTube might not be scrapable. yt-dlp might just be the only scraping project with better staffing and more contributor attention than ani-cli.
And indeed, YouTube is a valuable target as well as a massive company. 
YouTube is owned by Google, a major AI lab, so we can expect YouTube engineers to have access to some pretty good AI models, maybe even better ones than are publicly available and at generous usages. 
So, if my fear comes true, yt-dlp will break before ani-cli. 

## Hopeful Outlook / Silver Lining

It is true that the future is uncertain.
I certainly hold no crystal ball in my hands and as such it was important to me to share my thoughts and give a perspective of what to expect.
I want to also mention that there are some positives with this this AI revolution as it pertains to the maintenance and quality of ani-cli.

First of all, agents can can try a dozen shells, a dozen players on a dozen simulated operating systems. We can catch edge cases and troubleshoot bugs more thoroughly and better than ever before. And the error output that has been introduced in sometime the second half of this year is verbose and valuable enough that if two or three users report similar issues, an agent can already form some pretty concrete hypotheses as to the cause and often already suggests a fix proactively or give a good starting point for further investigation and management.

This means that I hope to provide a higher quality of maintenance heading into 2027 as far as my own time permits. Since the hard part of technical investigation and even the generation of fixes can be in great part offloaded to the AI, and I can do what I have enjoyed the most from day one: review and coordination.
It is true that my pride in ani-cli has been our great support and maintenance as well as our longevity. I hope to continue to provide my services for this project and encourage contributions both of users that still like to code by hand as well as anyone who wants to throw their agent at something.
This is also good news for feature requests. Even if I reject your feature request, which nine times out of ten I will, if you throw up a PR, some other person can probably find it with his agent, download it and benefit from either your work or the work of your agent. 

I choose to be optimistic about the future of ani-cli in 2027, but perhaps a bit pessimistic for our time beyond. Thank you for listening or reading and have a nice Christmas season.
