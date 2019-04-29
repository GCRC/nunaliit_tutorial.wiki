<h1 id="install_nunaliit_on_a_vm">Install Nunaliit on a Virtual Machine</h1>
<p>Nunaliit is an open source web mapping framework, designed for a Linux operating system (OS) and uses a number of open source software packages. However, this tutorial recognizes that most users are coming from a Windows OS background, and are not accustom to working with Linux.</p>
<p>This tutorial instructs how to install Nunaliit using a virtual machine, which is available to deploy in most OS environments, including; Windows, Mac OS or various Linux distributions. Using a virtual machine allows users to try Nunaliit without forcing them to completely abandon their OS of choice, creating a Linux partition, or needing to invest in a server to see Nunaliit’s potential as a free web mapping framework.</p>
<p>If you’re currently a Linux user and have Ubuntu installed on your desktop or server environment, you can skip <strong>steps 1</strong> and <strong>2</strong> and start on <strong>step 3</strong>. Note: Nunaliit officially supports being run on Ubuntu, but can also work on other distributions.</p>

<h2>Step 1 - Download Linux distribution: </h2>
<p>Before you can install a new Linux OS as a virtual machine, you will need to download a copy of the OS. For this exercise we will download the popular distribution Ubuntu, which can be downloaded from <a href="http://www.ubuntu.com/download">http://www.ubuntu.com/download</a>. Note: If you're familiar with Linux, you may want to download the server version of Ubuntu instead of the desktop version, if you have no need for a graphical user interface for your virtual machine.</p>
<p>When downloading the distribution, make sure it’s in an iso file format, and is supported by your hardware (note: if the 64 bit OS is not possible in VirtualBox, then you will likely need to use the 32 bit version of Ubuntu).</p>

<h2>Step 2 - Creating a virtual machine with VirtualBox:</h2>
With a copy of Ubuntu downloaded, you will now create a virtual machine using the popular open source software VirtualBox.

<h3>Step 2.1 - Download VirtualBox:</h3>
<p>First you will need to download VirtualBox, a free piece of software allowing you to create virtual machines within your own OS (i.e. you can run a copy of Ubuntu within Windows, MacOS or Linux environment). Go to <a href="https://www.virtualbox.org/">https://www.virtualbox.org/</a>, to download the software required for your computer, and install it on your system.</p>

<h3>Step 2.2 - Create a new virtual machine:</h3>
<p>Once successfully installed, run VirtualBox and click the <strong>New</strong> button.</p>

