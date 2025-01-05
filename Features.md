JAutodoc has the following features:

![](images/preferences.gif)

#### Mode

*   **Complete existing Javadoc**
    <br><br>
    Existing Javadoc will not be touched. Only missing tags will be added and so far undocumented elements will be documented.
    <br><br>
*   **Keep existing Javadoc**
    <br><br>
    Existing Javadoc will not be touched. Missing tags will not be added, but so far undocumented elements will be documented.
    <br><br>
*   **Replace existing Javadoc**
    <br><br>
    Existing Javadoc will be totally replaced by the generated Javadoc. Be sure, if you use this option.

#### Visibility

*   **Public, protected, package or private**
    <br><br>
    Decide for which visibilities you like to create Javadoc.

#### Filter

*   **Comment Types, Fields, Methods or Getter/Setter only**
    <br><br>
    Decide for which kind of members you like to create Javadoc.

#### Markdown (Java 23 required)

*   **Use Markdown**
    <br><br>
    Use Markdown for new comments.
    <br><br>
*   **Change existing comments**
    <br><br>
    Existing Javadoc will be switched to Markdown comment style and vice versa, depending on the previous option.

#### Options

*   **Add ToDo for auto-generated Javadoc**
    <br><br>
    Add ToDo flag in order to find all sources with auto-generated Javadoc. This is done once only for a source file.

    ![](images/todo.gif)
*   **Create comment from element name**
    <br>
    With this option checked JAutodoc will generate comments from element name as shown below. [Templates](https://github.com/mkesting/jautodoc/wiki/Templates) can be used, to define how this comments will be created. Additionally for fields, methods and parameters shortcut [Replacements](#replacements) can be defined.

    Fields:

    ![](images/create_from_name1.gif)

    Methods:

    ![](images/create_from_name4.gif)

*   **Single line field comment**
    <br><br>
    Option to create single line field comments.

    ![](images/single_line.gif)

*   **Use Eclipse comment formatter**
    <br><br>
    Use Eclipse internal formatter to format the generated comments. The format can be defined under the preferences of

    ![](images/formatter.gif)

*   **[G,S]etter from field comment**
    <br><br>
    Create Getter/Setter comments from related field comment.
    <br><br>
    *   **First sentence only**
        <br>
        Use first sentence only or complete field comment.
        <br>
    *   **Replace existing \[G,S\]etter**
        <br>
        Replace or keep existing \[G,S\]etter comment.
        <br>
*   **Include subpackages**
    <br><br>
    Include subpackages when adding Javadoc for package members.

#### Tag Order

Configuration of Javadoc tag order.

![](images/tag_order.gif)

#### File Header

*   **Add/Replace file header**
    <br><br>
    You can specify a file header that will be added to your source, if no header exists. Optionally, existing headers can be replaced. With option **Multi comment header** checked, multiple comments at the beginning of the source can be replaced.

    Inside header text the Velocity Template Language ([VTL](http://velocity.apache.org/engine/1.5/vtl-reference-guide.html)) and pre-defined [Variables](https://github.com/mkesting/jautodoc/wiki/Templates#variables-and-properties) can be used.

    ![](images/edit_header.gif)

    **Note:** In order to use dollar signs inside the header template (e.g. for SVN/CVS properties like $id$) you have to escpape these signs by an backslash (\\$).

#### Package Javadoc

*   **Edit Template**
    You can specify the initial content of `package.html` or `package-info.java`, which can be added via context menu of package nodes in the **Package Explorer**.

    ![](images/add_pkgdoc.gif)

    Like for headers the Velocity Template Language ([VTL](http://velocity.apache.org/engine/1.5/vtl-reference-guide.html)) and pre-defined [Variables](https://github.com/mkesting/jautodoc/wiki/Templates#variables-and-properties) can be used inside the template.

*   **Use package-info.java**
    Use `package-info.java` instead of `package.html`

#### Replacements

When creating comments from element name, shortcuts inside of fields, methods and parameters can be replaced by another text. For example "set" will be replaced by "Sets the" or "db" can be expanded to "Database".

These replacements can be added, deleted or changed via the [preferences](https://github.com/mkesting/jautodoc/wiki/Features). The scope of an replacement can be "Field", "Method" or "Both". Use "Field" for fields and parameters. Optionally only the prefix (Prefix) or every occurrence (All) of the shortcut can be replaced.

**Note:** Shortcuts are case insensitive. They are detected by changes between upper and lower case letters inside the element name (e.g. setDbName).

#### Import/Export All...

Import/Export of the complete configuration from/to a single file.

![](images/export_preferences.gif)

#### Clean Up and Save Action for file headers

Add/Replace file headers on clean up or each save of the Java editor.

![](images/save_actions1.gif)

![](images/cleanup.gif)

![](images/save_actions2.gif)
