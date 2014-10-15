# Versioning
The examples are using the root node

## Add versionable mixin
```php
$node = $session->getRootNode();
$node->addMixin('mix:versionable');
```

## Create checkpoint
```php
$versionManager = $session->getWorkspace()->getVersionManager();

// checkout a version to edit
$versionManager->checkout($node->getPath());

// do some manipulations
$node->setProperty('v', 1);
$session->save();

// checkin and freeze the new version
$versionManager->checkin($node->getPath());
```

If the last step (the checkin) is omitted, the latest version of the node won't contain these changes.
Additional it is possible to use the `VersionManger`'s method `checkpoint`, which just creates a new version, without a previous checkout.

## Read versioned node
```php
echo $node->getProperty('v')->getValue(); // return latest, maybe also unversioned changes
echo $vm->getBaseVersion($node->getPath())->getFrozenNode()->getPropertyValue('v'); // latest versioned changes
```