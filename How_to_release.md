  # Update the change log indicating the date of the release
  # Switch to Java 8
  # Run `mvn release:prepare -Prelease`
  # Run `mvn release:perform -Prelease`
  # Log in to [https://oss.sonatype.org Sonatype]. 
  # Remove the awaitility-java8-test project so that it's not synced to central
  # Follow the [https://docs.sonatype.org/display/Repository/Sonatype+OSS+Maven+Repository+Usage+Guide Sonatype release directions] in bullet 8.  
  # Upload the artifacts to [http://bintray.com bintray].
  # Upload the javadoc to googlecode:
   # Unzip the `awaitility-X-javadoc.jar` into `tags/X/apidocs`
   # Run `find . -name '*.html' | xargs svn propset svn:mime-type text/html`
   # Run `find . -name '*.css' | xargs svn propset svn:mime-type text/css`
   # svn ci -m "Uploading javadocs for version X"
  # Update the front page and the getting started page.
  # Send a message to the mailing-list and twitter announcing the new release.

The release is automatically synced to Maven central (the sync process runs hourly).