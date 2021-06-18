For the purposes of this section, we’ll assume we’re using a `uniqname` to use the `server_name` server, and that you’re running potato on the server’s port `8000`. You should switch out your uniqname and use a different server name (bagel, burger, pizza, taco) and port numbers as needed - all you need to do is change these parts of the commands below accordingly for this to work!

## Step 0: Download the potato-master folder from Github

* Option 1: Download the folder directly from Github (Code > Download Zip)
XX SCREENSHOT XX
* Option 2: Use terminal to clone the repository to your system (follow Github’s instructions)
    - Type `git clone https://github.com/davidjurgens/potato.git`
    - Unzip the folder and move or copy it to the desired location
        - You can do this using terminal: 
            - Move folder (may need more permissions): `mv current_path_to_folder/potato-master/ desired_path_to_folder/`
            - Copy folder: `cp -r current_path_to_folder/potato-master/ desired_path_to_folder/`
            - Copy folder from your laptop to the servers: `scp -r current_path_to_folder/potato-master/ uniqname@server_name.si.umich.edu:desired_path_to_folder/`

## Step 1: Set up your annotations

### Documents:

* Add a json file with your documents to annotate under `potato-master/potato/data/`. Each element should correspond to one document and have three attributes:
    - **"id":** unique identifier for the document. _This has to be formatted as a string._ If you’re calling this field something other than "id", specify that under `item_properties > id_key` in the `config_single.yaml` file.
    - **"text":** document’s text, used in annotation. If you’re calling this field something other than "text", specify that under `item_properties > text_key` in the `config_single.yaml` file.
        XX SCREENSHOT XX
    - **"annotations": []** (an empty list); don’t change this
