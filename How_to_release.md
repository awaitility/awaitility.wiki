1. Update the change log indicating the date of the release
2. Switch to Java 8
3. Run `mvn release:prepare -Prelease`
4. Run `mvn release:perform -Prelease`
5. Log in to <a href="https://oss.sonatype.org">Sonatype</a>. 
6. Remove the awaitility-java8-test project so that it's not synced to central
7. Follow the <a href="https://docs.sonatype.org/display/Repository/Sonatype+OSS+Maven+Repository+Usage+Guide Sonatype">release directions</a> in bullet 8.  
8. Upload the artifacts to <a href="http://bintray.com">bintray</a>.
9. Update the javadoc links on each wiki page to point to `http://www.javadoc.io/doc/org.awaitility/awaitility/<version>`
9. Update the front page, getting started page and the website.
10. Send a message to the mailing-list and twitter announcing the new release.

The release is automatically synced to Maven central (the sync process runs hourly).