[[https://github.com/boikle/nunaliit_tutorial/blob/master/media/virtualboxscreenshot.png]]

<h3>Step 2.3 - Create a new virtual machine:</h3>
<p>Provide the name of the OS and select the correct type and version. In our case it will be;</p>

<ul>
<li>
<p>Name: Ubuntu 16.04</p>
</li>
<li>
<p>Type: Linux</p>
</li>
<li>
<p>Version: Ubuntu (32bit) (Note: this may be 64 bit depending on Step 1)</p>
</li>
</ul>

[[https://github.com/boikle/nunaliit_tutorial/blob/master/media/newlinuxvm.png]]

<h3>Step 2.4 - Define the memory size available for the virtual machine:</h3>
<p>Note: A minimum of 2048 MB should be used for Ubuntu. (Note you can change this value afterwards through the settings. If you have memory to spare, providing more than 2048 MB is recommended for improved performance of Nunaliit)</p>

[[https://github.com/boikle/nunaliit_tutorial/blob/master/media/memorysize.png]]

<h3>Step 2.5 - Create a virtual hard disk:</h3>
<p>Select ‘Create a virtual hard disk now’ and click <strong>Create</strong>.</p>

[[https://github.com/boikle/nunaliit_tutorial/blob/master/media/virtualharddisk.png]]

<h3>Step 2.6 - Virtual disk type:</h3>
<p>Select the hard disk file type: ‘VirtualBox disk image’, and then click <strong>Next</strong>.</p>

[[https://github.com/boikle/nunaliit_tutorial/blob/master/media/virtualdisktype.png]]

<h3>Step 2.7 - Select dynamically allocated for the disk:</h3>

[[https://github.com/boikle/nunaliit_tutorial/blob/master/media/dynamicorfixedsize.png]]

<h3>Step 2.8 - Set the file location and size:</h3>
<p>Set the size of the virtual hard disk and the folder location. Make sure to provide enough space for the work you intended to do in the virtual environment.</p>

[[https://github.com/boikle/nunaliit_tutorial/blob/master/media/filelocationandsize.png]]

<h3>Step 2.9 - Run the virtual machine:</h3>
<p>Select the virtual machine you wish to run (if you only have one, it will automatically be selected). Under the Storage section click '<strong>[Optical Drive] Empty'</strong>, select the option '<strong>Choose disk image ...</strong>' and then select the Ubuntu iso file you downloaded in <strong>Step 1</strong>. Lastly click the <strong>Start</strong> button. Note: If you see an error message stating, ‘FATAL: No bootable medium found! System halted.’ This likely means you need to select the iso file you downloaded in <strong>Step 1</strong> to be booted.</p>

[[https://github.com/boikle/nunaliit_tutorial/blob/master/media/runcreatedvm.png]]

<h3>Step 2.10 - Installing Ubuntu on the virtual machine:</h3>
<p>After a couple minutes, an Ubuntu install window should pop up. Next, click the <strong>Install Ubuntu</strong> button.</p>

[[https://github.com/boikle/nunaliit_tutorial/blob/master/media/installubuntu.png]]

<p>Check both boxes on the preparing to install Ubuntu screen and click the<strong> Continue</strong> button</p>

[[https://github.com/boikle/nunaliit_tutorial/blob/master/media/preparingtoinstallubuntu.png]]

<p>Select the option<strong> Erase disk and install Ubuntu</strong>, and then click the <strong>Install Now</strong> button.</p>

[[https://github.com/boikle/nunaliit_tutorial/blob/master/media/installationtype.png]]

<p>You will then be asked to confirm you want to write these changes to disk, and you will need to click <strong>Continue</strong>.</p>

[[https://github.com/boikle/nunaliit_tutorial/blob/master/media/writechangestodisk.png]]

<p>Define where you are in the world (this will set your timezone/clock on the desktop) and then click <strong>Continue</strong>.</p>

[[https://github.com/boikle/nunaliit_tutorial/blob/master/media/whereareyou.png]]

<p>Define the keyboard layout, and click the <strong>Continue</strong> button.</p>

[[https://github.com/boikle/nunaliit_tutorial/blob/master/media/definekeyboardlayout.png]]

<p>Provide your user information for your user account in Ubuntu, and then click <strong>Continue</strong>. Make sure to remember your username and password (you will need these to log into the system after your installation and for downloading/installing new software).</p>

[[https://github.com/boikle/nunaliit_tutorial/blob/master/media/whoareyou.png]]

<p>When the installation is complete it will prompt you to restart your virtual machine. Click <strong>Restart Now.</strong></p>

[[https://github.com/boikle/nunaliit_tutorial/blob/master/media/restartnow.png]]

<p>Note: If the machine doesn’t restart automatically go to <strong>machine -> reset</strong>, or you can try closing the window and selecting the option '<strong>power off machine</strong>' if the virtual machine is unable to restart and then run it again.</p>
<p>Your virtual machine should now be up and running.</p>

<h2>Step 3 - Installing Nunaliit prerequisites:</h2>

<p>Now that Ubuntu is installed on your virtual machine and you have logged in with your Ubuntu username and password. Open the program called terminal (you can find it by clicking the window’s key or clover leaf key and type terminal into the search window)</p>

<h3>Step 3.1 - Get the latest updates and upgrade software:</h3>

<p>In the terminal, type the following commands:</p>
<code>sudo apt-get update</code>
<p>'sudo apt-get update' retrieves the latest list of software available via apt-get (Note: You will be prompted for your password when you type sudo for the first time. This is the same password as the one provided for your user account).</p>
<code>sudo apt-get upgrade</code>
<p>'sudo apt-get upgrade' downloads the latest software for your system. Next type <strong>Y</strong> to install the latest software updates.</p>

<h3>Step 3.2 - Install Java on your system:</h3>
<code>sudo apt-get install -y openjdk-8-jre-headless</code>

<h3>Step 3.3 - Install Couchdb:</h3>
<code>sudo apt-get install -y couchdb</code>

<h3>Step 3.4 - Install FFMpeg:</h3>

<code>sudo apt-get install -y ffmpeg libav-tools ubuntu-restricted-extras libavcodec-extra</code>

<h3>Step 3.5 - Install ImageMagick:</h3>

<code>sudo apt-get install -y imagemagick</code>

<h2>Step 4 - Download the Nunaliit software development kit:</h2>

<p><a href="http://nunaliit.org" target="_blank" rel="noopener">Nunaliit</a> can be downloaed from the following <a href="http://central.maven.org/maven2/ca/carleton/gcrc/nunaliit2-couch-sdk/" target="_blank" rel="noopener">website</a>.</p>
<p>Pick the latest release (2.2.6 at the time of this instruction) and download the Nunaliit development kit (SDK) tar ball (e.g. <a href="http://central.maven.org/maven2/ca/carleton/gcrc/nunaliit2-couch-sdk/2.2.6/nunaliit2-couch-sdk-2.2.6-nunaliit.tar.gz">http://central.maven.org/maven2/ca/carleton/gcrc/nunaliit2-couch-sdk/2.2.6/nunaliit2-couch-sdk-2.2.6-nunaliit.tar.gz</a>). Note: v. 2.2.7 is now released.</p>
<p>Next you will need to uncompress/extract the tar-ball's files. You can either double click the file and uncompress/extract it to the desired directory using the graphical user interface, or you can uncompress/extract the files through the terminal (see command below).</p>
<code>tar –xzvf nunallit2-couch-sdk-2.2.6-nunaliit.tar.gz</code>

<h2>Step 5 - Change CouchDB Admin Password:</h2>
<p>Before you can run an atlas you will first need to add an admin account in CouchDB. Start by opening a browser by going to the following url: http://127.0.0.1:5984/_utils (CouchDB's futon page). Note: If CouchDB is installed by not running, you may need to start the service from the terminal, see this <a href="https://offnadir.wordpress.com/2016/11/18/quick-tip-start-couchdb-from-terminal/" target="_blank" rel="noopener">post</a> for instructions.</p>
<p>Click on the link ‘<strong>Fix this</strong>’, located at the bottom right-hand corner. Then in the create server admin window, add an admin password by typing admin into the username text field and then a password into the password field (Note: make sure to write this password down, you will need it to run Nunaliit).</p>

[[https://github.com/boikle/nunaliit_tutorial/blob/master/media/changecouchdbpassword.png]]

<h2>Step 6 - Create a new Nunaliit Atlas:</h2>

<p>You can create a new Nunaliit atlas using the following command in terminal. Note: make sure your current directory contains the extracted SDK sub-directory from the tar-ball:</p>
<code>./nunaliit2-couch-sdk-2.2.6/bin/nunaliit create</code>
<p>Provide the information for configuring a new atlas.</p>

<ul>
<li>
<p>Enter the name/location where the atlas will be created (keep the name lowercase and without spaces or special characters)</p>
</li>
<li>
<p>Note: many of the fields used for creating an atlas have default values (shown in [ ]), to accept these values simply hit enter/return.</p>
</li>
<li>
<p>Update the admin password to the new CouchDB admin password provided in <strong>Step 5</strong>.</p>
</li>
<li>
<p>See the screenshot of the create atlas configuration questions below;</p>
</li>
</ul>

[[https://github.com/boikle/nunaliit_tutorial/blob/master/media/createanewatlas_config.png]]

<h2>Step 7 – Update and Run a Nunaliit Atlas:</h2>

<p>Once the atlas has been created, it will need to be updated first and then run. Start by changing the directory to the new atlas sub-directory, and then run the atlas update command as follows (Note: you may need to update the command below, if your copy of Nunaliit is located elsewhere):</p>
<code>../nunaliit2-couch-sdk-2.2.6/bin/nunaliit update </code>
<p>and then type the following to run the atlas:</p>
<code>../nunaliit2-couch-sdk-2.2.6/bin/nunaliit run</code>
<p>To see your atlas up and running go to the URL <span style="font-family: Courier New, monospace;">http://127.0.0.1:8080</span> (Note: replace the port 8080 with the port you provided in the initial create procedure if it’s different).</p>

[[https://github.com/boikle/nunaliit_tutorial/blob/master/media/newnunaliitschema.png]]

<h2>Step 8 – Stop a running atlas:</h2>
<p>To stop the running atlas, type CTRL+C in the terminal</p>

___

<h1 id="atlas_directory_structure">Nunaliit Atlas Directory Structure</h1>
This overview provides details on the structure of a Nunaliit atlas, with a focus on the files which are most relevant to a new user. For additional information on the atlas directory structure, please consult the <a href="https://github.com/GCRC/nunaliit/wiki/Atlas-Builder-Documentation#directory_structure" target="_blank">nunaliit atlas builder wiki page.</a>

<b>Tree view of basic atlas:</b>
atlas/<br/>
├── config<br/>
│ ├── install.properties<br/>
│ ├── mail.properties<br/>
│ ├── multimedia.properties<br/>
│ ├── nunaliit_manifest.json<br/>
│ ├── nunaliit.properties<br/>
│ ├── sensitive.properties<br/>
│ └── upload.properties<br/>
├── docs<br/>
│ ├── approved<br/>
│ ├── help.browsers<br/>
│ ├── help.demo<br/>
│ ├── module.demo<br/>
│ ├── navigation.demo<br/>
│ ├── org.nunaliit.email_template.daily_vetter<br/>
│ ├── org.nunaliit.email_template.form_email<br/>
│ ├── org.nunaliit.email_template.password_recovery<br/>
│ ├── org.nunaliit.email_template.password_reminder<br/>
│ ├── org.nunaliit.email_template.submission_approval<br/>
│ ├── org.nunaliit.email_template.submission_rejection<br/>
│ ├── org.nunaliit.email_template.upload<br/>
│ ├── org.nunaliit.email_template.user_creation<br/>
│ ├── org.nunaliit.user_agreement<br/>
│ ├── public<br/>
│ ├── schema.demo_comment<br/>
│ ├── schema.demo_doc<br/>
│ ├── schema.demo_media<br/>
├── extra<br/>
│ └── nunaliit.sh<br/>
├── dump<br/>
│ └── dump_2016-11-25_14:55:07<br/>
├── htdocs<br/>
│ ├── css<br/>
│ ├── favicon.ico<br/>
│ ├── index.html<br/>
│ ├── js<br/>
│ ├── nunaliit_custom.js<br/>
│ └── nunaliit_lang.en.js<br/>
├── logs<br/>
│ └── nunaliit.2016-11-25<br/>
├── media<br/>
└── site<br/>
└── views<br/>

As seen in the tree view above, every Nunaliit atlas contains a number of sub-directories which each relate to specific aspects of an atlas. For the purpose of simplicity, this overview will focus on the two directories which new atlas builders spend most of their time in; the docs and htdocs directories. The config, extra, dump, logs, media and site sub-directories will be ignored for the time being but future lessons will provide greater details on these excluded directories.

<b>The Docs Directory: </b>
The docs directory contains documents which are pushed into the CouchDB database used by Nunaliit, and provide much of the structure of how data is viewed, edited and collected in an atlas. When you create a schema, module, layer, import profile, help document, or want to change the appearance of the navigation bar, this is the directory where you will need to work in.

The docs tree view below is of a newly created docs directory, which contains a variety of documents used to created the initial template of an atlas.

<b>Docs Tree Structure:</b>
docs/<br/>
├── approved<br/>
├── help.browsers<br/>
├── help.demo<br/>
├── module.demo<br/>
├── navigation.demo<br/>
├── org.nunaliit.email_template.daily_vetter<br/>
├── org.nunaliit.email_template.form_email<br/>
├── org.nunaliit.email_template.password_recovery<br/>
├── org.nunaliit.email_template.password_reminder<br/>
├── org.nunaliit.email_template.submission_approval<br/>
├── org.nunaliit.email_template.submission_rejection<br/>
├── org.nunaliit.email_template.upload<br/>
├── org.nunaliit.email_template.user_creation<br/>
├── org.nunaliit.user_agreement<br/>
├── public<br/>
├── schema.demo_comment<br/>
├── schema.demo_doc<br/>
└── schema.demo_media<br/>

In order to aid the understanding of what each of these files control in an atlas, the atlas screenshot shown below, describes which documents control which aspects of an atlas’s design.

[[https://github.com/boikle/nunaliit_tutorial/blob/master/media/labelled_atlas_window1.png]]

<b>The Htdocs Directory:</b>

The htdocs directory contains the documents typically found in most web pages, including html, javascript and css files. When you need to edit the appearance of the atlas, add additional javascript libraries, or provide custom functionality, these changes typically occur in the htdocs directory.

<b>Htdocs Tree Structure:</b>
htdocs/<br/>
├── css<br/>
│ └── atlas.css<br/>
├── favicon.ico<br/>
├── index.html<br/>
├── js<br/>
│ └── index.js<br/>
├── nunaliit_custom.js<br/>
└── nunaliit_lang.en.js<br/>

<b>Tips for naming atlas files:</b>
When creating new content in an atlas, consistency between directory names can prevent confusion (and in some cases errors) from arising. When creating a new files in the docs directory, the following format has proven useful.

```<document_type>.<group_name>_<document_name>```

e.g.<br/>
module.testatlas_about<br/>
module.testatlas_map<br/>
schema.testatlas_person<br/>
schema.testatlas_bank<br/>
navigation.testatlas<br/>
help.testatlas_map<br/>
layer.testatlas_banks<br/>

Although you’re not prevented from using your own directory structure, adopting something consistent in format will make identifying atlas content easier.

<b>Tips for editing files: </b>
When editing atlas files, ensure that your text editor is set to utf-8 character encoding when editing and saving files. In some cases, text editors can add special characters or may leave temp files in the directory you’re editing in, so take care when selecting a text editor to edit files.
___

<h1 id="schemas">Schemas</h1>
<h2 id="create_a_schema">Create a Schema</h2>
<h3>What is a schema?: </h3>

A schema provides guidelines for Nunaliit in the creation, editing and viewing of documents. They allow atlas builders a means to define what data to collect and how it should be viewed by the user. However, it’s important to note that how a schema is defined shouldn’t be viewed as hard set rules, but rather suggestions of the type of content expected in a document.

By default each atlas provides a demo document schema, a demo comment schema and a demo media schema. These schemas provide a new atlas builders a place to start testing out the functionality of the atlas right away. However, if you continue to use Nunaliit, you will likely need to build your own schema for a specific project. This tutorial provides the steps for creating your own schemas.

<h3>Designing a schema definition:</h3>

Typically when designing a schema, an atlas builder should first consider what data will be collected, and how to segment it into it’s core components. For example, an atlas which focuses on financial institutions, may contain data on banks, bank staff, bank clients, and transactions. This data can be simplified into three schemas: bank, person, and transaction. Notice that both bank staff and bank clients are merged into a single person schema, since their data will likely contain similar information. See below for an example of the fields needed for these three schemas.

[[https://github.com/boikle/nunaliit_tutorial/blob/master/media/schemadesign.png]]

<h3>Add a schema to the atlas:</h3>

To add a new schema to the atlas, you will need to run the command ‘nunaliit add-schema –id schemaid’ from the root directory of the atlas (similar to how you would run the update or run commands).
<pre> e.g. ../nunaliit2-couch-sdk-2.2.6/bin/nunaliit add-schema --id bank</pre>
This command will create a new schema, which is added to the atlas’ docs folder with the name ‘schema.groupname_schemaid’. Within the new schema’s directory, you will see the required files which define the structure of a schema. Initially these files contain the basic structure of the schema, and will need to be updated to represent the schema design mentioned above.

[[https://github.com/boikle/nunaliit_tutorial/blob/master/media/schemadircontents.png]]

schema.testatlas_bank/<br/>
├── brief.txt<br/>
├── create.json<br/>
├── csvExport.json<br/>
├── definition.json<br/>
├── display.txt<br/>
├── export.json<br/>
├── form.txt<br/>
├── _id.txt<br/>
├── isRootSchema.json<br/>
├── label.txt<br/>
├── name.txt<br/>
├── nunaliit_schema.txt<br/>
├── nunaliit_type.txt<br/>
└── relatedSchemas.json<br/>

Updating the schema’s design can be performed by defining the structure of the schema in the definition.json file. Instructions on how to create defintion.json files, including a complete list of field options, can be found on the <a href="https://github.com/GCRC/nunaliit/wiki/Atlas-Builder-Documentation#schema-definition" target="_blank" rel="noopener">atlas builder wiki pages</a>.

Using the schema designs shown above, I’ve included three examples of the definition files for the bank, person and transaction schemas.

<b>Bank Schema Definition:</b>

```javascript
{
    "group": "testatlas"
    ,"id": "bank"
    ,"label": "Bank"
    ,"relatedSchemas": [ ]
    ,"initialLayers": [ "public" ]
    ,"attributes":[
    {
        "type":"string"
        ,"id":"name"
        ,"label":"Name"
        ,"includedInBrief":true
    }
    ,{
        "type":"string"
        ,"id":"branch_number"
        ,"label":"Branch #"
    }
    ,{
        "type":"string"
        ,"id":"address"
        ,"label":"Address"
        ,"textarea": true
    }
    ,{
        "type":"string"
        ,"id":"phone_number"
        ,"label":"Phone #"
    }
    ,{
        "type": "array"
        ,"elementType":"reference"
        ,"id":"employees"
        ,"label":"Employees"
    }
    ,{
        "type":"checkbox"
        ,"id":"atm"
        ,"label":"ATM location?"
    }
    ]
}
```

<b>Person Schema Definition:</b>
```javascript
{
    "group": "testatlas"
    ,"id": "person"
    ,"label": "Person"
    ,"relatedSchemas": [ ]
    ,"initialLayers": [ ]
    ,"attributes":[
    {
        "type":"string"
        ,"id":"name"
        ,"label":"Name"
        ,"includedInBrief":true
    }
    ,{
        "type":"string"
        ,"id":"address"
        ,"label":"Address"
        ,"textarea": true
    }
    ,{
        "type":"string"
        ,"id":"phone_number"
        ,"label":"Phone #"
    }
    ]
}
```

<b>Transaction Schema Definition:</b>
```javascript
{
    "group": "testatlas"
    ,"id": "transaction"
    ,"label": "Transaction"
    ,"relatedSchemas": [ ]
    ,"initialLayers": [ ]
    ,"attributes":[
    {
        "type": "reference"
        ,"id":"payer"
        ,"label":"Payer"
    }
    ,{
        "type": "reference"
        ,"id":"payee"
        ,"label":"Payee"
    }
    ,{
        "type":"string"
        ,"id":"amount"
        ,"label":"Amount"
    }
    ,{
        "type":"date"
        ,"id":"date"
        ,"label":"Date"
    }
    ,{
        "type":"string"
        ,"id":"details"
        ,"label":"Details"
        ,"textarea": true
    }
    ]
}
```

<h3>Updating Schemas:</h3>
Once the definition.json files are updated with the new schema design structures, you can update the schemas in a number of ways. You can either update each schema individually or you can update all of the schemas at once.

<h3>Update a specific schema:</h3>
<pre> e.g. ../nunaliit2-couch-sdk-2.2.6/bin/nunaliit update-schema --name testatlas_bank</pre>
Note: The name of the schema is typically the groupname_schemaid. If you are unsure of the name of the schema, you should consult the name.txt file within the schema’s directory

<h3>Update all schemas:</h3>
<pre> e.g. ../nunaliit2-couch-sdk-2.2.6/bin/nunaliit update-schema --all</pre>

<h4>Updating the Atlas after updating a schema:</h4>

The update-schema tool updates each of the files in the schema directory with the newly defined schema’s structure. However these changes won’t be seen in the atlas until the atlas it’s self is updated.
<pre> e.g. ../nunaliit2-couch-sdk-2.2.6/bin/nunaliit update</pre>
Following the update of the atlas, you should now be able to use these schemas in your atlas. See a screenshot of the schema form view below.

[[https://github.com/boikle/nunaliit_tutorial/blob/master/media/screenshotofschemadisplay.png]]

<h3>Customizing your schema:</h3>

Using the add-schema and update-schema tools allows for quick creation and updating of schema documents in Nunaliit. However, you are not limited to the use of these tools. You can edit the files in the schema directory, allowing an atlas builder to customize your schema’s design. Note: If you decided to customize a schema, you will likely want to delete your definition.json file from the schema directory to prevent your custom changes being overwritten accidentally with the nunaliit update-schema --all.

___

<h1 id="module">Modules</h1>
<h2 id="create_a_module">Create a module</h2>

Modules provide a means to organize the atlas into related content. They can contain a variety of data, and be presented in numerous formats including the use of dynamic maps, canvases, or if you prefer a simple html page containing traditional content like text and media.

The easiest method to create a new module, is to simply copy an existing module and update the id file. The following tutorial will provide instructions on how to accomplish this task.

<h3>Basic Structure of a Module:</h3>
module.demo/<br/>
├── _id.txt<br/>
├── nunaliit_module<br/>
│ ├── display.json<br/>
│ ├── edit.json<br/>
│ ├── help.json<br/>
│ ├── introduction<br/>
│ │ ├── content<br/>
│ │ │ ├── en.html<br/>
│ │ │ ├── fr.html<br/>
│ │ │ └── nunaliit_type.txt<br/>
│ │ └── type.txt<br/>
│ ├── map.json<br/>
│ └── title.json<br/>
└── nunaliit_schema.txt<br/>

<h3>Copying an existing module:</h3>
Within the docs directory of your atlas, first locate an existing module which you can copy.  Note: If you’ve just created an atlas, a template for a module called module.demo should be available for copying.

To copy an existing module via the terminal, type the following command (Note: the Unix copy command ‘cp’ requires you to add the ‘-r’ recursive option in order to copy the directory and its contents):

```cp -r <the name of the original module directory> <the name of the new module directory>```

e.g. ```cp -r module.demo module.testatlas_map```


Note: If you’re working in a GUI, you can alternatively copy the directory and paste it with a new name in the docs directory, as you would copy any directory on your OS.

<h3>Updating the ID of the new module:</h3>

Following the copying of the module, you should now have two modules with different directory names. However you still need to update the id of the new module, so that its different from the original module it was copied from.

Using a text editor, update the _id.txt file (located within the new module directory) with the new module id. The file will consist of a single line of text containing the id of the module. Using the example above the _id.txt file will contain the text ‘module.demo’ and will need to be updated to something else, such as ‘module.testatlas_map’.

___

<h2 id="update_module_title">Update Module Title</h2>

The title of the module (seen in the <a href="https://offnadir.files.wordpress.com/2016/12/labelled_atlas_window1.png" target="_blank">thin bar beneath the larger navigation bar in the atlas</a>), can easily be updated to any string of text. Within the module’s directory you will find the nunaliit_module directory, which will contains the title.json file that you will need to  update.

<strong>Where to find the title.json file in a module:</strong></br/>
module.demo/<br/>
└──  nunaliit_module<br/>
­&nbsp;&nbsp;&nbsp;&nbsp;└── title.json</br/>

<strong>Example title.json:</strong>

```javascript
{
"nunaliit_type":"localized"
,"en":"Demo Atlas"
,"fr":"Atlas Demo"
}
```

<strong>Updating the title of the module:</strong>

As seen in the example above, the title.json file can contain multiple versions of the module title for different languages. Each version of the title is identified with the language code key (e.g. “en” for English) and corresponding value of the title in that language (e.g. “Demo Atlas”).  If you wish to update the module’s title, simple update the title's text value for each required language used in your atlas (e.g. “en”:”Demo Atlas” could be updated to “en”:”Test Atlas Map”).

Note: If your atlas uses other languages in addition to the default English (en) and French (fr), simply include the language code and corresponding translated title, in the same manner as the en and fr examples above.

___

<h2 id="update_default_module">Update Default Atlas Module</h2>

When accessing your atlas from the root domain (e.g. http://127.0.0.1:8080) it should load a default module. Initially this is set to the demo module but can be updated to a different module within the nunaliit_custom.js file, located in the htdocs directory.

<strong>Location of nunaliit_custom.js file in your atlas:</strong><br/>
atlas/<br/>
└── htdocs<br/>
­&nbsp;&nbsp;&nbsp;&nbsp;└── nunaliit_custom.js<br/>

<strong>Updating nunaliit_custom.js:</strong>

Within the custom service configuration portion of the nunaliit_custom.js file, you should see a line of code which looks like the following;

```javascript
customService.setOption('defaultModuleIdentifier','module.demo');
```

You will notice that the final parameter being passed to the setOption method, states the id of the demo module ‘module.demo’. To change the default module, simply replace the ‘module.demo’ id with the id of the new module you wish to have as the default.