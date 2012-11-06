# Concept: Uploading via hexabus packets

The state machine should be replaceable by using ordinary hexabus packets. The contition, transition and datetime-transition tables must be cut in small parts and transferred individually. A CRC-16 checksum is then computed (as for any hexabus packet). If the packet is valid, it can be written into the EEPROM and the next packet will be requested. If it is invalid, a retransmission is requested.


# The old, broken, ugly way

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




