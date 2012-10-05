***

### **Currently this only applies to the fw-sm_control branch!**

***


* Assemble your statemachine with `hbasm -i <hba file> -o <output_file_name> -d <datatype_definition_file_name>`

     Example: `hbasm -i switchonoff.hba -o onoff -d datatypes`
     
     This should create a .cond, .trans und a .dttrans file.
* Upload these files per POST to /sm_post.shtml to your device:
    This can be done using the script sm_upload.sh in hba/examples:

    `upload_sm.sh output_file_name device_ip`

    Example: 

    `upload_sm.sh onoff efef::9876:1234`


    Or manually via curl:

    `curl -6 -X POST --data-binary @output_file_name.cond http://device_ip/sm_post.shtml`

    `curl -6 -X POST --data-binary @output_file_name.trans http://device_ip/sm_post.shtml`

    `curl -6 -X POST --data-binary @output_file_name.dttrans http://device_ip/sm_post.shtml`

    Example:

    `curl -6 -X POST --data-binary @onoff.trans http://device_ip/sm_post.shtml`




