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
    * Add a json file with your documents to annotate under potato-master/potato/data/. Each element should correspond to one document and have three attributes:
        - **"id":** unique identifier for the document; if you’re calling this field something other than "id", specify that under `item_properties > id_key` in the `config_single.yaml` file
        - **"text":** document’s text, used in annotation; if you’re calling this field something other than "text", specify that under `item_properties > text_key` in the `config_single.yaml` file
        XX SCREENSHOT XX
        - **"annotations": []** (an empty list); don’t change this
    * If you have these in a spreadsheet, you can use the python script below to turn this into a json file. And here’s a sample document (see the narratives_for_annotation.json file for longer list): XX SCREENSHOT XX
    * You can add multiple json files, if XX
