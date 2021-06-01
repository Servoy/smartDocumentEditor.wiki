

### Getting Started

#### Working with documents

#### Customize the Toolbar

#### Mention Tags

#### PDF Export

#### Working with Files/Images

#### Debugging

------

### API reference



------

#### Properties

| Property                  | Type                                  | Summary                                                      |
| ------------------------- | ------------------------------------- | ------------------------------------------------------------ |
| **Attributes**            | Object                                | Standard property for all components. HTML attributes which can be sent to the browser. Simple `name:value` entries |
| **dataProvider**          | DataProvider<String\>                 | Standard property for many components. Binds the contents of the editor to a Data Provider, with data type `String` |
| **editorStyleSheet**      | String                                | Override the default styling of the editor with a Style Sheet reference. |
| **language**              | String                                | The language code that defines which language the editor controls will display. Default is the locale language of the client. |
| **mentionFeeds**          | Array<[MentionFeeds](#mentionfeeds)\> | Defines the mention tags that will be used by the editor.    |
| **overWriteTabForEditor** | Boolean                               | Defines the `TAB` key action in the editor. Default is `true`, meaning the `TAB` key is written in the document. |
| **readOnly**              | Boolean                               | Can be used to lock the editor form receiving input. Default is `false`. |
| **responsiveHeight**      | Number                                | The minimum height of the component. Only applies for a responsive form. |
| **showInspector**         | Boolean                               | This can be used to enable the component inspector in the browser. The user can more easily troubleshoot the component and view the generated markup real-time. Default is `true`. |
| **showToolbar**           | Boolean                               | This setting can be used to toggle the visibility of the toolbar. Default is `true`. |
| **styleClass**            | String                                | Standard property for all components. Enables additional style customization. |
| **toolbarItems**          | Array<[ToolbarItems](#toolbaritems)\> | The items that will be shown in the toolbar.                 |
| **viewType**              | Enum<DOCUMENT\|WEB>                   | This setting changes how the document will be displayed in the editor. The default is `DOCUMENT`, which shows a standard page layout view. This is ideal for printable docs. One can switch to `WEB` to enable a pure web view, where the editor will take up the entire space of its container. This is ideal for in-app use cases, such as comment/activity streams. |
| **visible**               | Boolean                               | Standard property for all components. Toggles the visibility of the component. |



------

#### Event Summary

| Name                                 | Summary                                                      |
| ------------------------------------ | ------------------------------------------------------------ |
| **[onAction](#onready)**             | Standard event for all components to indicate a default action. |
| **[onDataChange](#ondatachange)**    | Standard event for all input controls to indicate that the model has changed. In the case of the editor, this event is invoked when the document contents are changed via the editor. (Unlike other input controls, the user need not lose focus.) |
| **[onError](#onerror)**              | An event to indicate that an unexpected runtime error has happened in the component rendering. This should be used only for debugging purposes. |
| **[onFileUploaded](onfileuploaded)** | Indicates that a file has been uploaded through the component. |
| **[onFocusGained](onfocusgained)**   | Standard event for all input controls to indicate that the component acquired focus. |
| **[onFocusLost](onfocuslost)**       | Standard event for all input controls to indicate that the component lost focus. |
| **[onReady](onReady)**               | Indicates that the component is fully rendered and ready for user input, runtime commands. |



#### Event Details

------

##### onAction

Standard event for all components to indicate a default action. In the case of the editor, the event is invoked if it is clicked while in a `readOnly` state.



#### Methods

#### Custom Types

##### MentionFeeds

##### ToolbarItems

------





Welcome to the smartDocumentEditor wiki!

## Overview

**Table of Contents**

The feature-rich document editing component which can plug into your Servoy application to provid rich editing functionality and so much more!<br/>
In combination with the svyUtils$documentEditor module it offers fields merge and printing functionalities.

# Quick Start

* Place the smartDocumentEditor into your form.
* Initialize the DocumentEditor object by getting a new instance bound to the form's element.
* Add fields into the tagBuilder

```
 var docEditor

 function onLoad(event) {
	// GET NE INSTANCE OF THE DOCUMENT EDITOR
	docEditor = scopes.svyDocEditor.getInstance(elements.smartDoc);
 
	// POPULATE THE TAG FIELDS LIST
	var tagBuilder = docEditor.tagBuilder(datasources.db.example_data.orders.getDataSource());
	tagBuilder.addField('orderid');
	tagBuilder.addField('displayAddressHTML', 'Address');
	tagBuilder.addField('displayOrderDate', 'Order Date');
	tagBuilder.addField('displayShippedDate', 'Shipped Date');
	tagBuilder.addField('displayOrderTotal', 'Total');
	tagBuilder.addField('orders_to_customers.companyname', 'Customer.Company', false);
	tagBuilder.addField('orders_to_order_details.quantity', 'OrderDetails.Quantity');
	tagBuilder.addField('orders_to_order_details.unitprice', 'OrderDetails.Unit Price');
	tagBuilder.addField('orders_to_order_details.subtotal', 'OrderDetails.Subtotal');
	tagBuilder.addField('orders_to_order_details.order_details_to_products.productname', 'Product.Name', false);
  
	// BUILD THE TAG LIST
	tagBuilder.build();
 }
 
```


Replace the tags in document with actual record data. Use the exporter to save the document as PDF.

```
	// MERGE TAGS WITH THE RECORD DATA
	var displayContent = docEditor.mergeTags(record);

 	// GET THE EXPORTER
	var docExporter = docEditor.exporter();
	
	try { // throws an exception if the API key isn't registered.
		var bytes = docExporter.exportToPDF();
		if (bytes) {
			var pdf = plugins.file.createFile('export.pdf');
			plugins.file.writeFile(pdf,bytes);
			plugins.file.openFile(pdf);
		} else {
			plugins.dialogs.showErrorDialog("Print Failed","Sorry cannot print the document.")
		}
	} catch (e) {
		plugins.dialogs.showWarningDialog("Print Failed", "API Key required for export");
	}
```
