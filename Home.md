h1. Introduction

Repit is the name of a community chalet in the Swiss alps. http://www.repit.ch is the website used by members of this community to book the chalet and share information.

The code of this application is published here. It is architected in such a way that most functionality may be reused if you want to build a similar website. I can show you how, and provide you help if you want to ga along that path. It is however not a professional framework, so just don't build a nuclear power plant with it...

h1. Technical Overview

The drivers of this project were really to have fun with new technologies. 
* The client is in AJAX. The amount of information to load being small, I decided to cache all information on the client, and to fetch the delta through regular polling. 
* The server-side is deployed in GoogleAppEngine-java. 
* Generic Data Transfer Objects are used to encapsulate all data transfer. I call them "Bento" ("BEN" for "Benne" and "TO" for "Transfer Objects"). I found that the Japanese lunch boxes where you can redefine cases for various foods is a good abstraction for these types of objects.

The services implemented that add value to GWT and GAE are the following: 
* Bentos have by default an owner, update time, list of comments. It may additional have various primitives (strings, refs, list of the 2 latter, integer, dates, booleans) 
* High-level UI frameworks with notions of site, pages. Pages can be lists, objects edited in forms. Amongst all UI widgets developed and connected directly with Bentos, there is a way to upload files with server-side code! 
* User and security model based on roles (that's my day job...), sub roles, permissions on object types, either own or all objects. 
* Persistence mechanism relying on JDO, but adding audit capabilities, as well as notifications of events (either direct via mail and twitter, or in scheduled reports) 
* PDF Generation of pages with iText (don't believe the web, it does work on GAE!) 
* statistics display with google charts 
* more to come...