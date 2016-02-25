The web application is made of several modules. In particular, the User Interface is composed of small, self-contained [Knockout components](http://knockoutjs.com/documentation/component-overview.html). To make it easier to understand how these components are organized, the diagram below shows how each component is consumed and instantiated by other components, as well as how they interact with other modules.

In this diagram, the white boxes represent the UI components present in the `src/components/` directory (with the exception of `index.html`, which is the point of entry into the app and is not a Knockout component), while the gray boxes represent the "core" [singleton](https://en.wikipedia.org/wiki/Singleton_pattern) modules present in the `src/app/` directory.

***

![sysbuild-module-hierarchy](https://db.tt/E1NwY46S)

***

The diagram is relevant for commit [c4b84ff9dc29c28918539943973790c929e256e4](https://github.com/cs-education/sysbuild/commit/c4b84ff9dc29c28918539943973790c929e256e4), and is bound to become outdated as more components are added. However, an attempt will be made to update the diagram whenever major changes are introduced.

### Download the diagram:
* [PDF](https://db.tt/FYrqCXaQ)
* [PNG](https://db.tt/E1NwY46S)
* [Source](https://db.tt/YK0jloGT) (which can be opened in [draw.io](https://www.draw.io/), the tool used to create this diagram)