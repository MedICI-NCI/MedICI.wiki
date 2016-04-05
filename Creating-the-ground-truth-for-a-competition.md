Creating the ground truth for a competition starts with adding new fields to the competition configuration YAML file. The new fields are called tcia_shared_list and annotators. The tcia_shared_list field contains the name of the TCIA shared list. This list contains Series UIDs of images stored in the TCIA archive that will be used in a competition.  The annotators field contains information about annotators who will be annotating the images. The annotator information contains three fields: their first name, last name and email. The email will be used to send a request to login to ePAD and annotate the images. After the competition bundle is uploaded to the website these fields can be modified later on the competition Edit page. Here is an example of YAML file that contains the TCIA shared list and anotators information:

```
tcia_shared_list: my_tcia_list
annotators:
    1:
        first_name: John
        last_name: Doe
        email: john_doe@example.com

    2:  
        first_name: Jane
        last_name: Doe
        email: jane_doe@example.com
    3:  
        first_name: John
        last_name: Smith
        email: john_smith@example.com
```

The next step is to upload the competition bundle to the MediCI website. After the competition bundle is uploaded an organizer can navigate to the Edit page of the competition and modify the fields. The edit page now has a separate section called "Generating ground truth". This section contains all the fields related to creating the ground truth. The fields that can be modified include changing the name of TCIA shared list, changing the first, last name and email of an annotator, deleting an annotator and adding a new annotator. 

Under the TCIA shared list field a new button is added named "Upload to ePAD" which downloads and parses the TCIA shared list from the TCIA website and extracts Series UIDs of images. The corresponding images are then uploaded from TCIA archive to ePAD and opens an ePAD window for visualization and checking.

In the Edit page of a competition under the Annotators field there is another button called "Send email to all annotators". Clicking on this button will send an email to all annotators. The email contains a link to ePAD, ePAD with images downloaded from TCIA, ePAD credentials and a request to follow the link. Annotators follow the link, log on the ePAD with provided credentials and make annotations. 

