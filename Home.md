## Run the 'elegant' examples from a GUI
We present here the full suite of official 'elegant' example simulations.

Each example will be imported into the [Sirepo](http://sirepo.com) implementation of 'elegant', with a browser-based GUI to enable immediate use of the code and instantaneous sharing with colleagues.

To date, only a small fraction of the examples have been imported into Sirepo; however, you can help!

Select examples that interest you, from the sidebar along the right -->

## Run the 'elegant' examples from the command line
If you prefer to work from the command line, then you can execute the 'elegant' examples from our [JupyterHub server](https://jupyter.radiasoft.org)

You have to authorize the server with GitHub so it can verify your identity and provide a simulation work space that persists when you login again from any computer or browser. The server acquires and saves your GitHub username, but never sees your password.

When you first login, you might see the following screen. If so, just select 'My Server' to activate your personal instance of the Jupyter server.

![Screenshot1](https://github.com/radiasoft/images/blob/master/jupyter/jupyter_instructions_screenshot_01.png)

After that, you should see something like the following, except that there will be no files or folders present:

![Screenshot2](https://github.com/radiasoft/images/blob/master/jupyter/jupyter_instructions_screenshot_02.png)

To upload a Jupyter notebook (aka IPython notebook), or a Python script, or any kind of file at all, click on the 'Upload' button to browse your local computer for files.

To create a subdirectory for organizing your files and notebooks, click on the 'New' button and then select 'Folder'. If you want to rename, delete or move a file or folder, then select the box to its left, which will cause the necessary buttons to appear in the upper-left region of your browser.

To work from the command line in a bash terminal, click on the 'New' button and select 'Terminal'. The terminal window will open in a new tab of your browser, looking something like the following.

![Screenshot3](https://github.com/radiasoft/images/blob/master/jupyter/jupyter_instructions_screenshot_03.png)

It's just like working in any Linux terminal with bash, but you don't have any X11 features. The working directory is 

     /home/vagrant/jupyter/ 

and everything uploaded via the JupyterHub interface will appear within that directory.  However, you are free to 'cd' upward and create other directories. You can also 'scp' files to/from other computers.

'elegant' is pre-installed on the Jupyter server, but you need to get copies of the example input and configuration files. One good way to do that is to clone this GitHub repository with the following command:

     git clone https://github.com/radiasoft/elegant.git

You can then find the examples as follows:

     cd elegant/examples
     ls
     cd alphaMagnet
     ls
     elegant compress.ele

If you want to be notified of what's going on with the Jupyter server, then 'watch' [the GitHub repository](https://github.com/radiasoft/jupyter.radiasoft.org)

If you have questions or want to report problems, then please [create a GitHub 'issue'](https://github.com/radiasoft/jupyter.radiasoft.org/issues) by selecting the green 'New issue' button.

## Funding Acknowledgements
Support for the development and maintenance of 'elegant' is provided by the US Department of Energy, Office of Science, Office of Basic Energy Sciences, through it's support of Argonne National Laboratory and the Advanced Photon Source.

Sirepo and Jupyter server development has been supported by the U.S. Department of Energy, Office of Science, under multiple awards, including:

      DE-SC0006284, DE-SC0011340, DE-SC0011237, DE-SC0013855,
      DE-SC0015209, DE-SC0015897, DE-SC0017161, DE-SC0017162,
      DE-SC0017057

The ‘elegant’ interface is supported by the Office of Basic Energy Sciences under Award Nos.

     DE-SC0006284 and DE-SC0017161.

