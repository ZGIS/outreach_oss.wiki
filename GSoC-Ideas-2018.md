1. ### Review OGC OWS Context GeoJSON Encoding Standard 14-055r2 ambiguities and GeoJSON conformity (Scala, Play Framework, Standards, GeoJSON)
  * _**Description:**_ OWS Context, or short OWC is a great geospatially enabled colections format, a real open standard. There are two main encodings, Atom/RSS (XML) and GeoJSON. We have the GeoJSON implemented, but it is backend by the conceptual OWC classes, which should also easily map into ATOM/XML. We currently don't have a use case, but we could imagine, that using the Atom encosing would a great way to allow for RSS updates for public user collections.
1. ### OGC OWS Context Atom Encoding for GeoRSS enhancement (Scala, Play Framework, Standards, ATOM/XML)

_**Description:**_ We think we have done a reasonable job of implementing GeoJSON and OWC. But the underlying spatial library Spatial4J does some assumptions that we haven't fully exploited yet, in particular things like coordinate order in polygons or data-line wrapping behaviour. If you think you can help us here, that'd be great.

1. ### Develop a great mapviewer based on collections, try different libraries

_**Description:**_ The main aim of our platform services is making work with geospatial data easier. For this, obviously we should have a great seamless mapviewer experience. We are open for suggestions and improvements.


1. ### Increase fields and accuracy for ISO Md_Metadata elements parsing and transform to OWC Context elements  (Scala, Play Framework, Standards, XML parsing, ISO 19139 XML Metadata, Akka Actors)

_**Description:**_ In our Metadata Index we use Akka Actors in ordr to distribute large XML parsing. Matadata records can be also nested and often complex. We are currently mostly only filtering a default subset, but it would be great to catch more cases in order to provide a better user experience for different data ecosystems.


1. ### Fork out MdMetadataSet as lib with XML and Json marshallers like the OWC Context GeoJson library (Scala, Play Framework, XML)

_**Description:**_  Similar as we have made our OWC GeoJSON encoding more widely available by forking it out into a separate library, we imagine that making ISO metadata parsing modular as a library would be of great benefit for users who only want this particular functionality in their application.


1. ### The Backend Services can provide a vast range of possibilities to support more interactivity and user-friendlyness in the Webgui (Scala, Play Framework, JSON API, databases, Google Cloud Services)'

_**Description:**_  We have started a good integration and support with Google Cloud Platform. Our server-side backend provides a huge playing field to try out new stuff. Think of NOSQL database, Kubernetes interaction, Microservices, multiple databases ... you name it.


1. ### sharecropper.earth

_**Description:**_  sharecropper.earth is a geographic Web application for curating and communicating geographic information of cash crop cultivation considering environmental, social and economic impacts. The first prototype focuses on mapping large-scale palm oil plantations in south-east Asia to support the achievement of sustainable development goals. Extracted information from remote sensing images is combined with (crowd-sourced) land ownership data in a spatial database. Find more information on http://sharecropper.earth and https://zenodo.org/communities/sharecropper/.


1. ### Improve the build system with sbt+Scala+Play and webpack+TypeScript+Angular updates, you name it (wrangling the sbt, jar or npm hell 😄 )

_**Description:**_  Every project has to deal with a good build system. We believe we have a reasonably well working CI/CD pipeline in place, from Github, to Travis to Docker builds and Kubernetes deployments. But software updates take time. If love DevOps, get in touch.

1. ### Generally newer or multiple library versions, Play-Json 2.5 -> 2.6, Scala 2.11 + 2.12 or similar multi-/cross-platform builds

_**Description:**_ Most of our server-side technologies are built upon Scala 2.11, Play Framework 2.5.x and Akka Actors. But version-wise, we'd like to offer more flexibility for end-users to use the software in their environments.

