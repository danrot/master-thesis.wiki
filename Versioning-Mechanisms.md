# Jackrabbit
In Jackrabbit a versioned node seems to have a property called `jcr:versionHistory`, which contains an UUID showing to a version node. This node contains all the versions as so called frozen nodes containing the data at the time the node was frozen. There is also additional information stored such as predecessors and successors, as it can be seen in the following screenshot.

![image](https://cloud.githubusercontent.com/assets/405874/6175906/e67c9a78-b2fa-11e4-84ea-56f37d741139.png)

More about the versioning in the JCR specification: http://www.day.com/specs/jcr/2.0/15_Versioning.html