# Updated Design (First semester)
The design had been through multiple iterations throughout the first semester. The current class diagram can be found on [gliffy](https://www.gliffy.com/go/html5/9344405?toke=&app=1b5094b0-6042-11e2-bcfd-0800200c9a66&dev=false).

[![](http://ibin.co/2V3swx5i2EHB)](https://camo.githubusercontent.com/48ba6f6316cb3155b949f865ad4793e16e7f1806/687474703a2f2f6962696e2e636f2f325633737778356932454842)

# Initial Design

The search engine will take in a `Request` and return a `Response`. The api will always return a `Response`. The api should never fail to return a `Reponse`.

When a `Request` is received, a `Search Strategy` is picked. The `Strategy` may include running the `Request` through a `Tagger`. The `Tagger` interface may return `Coordinates`, which would then need to be processed through a `Geo Code Mapper` in order to get the name:`String` of the given `Coordinates`. Any text will then need to be mapped through a `Text Mapper` in order to get synonyms for the given text.

Once a `Request` has been transformed into a series of keywords:`array<String>` consisting of places, names, organizations and their synonyms, the series of keywords will be passed to a `Search` interface that will pull related documents from SOLR.

![gios-tagger-11](https://cloud.githubusercontent.com/assets/412382/10029288/e2860f88-6125-11e5-8b4b-efaeef6932f8.jpg)
