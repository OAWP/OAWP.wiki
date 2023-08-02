### Installing with `make`
Installing with `make` is easy as pie, the only command needed is the following:
```bash
root# make install
```
### Installing manually
However, there is another manual option that requires copying by the final build to the system and making it executable:
```bash
root# cp ./build/oawp /usr/bin/ # Copies the build to /usr/bin
root# chmod +x /usr/bin/oawp    # Changes the permissions of the file to be executable
```
<hr>
You also need to install the configuration file. To do so, follow the next steps:

### Installing configuration with `make`
Just like installing with `make`, using using it to install the configuration file across all users is easy:
```bash
root# make install-config
```

### Installing configuration manually
There are 2 ways to install the configuration file manually:<br>
**1. By installing across all users**
```bash
root# for f in /home/*/; do \
	install -d --owner=$(stat -c "%U" $f) --group=$(stat -c "%G" $f) -m 755 "$f.config/" ; \
	install -d --owner=$(stat -c "%U" $f) --group=$(stat -c "%G" $f) -m 755 "$f.config/oawp/" ; \
	install -t "$f.config/oawp/" --owner=$(stat -c "%U" $f) --group=$(stat -c "%G" $f) -m 755 ./.config/oawp/oawp.conf ; \
done
```
This will make sure that every user with a home directory located in `/home/` will have `.config/oawp/oawp.conf`

**2. By copying the configuration file to yourself only**
```bash
foo$ cp --parents -r ./.config/oawp/oawp.conf $HOME
```
This will make sure ./.config/oawp/oawp.conf will be copied completely to your home directory. You can replace `$HOME` with another directory as well, but it would be required for the right file permissions to do so.

To uninstall OAWP, see the [uninstalling](Uninstalling) page.<br>
See how to use OAWP in the [usage](Usage) wiki page.
