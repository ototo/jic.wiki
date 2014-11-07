In order to be able to use jic a few actions are to be taken to set it up.

# Installing jic and its dependencies

First - clone [git repository](git@github.com:ototo/jic.git) and checkout [master branch](https://github.com/ototo/jic/tree/master). Then please take a look at INSTALL file in your cloned repository - it describes how to install all the dependencies.

If you face some issue - please report a bug on [public Linaro bugzilla](https://bugs.linaro.org/describecomponents.cgi?product=jic) providing all the information about the problem you have.

# Configuring your jic

Copy the [initial config file](https://github.com/ototo/jic/blob/master/config) into ~/.jic/ on your machine and edit it making sure that your JIRA server is registered (lines starting with 'o.servers.default' should be updated as a minimum).

If you leave password line commented out, jic will ask for password every time you run it. If you uncomment it and add your password (nor really recommended - storing passwords in plain text is a bad idea) it will not ask it again. What I'd recommend you doing instead is to ask jic to perform an OAuth dance with your JIRA server and get OAuth token/secret pair, which is used as credentials and lets you using jic with no need to enter password. Please see an [OAuth guide](https://github.com/ototo/jic/wiki/Oauth) with a description on how to do the OAuth dance.

If you have a problem performing OAuth dance - please take a look at [this bug report](https://bugs.linaro.org/show_bug.cgi?id=813) (which contains an explanation of the cause and a proposed solution)

In order to use jic's porcelain commands (see man jic) jic needs to create symlinks for those - one per command. Make sure that **o.symlink.location** option is pointing to a folder which is both writable for you and is in your PATH. Then just run the following command:
```shell
$ jic commands symlink
```

This way jic will create a set of porcelain commands - according to the collection of **o.commands** options in your config file.