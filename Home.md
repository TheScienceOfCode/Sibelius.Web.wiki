Welcome to the Sibelius.Web wiki!

# Roadmap

## Upcoming features

* New UI! (Comming soon)
* Improved magazine navigation (Comming soon)
* Improved series navigation (Comming soon)
* Friendly URLs.
* Assets section for game developers: free curated 3d models, 2d sprites, music, sounds (...)
* Add a sitemap.xml generator.
* Start some Open source projects with the community!

## Future changes (2017, maybe?)
* Update UI when Bootstrap 4 is ready.
* Remove mongo-repository to use directly mongo's c# driver.

## 2018

* Migrate to ASP.NET CORE.
* ???
* ???
* ???

# FAQ

* **Why don't you have a business logic tier?** The application logic is very simple, if we have added a BL tier it will be a tier of empty classes calling a Data Access Layer. That doesn't make sense, right?

* **Why your DAL objects were called behaviors?** Because they aren't strictly Data Access Objects, our behaviors are an agnostic component that can handle some BL. As said before, creating a complete BL tier is totally a waste of time.

* **Why don't you use IoC? Why don't you use more software patterns? Where are all your unit tests? You suck as programmers** Do we really need to discuss this for a small project? -.-