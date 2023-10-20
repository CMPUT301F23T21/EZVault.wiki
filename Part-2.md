# Backlog

see Projects

# Mock up
![Login_screen](https://github.com/CMPUT301F23T21/EZVault/assets/28428316/2264b558-1bfa-40e4-8616-fd26cc75a230)
![Home Page](https://github.com/CMPUT301F23T21/EZVault/assets/28428316/86234330-cbb1-4fc9-aafe-ce2116514c3d)
![Filter/Sort](https://github.com/CMPUT301F23T21/EZVault/assets/28428316/181c946c-6932-46d9-9be9-7c745e1ce0ef)
![Tags](https://github.com/CMPUT301F23T21/EZVault/assets/28428316/efe4cdd0-48a1-47d4-9294-da59a7f93801)
![Deleting](https://github.com/CMPUT301F23T21/EZVault/assets/28428316/6aaafe4a-5bb8-49a0-a549-44a14246a7f0)



# Story Board
![Arrows!](https://github.com/CMPUT301F23T21/EZVault/assets/28428316/5c76295c-8c26-4013-a185-2a875469e604)


# CRC Cards


## Items
<!-- ITEM -->

<table>
  <tr>
    <th colspan="2">Item</th>
  </tr>

  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>

  <tr>
    <td>Has a date of purchase</td>
    <td>Tag</td>
  </tr>

  <tr>
    <td>Has a description</td>
    <td>Image</td>
  </tr>

  <tr>
    <td>Has a make</td>
    <td></td>
  </tr>

  <tr>
    <td>Has a model</td>
    <td></td>
  </tr>

  <tr>
    <td>Can have a serial number</td>
    <td></td>
  </tr>

  <tr>
    <td>Has an estimated value</td>
    <td></td>
  </tr>

  <tr>
    <td>Has a user comment</td>
    <td></td>
  </tr>

  <tr>
    <td>Has a list of tags</td>
    <td></td>
  </tr>

  <tr>
    <td>Has a list of images</td>
    <td></td>
  </tr>
</table>

<br/>
<!-- ITEM LIST -->

<table>
  <tr>
    <th colspan="2">ItemList</th>
  </tr>

  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>

  <tr>
    <td>Keep track of all user added items</td>
    <td>ItemSync</td>
  </tr>

  <tr>
    <td>Keep track of items that are currently selected by the user</td>
    <td>Tag</td>
  </tr>

  <tr>
    <td>Apply and remove tags to currently selected items</td>
    <td>CameraProvider</td>
  </tr>

  <tr>
    <td>Handle and respond to the addition and deletion of items</td>
    <td>Image</td>
  </tr>

  <tr>
    <td>Notify the item synchronizer to update when<br/> additions/deletions are made to items or item details</td>
    <td></td>
  </tr>

  <tr>
    <td>Apply and remove images to currently selected items</td>
    <td></td>
  </tr>
</table>

<br/>
<!-- LIST APPRAISER-->

<table>
  <tr>
    <th colspan="2">ListAppraiser</th>
  </tr>

  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>

  <tr>
    <td>Generate an estimated value of an entire item list</td>
    <td>ItemList</td>
  </tr>
</table>

<br/>
<!-- ITEM SORTER-->

<table>
  <tr>
    <th colspan="2">ItemSorter</th>
  </tr>

  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>

  <tr>
    <td>Sort items by date of purchase</td>
    <td>ItemList</td>
  </tr>

  <tr>
    <td>Sort items by description</td>
    <td>Tag</td>
  </tr>

  <tr>
    <td>Sort items by make</td>
    <td></td>
  </tr>

  <tr>
    <td>Sort items by estimated value</td>
    <td></td>
  </tr>

  <tr>
    <td>Sort items by tag</td>
    <td></td>
  </tr>
</table>

<br/>
<!-- ITEM FILTER-->

<table>
  <tr>
    <th colspan="2">ItemFilter</th>
  </tr>

  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>

  <tr>
    <td>Filter items based on date range</td>
    <td>ItemList</td>
  </tr>

  <tr>
    <td>Filter items based on description key words</td>
    <td>Tag</td>
  </tr>

  <tr>
    <td>Filter items based on make</td>
    <td></td>
  </tr>

  <tr>
    <td>Filter items based on tag</td>
    <td></td>
  </tr>
</table>

<br/>
<!-- ITEM SYNC-->

<table>
  <tr>
    <th colspan="2">ItemSync</th>
  </tr>

  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>

  <tr>
    <td>Synchronize additions and deletions to item list with the database</td>
    <td>ItemList</td>
  </tr>

  <tr>
    <td>Synchronize changes to item details with the database</td>
    <td>Image</td>
  </tr>

  <tr>
    <td></td>
    <td>Tag</td>
  </tr>

  <tr>
    <td></td>
    <td>UserData</td>
  </tr>
</table>

## Tags
<!-- Tag -->

<table>
  <tr>
    <th colspan="2">Tag</th>
  </tr>

  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>

  <tr>
    <td>Has an identifier</td>
    <td></td>
  </tr>
</table>

<br/>
<!-- TAG SYNC-->

<table>
  <tr>
    <th colspan="2">TagSync</th>
  </tr>

  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>

  <tr>
    <td>Synchronize tag additions and deletions with database</td>
    <td>Tag</td>
  </tr>
  <tr>
    <td></td>
    <td>TagManager</td>
  </tr>
  <tr>
    <td></td>
    <td>UserData</td>
  </tr>

</table>

<br/>
<!-- TAG MANAGER-->

<table>
  <tr>
    <th colspan="2">TagManager</th>
  </tr>

  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>

  <tr>
    <td>Keep track of all user created tags</td>
    <td>Tag</td>
  </tr>

  <tr>
    <td>Create and keep track of newly created tags</td>
    <td>TagSync</td>
  </tr>

  <tr>
    <td>Delete tags</td>
    <td></td>
  </tr>

  <tr>
    <td>Notify tag database to update on additions/deletions to tags</td>
    <td></td>
  </tr>
</table>

## Camera

<!-- CAMERA PROVIDER-->

<table>
  <tr>
    <th colspan="2">CameraProvider</th>
  </tr>

  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>

  <tr>
    <td>Check to make sure camera is supported on device</td>
    <td>Image</td>
  </tr>

  <tr>
    <td>Offer access to the device's camera for other components to utilize</td>
    <td></td>
  </tr>

  <tr>
    <td>Expose the camera's current frame</td>
    <td></td>
  </tr>

  <tr>
    <td>Capture an image of the camera's current frame</td>
    <td></td>
  </tr>
</table>

<br/>
<!-- IMAGE-->

<table>
  <tr>
    <th colspan="2">Image</th>
  </tr>

  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>

  <tr>
    <td>Has serializable byte data of a camera capture</td>
    <td></td>
  </tr>
</table>

<br/>
<!-- Barcode -->

<table>
  <tr>
    <th colspan="2">Barcode</th>
  </tr>
  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>

  <tr>
    <td>Stores barcode data</td>
    <td></td>
  </tr>
</table>

<br/>
<!-- BARCODE SCANNER -->

<table>
  <tr>
    <th colspan="2">BarcodeScanner</th>
  </tr>

  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>

  <tr>
    <td>Scans for barcodes from an image</td>
    <td>CameraProvider</td>
  </tr>
  <tr>
    <td></td>
    <td>Image</td>
  </tr>
  <tr>
    <td></td>
    <td>Barcode</td>
  </tr>
</table>

<br/>
<!-- SERIAL NUMBER SCANNER-->

<table>
  <tr>
    <th colspan="2">SerialNumberScanner</th>
  </tr>

  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>

  <tr>
    <td>Scans for serial numbers from an image</td>
    <td>CameraProvider</td>
  </tr>
  <tr>
    <td>Updates the serial number for an item if it is valid</td>
    <td>Image</td>
  </tr>
  <tr>
    <td></td>
    <td>Item</td>
  </tr>
</table>

<br/>
<!-- BarcodeLookup -->

<table>
  <tr>
    <th colspan="2">BarcodeLookup</th>
  </tr>

  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>

  <tr>
    <td>Looks up information on an item based on barcode</td>
    <td>Barcode</td>
  </tr>
  <tr>
    <td></td>
    <td>ItemList</td>
  </tr>
</table>

## User

<!-- USER CREATE-->

<table>
  <tr>
    <th colspan="2">UserCreate</th>
  </tr>

  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>

  <tr>
    <td>Allow user to choose a unique name</td>
    <td>UserData</td>
  </tr>

  <tr>
    <td>Make sure user's name isn't taken</td>
    <td></td>
  </tr>

  <tr>
    <td>Assign user a unique identifier</td>
    <td></td>
  </tr>

  <tr>
    <td>Add the new user to the database</td>
    <td></td>
  </tr>

</table>

<br/>
<!-- USER LOGIN-->

<table>
  <tr>
    <th colspan="2">UserLogin</th>
  </tr>

  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>

  <tr>
    <td>Verify that the user has an account</td>
    <td>UserData</td>
  </tr>

  <tr>
    <td>Perform login sequence for valid users</td>
    <td></td>
  </tr>

</table>

<br/>
<!-- USER UPDATE-->

<table>
  <tr>
    <th colspan="2">UserUpdate</th>
  </tr>

  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>

  <tr>
    <td>Allow for the user to update their username</td>
    <td>UserData</td>
  </tr>

  <tr>
    <td>Allow for the user to update their password</td>
    <td></td>
  </tr>

</table>

<br/>
<!-- USER DATA-->

<table>
  <tr>
    <th colspan="2">UserData</th>
  </tr>

  <tr>
    <th>Responsibilities</th>
    <th>Collaborators</th>
  </tr>

  <tr>
    <td>Access the user's username from the database</td>
    <td>Item</td>
  </tr>

  <tr>
    <td>Access the user's items database</td>
    <td>Tag</td>
  </tr>

  <tr>
    <td>Access the user's tags from database</td>
    <td>Image</td>
  </tr>

  <tr>
    <td>Access the user's images from database</td>
    <td></td>
  </tr>

</table>