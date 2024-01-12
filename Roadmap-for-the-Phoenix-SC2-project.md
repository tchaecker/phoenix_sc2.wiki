## Setting up the Roadmap
This roadmap is part of the “Iterative Development and Testing” process we use for this whole project. For the foreseeable future, it will remain a work in progress.

## Integration of AI wherever beneficial
It's our goal to adopt cutting-edge Artificial Intelligence in Phoenix SC2. Presently, we collaborate with ChatGPT, including custom versions like [Denys Somok's AskTheCode](https://chat.openai.com/g/g-3s6SJ5V7S-askthecode), as well as languagetool.org. We intend to gradually increase the number of artificial intelligence systems and enhance our interactions with them. 

## Deep Dive into the s2protocol
Since [s2protocol](https://github.com/Blizzard/s2protocol) is the official Blizzard repository for parsing SC2 replays, it is crucial to thoroughly understand its structure, capabilities, and limitations. We conduct an analysis of the repository to comprehend its parsing process and the types of data it can extract. The calculation and comparison of the '[Spending Quotient](https://liquipedia.net/starcraft2/Spending_quotient)' between replays is planned for v 1.0.
After finishing v1, we can dream up captivating data. Analyzing an opponent's scouting routine ahead of a tournament could yield  insights. The minimum time after which a certain attack can hit could be extracted from numerous replays. Having a Spore Crawler in each mineral line at 4:50 on Alcyone could be a suggestion based on the data-analysis. Think of this as an automated process in the future,
## Examination of the Scelight Implementation
The next step will be to investigate the [Scelight](https://sites.google.com/site/scelight/) implementation of replay parsing. Understanding a different approach, especially one that's already in place and working, can yield valuable insights. There may be high-quality algorithms or methods that we can use or improve for our project. Of course, we do not use the work of others without being asked. Moreover, this is a good practice.

## Aligning with Best Practices
We must ensure that the methodologies and code structure we adopt are consistent with the best practices outlined in the Phoenix SC2 wiki. Code structure, testing protocols, documentation standards are examples. The full list of the best practices we intend to follow can be found here: https://github.com/tchaecker/phoenix_sc2/wiki/Best-Practices-in-Phoenix-SC2-Development

## Gap Analysis
We hope to identify any gaps in functionality or performance that our tool could fill or improve upon.  Comparing the capabilities of existing parsers to the goals of the Phoenix SC2 project is a solid start.

## Initial Prototype Development 
We are beginning the development of a prototype that allows us to extract a single value from an SC2 replay file. This basic prototype uses the information from the above steps. The S2 protocol will be used, if feasible, to decode this replay. The rationale behind this is that the earlier we can attract additional contributors, the better. A working prototype is needed to convince potential contributors. This prototype will be expanded to extract additional data from replays, which will result in the project becoming version 1.0.

## Defining version 2.0
After examining both s2protocol and Scelight, we can determine what the 2.0 version should include. We also establish transparent procedures and reliable guidelines to make Phoenix SC2 a desirable project for potential contributors.

## Iterative Development and Testing
It is crucial to develop our tool iteratively, testing each component thoroughly. After we start to engage the Starcraft community, collecting and parsing a higher number of replay files will ensure the accuracy and robustness of our code.

## Community Engagement
Once our project is complete, and we've figured out what “ready” means for us, we'll start interacting with the SC2 community outside tl.net. We can even hope to attract developers who are interested in the software project and not the game. This could entail sharing our progress or soliciting feedback on social media platforms. 

## Documentation and Usage Examples
Creating detailed documentation and usage examples will increase the number of contributors and supporters. We already decided to use the GitHub wiki for the repository as a starting point. Depending on how much and how well people contribute, we might go even further.  For example, videos, shorts, live-streams, illustrations, and animations. The process of iteratively enhancing the caliber of the project documentation and ensuring its conformity to the 'best practices' we have selected is a fundamental component of our approach.