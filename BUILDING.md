# Building and Testing Flickr4Java

## Building

Flickr4Java uses [Maven](https://maven.apache.org).
Run Maven from the directory that contains the `pom.xml` file.

The following commands are available:

* Clean up:                        `mvn clean`
* Compile:                         `mvn compile`
* Compile & test:                  `mvn test`
* Build jar, sources & docs jars:  `mvn verify`
* Create docs:                     `mvn javadoc:javadoc`
* Show dependencies (libs etc):    `mvn dependency:tree`

## Testing

By default the tests run against captured responses (see the Testing section of `README.md`).

To run the integration tests against the real Flickr API:

1. Copy `src/test/resources/setup.properties.example` to `src/test/resources/setup.properties`
2. Run `mvn test-compile exec:java -Dexec.mainClass=com.flickr4java.flickr.test.util.Setup -Dexec.classpathScope=test`
   — this will prompt for authorisation and update the `setup.properties` file with the test user's details
3. Run `mvn -DsetupPropertiesPath=src/test/resources/setup.properties test` — can be run as
   `mvn -DsetupPropertiesPath=src/test/resources/setup.properties -Dtest=NameOfTest test` to
   run only one test (because the full suite can take quite a while)

Most of the tests are integration tests and require hitting the actual Flickr
API service with DELETE permissions. The safest and easiest way to do this is to
set up a test user account with the following:

1.  At least one photo with a location set, in at least one album, with exactly 3 tags.
    Add this photo's ID as `photoid` and `geo.write.photoid` in `setup.properties`.
2.  At least one collection with title and description, containing at least one album
    (the ID of the collection should be retrieved manually via the
    [API explorer](https://www.flickr.com/services/api/explore/flickr.collections.getTree)
    and be added as `collectionid` in `setup.properties`).
3.  At least one comment on another user's photo.
4.  Following at least one other user.
5.  At least one favorite.
6.  Allows 'anyone' "to see your stuff on a map".
7.  A member of at least one group, whose ID is saved as `testgroupid`.
8.  A gallery, containing at least one photo.
9.  An "[own Flickr address](https://www.flickr.com/profile_url.gne)" set to `username` (see below).
10. *[List is incomplete]*

The last few keys in the `setup.properties` need to be as follows:

* Set the following keys in `setup.properties` to match your test user:
  `nsid`, `username`, `displayname`, and `email`.
* Point `imagefile` to a test image that will be uploaded (and then deleted).