* If you have these in a spreadsheet, you can use this sample python [script](https://github.com/davidjurgens/potato/wiki/Configuration-Details#script-put-documents-from-spreadsheet-into-json) to turn this into a json file. And here’s a sample document (see the narratives_for_annotation.json file for longer list): XX SCREENSHOT XX
* You can add multiple json files, if XX

### HTML Templates:
_Coming soon!_

### Settings:

* Open and edit the `potato-master/config/config_single.yaml` (I was able to do this using a simple text editor). 
    - Note: If you want to copy/rename the `config_single.yaml` file, that’s fine. It’s highlighted everywhere it gets used, so just update the filename in future commands. 
* Things you’ll need to update (see [table](https://github.com/davidjurgens/potato/wiki/Configuration-Details#config_singleyaml-elements) for details):
    - Add **names of the annotators** who can access your annotation task (modify users element)
        - Soon: can enter annotators on task setup instead of in the configuration file!
    - Specify the json file with the **documents** to be annotated, from [prior step](#documents) (modify _data_files_ and _item_properties_ elements)
    - Specify the **html templates and settings** to use in the GUI, from [prior step](#html-templates) (modify _html_template_, _header_file_, _site_file_, _site_dir_, _annotation_task_name_, and _alert_time_each_instance elements_)
    - Specify the **codes and keywords** annotators should apply to the data, along with any restrictions on their use (modify _annotation_schemes_, _keyword_highlights_file_, and _annotation_codebook_url_ elements)
    - Specify where to store **outputs** (modify _user_state_dir_ and _server_name_ elements)

## Step 2: Launch Potato
* If you want to run potato on the Blablablab servers, connect to UM’s VPN and login to the server you’re using. See [Getting Started](https://docs.google.com/document/d/1ksLeEfZf_a3dX6Qb8Rh1RIU9m2BRzzSbACWlXvA1pPo/edit#heading=h.g9q21hysxnpt) in the Blablablab handbook for details.
    - If you start potato on the servers, all of your annotators will need to be connected to UM’s VPN in order to access your annotation task. 
    - However, the benefit of running the task from the server is that anyone on the UM VPN should be able to access it via the same URL. This is useful if you have multiple annotators.
    - Note: You can also do this on your own personal computer, in which case you don’t need the VPN; however, you’ll only be able to access the annotations from that laptop.
* Start a new screen, using terminal:
    - Open terminal, login to the server if needed, and type `screen`
    - It may have you read through some terms - press space a few times until you land on an empty page
    - Note: this ensures that you will be able to continue to access the annotation url for as long as you want
XX SCREENSHOT XX
* Kick off a session for your annotations, using terminal:
    - Change directory so you’re in the potato-master folder (wherever you put it when [downloading](#step-0-download-the-potato-master-folder-from-github)): `cd path_to_folder/potato-master/` 
    - Launch potato: `python3 potato/flask_server.py config/config_single.yaml`
        - Soon changing to: `python -m potato config/config_single.yaml`
    - Possible errors and what to do:
        - `Error: ModuleNotFoundError: No module named lib_name'`
            - Cause: generally these are python libraries that haven’t been installed on your machine yet
            - Solution: if you have sufficient permissions on your laptop, install the library by typing in terminal pip install lib_name or pip3 install lib_name
        - `Error: OSError: [Errno 98] Address already in use`
            - Cause: this is generally because the port potato is trying to attach to (8000 by default) is already in use
            - Solution: specify which port to use in your command to launch potato: `python3 potato/flask_server.py config/config_single.yaml -- port 8000`
                - You can change from 8000 to something else
                - You may need to try a few port numbers before you find one that’s free; try larger numbers first, since the system usually allocates ports from smallest to largest
* Towards the bottom of the output, it will give you the port potato is on - in this case, `8000`.
XX SCREENSHOT XX
* On any laptop, open your preferred browser (e.g., Chrome) and connect to this port by navigating to the appropriate URL. 
    - On your laptop: `http://localhost:8000`
    - On the servers: `http://server_name.si.umich.edu:8000`
        - Note: You’ll need to be connected to UM’s VPN in order to access potato on the servers. However, the benefit of running the task from the server is that anyone on the UM VPN should be able to access this URL and, if you’ve added their name to the users list, contribute to the annotations. This is useful if you have multiple annotators.
* Keep your annotation task alive by detaching from the screen by clicking `Ctrl + a then d`. The annotation tool will remain alive (meaning you can return to it via the URL in the prior bullet) as long as the server is running and you haven’t [killed the screen](#step-4-end-the-session).
    - Note: when you detach, it’ll show you the name of the screen — which you’ll use to reconnect to the screen in the future. 
XX SCREENSHOT XX
    - You shouldn’t ever need to return to the screen to keep using potato. However, if you want to reopen the screen, login to the server and type `screen -r name_of_screen`
    - If you’ve forgotten the screen name from the prior step, you can type `screen -x` to see a list of screens you have running.




## Step 3: Annotate Data
* On any laptop, open your preferred browser (e.g., Chrome) navigate to the URL from the prior step. 
    - On your laptop: `http://localhost:8000`
    - On the servers: `http://curry.si.umich.edu:8000`
         - Note: You’ll need to be connected to UM’s VPN in order to access potato on the servers. However, the benefit of running the task from the server is that anyone on the UM VPN should be able to access this URL and, if you’ve added their name to the users list, contribute to the annotations. This is useful if you have multiple annotators.
* Enter your first and last name on the first page, when prompted. Remember, only the names you specified in the `config_single.yaml` file will take you to the next page. 
    - Soon: can enter annotators on task setup instead of in the configuration file!
XX SCREENSHOT XX
* XX Coming Soon: list of features, output format

## Step 4: End the Session
* Once you’re done with the annotations, you can kill the screen, which will kill potato. This is necessary to release the port you were using.
    - Open terminal and login to the server if you are running potato there
    - Type `screen -X -S name_of_screen kill`
         - If you’ve forgotten the screen name from launching potato, you can type `screen -x` to see a list of screens you have running.
