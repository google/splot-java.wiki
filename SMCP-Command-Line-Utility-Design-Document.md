The SMCP command line utility will facilitate the discovery,
configuration, monitoring, and control of SMCP-based devices from the
command line.

## Administrative Domain ##

The utility keeps track of various bits of state in something it calls
an *administrative domain*. State tracked by the administrative domain
includes:

*   Keychain Items (certificates, shared secrets, passwords, etc).
*   Known/Cached Things and their last known associated metadata.
*   Which keychain items to use with which things.
*   Groups and their last known memberships.
*   Recipe instances and their last known configurations.

With the exception of the keychain items, all details of the
administrative domain can be recovered by querying the devices
themselves. This can be accomplished with the `sync` command.
Ultimately the state on the devices is considered "truth" and will
override the state in the administrative domain when learned.

The keychain items and cached state for an administrative domain is
stored in a CBOR-encoded datafile. The secrets for the keychain items
may be encrypted and require a password before they can be used for
authentication.

A defined administrative domain is not required for all operations. In
cases where anonymous, unauthenticated operation is acceptable, a
default anonymous administrative domain will be used.

## Commands ##

*   `list` - List known/cached things, groups, recipe instances, and
    keychain items in this administrative domain.
*   `get` - Fetches a value from the given URL.
*   `observe` - Monitors a value at the given URL for changes.
*   `set` - Changes the value at the given URL to a new value.
*   `increment/decrement` - Increments (or decrements) the value at
    the given URL.
*   `toggle` - Toggles the value at the given URL.
*   `insert` - Inserts a value into the list/dictionary at the given
    URL.
*   `remove` - Removes a value from the list/dictionary at the given
    URL.
*   `perform` - Performs/executes a method on the given URL.
*   `replace` - Replaces a thing that had a specific UID with a new
    thing, updating recpie instances, pairings, etc.
*   `sync` - Fetches the configuration of all known things and updates
    the administrative state accordingly.
*   `discover` - Discover nearby things.
*   `group`
    *   `new` - Creates a new group of things.
    *   `add` - Adds a thing to a group.
    *   `remove` - Removes a thing from a group.
    *   `delete` - Deletes a group.
*   `keychain` - Manage the local keychain.
    *   `new` - Create a new keychain item.
    *   `list` - List keychain items.
*   `recipe` - Create and manage recipe instances.
    *   `new` - Create a new recipe instance.
    *   `update` - Update an existing recipe instance.
    *   `delete` - Delete an existing recipe instance.
    *   `info` - Get information about a recipe or an existing
        instance of that recipe.
