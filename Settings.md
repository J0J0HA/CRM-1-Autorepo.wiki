The settings are located in the ``settings.json`` file.
This file is a JSON file that contains all the settings for the CRM-1-Autorepo.

The following fields are available in the settings file:

- ``rootId``: The root-id of the repo to be generated. The root-id is the id of the repo that will contain all the mods. In the case of the CRM-1-Autorepo, the root-id is ``de.jojojux.crm-repo`` itself.
- ``mods``: This is a list of all the git repositories that are containing mods. The format of the entries is explained under [Mod Settings](#mod-settings).
- ``address``: The webaddress of the repo to be generated. This will be used to determine the download links of self-built jars. In the case of the CRM-1-Autorepo, the address is ``https://crm-repo.jojojux.de``.
- ``repos``: This is a list of the known CRM-1-repos. This will be used to generate the ``repo_mapping.json`` file, which keeps track of which mods are listed in which repositories.
- ``notes``: This is a list of notes that will be displayed at the top of  the generated ``repo.json``. Each key-value pair will be displayed as a note in the format of ``_note_key``: ``value``.

## Mod settings

THis explains the format used to define the settings for a single mod. The following fields are available: (The fields marked wirh a * are required)

- ``provider``*: The git provider of the repository. This can be either ``github``, ``forgejo`` or ``codeberg``.
- ``repo``*: The name of the repository. Format: ``owner/repo``.
- ``instance``: The forgejo instance to use. This is only used if the provider is ``forgejo`` or ``codeberg`` and falls back to ``https://codeberg.org`` if not set.
- ``folder``: The folder in the repository where the mod is located. This is only required if the mod is not in the root of the repository.
- ``devBuilds``: If set to ``true``, the script will try to build the mod from the source code and provide it with the version ``dev``.
