# How to organize your work

Organization is important to avoid getting lost in your data.

For our tutorial, we suggest you to use a nested organization per sequencing technology, for example like follows:

```
~/minion/dna
        /rna
 /pacbio/dna
        /rna
 /reference/dna
           /rna
 /scripts
```

You can create these directories using the commands you learned in the [[previous wiki section|Unix: useful tips]] (mkdir).

The ideal use of this nested organization would be to move to the corresponding sub-folder when you're dealing with that particular kind of data. For example, if you are working on genome assembly from PacBio reads, you will move to the corresponding sub-folder before executing any commands about this topic:

```
cd ~/pacbio/dna
<do_stuff>
cd ~
```

# Custom Bash variables

[Bash](https://en.wikipedia.org/wiki/Bash_(Unix_shell)) is the Unix shell we will be using in this tutorial. It is a user interface for access to the operating system's services. You can do many cool stuff with it, for example creating custom [variables](http://tldp.org/HOWTO/Bash-Prog-Intro-HOWTO-5.html).

Once you have chosen your preferred folder names for nested organization, we suggest you to assign to these folders a unique bash variable name **exactly** as follows, in order to better follow the tutorial:

```
~/minion/dna -> $minion_dna
        /rna -> $minion_rna
 /pacbio/dna -> $pacbio_dna
        /rna -> $pacbio_rna
 /reference/dna -> $reference_dna
           /rna -> $reference_rna
 /scripts -> $scripts
```

Bash variable assignment is very easy. You don't even need to declare variable, just assigning a value to its reference will create it. For example:

```
minion_dna=/home/<username>/minion/dna    # create the variable
echo $minion_dna                          # invoke the variable
```

You can use such variable as long as your terminal session is up:

```
cd $minion_dna                            # check if it worked with pwd
```

# Create a Bash source script

If you want to save your variable names to preserve them after the session is turned off, you need to create a source script and save it. In your case, this will correspond to a script where to store your variable names to call them again on the next session, e.g. tomorrow.

To create your source script, simply use your favorite text editor - as suggestion, use vim:

```
cd $scripts
vim variables_source.sh
```

Some notes about [vim](https://en.wikipedia.org/wiki/Vim_(text_editor)). This text editor comes in two modes: *command* and *insert* mode. You can distinguish these modes by the footer at the very bottom of your file - it will display `-- INSERT --` if you are in *insert* mode. All you need to keep in mind for this tutorial is the following:
* you should use *insert mode* to modify your file content, and *command mode* to save the file and exit the editor
* to enter the insert mode, press `i`: this allows you to insert text at the cursor position
* to delete text when in insert mode, just press `return` key (as you would normally do on a GUI editor)
* to exit the insert mode, press `esc` key - you are now in command mode
* to save the file in command mode, type: `:w`
* to save the file and quit the editor in command mode, type: `:wq!`

Be sure that your script has extension `.sh` (for shell script). Be sure that your script includes a [shebang](https://en.wikipedia.org/wiki/Shebang_(Unix)), to specify the interpreter we want to use for the script content. As we said before, we are using the Bash shell for interpretation, so your script should look like this:

```
#!/usr/bin/env bash
minion_dna=/home/<username>/minion/dna
<add your other variables>
```

Save the script in your `$scripts` directory, then make it executable:

```
chmod +x variables_source.sh
```

Et voilà! You prepared your file, to be sourced when needed, with:

```
source variables_source.sh
```

# Next

Go to [[ Table of content | Home#table-of-content ]].

Test your knowledge in the [[ Checkpoint | Checkpoint:-sequencers ]].
