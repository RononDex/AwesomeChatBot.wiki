### NOTE:
This framework is in pre-release / alpha stage, not everything has been implemented yet and the Framework API might change from one release to another.

# AwesomeChatBot

AwesomeChatBot is a chat bot framework that can work with any chat program.
It is built on .net core, and thus OS independent.

**Nuget** package: https://www.nuget.org/packages/AwesomeChatBot/

# Introduction
## What is AwesomeChatBot?
AwesomeChatBot is a framework / library allowing you to build chat bots that are completly **independent** from the chat app (for example discord).

This has the huge advantage, that you only have to write the logic for your bot once, and then can use the same code for every chat app (discord, rocket chat, slack, ...)

Further, the framework is built upon the .net core framework, allowing you to run your bot on your favorite OS.
And since the framework is full **open source**, it's completly **free!**

## What can the AweseomChatBot do?
The framework is basically an abstraction, abstracting general chat bot features, like commands, configuration, command handlers, ...

It provides to you an easy to use framework, where you can add your own command with very little code, and still have full control on every part of the framework. Every part of the framework is interchangable and decoupled, meaning you can inject your own code / override functions whenever needed.

## How can I use it?
First, since this framework is an abstract chat bot framework, it doesn't work on its own! 

It will need an Api wrapper to work. For example for the discord API there is the wrapper [AwesomeChatBot.Discord](https://www.nuget.org/packages/AwesomeChatBot.Discord/) that will allow your bot to work with discord. Since this framework is open source, it's very easy to create your own api wrapper if a wrapper for your favorite chat app does not exist yet. Check github repository from the discord wrapper for more information: https://github.com/RononDex/AwesomeChatBot.Discord

The framework can then be initialized using 
```csharp
var discordWrapper = new AwesomeChatBot.Discord.DiscordWrapper(discordToken, loggerFactory);
var chatbotFramework = new AwesomeChatBot.AwesomeChatBot(discordWrapper, loggerFactory, chatbotSettings);
```


