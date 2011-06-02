## Overview
Pronounced "Sharp Architecture," this is a solid architectural foundation for rapidly building maintainable web applications leveraging the ASP.NET MVC framework with NHibernate. The primary advantage to be sought in using any architectural framework is to decrease the code one has to write while increasing the quality of the end product. A framework should enable developers to spend little time on infrastructure details while allowing them to focus their attentions on the domain and user experience. Accordingly, S#arp Architecture adheres to the following key principles:

* Focused on Domain Driven Design
* Loosely coupled
* Preconfigured Infrastructure
* Open Ended Presentation

The overall goal of this is to allow developers to worry less about application "plumbing" and to spend most of their time on adding value for the client by focusing on the business logic and developing a rich user experience.

Absolutely essential reading is Eric Evans’ Domain Driven Design. For a quick introduction to the subject, see Domain Driven Design Quickly which is a concise summary of Evans’ classic work. Other useful background material, albeit dated, includes [NHibernate Best Practices](http://www.codeproject.com/KB/architecture/NHibernateBestPractices.aspx). Although there are major infrastructural changes from the referenced article when compared to the current S#arp Architecture, the general structure is very similar and the background reading is helpful in understanding many of the ideas behind this development foundation.

## Thanks

Sharp Architecture attempts to represent the combined wisdom of many software development giants. Included patterns and algorithms reflect best practices described by the GoF, Martin Fowler, Uncle Bob Martin, Steve McConnell, many gurus in the blogosphere and other industry leaders. Many have been personally involved with helping to shape S#arp Architecture’s current form including and in no paticular order: Alec Whittington, Chris Richards, Seif Attar, Jon George, Howard van Rooijen, Billy McCafferty, Frank Laub, Kyle “the coding hillbilly” Baley, Simone Busoli, Jay Oliver, Lee Carter, Luis Abreu, James Gregory, and Martin Hornagold ... along with many others who have asked WTF at all the right times. A special thanks to Roy Bradley who was brave crazy enough to commission Billy to develop the first version 0.1. Finally, none of this would have been possible and/or applicable without the tireless, unpaid efforts of the teams behind projects such as NHibernate, Fluent NHibernate, NHibernate Validator, MvcContrib, and Castle.

# Architecture
The project is divided into the following layers:

* Tasks
* Domain
* Infrastructure
* Presentation
* Specs/Tests

Despite their divergent names, the layers and their functions should be familiar to anyone with experience with the MVC pattern.

[[More on Architecture]]

## Tasks
Previous known as "Application Services," the *Tasks Layer* serves to tie together any non-business logic from a variety of third-party services or persistence technologies. While setup and defining a service such as Twitter would occur in the *Infrastructure Layer*, executing and combining the results with, say, a local NHibernate database, would occur in the *Tasks Layer*. The resulting viewModel or DTO would be sent down to the *Presentation Layer*

### Additional occupants
* CommandHandlers
* Commands

## Presentation

The *Presentation Layer* contains the familiar MVC project with views, viewmodels and controllers, along with application setup tasks. Previous iterations of Sharp Architecture spun out controllers to a separate application, but as of 2.0 this is no longer the case.

### Additional occupants
* ViewModels
* Query Objects
* Controllers
* Views

## Infrastructure

The *Infrastructure Layer* setups up third party data sources, along with items such as NHibernate maps. Previously, methods on a repository would exist here, but are superseded by IQuery<T>.

## Domain

The *Domain Layer* is where business entities and other business logic resides. The domain layer should be persistence ignorant, with any persistence existing in the *Tasks Layer* or in the *Presentation Layer* (for populating viewModels).

### Additional occupants

* Contracts for Tasks
* Contracts for IQuery<T>

# Additional Resources

* [[Frequently Asked Questions]]
* [[Using SharpArchitecture with NHibernate.Search (Lucene.Net)]]
* [[SharpArchContrib]]