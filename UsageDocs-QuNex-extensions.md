# QuNex extensions

QuNex can be extended with commands that are not part of the suite. An extension is a
folder of code — written by your lab, by a collaborator, or by you — that QuNex picks up
and offers as ordinary commands. Once an extension is in place, its commands are run
exactly like any other QuNex command:

```bash
qunex example_hello --example_name=QuNex
```

They take parameters the same way, they are listed by `qunex --a`, they explain
themselves through `qunex <command> --help`, they write the same logs, and they can be
sent to a scheduler in the same way. Nothing about using an extension command is special,
which is the point.

This page is about **using** extensions: where they go, how to confirm QuNex found one,
how to install the Python packages some extensions need, and what it means when an
extension replaces a command QuNex provides. Writing an
extension is a developer topic, covered by the QuNex SDK documentation — look there for
*Writing a QuNex extension* and *The QuNex extensions whitepaper*.

## Where an extension goes

An extension is a single folder whose name starts with `qx_` — for example
`qx_example`. QuNex looks for such folders in three places:

| Location | Use it when |
|---|---|
| `$QUNEXPATH/qx_extensions` | the extension should travel with the QuNex installation |
| `$TOOLS/qx_extensions` | the extension is shared by everyone using this installation |
| any folder listed in `QUNEXEXTENSIONSFOLDERS` | the extension lives somewhere of your own choosing |

The first two are searched automatically. The third is an environment variable holding a
colon-separated list of folders, in the same style as `PATH`, and it is the one to use
for an extension you keep in your home directory or on a shared filesystem.

The important detail is that these are folders that **contain** extensions, not
extensions themselves. If your extension is at
`/home/user/qunex_extensions/qx_example`, the variable names the folder above it:

```bash
# names the folder holding qx_example, not qx_example itself
export QUNEXEXTENSIONSFOLDERS="/home/user/qunex_extensions"

# QuNex reads it every time it runs -- nothing else has to be set up
qunex example_hello --example_name=QuNex
```

QuNex reads the variable on every call, so it is enough for it to be exported in the
shell you run `qunex` from. If you name a folder that is not there, QuNex says so and
carries on with the rest:

```
WARNING: extensions folder '/data/shared/qx_extensions' does not exist or is not a folder, skipping it.
```

Where more than one location holds an extension of the same name, the one found later
wins — so a copy in a folder of your own takes precedence over one installed for
everybody. That is a convenient way to try a modified version of a shared extension
without disturbing the shared copy. The copy that wins is used whole and the other one
not at all, and sourcing the QuNex environment says which is which:

```
WARNING: extension qx_example is in more than one extensions folder: using '/home/user/qunex_extensions/qx_example', ignoring '/opt/software/qx_extensions/qx_example'.
```

