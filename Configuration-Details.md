For the purposes of this section, we’ll assume we’re using a `uniqname` to use the `server_name` server, and that you’re running potato on the server’s port `8000`. You should switch out your uniqname and use a different server name (bagel, burger, pizza, taco) and port numbers as needed - all you need to do is change these parts of the commands below accordingly for this to work!

## Script: Put Documents from Spreadsheet into json

Let’s say you have the documents you want to annotate in a csv file. You can use the following python script to turn that csv file into the json file (narratives_for_annotation.json above) that potato will read in for annotation. The parts of the script you’ll need to edit (mostly file paths) are highlighted in pink (`path_to_csv_file`, `path_to_potato`, `id`, `text`).

Some notes about the csv file you’re creating:
* You’ll want each row of your csv file to contain a different document; 
* One column should have a unique identifier for the document (e.g., numbers 0 - n)
* Another column should have the document’s text that annotators will read. 
* If you’re running this script on the server and your csv file is on your laptop, you can use the `scp` command to move the csv file to the server. 

```` python
import json
import pandas as pd

# read in the csv file containing documents 
## each row corresponds to a different document to annotate
## the spreadsheet has at least two columns: one for the document's unique identifier, one for the text of the document
raw_data = pd.read_csv("path_to_csv_file").fillna('')
id_key = "id" # name of the column in the spreadsheet contains the unique identifier
text_key = "text" # name of the column in the spreadsheet that contains the text 

# create a new empty file to put your json into
data_file="/path_to_potato/potato-master/potato/data/narratives_for_annotation.json"
with open(data_file, 'w') as outfile:
    pass

# go through each row of your spreadsheet and add the id/text to the json file one at a time
for i in range(raw_data.shape[0]):
    item = {"id": str(raw_data[id_key].iloc[i]), #id should be a string
            "text": raw_data[text_key].iloc[i], 
            "annotations": []}
with open(data_file, 'a') as outfile:
         json.dump(item, outfile)
         outfile.write('\n')
````

## Sample Annotation JSON
_Coming soon_

## config_single.yaml Elements

| Element | Type | Description |
| --- | --- | --- |
| users | (list, dict) | first and last names of annotators who can access the file (including yourself) + assign each person a unique id -- note that one can only access your annotation task by entering one of the names on this list, so be sure to add anyone whom you want to give access. Sample: `` test`` |
| data_files | (list, char) | filenames containing the documents to annotate (this is the file you created in the prior step). Sample: XX |
| item_properties | (dict) | Specify what you called the document unique identifier and text in the json annotation file; default is “id” and “text,” respectively. Sample: XX |
|html_template | (char) |_Coming soon_|
|header_file | (char) |_Coming soon_|
|site_file | (char) |_Coming soon_|
|site_dir | (char) |_Coming soon_|
|annotation_task_name | (char) |_Coming soon_|
|alert_time_each_instance | (int) | After this number of seconds on a document, the page will pop up an alert to annotators. You can think of this as a way to ensure that annotators aren’t unintentionally spending too much time per document. If you want to disable this feature, enter XX.|
|annotation_schemes | (list, dict) | See [table](#annotation_schemes-options) below for format |
|annotation_codebook_url | (url) | A link to an external URL (e.g., a Google Doc) that contains the details of the annotation codebook or other supplementary materials for the task. Annotators will be able to access this link from the task page. |
|keyword_highlights_file | (char) | .csv file with the following format: XX |
|user_state_dir | | |
|server_name | | |
|port | | |
|output_dir | | |
|state_update_rate | | |




## annotation_schemes Options

| Element | Type | Description |
| --- | --- | --- |
|annotation_type | char | Options: * "multiselect" * "radio" * "text" |
|single_select | bool | Options:* “True”: * “False”: If unspecified, default is “False”|
|name| char | |
|labels| list (dict) | |

Labels 

| Element | Type | Description |
| --- | --- | --- |
|name | char | |
|tooltip | char | |
|tooltip_html | char (filepath) | |
|video_as_label | | _Coming soon_|
|videopath | char (filepath) | _Coming soon_|
|key_value | char | |
|exclude_other | bool | Options: *“True”:  * “False”: If unspecified, default is “False” |


### Example:
````
    "annotation_schemes": [
        {
            "annotation_type": "multiselect",             #annotators can select one or more of the following options
            "name": "Dimension 1",                        #value displayed to annotator as the question header
            "labels": [

                { "name": "Option 1",                     #value displayed to annotator for this option
                  "tooltip": "option 1 help text",        #plain text tooltip on hover
                  "key_value": '1'                        #if the annotator presses 1, this option will be selected
                },
                { "name": "Option 2",
                  "tooltip_html": "tooltips/opt2.html",   #rich text tooltip on hover, specified in opt2.html file
                  "key_value": '2'
                },
                { "name": "Option 3",
                  "tooltip": "option 3 help text",
                  "video_as_label": "True"                 #for option 3, display a video in addition to the label text and tooltip
                  "videopath": "videos/d1l3_video.mp4"     #video is stored in a folder called "videos" inside the potato-master folder
                  "key_value": '3'
                },
                { "name": "None",
                  "tooltip": "This is not a good text sample or nothing applies here",
                  "exclude_other": "True",                #this label will be used exclusively with other labels
                  "key_value": 'None'                     #shortkey is disallowed for this category
                }
            ]

        },
        {
            "annotation_type": "multiselect",
            "single_select":"True",                       #annotators can select only one of following options  
            "name": "Dimension 2",
            "labels": [
                {
                   "name": "Option a",
                   "tooltip": "option a help text",
                   "key_value": 'a'
                },
                {
                  "name": "Option b",
                  "tooltip": "option b help text",
                   "key_value": 'b'
                }
            ]

        }
    ],
````