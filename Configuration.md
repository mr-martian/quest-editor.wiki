Configuration has been one of the topics we have talked about the most when discussing Quest, as well as when discussing other editors. This page serves to collect and organize those discussions into something approaching a design.

***

# The Basics

It has been agreed that one of the primary responsibilities of Quest's Core component will be to maintain and mediate access to a hierarchical key-value store for all persistent configuration and non-buffer state. Core will be responsible for loading and saving the database to disk, as well as for firing 'on-change' events to plugins when their configurations are modified. All configurations will be available in an organized GUI, or editable on disk while the editor is not running. (Nobody has discussed whether the editor should monitor config files for changes while it runs. In any case, it shouldn't be necessary to ever change them while the editor is running, because the database will be easily accessed by the user through the GUI and by plugins.)

In the interests of making Quest fast and light, the paradigm of configuration scripts found in editors such as Emacs has been explicitly rejected, instead, configuration data will be simple and static. There will be no arbitrary code execution during the configuration loading step. Only once all configurations have been read will the plugins be initialized. Plugins are encouraged to pre-compute all their settings as static values, rather than dynamically generate them during initialization. Complex initialization is slow and memory-intensive, and very difficult to optimize. This is possibly the single-most-cited complaint about Emacs.

## The Database

The database will be a hierarchical key-value store for simplicity. All settings will be prefixed by the plugin that they belong to, but the substructure is free. The values will at least be allowed to be strings, lists, and maps/objects, but numbers will probably also have first-class support, as well as custom data types such as color values, sizes in bytes, or enumerated values. Individual keys will be able to be marked as volatile, and will not be saved to disk when their values change.

An example key to control how large a file must be before it is considered "large" for the purposes of large file support might look like:
```
core.lfs.threshold = 16MB
```

It is intended that most keys will be nonvolatile, which prevents work from being lost due to crashes. It is also intended that the database and the contents of buffers will be the only two ways in which plugins can directly share state with each other and with Core.

## The Filesystem

Bee has suggested using TOML as the configuration file format. It is a configuration file format somewhat like INI specifically designed for storing human-readable structured data in as simple a way as possible.

Note: This design is not finalized and may change. The only alternative that has been discussed is using the filenames to convey their priority, commonly used for daemons on Unix systems. This was considered inelegant and potentially unfriendly to the user. However, some concerns have also been raised about the design presented below.

Given a user configuration directory `$CFG`, there will be one file named `$CFG/config.conf` which holds the root of the configuration database. The root file has the lowest priority. Other files will have names corresponding to keys in the database, such as `$CFG/core.lfs.conf`, all keys inside of which would be implicitly prefixed by `core.lfs.`, so that, for instance, it might contain a line saying only
```
threshold = 16MB
```
with exactly the same meaning as the fully-qualified example above.

The most specifically named file is used for any given key. If another declaration is found that is being overridden in this way, a warning shall be presented to the user. When any config is changed at runtime and saved, Core will find the most specific file to add the declaration to and erase any other declarations of the same name rather than shadowing them.

Note that if TOML is selected, every file has a map object at its top level; thus it will not be possible to have specific files corresponding solely to list or scalar keys. In Bee's opinion, this is probably not an issue, as dedicating a whole file (which generally takes a minimum of 4kB of disk space, possibly more depending on the filesystem) to a single scalar value is something that should not be encouraged anyway. Lists pose slightly more of a realistic issue, but generally most lists will be inside of a mapping which will contain other closely associated data.

### Caching

If loading multiple discrete text files proves to be too slow, we may use a binary cache. This cache will contain timestamps for all of its keys which will allow the loader to very quickly and efficiently determine if any configuration file has been updated without needing to read it. d_us_vb and Bee expect that on SSDs, or even on fast hard drives, the loading and parsing time is unlikely to exceed a few dozen milliseconds, so this feature may never be necessary.