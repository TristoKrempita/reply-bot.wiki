# Welcome to the Reply Bot wiki!

1) [What is Reply Bot?](#What_is_Reply_Bot?)
2) [How does it work?](How_does_it_work?)
3) [How can I use it?](How_can_I_use_it?)

## What is Reply Bot?

Reply Bot is a bot using the latest version of [discord.py](https://pypi.org/project/discord.py/) aimed at bringing the functionality of replying to a message that other chat services (like WhatsApp) have using only the API provided by Discord.

## How does it work?

Reply Bot sits and waits until someone reacts to a message with a certain emoji.  
The bot then knows that the person will be replying to that message so when they send one, the bot will capture its content, delete it and post a webhook containing the information about both users and the contents of the message.  
The webhook will have the name and profile picture of the user that replied along with the message content that they've sent and a rich embed containing the message they've replied to and the username and profile picture of the user they've replied to.

## How can I use it?
 
You want to reply to a message so you:

##### React to that message  
![reacting](https://i.imgur.com/Dgh1g6j.gif)  

##### Write your reply  
 ![writting](https://i.imgur.com/nNvz8BH.gif) 
 
##### ...and you're done! The bot will take care of the rest.  
![bot](https://i.imgur.com/VVscfM0.gif)