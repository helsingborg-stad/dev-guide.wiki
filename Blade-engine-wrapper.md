# The engine

The engine is a huge part of our component library.
It is responsible for registering view paths that in turn are used to
read .blade.php and render them as HTML. The rendered HTML files are stored in a cache-path.

The engine is not only used inside of the Component library but has the responsibility to
render pages in all of our other Wordpress plugins.

## Initialization



