# Meeting 5/16/17:
Return to: [[Committers-Weekly-Meeting]]

## MEETING NOTES:
* EMS2/MMS3 open action items
  * Moved the wiki
     * Do we want to integrate it with the home site?
  * Moved the meeting 1pm Pacific
* Community Issues
  * Boeing is now officially on C5!
  * MATHJax Greg installed it locally CDN is blocked by Boeing
    * Downloaded latest and run it locally from the webapps/alfresco directory and fixed the url
    * Might be able to deploy from Artifactory
    * http://docs.mathjax.org/en/latest/installation.html
  * Do a View Editor code walkthrough next meeting
  * For VE 3.0: Are the URL's different?
    * running the embedded tomcat how do you connect the grunt to the running alfresco
    * `grunt server:your_server`
    * Then add in the JSON file for mapping the server info (learn more in the EMS-Vieweditor Github README.md)
      * if running locally use "localhost" as the key so it wont use https (no port,8080 is automatically added in)
* Status
  * MMS
    * RC3 released
       * project mount support (cross-project get, bulk-get)
    * RC4
       * Redoing how views get added and reordered
       * Current method may cause corruption on MDK sync
  * VE
    * RC3 released
      * Now with working search
      * Tab was re-added to the right pane
      * various bug fixes for adding presentation elements
    * RC4 coming
      * new directive ported from Crushinator that gives a was/is for element attributes
  * MDK
    * Waiting on Migration from C5 to D0 for JPL to internally release
    * No Ivan present RC71? pending

* Programmatic

