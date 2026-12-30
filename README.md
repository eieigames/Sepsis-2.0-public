# Sepsis-2.0-public

Public discussion board and information about the Sepsis 2.0 mobile game

This repository allows You to post issues about the software; bugs, feature requests, whatever.
[>> Issues](https://github.com/eieigames/Sepsis-2.0-public/issues)

Also, there is a discussion board that can be used for topics far or near concerning the game
[>> Discussion board](https://github.com/eieigames/Sepsis-2.0-public/discussions)


## About the project

The project started as a project work for *Helsinki University* [**Fullstack Open** -course](https://fullstackopen.com/), which I cannot praise enough; I had been doing stuff with Python, ML and LLM's but the **Fullstackopen** really re-ignited my love and drive for programming again.

At first I was not sure what I thought of JavaScript altogether after years of python and TypeScript course especially rubbed me in whirly ways. However, as the project work was finally relevant, I thought I will combine my two weak spots, mobile developement and TypeScript and try to finish something with that.

I eventually decided to make a game, a sequel to one of my games from the 1990's, as my brother had insisted on this for several years. Initially, would have wanted to expand my projects on adventure games implemented with LLMs, but this is where I was headed anyhow.

The **Sepsis 1.0** from the 1990's is probably lost in the bitverse; at least I don't have it and probably if it would emerge from somewhere, it would be hard to run; it was written in Borland's *Turbo Pascal 5.0* (or 5.5??) and it relied on graphics with straight interaction with video card memory. But, the game was in memory anyhow; the player plays as the bacteria and tries to succumb the patient to a microbial invasion. The homunculus representing the game progress and user actions were there; the two-dimensional battle is a totally new feature. Anyhow, the game was quite simple, I bet it was hardly over 1000 lines of code. Alas, as the source code is lost in time, we will never know.

I really hope you enjoy **Sepsis 2.0**; I know it is not an easy game and I am not sure if everyone enjoys discovering the game mechamics as part of actual "game", but I think this grasps the original essence of the original Sepsis and perhaps also the feel and mood of last millenium games. Anyhow, I am sincerely sorry, if the game does not meet your expecations and leaves you disappointed.

## Tech

Originally, the project needed to be "full stack", thus I added the high score leaderboards, backend and the database; the game itself is totally agnostic about the existence of internet *per se* and can be played without that.

The actual game or frontend is made using TypeScript within Expo framework. My great thanks to fullstackopen course for introducing me this wonderful tool! And special thanks for everyone in **expo.dev** who have made this amazing technology available and fairly even a free tier for beginning solo developers that can utilize your cloud resources!

I use React Native Paper for UI elements, thank you also for the crew there making this available!

The backend is all Python. Without more elaborate thanks to particular frameworks and tools used in this particular project, I am grateful for everyone contributing to the python ecosphere. My opinion is, that this and everything done with it is the pinnacle of human achievements.

The backend operates on Fly.io and uses Neon.tech database. In the earlier phases of my career, thank you for both sustaining me with a free tier service, so I have been able to learn the technology.

Lastly, the game depends on Google's infrastructure; Google Cloud is used both for CI/CD pipeline and Google Integrity API. Google Play has provided a path for me to publish my game to others and also, the verification with Integrity API;
During the closed tests, it took only couple of days until one skillful tester could hack the minimal securities concerning high scores and game results; It did not take me long to realize how useless the high scores are without certainty that they are authentic. It took me a couple of hundred lines of code, but now the game results from frontend are verified by Google Integrity API.

## Changelog

Please check [CHANGELOG.md](CHANGELOG.md)

## Further info

You can find some concrete numbers about the project in [PROJECT_IN_NUMBERS.md](PROJECT_IN_NUMBERS.md)

