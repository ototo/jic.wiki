This page was originally created by Amro Hassaan on Linaro wiki.

# WHAT IS OPEN AUTHENTICATION (OAUTH) BRIEFLY?
OAuth is a protocol that enables users to grant access permissions to third party applications to access their resources on a given server(s) without having to provide their credentials (username/password) to that application.

* Consumer/Client = application = jic in our case
* Resource Owner = user = Linaro employees
* Service provider = server = Linaro instance(s) of JIRA

In order to setup OAuth for jic we have to perfrom an "OAuth dance", in which the above mentioned love triangle go throw specific steps to perform the grant of the access token to jic.

# WHAT IS OAUTH DANCE?
An OAuth dance is the performing of the procedure necessary to complete the granting of an access token to the application to access the user resources on the server and it comprises of the following three steps respectively:

1. Request
This is the first step where the application (jic) will ask the JIRA server to grant him access to a Linaro employee resources. The JIRA server will issue a temporary token to the application to be used in the next step.

2. Authorization
Here the server will open in the user browser an authorization dialogue asking the user to Allow or Deny jic to access the user resources on JIRA.

3. Access Token Grant
After user agrees to allowing jic to access JIRA in the browser, the JIRA server will exchange the temporary token mentioned in the first Request step with a permanent access token that jic can use.

# RECOMMENDED SETUP OF JIC
As of the time of writing this wiki, there is a bug in newer versions of **tlslite** specifically versions >=**0.4.4** which will cause the OAuth dance to fail. Therefore it is recommended to install version **0.4.3** or older for OAuth dance to complete successfully with jic. BUT, if you issue a `pip list` command in your terminal you may see newer version of **tlslite** that is currently used by some other applications you use. So we highly recommend using **virtualenv** specific to jic in which we will install jic's specific dependencies. The easiest way to use **virtualenv** is to install **virtualenvwrapper** to make our lives much easier when we come to use jic or other applications. The recommended optimum method is to have a **virtualenv** for every python application with different requirements in order to avoid polluting your global system python installation. With **virtualenvwrapper**, all you need to do is to issue `workon <env-name>` command to switch to any virtual environment specific to a given application. Once done you can issue deactivate command to get back to your system-wide python environment. To setup jic properly and cleanly, type the following in your command line:

```shell
sudo pip install virtualenv
sudo pip install virtualenvwrapper
mkvirtualenv <chosen-jic-env-name>
```

That will create and activate a virtual environment exclusive to jic where you can safely install all jic dependencies including the specific version of **tlslite** required for jic to successfully perform OAuth dance.
Once you are done using jic, you can simply run `deactivate` to go back to our original system python environment. To work on jic again you simply run `workon <chosen-jic-env-name>` to activate jic's environment.

NOTE: It is recommended to create and use virtualenv specific to every python application/tool with multiple dependencies in order to keep your system wide python clean and isolated from specifics of each tool required installations.

# PERFORMING THE OAUTH DANCE
Once you have installed all jic dependencies, and upon first run of the script, it should create a ".jic" directory in user home directory. To perform OAuth dance between jic and 'https://dev-cards.linaro.org', nicknamed as 'dev_linaro' for example :
1. Copy the config file that comes with jic into ".jic" directory under your home directory.
2. type `jic servers add  dev_linaro url:https://dev-cards.linaro.org user:youruser@linaro.org`
3. type `jic servers dance my_staging jic.pem`
you should see a confirmation dialog in your browser asking you to authenticate jic. After you confirm that, you need to also confirm that for jic by pressing 'y' at the prompt. Now you are done and ready to use jic without credentials being asked from you.

NOTE: **jic.pem** is a file with a private key whose respective public key was used to register jic on your JIRA server.