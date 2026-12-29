# OLX Electro Hunter · Source Index

A Java project for reviewing listings of damaged or untested electronics. The application reads listing details, analyzes the seller’s description and looks for comparable working devices.

**Technology stack** · Java, Maven, HTML, JSON-LD, OpenAI Responses API, Telegram

## How it works

The archived application reads an electronics listing, extracts the seller’s description and uses it to suggest possible faults and a search for comparable devices. These suggestions are estimates that require a buyer’s judgment.

## Find the source

The code is stored in the [project archive](https://github.com/krzysztofkasprzyk/DjangoUdemy/blob/First-release/archive/projekt%20scrapper%20olx.zip) in the DjangoUdemy repository. This repository serves as an index.

After extracting the ZIP, start with `OS/README.md`. The Java project has its own Maven build in `OS/pom.xml`, application code in `OS/src/main/java` and an example configuration in `OS/.env.example`. Keep local credentials out of version control.
