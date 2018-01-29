1. ### OGC OWS Context Atom Encoding for GeoRSS enhancement

  * _**Description:**_ [OWS Context](http://www.opengeospatial.org/standards/owc), or short OWC is a great geospatially enabled collections format, a real open standard. There are two main encodings, Atom/RSS (XML) and GeoJSON. We have an implementation that supports [GeoJSON](https://github.com/ZGIS/smart-owc-geojson), but it is backend by the conceptual OWC classes. These should easily map to ATOM/XML. We think using OWC Atom feeds would be a great way to allow users to follow updates on public user collections. Your task would be to implement a solution.

  * _**Difficulty & Skills:**_ Easy to Intermediate / Scala, Play Framework, Standards, ATOM/XML

  * _**Possible Mentors:**_ Alex Kmoch, Steffen Reichel

2. ### Review OGC OWS Context GeoJSON Encoding Standard 14-055r2 ambiguities and GeoJSON conformity

  * _**Description:**_ We think we have done a reasonable job of implementing GeoJSON and OWC. But the underlying spatial library [Spatial4J](https://github.com/locationtech/spatial4j) makes some assumptions that we haven't fully explored yet, in particular things like coordinate order in polygons or data-line wrapping behaviour. If you think you can help us here, that'd be great. We need a better defined behaviour of treating coordinates and moving them back and forth from Spatial4J Bounding Box rectangles and GeoJSON polygons (here the coordinate order becomes important a the point of dateline wrap)

  * _**Difficulty & Skills:**_ Intermediate / Scala, Play Framework, Standards, GeoJSON

  * _**Possible Mentors:**_ Alex Kmoch

3. ### Develop a great mapviewer based on collections, try different libraries

  * _**Description:**_ The main aim of our platform services is making work with geospatial data easier. For this, obviously we should have a great seamless mapviewer experience. Our current mapviewer is based on [OpenLayers 3](https://openlayers.org/). We want a flashy new mapviewer that can show different datasets and layers by consuming [OWS Context](http://www.opengeospatial.org/standards/owc) documents. It could be based on OpenLayers (latest version) or [Leaflet](http://leafletjs.com/) if you can convince us that this works better. A perfect solution would provide a complete [Angular](https://angular.io/) component.

  * _**Difficulty & Skills:**_ Intermediate to Advanced / JavaScript, TypeScript, OpenLayers, Leaflet, Angular

  * _**Possible Mentors:**_ Steffen Reichel, Alex Kmoch

4. ### Increase fields and accuracy for ISO Md_Metadata elements parsing and transform to OWC Context elements

  * _**Description:**_ In our [Metadata Indexer](https://github.com/ZGIS/smart-csw-ingester) we use [Akka Actors](https://akka.io/) in order to distribute large XML parsing and index geographic metadata into a [Lucene](https://lucene.apache.org/) index. [MD_Metadata](https://www.iso.org/standard/53798.html) records can be nested and often complex. We are currently mostly only filtering a default subset. To cover more use-cases and have a more flexible and powerful way to index and search for those documents, it would be great to have a configurable indexer. You'd feed it with catalog urls and a mapping von how to index each and it provides a unified index over all configured catalogues.

  * _**Difficulty & Skills:**_ Intermediate to Advanced / Scala, Play Framework, Standards, XML parsing, ISO 19139 XML Metadata, Akka Actors

  * _**Possible Mentors:**_ Alex Kmoch, Steffen Reichel

5. ### Fork out MdMetadataSet as lib with XML and Json marshallers like the OWC Context GeoJson library

  * _**Description:**_  Similar as we have made our OWC GeoJSON encoding more widely available by forking it out into a separate library, we imagine that making ISO metadata parsing modular as a library would be of great benefit for users who only want this particular functionality in their application.

  * _**Difficulty & Skills:**_ Easy to Intermediate / Scala, Play Framework, XML

  * _**Possible Mentors:**_ Alex Kmoch

6. ### sharecropper.earth, add mapping module for new datasets

  * _**Description:**_  sharecropper.earth is a geographic Web application for curating and communicating geographic information of cash crop cultivation considering environmental, social and economic impacts. The application focuses on mapping large-scale palm oil plantations in south-east Asia to support the achievement of sustainable development goals. Extracted information from remote sensing images is combined with (crowd-sourced) land ownership data in a spatial database. Find more information on http://sharecropper.earth and https://zenodo.org/communities/sharecropper/.

  * _**Difficulty & Skills:**_ Easy to Intermediate / JavaScript, Python, SQL

  * _**Possible Mentors:**_ Martin Sudmanns

7. ### Improve the build system with sbt+Scala+Play and webpack+TypeScript+Angular updates, you name it (wrangling the sbt, jar or npm hell 😄 )

  * _**Description:**_  Every project has to deal with a good build system. We believe we have a reasonably well working CI/CD pipeline in place. [SBT](https://www.scala-sbt.org/)-based for the backend services and [webpack](https://webpack.js.org/)-based for the frontend. [Travis](https://travis-ci.org/) controls a build-test-deploy pipeline from Github, to [Docker](https://www.docker.com/) builds and [Kubernetes](https://kubernetes.io/) deployments into the Google cloud. But software updates still take time and need some manual steps that we'd like to automate further. So if you love DevOps, get in touch. We want to overhaul the system and need someone to implement and test new configurations and newer versions of build dependencies.

  * _**Difficulty & Skills:**_ Intermediate / sbt+Scala+Play OR webpack+TypeScript+Angular, Kubernetes, Travis CI, DevOps

  * _**Possible Mentors:**_ Alex Kmoch

8. ### Generally newer or multiple library versions, Play-Json 2.5 -> 2.6, Scala 2.11 + 2.12 or similar multi-/cross-platform builds

  * _**Description:**_ Most of our server-side and library technologies are currently built upon Scala 2.11, Play Framework 2.5.x and Akka Actors. But version-wise, we'd like to offer more flexibility for end-users to use the software in their environments. We want to provide the libraries in cross-version (scala 2.11 and scala 2.12 and play-json 2.5 and play-json 2.6) builds.

  * _**Difficulty & Skills:**_ Easy to Intermediate / Play-Json 2.5 -> 2.6, Scala 2.11 + 2.12, SBT 0.13.7 -> SBT 1.0.3

  * _**Possible Mentors:**_ Alex Kmoch

9. ### The Backend Services can provide a vast range of possibilities to support more interactivity and user-friendlyness in the Webgui

  * _**Description:**_  We have started a good integration and support with Google Cloud Platform. Our server-side backend provides a huge playing field to try out new stuff. Think of NOSQL database, Kubernetes interaction, Microservices, multiple databases ... you name it. This is place-holder project idea if you have something interesting to contribute that we haven't thought of yet.

  * _**Difficulty & Skills:**_ Easy to Advanced / Scala, Play Framework, JSON API, databases, Google Cloud Services

  * _**Possible Mentors:**_ Alex Kmoch, Steffen Reichel, Martin Sudmanns