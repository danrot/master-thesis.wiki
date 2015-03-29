```
[21:26:04]  <danrot>	I am currently working on the versioning implementation of jackalope-doctrine-dbal, and asking myself where the best place would be to add the required properties for the mix:versionable mixin
[21:26:15]  <danrot>	Any ideas? /cc dantleech lsmith
[21:30:57]  <@lsmith>	i think to answer that you need to explain a bit more about your general storage concept for versioning
[21:31:40]  <@lsmith>	are you just using a special workspace?
[21:31:54]  <GitHub85>	[BlockBundle] dbu pushed 2 new commits to master: https://github.com/symfony-cmf/BlockBundle/compare/99ecd8b4418e...6a18e401b49f
[21:31:54]  <GitHub85>	BlockBundle/master b88835b Emmanuel Vella: Relax sonata/block-bundle dependency
[21:31:54]  <GitHub85>	BlockBundle/master 6a18e40 David Buchmann: Merge pull request #227 from EmmanuelVella/patch-3...
[21:32:09]  <danrot>	as far as I have seen the specification says that the version information has to be stored in the jcr:system node
[21:32:10]  <@lsmith>	also i assume you are implementing just simple versioning, right?
[21:32:39]  <danrot>	so it should be on the same workspace, if I understood that correctly
[21:33:03]  <danrot>	depends on how I progress...
[21:33:12]  <@lsmith>	note: i have done very little work on the versioning support in jackalope. i think dbu did most of that
[21:34:01]  <danrot>	ok, good to know :)
[21:34:34]  <@lsmith>	does this data need to be easily queryable, ie. do you need an rdbms index for this data to be readable sufficiently fast?
[21:34:35]  <danrot>	but I think I'll have this problem anyway, since in both, simple and full versioning, there is at least a jcr:isCheckedOut node
[21:34:54]  <@lsmith>	if yes then we need proper table columns
[21:35:21]  <danrot>	but I guess then the entire properties have to be moved to these type of columns, right?
[21:35:28]  <danrot>	Isn't that abstracted anyway?
[21:35:35]  <@lsmith>	and in this case i think a new table that models a 1:1 relation might be favorable over modifying existing tables
[21:36:07]  <danrot>	but I think we are going into a different direction than I have thought
[21:36:21]  <danrot>	I'd like to know where the best location in terms of code is
[21:36:44]  <danrot>	sounds to me like I have to add some properties together with the mixin
[21:36:59]  <@lsmith>	i must admit i am a bit tired. i think it would be best for you to document your current ideas/options and then post it to the list
[21:37:06]  <danrot>	and couldn't find an example of that yet
[21:37:16]  <@lsmith>	we can then work together to explore this
[21:37:48]  <@lsmith>	afaik right now everything just ends up in the xml
[21:38:00]  <@dbu>	hi danrot
[21:38:01]  <danrot>	ok, then I'll try to dig a bit deeper, and maybe I'll find something out on my own
[21:38:10]  <danrot>	dbu hi :)
[21:38:10]  <@lsmith>	ie. we do not dynamically add any rdbms columns
[21:38:55]  <danrot>	that's not my issue now... maybe dbu is willing to talk about this a bit more, otherwise we really can postpone it to tomorrow
[21:39:16]  <@dbu>	afaik jackrabbit just uses a special path within each workspace that is protected from writing into it as if it was normal nodes, and using references to build chains of versions
[21:39:32]  <danrot>	yeah, I have understood that
[21:39:44]  <@dbu>	(i did not see all of the above discussion)
[21:39:54]  <danrot>	my question is where the best place in the code is to add these properties
[21:40:19]  <@dbu>	i would go either with the same approach - then you only need to find a way to prevent direct updates
[21:40:25]  <@dbu>	or with a separate table
[21:40:32]  <@dbu>	hm, which properties?
[21:40:36]  <danrot>	because to me it looks like with the addition of the mix:versionable mixin jackrabbit automatically adds some properties (e.g. jcr:isCheckedOut)
[21:41:23]  <@dbu>	ah right. i think you want to use a brand new feature then that is not fully used yet - the NodeProcessor
[21:41:35]  <@dbu>	https://github.com/jackalope/jackalope-doctrine-dbal/pull/223 is missing to actually have it active
[21:41:43]  <danrot>	I think now we are on the same page :)
[21:42:04]  <@dbu>	its around here: https://github.com/jackalope/jackalope/blob/fix-nodeprocessor/src/Jackalope/NodeType/NodeProcessor.php
[21:42:47]  <danrot>	auto generate property values sounds like what I need :)
[21:43:11]  <@dbu>	only i fear you will need to extend NodeProcessor so you can plug in handlers
[21:43:19]  <danrot>	but then I can probably talk to dantleech tomorrow in person
[21:43:41]  <danrot>	hm, ok... I'll have a look at this class for now
[21:44:12]  <danrot>	Was missing something like this, couldn't encounter a good location for this while stepping through the code
[21:45:01]  <@dbu>	we need to distinguish between just auto-created properties and things updated by the VersionManager. jcr:isCheckedOut should be defined as autocreated but maybe not handled in the processor (and for jackalope-jackrabbit we do not want it to be). but it has to be updated by the VersionManager
[21:45:22]  <@dbu>	yeah, i think that class and things around it are a good point to start reading.
[21:45:39]  <@dbu>	jackalope-doctrine-dbal is not yet using it though, that is the pull request i linked
[21:51:13]  <danrot>	The question to me is where the version manager can hook in
[21:51:28]  <danrot>	How is that handled in jackrabbit? I guess jackrabbit is doing all of this work, right?
```