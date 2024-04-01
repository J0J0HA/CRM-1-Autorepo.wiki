This contains a list of problems with the automated generation that have yet to be fixed.

## Icons

If a mod provides a path to an icon, the path is not resolved and therefore the ``icon`` field in the generated ``repo.json`` is kind of useless.
One possible solution would be to download the icon and provide a link to the downloaded icon in the ``repo.json``, but this could make problems with the license of the icon.
Another solution would be to try to resolve the full url of the icon, but this could be unstable if for example the icon-file is moved in the mods build process.

## Dependencies

The dependencies ``modid``s are not resolved to the actual maven groups. This makes resolving dependencies through the ``repo.json`` impossible.
A possible solution would be to provide a mapping of the ``modid``s to the maven groups in the ``repo.json``, but this would either only work for mods that are already in the repo or would require a manual mapping of all mods.

## Slow

The generation of the repo is quite slow. This is because the script has to clone all the repositories and build the mods, and also download all of the already built jars and unzip them.
This could be fixed through caching the already built jars and only building the mods that have changed since the last build. This would probably be done through a folder in the user's home directory, which is also cached through GitHub Actions' caching mechanism.
