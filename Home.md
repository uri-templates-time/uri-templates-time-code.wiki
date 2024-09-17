[Specification](Specification)

Unit tests are located in https://github.com/uri-templates-time/uri-templates

The specification was created by developers who had created their own flavor of URI Templates. Code for interpreting various types of templates include:

* UriTemplatesJava is a stand-alone implementation: https://github.com/uri-templates-time/uri-templates/tree/master/UriTemplatesJava
* Autoplot (Java) implementation: http://jfaden.net/AutoplotServlet/URI_Templates.jsp
* FileFinder (Java) http://filefinder.elasticbeanstalk.com/v1/finder
* TSDSET (Javascript) https://github.com/rweigel/tsdset/blob/master/lib/expandtemplate.js (limited set of features supported)
* Server for expanding templates and comparing results from three different template engines: https://github.com/rweigel/tsdset

At present, there is no full implementation of the specification, but as of May 2019 code the parses and formats Autoplot-flavored URI Templates is being extracted from the Autoplot codebase and will be placed in a stand-alone repository.
