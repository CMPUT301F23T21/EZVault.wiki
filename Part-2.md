# Backlog

see Projects

# Mock up

TODO

# Story Board
Link to [Figma] (https://www.figma.com/file/xiKwpXFIKws1C92I6TcyOg/EZGuard-UI?type=design&node-id=0%3A1&mode=design&t=XIdnKUvkpj3LKNeu-1)
TODO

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
    <td>TBD</td>
  </tr>

  <tr>
    <td>Has a description</td>
    <td></td>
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
    <td>Has a list of photographs</td>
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
    <td>TBD</td>
  </tr>

  <tr>
    <td>Keep track of items that are currently selected by the user</td>
    <td></td>
  </tr>

  <tr>
    <td>Apply tags to currently selected items</td>
    <td></td>
  </tr>

  <tr>
    <td>Handle and respond to the addition and deletion of items</td>
    <td></td>
  </tr>

  <tr>
    <td>Notify the item synchronizer to update when<br/> additions/deletions are made to items or item details</td>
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
    <td>TBD</td>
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
    <td>TBD</td>
  </tr>

  <tr>
    <td>Sort items by description</td>
    <td></td>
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
    <td>TBD</td>
  </tr>

  <tr>
    <td>Filter items based on description key words</td>
    <td></td>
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
    <td>TBD</td>
  </tr>

  <tr>
    <td>Synchronize changes to item details with the database</td>
    <td></td>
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
    <td>TBD</td>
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
    <td>TBD</td>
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
    <td>TBD</td>
  </tr>

  <tr>
    <td>Create and keep track of newly created tags</td>
    <td></td>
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
    <td>TBD</td>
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
<!-- CAMERA PROVIDER-->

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
    <td>TBD</td>
  </tr>
</table>

<h3> Still need to think about scanning and other camera related stuff...</h3>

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
    <td>Image</td>
  </tr>
  <tr>
    <td></td>
    <td>Barcode</td>
  </tr>
</table>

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
    <td>Image</td>
  </tr>
</table>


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
</table>

## User

<br/>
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
    <td>TBD</td>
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
    <td>TBD</td>
  </tr>

  <tr>
    <td>Load the user's data from the database</td>
    <td></td>
  </tr>

</table>