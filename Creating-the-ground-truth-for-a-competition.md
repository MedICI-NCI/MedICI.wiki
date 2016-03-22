Creating the ground truth for a competition starts with adding new fields to the competition configuration (YAML) file. The new fields are called tcia_shared_list and annotators. The tcia_shared_list contains the name of the TCIA shared list that contains Series UIDs of images for which the ground truth will be created. The annotators field contains information about annotators who will be annotating the images. The annotator information contains three fields: their first name, last name and email. The email will be used to send a request for annotating the images. These fields don't have to be final and can be later modified in the competition Edit page after the competition bundle is uploaded to the website. 

The next step is to upload the competition bundle to the MediCI website. After the competition bundle is uploaded an organizer can navigate to the Edit page of the competition and modify the fields. The edit page now has a separate section called "Generating ground truth". This section contains all the fields related to creating the ground truth. The fields that can be modified include changing the name of TCIA shared list, changing the first, last name and email of an annotator, deleting an annotator and adding a new annotator. 

Under the TCIA shared list field a new button is added named "Upload to ePAD" which downloads and parses the TCIA shared list from the TCIA website and extracts Series UIDs of images. The corresponding images are then uploaded from TCIA archive to ePAD and opens an ePAD window for visualization and checking.

In the Edit page of a competition there is another button called "Send emails to all annotators" 


