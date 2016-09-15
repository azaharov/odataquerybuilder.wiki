# Example
```javascript
var url = 'https://services.odata.org/V4/Northwind/Northwind.svc';
var builder = new Xrm.oData.QueryBuilder(url)
			.setEntity('Orders')
			.setColumns('OrderID,CustomerID,ShipCountry')
			.setExpand('Order_Details')
			.setFilters(new Xrm.oData.FilterInfo({
				filterType: Xrm.oData.FilterTypes.And,
				filterExpressions: [
					"ShipCountry eq 'Sweden'",
					'OrderID lt 10800'
				],
				filters: [
					new Xrm.oData.FilterInfo({
						filterType: Xrm.oData.FilterTypes.Or,
						filterExpressions: [
							"CustomerID eq 'BERGS'",
							'OrderID gt 10700'
						],
						filters: [],
					}),
				]
			}))
			.setOrders([
				new Xrm.oData.OrderColumn({
					column: 'CustomerID',
					order: Xrm.oData.OrderTypes.Asc
				}),
				new Xrm.oData.OrderColumn({
					column: 'OrderID',
					order: Xrm.oData.OrderTypes.Desc
				})
			])
			.setSkip(10)
			.setTop(5);

builder.sendQuery(function(data) {
	for(var i = 0; i < data.value.length; i++) {
		var company = data.value[i];
		for (var prop in company) {
			if (company.hasOwnProperty(prop)) {
				console.log(prop + ': ' + company[prop]);
			}
		}
		console.log('---');
	}
},
function(error) {
	var data = JSON.parse(error.responseText);
	console.error(data.error.message);
});
```
This text you can see in JavaScript console;
```
OrderID: 10384
CustomerID: BERGS
ShipCountry: Sweden
Order_Details: [object Object],[object Object]
---
OrderID: 10280
CustomerID: BERGS
ShipCountry: Sweden
Order_Details: [object Object],[object Object],[object Object]
---
OrderID: 10278
CustomerID: BERGS
ShipCountry: Sweden
Order_Details: [object Object],[object Object],[object Object],[object Object]
---
OrderID: 10774
CustomerID: FOLKO
ShipCountry: Sweden
Order_Details: [object Object],[object Object]
---
OrderID: 10762
CustomerID: FOLKO
ShipCountry: Sweden
Order_Details: [object Object],[object Object],[object Object],[object Object]
---
```