This means your copy needs a command listing of its own
(see [Confirming that QuNex found it](#confirming-that-qunex-found-it)): until it is
built, the extension's commands are not available, and QuNex tells you so.

## Confirming that QuNex found it

Sourcing the QuNex environment reports every extension it picks up, with a line for each
part of it, and that listing is a convenient confirmation that the search location is
set the way you think it is:

```
QuNex extensions identified
---> Registering extension qx_example
    ... setting QXEXAMPLEPATH to '/home/user/qunex_extensions/qx_example'
    ... setting QXEXAMPLEBIN to '/home/user/qunex_extensions/qx_example/bin'
    ... added /home/user/qunex_extensions/qx_example/bin to PATH
    ... added /home/user/qunex_extensions/qx_example/python to QXEXTENSIONSPY
    ... added /home/user/qunex_extensions/qx_example/matlab to MATLABPATH
```

Note, though, that QuNex does not depend on this. An extension installed after you last
sourced the environment still works — the listing simply will not mention it.

Being found is the first half. The second is that QuNex knows which commands the
extension offers, which it reads from a listing inside the extension folder called
`qx_commands.yaml`. Most extensions arrive with one already built. If yours does not, or
if the extension has been updated, one command builds it:

```bash
# build the command listing of the extension called qx_example
qunex build_qx_extensions --extensions=example
```

You have to say which extensions to build. If you are not sure what is installed, ask
with `--extensions=check`: it builds nothing and tells you what it can see.

```bash
qunex build_qx_extensions --extensions=check
```

```
--> Extensions QuNex can see (2):
    qx_example  /home/user/qunex_extensions/qx_example  [registry built]
    qx_mytools  /home/user/qunex_extensions/qx_mytools  [no registry yet]

--> Name the ones to build:
        qunex build_qx_extensions --extensions=<name>[,<name>...]
    or build every one of them:
        qunex build_qx_extensions --extensions=all
```

The name may be written with or without the `qx_` prefix, several names may be given
separated by commas, and `--extensions=all` builds every extension QuNex can find. When
the build finishes, it names what it wrote:

```
--> Built 1 extension registry:
    - extension:example: /home/user/qunex_extensions/qx_example/qx_commands.yaml
```

This never touches the installation's own command listing, only the extension's. That
matters more than it sounds: on a shared installation, and inside a container, the
installation is usually read-only, and an extension is something you can register
without needing to write to it at all.

The final confirmation is to ask QuNex for the commands you are expecting. They are
listed alongside every other QuNex command:

```bash
qunex --a | grep example
```

```
- example_banner: Greets whoever is named in large letters, using packages the extension installs for itself.
- example_bash_greet: Greets whoever is named, from a bash script.
- example_greet_sessions: Greets every session in the batch file, once per session.
- example_hello: Greets whoever is named -- the smallest useful command an extension can ship.
- example_matlab_greet: Greets whoever is named, from MATLAB.
```

And each one explains itself in the usual way:

```bash
qunex example_hello --help
```

## Installing the Python packages an extension needs

Some extensions need Python packages that QuNex does not come with. Such an extension
lists them in a file called `pyproject.toml` in its folder, and one QuNex command
installs them:

```bash
# install the Python packages qx_example needs; --extensions=all covers every extension
qunex install_qx_extension_dependencies --extensions=example
```

The packages go into a folder inside the extension, and QuNex uses them only when it
runs one of that extension's commands. Nothing is installed into QuNex itself, and none
of QuNex's own commands is affected. The command reports what it installed, where, and
for which Python:

```
--> qx_example: /home/user/qunex_extensions/qx_example
    Installed into /home/user/qunex_extensions/qx_example/lib/python3.12-bc0b37a1, for /opt/miniconda/envs/qunex/bin/python:
      pyfiglet==1.0.4
      termcolor==3.3.0
    These replace QuNex's own version, for the commands of qx_example only:
      termcolor 3.1.0 -> 3.3.0
```

Reading it from the top: the extension and where it was found; the folder the packages
went into and the Python they were installed for; the packages themselves. The last two
lines appear only when the extension needs a different version of a package QuNex also
has — here `termcolor`. The extension's commands use its version, and everything else
keeps QuNex's. QuNex installs a replacement only if it breaks none of QuNex's own
packages; otherwise the install stops and says which package is in the way.

If an extension has no `pyproject.toml`, or QuNex already has everything it lists, the
command says so and installs nothing:

```
--> qx_example: /home/user/qunex_extensions/qx_example
    No dependencies declared in pyproject.toml, nothing to install.
```

A few things are worth knowing:

* **It needs internet access**, to download the packages from the Python package index.
  If your site reaches the index through a proxy or a mirror, configure pip for it as
  usual; the install uses pip's settings.
* **Run it again after updating QuNex or the extension.** It replaces the folder each
  time. If anything fails, the previous folder is kept.
* **Each QuNex installation needs its own install.** The host and a container keep
  separate folders in the same extension, side by side — see
  [Using an extension with a container](#using-an-extension-with-a-container).

If you run one of the extension's commands before installing its packages, the command
stops and tells you exactly what to do:

```
---> ERROR in completing example_banner at load_python_callable:
     Extension 'example' needs the python package providing 'pyfiglet', which is not installed
     Install the extension's dependencies with: qunex install_qx_extension_dependencies --extensions=example
     They go into /home/user/qunex_extensions/qx_example/lib/python3.12-bc0b37a1, for this interpreter (/opt/miniconda/envs/qunex/bin/python).
```

And if QuNex has been updated since the packages were installed, the command still runs,
but warns first:

```
WARNING: the python packages of extension 'example' were installed for a different set of QuNex's packages than this one. If its commands fail, reinstall them with: qunex install_qx_extension_dependencies --extensions=example
```

### Checking the installed extensions

When an extension's command fails in a way that does not explain itself, or after you
have installed or updated one, ask QuNex to look over all of them:

```bash
# look over every extension QuNex can see; changes nothing
qunex check_qx_extensions --extensions=all
```

```
--> QuNex's python packages
    tensorflow 2.19.0 has requirement numpy<2.2.0,>=1.26.0, but you have numpy 2.4.6.
    ...

--> qx_example: /home/user/qunex_extensions/qx_example
    pyfiglet is not installed; run: qunex install_qx_extension_dependencies --extensions=example
    termcolor 3.1.0 does not meet '>=3.2'; run: qunex install_qx_extension_dependencies --extensions=example

--> Across extensions
    nothing to report
```

The first block is about QuNex's own Python packages and is independent of any
extension. Then there is a block for each extension, and every problem in it ends with
the command that fixes it. Here, `qx_example`'s packages have not been installed yet.
The last block reports clashes between extensions, such as two extensions declaring the
same parameter. A block that says `nothing to report` is in order.

## Running an extension's commands

There is nothing to learn here: an extension command behaves like any other QuNex
command.

```bash
qunex example_hello --example_name=QuNex --example_times=2
```

```
---> Command example_hello is provided by extension example

---> Parameters for example_hello

     parameter       source         value
     ------------------------------------
     example_name    command line   QuNex
     example_times   command line   2
     ------------------------------------

---> Logs: /home/user/qunex_logs/2026-08-21_16.25.07.512345_example_hello

started running example_hello at 2026-08-21 16:25:07, track progress in
/home/user/qunex_logs/2026-08-21_16.25.07.512345_example_hello/comlogs/tmp_example_hello_....log
-----------------------------------------
Hello, QuNex!
Hello, QuNex!
-----------------------------------------

---> Successful completion of task at 2026-08-21 16:25:07
```

The one line that is not quite like every other command is the first: whenever the
command being run comes from an extension, QuNex says which extension it came from,
before it lists the parameters. Commands that are part of the suite print no such line.

Commands that process sessions take `--batchfile`, `--sessions` and the rest of the
usual machinery, run over the sessions you select, and produce the same per-session
reports and final summary as the suite's own processing commands. Parameters can be set
in the batch file header exactly as they are for any command — see
[On specification of processing parameters](UsageDocs-ProcessingParameters).

## When an extension replaces a QuNex command

An extension may ship a command with the **same name** as one QuNex provides. When it
does, the extension's version is the one that runs, for every command you issue in that
environment.

This is intended behaviour and is often the reason an extension exists: it lets a lab
adjust how a step works for its own studies without modifying the QuNex installation.
Nothing is changed on disk. The QuNex command is still there, and it is used again as
soon as the extension is out of the way.

It does mean that two people running what looks like the same command can get different
results, so QuNex tells you when it happens. The run says so above the parameter table,
and writes the same line into the log:

```
---> Command check_study is provided by extension example, replacing the core command of the same name
```

To find out what the replacement actually does before you run it, ask for its help,
which shows the description of whichever version is active:

```bash
qunex check_study --help
```

If that describes something other than what the QuNex documentation describes, the
extension's version is what you would get. The commands each extension provides can be
seen in the `qx_commands.yaml` file inside its folder.

To stop using an extension, take its folder out of the search location — or remove that
location from `QUNEXEXTENSIONSFOLDERS`. The commands it provided disappear on the next
call, and any command it was replacing is back.

## What an extension can add

An extension can contribute three kinds of code, and as a user you will not usually need
to know which is which — the commands look the same either way:

* **Python commands**, which is what most extensions provide;
* **MATLAB commands**, called through the MATLAB or Octave installation QuNex is
  configured with;
* **bash commands**, which are shell scripts run as QuNex commands.

An extension may also carry plain scripts of its own, which its commands call by name.
Those are not QuNex commands. To run one yourself in a terminal, you need it on your
`PATH`: sourcing the QuNex environment puts it there, provided the extension was already
installed when you sourced it, and otherwise you can add the extension's `bin` folder to
`PATH` by hand.

## Using an extension with a container

If you run QuNex from a container, the tidiest arrangement is to prepare the extension
on the host and give it to the container when it starts. Build the extension's command
listing on the host as above, then bind the folder that *holds* the `qx_` folders onto
`/opt/qx_extensions`, which is one of the places QuNex always looks:

```bash
qunex_container --interactive \
    --container=/path/to/qunex_suite-latest.sif \
    --bind=/home/user/qunex_extensions:/opt/qx_extensions
```

Nothing else is needed: no environment variable, and no setting up inside the container.
An extension installed *after* the container has started works too, as long as QuNex can
see it, with one limitation — its plain scripts will not be on the `PATH` of the
container's prompt, because that was fixed when the container started.

### Python packages in a container

If the extension needs Python packages of its own, install them **through the
container** as well, even if you have already installed them on the host. The container
has its own Python, with its own set of packages, and the extension keeps a separate
package folder for each. The install writes into the bound extension folder, so the
bind has to be writable:

```bash
# run the install inside the container, as a single command
qunex_container install_qx_extension_dependencies --extensions=example \
    --container=/path/to/qunex_suite-latest.sif \
    --bind=/home/user/qunex_extensions:/opt/qx_extensions
```

The packages land on the host, in a folder of the extension's `lib/` named for the
container's Python, next to the host's own. Each folder is used only by the
installation it was made for, and the container image is never changed. If you skip
this step, the extension's commands in the container stop with the
"needs the python package" error shown above.

### Building the command listing from inside the container

You do not have to prepare the extension on the host. If you are working on an extension
and changing its commands, it is easier to bind the folder in and rebuild from inside the
container as you go:

```bash
# inside the container, after binding the extension folder in as above
qunex build_qx_extensions --extensions=example
```

The listing is written beside the extension's own code, so because the folder is bound in
from outside, the result is waiting for you on the host afterwards, and the next container
you start already has it.

One thing to know if you reach for the other command. `build_qx_registry` rebuilds the
installation's own command listing and, unless you ask for them with `--build_extensions=yes`
or `--extensions`, leaves extensions alone. Inside a container that listing lives on the
container image, which is read-only. QuNex will tell you so rather than failing obscurely:

```bash
qunex build_qx_registry
```

```
---> ERROR in completing build_qx_registry:
     Registry location is not writable
     Could not write the registry to: /opt/qunex/qx_commands.yaml
     The installation's own registry cannot be written, which is normal inside a
     container: it lives on the container image, and that is read only.
     Registering an extension does not need it. Build the extension instead:
         qunex build_qx_extensions --extensions=<name>
```

Registering an extension never needs that listing rebuilt, so `build_qx_extensions` is
the command to reach for, inside a container and out of one.
