***
## Overview
Pronounced "Sharp Architecture," this is a solid architectural foundation for rapidly building maintainable web applications leveraging the ASP.NET MVC framework with NHibernate. The primary advantage to be sought in using any architectural framework is to decrease the code one has to write while increasing the quality of the end product. A framework should enable developers to spend little time on infrastructure details while allowing them to focus their attentions on the domain and user experience. Accordingly, S#arp Architecture adheres to the following key principles:

* Focused on Domain Driven Design
* Loosely coupled
* Preconfigured Infrastructure
* Open Ended Presentation

The overall goal of this is to allow developers to worry less about application "plumbing" and to spend most of their time on adding value for the client by focusing on the business logic and developing a rich user experience.

Absolutely essential reading is Eric Evans’ Domain Driven Design. For a quick introduction to the subject, see Domain Driven Design Quickly which is a concise summary of Evans’ classic work. Other useful background material, albeit dated, includes [NHibernate Best Practices](http://www.codeproject.com/KB/architecture/NHibernateBestPractices.aspx). Although there are major infrastructural changes from the referenced article when compared to the current S#arp Architecture, the general structure is very similar and the background reading is helpful in understanding many of the ideas behind this development foundation.

# Architecture
The project is divided into the following layers:

* Tasks
* Domain
* Infrastructure
* Presentation
* Specs/Tests

Despite their divergent names, the layers and their functions should be familiar to anyone with experience with the MVC pattern.

[[More on Architecture]]

# Simple CRUD Application

Sharp Architecture makes it simple to do CRUD applications right out of the box. While we recommend the use of another framework such as Dynamic Data for CRUD heavy sites, take a look at how to do simple CRUD operations in Sharp Architecture.

[[Simple CRUD Application]]

#Updating dependencies via nuget

In Visual Studio, open the Package Manager Console, and run:

    Update-Package -Safe

This will update all packages to their latest compatible version. You can update a specific package by providing the package name.

If any of the assemblies that have been updated are strongly signed, you would need to add assembly binding redirects to your applications config files (including the test projects). Luckily this can be done easily with nuget, in the Package Manager Console select each project you want to add assembly binding redirects to and run:

    Add-BindingRedirect

# Additional Resources

* [[HiLoGenerator]]
* [[Frequently Asked Questions]]

SuperCasino is the leading online casino, you can play from home and gamble at your favourite [super casino](http://supercasino-games.co.uk/)game and enjoy Live Roulette, Live Blackjack, Table Poker, Video Poker, Craps, Slots and Keno. You will have a great experience while gambling as the games are exciting and thrilling. Join the upper casino and watch Roulette everyday Live on Channel 5 and Sky or just download our Roulette app to enjoy the most incredible Live Roulette gaming experience on the go.


Visit [Palace casino](http://whatiscasinos.co.uk/),for a very enjoyable, gambling and gaming experience, the smoke free hotel offers great service and food that is loved by all. If you love slots then you will definitely enjoy playing the game and have great winnings.

[Free online blackjack](http://play-black-jack.co.uk/) is offered in almost all the casinos online, you can play the game free and enhance your skills before playing for real money in a casino.

If you are unfamiliar with the rules of casino blackjack or simply need some clarification on the finer points, then play [blackjack free online](http://black-jackonline.co.uk/) and get familiar with the various odds and rules.

Play [free casino slot](http://acasinoroyale.com) and get the confidence to join the progressive jackpots and professional tournament plays to win great from the game.

Shops for [Cheap poker tables](http://play-pokergames.com/) online, of different shapes, made with different materials and along with different features, compare the costs easily and find a higher variety to choose from.

The [royal casino](http://casinoin-uk.co.uk) online offers you over 3000 online games that are free to download, including flash games , internet casino games , gambling games and various other games to best enjoy.

A [poker tournament](http://www.bunnypokers.com/) is a tournament where players compete by playing poker. It can feature as few as two players or numerous players playing on a single table.

 [Winstar casino](http://casinoonlinebestguide.com/) offers a world of luxury, excitement and entertainment. It features the best in casino games and offers daily, weekly and monthly poker tournaments and also offer great promotions to take advantage of.

[River rock casino](http://casinooonlineguide.com/) in northern California features slot machines, table games, casino games, and a variety of dining options with live entertainment, shows and events. It is a certified 4 star casino in the Alexander valley.

Visit the [choctaw casino](http://findbestcasinoguide.com/) that is a premiere Oklahoma casino, and is an ultimate destination for Poker, Blackjack and slots, you can also have the best of entertainment at the live shows and events and have the best accommodations and hospitality.

[Casino in michigan](http://findoninecasino.com/) feature slot machines and table games, the Blue Chip Casino & Hotel is the best in Michigan spread over 42500 square feet it is the largest casino in Michigan City.

Join the [play free bingo](http://asunbingo.co.uk) online and have free bingo fun, free bingo bonus offers, free bingo deals, and free bingo promotions to have a great time while you experience bingo.

[New billy bingo](http://anewbingo.co.uk/) is the no.1 multi award winning bingo companies that offers a great range of promotions, games to ensure that you have the best bingo gambling experience.


[Foxy bingo online](http://afoxybingo.co.uk/) was launched in 2005 and is now one of the biggest names in UK bingo industry. When you deposit £10 we'll give you £20 for free.


[Cheeky bingo online](http://costabingoonline.co.uk/) offer all the regular types of games, including both 90 and 75 ball games, in the cheaper 5p and 10p rooms, join the site to enjoy great winnings and also take part in the various on-going jackpots and tournaments.

Some of the best bingo games and offers can be claimed at the popular [bingo sites uk](http://newladbrokesbingo.co.uk/)like the foxy bingo, the wink bingo and the 123 bingo and many more.


[Online roulette](http://bestroulettetable.co.uk/) plays are the best, compared to the land plays they are convenient, and are easily available with best of offers, bonuses, promotions and free opportunities.


The [best roulette strategy](http://free-roulette-online.co.uk/) is to practice the game, learn the odds, the rules and try the different variations, get used to the tae before you wager, with knowledge and practice you can definitely be a great roulette gambler and [play free roulette online](http://free-roulette-online.co.uk/).

An online casino offer a wide variety of bonuses and offers, review sites will reveal the addresses of the sites that offer the [best casino bonuses](http://playbestcasinogames.co.uk/).

[Play poker online](http://777pokergame.co.uk) and experience the most popular casino game from your comfort zone conveniently.



* [[Using SharpArchitecture with NHibernate.Search (Lucene.Net)]]
* [Sharp Architecture Contrib](https://github.com/sharparchitecture/Sharp-Architecture-Contrib)
* [Sharp Architecture Cookbook](https://github.com/sharparchitecture/Sharp-Architecture-Cookbook)
* [[NHibernate Configuration Cache]]
* [Using MVCScaffolding with Sharp Architecture](http://blog.sharparchitecture.net/post/Integrating-MVCScaffolding-and-SharpArchitecture.aspx)

## Thanks

Sharp Architecture attempts to represent the combined wisdom of many software development giants. Included patterns and algorithms reflect best practices described by the GoF, Martin Fowler, Uncle Bob Martin, Steve McConnell, many gurus in the blogosphere and other industry leaders. Many have been personally involved with helping to shape S#arp Architecture’s current form including and in no paticular order: Alec Whittington, Chris Richards, Seif Attar, Jon George, Howard van Rooijen, Billy McCafferty, Frank Laub, Kyle “the coding hillbilly” Baley, Simone Busoli, Jay Oliver, Lee Carter, Luis Abreu, James Gregory, and Martin Hornagold ... along with many others who have asked WTF at all the right times. A special thanks to Roy Bradley who was brave crazy enough to commission Billy to develop the first version 0.1. Finally, none of this would have been possible and/or applicable without the tireless, unpaid efforts of the teams behind projects such as NHibernate, Fluent NHibernate, NHibernate Validator, MvcContrib, and Castle.