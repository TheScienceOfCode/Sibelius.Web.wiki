Welcome to the Sibelius.Web wiki!

# Roadmap

## Upcoming features

* Assets section for game developers: free curated 3d models, 2d sprites, music, sounds (...)
* Improved magazine navigation.
* Improved series navigation.
* Add a sitemap.xml generator.
* Friendly URLs.

## Future changes (2017, maybe?)

* Start some Open source projects with the community!
* Remove mongo-repository to use directly mongo's c# driver. 
* Update UI when Bootstrap 4 is ready.
* Change the courses UI to a MOOC style (and obviosly, creacte contents for virtual courses).

## 2018

* Migrate to ASP.NET CORE.
* ???
* ???
* ???

# FAQ

* **Why don't you have a business logic tier?** The application logic is very simple, if I'd made a BL tier it will be a tier of empty classes calling a Data Access Layer. That doesn't make sense for me.

* **Why don't you use IoC? Why don't you use more software patterns? Where are all your unit tests?** Do we really need to discuss this? -.-

* **Why your DAL objects were called behaviors?** Because they aren't strictly Data Access Objects, our behaviors are an agnostic component that can handle some BL. As I said before, creating a complete BL tier is totally a waste of time.