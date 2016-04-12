This project does not use file based configuration management. Drupal 8 was
originaly meant to store configuration data in YAML files. Over time, the Drupal
team moved toward storing the configuration in the database for performance and
usability reasons, but kept the YAML concept for importing and exporting config.
Drupal now supports a pluggable system for replacing configuration storage and
ships with a file based implementation. So it is possible to configure file
based configuration management.

I was attracted to this option because I thought it might allow a very simple
and direct git workflow:

```
/var/www/mysite.com/
  config/
    active/         <- Live configuration
    staging/        <- Staged configuration
  docroot/          <- Drupal root
    composer.json
    ...             <- Minimal Drupal install
```

Using this structure, I had hoped to be able to bring up new development
envornments without cloning databases. In development, a developer could make
his changes and the changes would be reflected in the config/active folder. I
was hoping that he or she could just commit them to git and deploy them into the
live site's active folder.

### Why doesn't it work?

It kind of does...

But it makes bringing up a development environment difficult. Bringing up an
empty Drupal installation from configuration is not something that Drupal
supports. But thanks to the [Configuration
Installer](https://www.drupal.org/project/config_installer) profile, it is
possible. A configuration tarball or configuration directory is specified
durring installation and the new site is built based on the config found there.
When specifying a directory, that directory is designated the "sync" directory
and the configuration is copied to the active context. In our case, the active
context is the "active" directory:

```
/var/www/mysite.com/
  config/
    active/         <- Live configuration but also necessarily the "sync"
                       configuration
  docroot/          <- Drupal root
    conposer.json
    ...             <- Minimal Drupal install
```

When trying to import the configuration from the "active" directory, the
installer tries to copy it to the "active" directory, where it obviously already
exists, and an error is thrown.

So, to make it work we have to do some directory swapping/obfuscation. I think
we could still make it work, but it's becoming much less attractive.