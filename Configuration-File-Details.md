Potato is driven by a yaml configuration file. [YAML](https://en.wikipedia.org/wiki/YAML) is a markup language that is _very_ similar to JSON but allows helpful things like comments. If you can write JSON, you can write YAML.


## Sample Annotation YAML outline

Potato's yaml files have a few configuration options. Following is a high-level skeleton of the configuration, which is detailed in parts below.

```
{
    "annotation_task_name": "Simple Likert Scale Example",
    "output_annotation_dir": "annotation_output/simple-likert/",
    "output_annotation_format": "csv", 
    "data_files": [ "data/toy-example.json" ],

    "item_properties": { },  # See Below!

    "user_config": { }, # See Below!
    "user_config_path": "potato/user_config.json",

    "annotation_schemes": [  ], # See Below!

    "html_layout": "templates/examples/plain_layout.html",
    "base_html_template": "templates/base_template.html",
    "header_file": "templates/header.html",

    "alert_time_each_instance": 10000000,
    "site_dir": "potato/templates/",
}
```

The core pieces you as a user will need to pay attention to are `item_properties`, `user_config`, and `annotation_schemes`. If you want to customize the visual layout of your task more, please see the [HTML Layouts](https://github.com/davidjurgens/potato/wiki/HTML-Layouts) wiki.

## High-Level Config Elements

**Required Elements**
| Element | Type | Description |
| --- | --- | --- |
|annotation_task_name | (char) |_Coming soon_|
| user_config | yaml | configuration options for which users are allowed to annotate |
| data_files | (list, string) | File names containing the documents to annotate |
| item_properties | (dict) | Specifies which parts of your item to display see [Item Properties](#Item Properties). |
|output_annotation_dir | directory name | The directory where the annotations will be written |
|output_annotation_format | str | The format the annotations will be written in |
|annotation_schemes | (list, dict) | Specific what kind of annotation task(s) you will use. See [Annotation Schemes](#Annotation Scheme Options) below for details |
|html_template | (char) | The HTML code used to layout your task's annotation |
|header_file | (char) | HTML code used for custom layout (e.g., javascript and CSS) |
|base_html_template | (char) | The core HTML UI code that drives the tool. You probably do not need to modify this. |
|site_dir | (char) | The directory where the fully-render annotation HTML lives |


**Optional Elements**

| Element | Type | Description |
| --- | --- | --- |
|user_state_dir | | |
|state_update_rate | | |
|alert_time_each_instance | (int) | After this number of seconds on a document, the page will pop up an alert to annotators. You can think of this as a way to ensure that annotators aren’t unintentionally spending too much time per document. If you want to disable this feature, enter XX.|
|annotation_codebook_url | (url) | A link to an external URL (e.g., a Google Doc) that contains the details of the annotation codebook or other supplementary materials for the task. Annotators will be able to access this link from the task page. |
|keyword_highlights_file | (char) | .csv file with the following format: XX |

## Item Properties

TODO

## User Config

TODO

## Annotation Scheme Options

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