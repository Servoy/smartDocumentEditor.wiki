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
