# Admin page
A quick note:
- Profiles are a set of configs, organisms and their relations that the game reads from the server on startup
- The default profile is read-only, and no changes can be made to it
- The game reads the values from one profile, designated the active profile ((Active) next to the name in dropdown).
- To set a profile to be the active profile, select the profile and click the "SET ACTIVE" button.

## Accessing the admin page
You can get to the admin page by adding /admin after the game url.

- In prod: https://eliopeli-prod.ext.ocp-prod-0.k8s.it.helsinki.fi/admin
- In staging: https://eliopeli-staging.ext.ocp-test-0.k8s.it.helsinki.fi/admin
- If running locally: http://localhost:5173/admin

Log in to the admin page using your password

## Creating a new profile
If you want to make edits to the games configuration, you must first create a new profile. To do so, click the "ADD PROFILE" button on the top left of the screen. Below the profile selector appears a new field, where you can enter the name of the profile. By default, the profiles will be copies of the default profile. If you want to create a copy of a different profile, select that profile, click add profile, and check the "Clone Current" checkbox, to make a copy of that profile.

Now that you have a new profile, make sure it is selected in the profile dropdown menu. If the profile is not the "Default" profile, you can now make changes to various config values and save them.

To have your edits affect the game, make sure the profile you want to take effect is selected on the profile dropdown bar, and then press the "SET ACTIVE" button. This sets the profile to be the one, which config the game will read on startup.


## Adding a new organism
To add a new organism, first make sure that you are on a profile that is not "Default". Create a new profile if no other profiles exist. Make sure the profile you want to add the new organism is selected in the dropdown menu.

Click on the "ORGANISMS" tab below the profile bar to view the organism editor. It features a dropdown menu of all the organism currently in the profile. You can select any one of them, and make edits to their values, but to add a new organism, click on "ADD ORGANISM" button below the dropdown selector. Below the button appears a form, outlined by a dashed line, with empty values, which to fill according to what you want your organism to be. You can also click "Cancel" to get rid of the form.

The fields are:
- **Organism image**: PNG/JPEG/WebP file up to 5Mb in size, and 512x512 in dimension, the image organism will use in the game. A PNG with a transparent background is ideal.
- **ID**: How the organism is referred to in the code itself. General practice is to have it be the organisms name, but in lowercase and spaces replaced by underscores
- **name**: The name of the organism that is displayed in the game itself
- **texture**: how the texture is called in the code, is filled automatically when adding an image
- **default_scale**: what size the organism is when it initially appears in the game
- **growth types**: a list of the ways an organism displays how much HP it has, currently selectable are "grow" and "multiply". "Grow" makes the organism grow or shrink according to it's HP value, "multiply" makes duplicates of the organism appear around it if it's HP increases. You can select one or both depending what you want the organism to do
- **offsetX**: Where the organism will appear  on the X(horizontal) axis relative to the center of the screen. Negative values shift to the left, positive to the right.
- **offsetY**: Where the organism will appear  on the Y(vertical) axis relative to the center of the screen. Negative values shift up, positive down.
- **description**: The description of the organism that appears on the information popup when it is clicked on with the cursor button
- **wikilinks**: Section for links that appear below the description in the info popup below description (can be a link to any website, not just wikipedia). 

Only ID and name are required to add the organism to the profile, but whithout an image, it won't function in the game. The image can of course be added later by selecting the organism from the dropdown menu.

***Now that you have added the new organism, it won't automatically be added to the game.*** Make sure you click the "SAVE" button at the bottom, then navigate to the config tab by clicking "CONFIG" below the profile section. Then, click on the "SPAWN ORDER" tab. This shows a list of organism in the order they spawn in the game. At the bottom, there is a "Add organism" section. Click on it, and it shows a list of organism, that exist on the profile, but haven't yet been added to the spawn order. Select your new organism from there, and then use the arrow buttons on the left to set where in the order the new organism appears. After you are done, make sure to click the "SAVE" button on the bottom, so your changes are applied to the profile.

Now the new organism should appear in the game.

## Deleting an organism

To delete an organism, select the organism you want to delete from the organism dropdown menu in the organism tab. Then click the red "DELETE ORGANIMS" button below the organisms details, above the Outgoing relations section. Confirm the delete and then save your changes at the bottom. All the relations associated with the organism are also automatically deleted, so you won't have to remove then from under other organisms.

#### NOTE!
After deleting the organism, you have to move to the "CONFIG" tab and remove the organism from the "SPAWN ORDER" tab under it. The organism should be highlighted in red. Click the x on the right to remove it from the spawn order. After removing the organism click "SAVE" to make sure the new spawn order is saved. Forgetting to remove the organism from the spawn order will cause the game progression to break since it will try to spawn an organism that doesn't exist.

## Adding relations
First make sure you are not on the "Default" profile. Then navigate to "ORGANISMS" tab using the button below the profile section. The relations are stored are in a way, where each organism contains it's outgoing relations under it( e.g. a positive relation from Acacia to AMF is under Acacia, and vice versa positive relation from AMF to Acacia is under AMF). Another thing to note is that currently only one relation from an organism A can exist to organism B (This means that from acacia, having both a positive and a negative relation/arrow simultaneously to AMF is not possible).

To add a new relation, select the organism you want to the origin of the relation from the dropdown selector, and then scroll down until you see the "ADD RELATION" under the outgoing relations section. Pressing this shows a new form for adding a relation, surrounded by dashed lines. The fields of the form are as follows:

- **Source**: The source of the relation. Cannot be changed and is the current selected organism.
- **Target**: What organism the relation goes to. Clicking it opens a list of available organisms.
- **Value**: Whether the relation is positive or negative. Select either 1 for positive or -1 for negative. While the value 0 is also available, it isn't currently supported, and selecting it will break the progress of the game, since you can't draw a neutral relation.
- **Mult**: How strong the relation is. Defaults to 1. Higher values mean the HP changes applied through this relation are higher, and lower values mean the HP changes are smaller.

Popup Text:
- **Title**: The title of the popup text that appears in the infobox when the relation is drawn or when the relation is clicked with the cursor tool
- **Relation**: What type of relation it is. Generally either "Symbiotic" or "Competitive". Is shown in the infobox
- **Description**: Description of the relation. Appears in the popup infobox.

Only the target and value are needed to be set when adding a relation.

After you have filled the fields you want to, click the "ADD" button. Then, make sure to scroll down and click the save button to save your changes.

## Config section

The config section contains many different sections and different variables. It is not recommended to edit a good chunk of these variables, since they can and will break the game if edited. Below are listed some values, that a user might want to change however.