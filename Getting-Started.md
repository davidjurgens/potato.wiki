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
    - **"id":** unique identifier for the document; if you’re calling this field something other than "id", specify that under `item_properties > id_key` in the `config_single.yaml` file
    - **"text":** document’s text, used in annotation; if you’re calling this field something other than "text", specify that under `item_properties > text_key` in the `config_single.yaml` file
        XX SCREENSHOT XX
    - **"annotations": []** (an empty list); don’t change this
* If you have these in a spreadsheet, you can use this sample python [script](https://github.com/davidjurgens/potato/wiki/Configuration-Details#script-put-documents-from-spreadsheet-into-json) to turn this into a json file. And here’s a sample document (see the narratives_for_annotation.json file for longer list): XX SCREENSHOT XX
* You can add multiple json files, if XX

### HTML Templates:
_Coming soon!_

### Settings:

* Open and edit the `potato-master/config/config_single.yaml` (I was able to do this using a simple text editor). 
    - Note: If you want to copy/rename the `config_single.yaml` file, that’s fine. It’s highlighted everywhere it gets used, so just update the filename in future commands. 
* Things you’ll need to update (see XX table XX for details):
    - Add **names of the annotators** who can access your annotation task (modify users element)
    - Specify the json file with the **documents** to be annotated, from [prior step](#documents) (modify _data_files_ and _item_properties_ elements)
    - Specify the **html templates and settings** to use in the GUI, from [prior step](#html-templates) (modify _html_template_, _header_file_, _site_file_, _site_dir_, _annotation_task_name_, and _alert_time_each_instance elements_)
    - Specify the **codes and keywords** annotators should apply to the data, along with any restrictions on their use (modify _annotation_schemes_, _keyword_highlights_file_, and _annotation_codebook_url_ elements)
    - Specify where to store **outputs** (modify _user_state_dir_ and _server_name_ elements)


