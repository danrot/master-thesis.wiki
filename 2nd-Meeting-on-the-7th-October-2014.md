* Checkpoint and versioning are different
  * Versioning also contains a release process
* PHPCR Interface has to be eventually adapted
* Is PHPCR already used by others?
  * Do some of the changes affect them?
  * Find other user
* Master thesis
  * Current situation
    * Current architecture
      * Symfony
      * Symfony CMF
      * PHPCR
      * Jackalope
        * Jackrabbit
        * Doctrine DBAL
  * Outlook
    * Additional work on Symfony CMF
    * Adjust PHPCR ODM to Sulu Structures
    * Model driven approach for JCR/PHPCR
* Always coordinate with maintainers
* Collect Sources and References
  * Also save information from websites (could disappear)
* Check DB2 extensions for temporary data
* Check versioning in other CMS
  * What can/can't they do?
* How to handle caching?
  * E.g. for publishing in the future
* Collect more use cases
  * surfing old versions of websites
  * process management
    * differentiation between minor and major changes
      * minor changes are only textual
      * no new version
      * minor changes could be abused
        * less restrictions on release process
        * hide changes from boss
* Goals to next meeting
  * Collect more use cases
  * Compare to other CMS
  * How interacts content lifecycle from Symfony CMF with versioning from PHPCR?
  * Have a closer look at the versioning interace of PHPCR