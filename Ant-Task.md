JAutodoc provides an [Ant](http://ant.apache.org) task, that can be used inside the Eclipse environment.

Ant task for Eclipse
--------------------

In order to use it, select "Run As->Ant Build..." for the Buildfile

![](images/run_ant1.gif)


and choose the option "Run in the same JRE as the workspace"

![](images/run_ant2.gif)


If you generate new source code during the build, you may need to refresh the workspace using the following task:

`<eclipse.refreshLocal resource="${ant.project.name}"/>`

before running the JAutodoc task.

#### Options

The JAutodoc task has the following options. Defaults are always taken from the current Workspace or Project specific settings.

<table border="1" cellpadding="2" cellspacing="0" width="950">
    <tr style="background: #ECE9D8;">
        <td width="170" valign="top"><b>Attribute</b></td>
        <td width="610" valign="top"><b>Description</b></td>
        <td width="170" align="center" valign="top"><b>Required</b></td>
    </tr>
    <tr>
        <td valign="top">srcdir</td>
        <td valign="top">Location of the java files.</td>
        <td valign="top" align="center">No; default is <code>src</code></td>
    </tr>
    <tr>
        <td valign="top">includes</td>
        <td valign="top">Comma- or space-separated list of files (may
        be specified using wildcard patterns) that must be included; all
        .java files are included when omitted.</td>
        <td valign="top" align="center">No; default is <code>**/*.java</code></td>
    </tr>
    <tr>
        <td valign="top">excludes</td>
        <td valign="top">Comma- or space-separated list of files (may
        be specified using wildcard patterns) that must be excluded; no
        files (except default excludes) are excluded when omitted.</td>
        <td valign="top" align="center">No</td>
    </tr>
    <tr>
        <td valign="top">verbose</td>
        <td valign="top">Log the files that are being processed.</td>
        <td valign="top" align="center">No; default is <code>false</code></td>
    </tr>
    <tr>
        <td valign="top">mode</td>
        <td valign="top">The mode to use:
        <ul>
            <li><code>complete</code> - Complete existing Javadoc</li>
            <li><code>keep</code> - Keep existing Javadoc</li>
            <li><code>replace</code> - Replace existing Javadoc</li>
        </ul>
        </td>
        <td valign="top" align="center">No</td>
    </tr>
    <tr>
        <td valign="top">public</td>
        <td valign="top">Comment public members<br>
        <code>(true|false)</code>.</td>
        <td valign="top" align="center">No</td>
    </tr>
    <tr>
        <td valign="top">package</td>
        <td valign="top">Comment package members<br>
        <code>(true|false)</code>.</td>
        <td valign="top" align="center">No</td>
    </tr>
    <tr>
        <td valign="top">protected</td>
        <td valign="top">Comment protected members<br>
        <code>(true|false)</code>.</td>
        <td valign="top" align="center">No</td>
    </tr>
    <tr>
        <td valign="top">private</td>
        <td valign="top">Comment private members<br>
        <code>(true|false)</code>.</td>
        <td valign="top" align="center">No</td>
    </tr>
    <tr>
        <td valign="top">types</td>
        <td valign="top">Comment Types<br>
        <code>(true|false)</code>.</td>
        <td valign="top" align="center">No</td>
    </tr>
    <tr>
        <td valign="top">fields</td>
        <td valign="top">Comment Fields<br>
        <code>(true|false)</code>.</td>
        <td valign="top" align="center">No</td>
    </tr>
    <tr>
        <td valign="top">methods</td>
        <td valign="top">Comment Methods<br>
        <code>(true|false)</code>.</td>
        <td valign="top" align="center">No</td>
    </tr>
    <tr>
        <td valign="top">getsetOnly</td>
        <td valign="top">Comment Getter/Setter only<br>
        <code>(true|false)</code>.</td>
        <td valign="top" align="center">No</td>
    </tr>
    <tr>
        <td valign="top">excludeGetset</td>
        <td valign="top">Exclude Getter/Setter<br><code>(true|false)</code>.</td>
        <td valign="top" align="center">No</td>
    </tr>
    <tr>
        <td valign="top">todo</td>
        <td valign="top">Add ToDo for auto-generated Javadoc<br>
        <code>(true|false)</code>.</td>
        <td valign="top" align="center">No</td>
    </tr>
    <tr>
        <td valign="top">comment</td>
        <td valign="top">Create comment from element name<br>
        <code>(true|false)</code>.</td>
        <td valign="top" align="center">No</td>
    </tr>
    <tr>
        <td valign="top">single</td>
        <td valign="top">Single line field comment<br>
        <code>(true|false)</code>.</td>
        <td valign="top" align="center">No</td>
    </tr>
    <tr>
        <td valign="top">format</td>
        <td valign="top">Use Eclipse comment formatter<br>
        <code>(true|false)</code>.</td>
        <td valign="top" align="center">No</td>
    </tr>
    <tr>
        <td valign="top">getsetFromField</td>
        <td valign="top">[G,S]etter from field comment<br>
        <code>(true|false)</code>.</td>
        <td valign="top" align="center">No</td>
    </tr>
    <tr>
        <td valign="top">header</td>
        <td valign="top">Add file header<br>
        <code>(true|false)</code>.</td>
        <td valign="top" align="center">No</td>
    </tr>
    <tr>
        <td valign="top">replaceHeader</td>
        <td valign="top">Replace existing header<br>
        <code>(true|false)</code>.</td>
        <td valign="top" align="center">No</td>
    </tr>
    <tr>
        <td valign="top">multiHeader</td>
        <td valign="top">Multi comment header<br>
        <code>(true|false)</code>.</td>
        <td valign="top" align="center">No</td>
    </tr>
    <tr>
        <td valign="top">headerOnly</td>
        <td valign="top">Add header only (No Javadoc created)<br>
        <code>(true|false)</code>.</td>
        <td valign="top" align="center">No</td>
    </tr>
</table>

Nestet [Filesets](http://ant.apache.org/manual/Types/fileset.html) are supported.

#### Examples

**Comment all sources using the current Project/Workspace settings**

`<jautodoc srcdir="src" includes="**/*.java"/>`

**Creating Header only**

`<jautodoc srcdir="src" includes="**/*.java" headeronly="true"/>`
