# Using the Repository Manager

<h2>Introduction</h2>
<p>If you wish to be able to view graphical diagrams of the protocols in a repository, you must firstly install <a href="http://www.graphviz.org/">Graphviz</a> (specifically, the 'dot' executable must be in your path).</p>

<p>The latest version of the Repository Manager can be found here. After downloading the JAR file, double-clicking on it should run the Repository Manager.</p>

<p>Please report bugs to the <a href="http://sourceforge.net/tracker/?group_id=115443&atid=671502">Agent Factory bug tracker</a>.</p>

<h2>Working with Remote Repositories</h2>

<p>A remote repository is one located on a web server, meaning that it is accessible via HTTP. For remote repositories, the Repository Manager offers read-only access so that you may examine the protocols it provides before implementing them within your agents. Accessing a remote repository is done by selecting the <code>Repository -> Open Remote</code> option from the menu (or using the <code>Ctrl+R</code> shortcut). This will prompt you for the URL of the repository (e.g. <a href="http://acre.lill.is/trading">http://acre.lill.is/trading</a>).</p>

<p>Once a repository has been opened, all the protocol definitions it contains are visible in the <em>Protocol Selector</em> (see screenshot below). If this is too long, protocols can be filtered by namespace (using the <em>Namespace Filter</em>) or by name (using the <em>Name Filter</em>). Once you have selected the desired protocol, clicking the <code>View</code> button on the left will open a view of the protocol.</p>

<img src="images/Repository-manager.png" />

<h2>Working with Local Repositories</h2>

<p>Local repositories are those located on the computer you are working on. These are read/write so the protocols they contain are editable. To create a new repository, choose the <code>Repository -> New</code> option (or use the <code>Ctrl+N</code> shortcut). This will prompt you to choose a location for the repository. This should be an empty directory. If you have previously created a repository, open it using the <code>Repository -> Open Local</code> option (or use the <code>Ctrl+L</code> shortcut).</p>

<p>Once open, the protocols already in a repository are viewable and filterable in the same way as for a remote repository. However, for local repositories, the buttons on the left are available to make changes to the protocols in the repository. These are:

<dl>
<dt>New</dt>
<dd>Create a new, empty, protocol and edit it with the Protocol Editor.</dd>

<dt>Edit</dt>
<dd>Make modifications to the protocol currently selected in the Protocol Selector. This also opens the Protocol Editor.</dd>

<dt>Import</dt>
<dd>Import a previously-created protocol definition into this repository. You must select a valid protocol definition (with a .acr) extension when prompted.</dd>

<dt>Delete</dt>
<dd>Delete the protocol currently selected in the Protocol Selector from the repository.</dt>
</dl>
</p>
