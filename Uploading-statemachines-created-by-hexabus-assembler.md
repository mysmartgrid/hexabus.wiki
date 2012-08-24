***

### **Currently this only applies to the fw-sm_upload branch!**

***


* Assemble your statemachine with `hbasm -i ../../examples/<hba file> -o output_file_name`

     Example: `hbasm -i ../../examples/switchonoff.hba -o onoff`
     
     This should create a .cond, .trans und a .dttrans file.
* Upload these files per POST to /sm_post.shtml to your device:

    Either via curl:

    `curl -6 -X POST --data-binary @output_file_name.cond http://device_ip/sm_post.shtml`

    `curl -6 -X POST --data-binary @output_file_name.trans http://device_ip/sm_post.shtml`

    `curl -6 -X POST --data-binary @output_file_name.dttrans http://device_ip/sm_post.shtml`

    Example:

    `curl -6 -X POST --data-binary @onoff.trans http://device_ip/sm_post.shtml

    Or using the script in hba/examples :

    `upload_sm.sh output_file_name device_ip`

    Example: 

    `upload_sm.sh onoff efef::9876:1234`


