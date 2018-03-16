Welcome to the materials wiki!

https://plnkr.co/edit/FDAAg8gJvsnBKdQzQRaD?p=preview -- resuable errors component

https://plnkr.co/edit/R1ERvqK97HcQjwJymoaT?p=preview  -- readonly form


  /** Whether the number of selected elements matches the total number of rows. */
  isAllSelected() {
    const numSelected = this.selection.selected.length;
    console.log('selected rows ...' + numSelected);
    const numRows = this.dataSource._pageData(this.dataSource.data).length;
     console.log('pageSize ...' + numRows);
    return numSelected === numRows;
  }

  handlePageEvents(event: PageEvent) {
    console.log('handling page events');
    console.log(event);
    const numSelected = this.selection.selected.length;
    this.isAllSelected();
  }

  /** Selects all rows if they are not all selected; otherwise clear selection. */
  masterToggle() {
    console.log('calling masterToggle');
    const data = this.dataSource._pageData(this.dataSource.data);
    this.isAllSelected() ? this.selection.clear() : data.forEach(row => this.selection.select(row));
  }

export const personObject = {
  settlementDate: {
    label: 'Name',
    value: 'Juri',
    type: 'text',
    validation: {
      required: true
    }
  },
  processingDate: {
    label: 'Name',
    value: 'Juri',
    type: 'text',
    validation: {
      required: true
    }
  }
};



<html>
<body>
	<script type="text/javascript">

// sample javascript object
		var sampleObject = {
		country:"Morocco",
		currency:"Moroccan Dirham",
		top4:[
		{city:"casablanca", population: 4.5},
		{city:"Fez", population: 3},
		{city:"Tanzier", population: 2.6},
			],
		democratic: true
		}

var fields  = {
  name: {
    label: 'Name',
    value: 'Juri',
    type: 'text',
    validation: {
      required: true
    }
  },
  age: {
    label: 'Age',
    value: 32,
    type: 'text'
  },
  gender: {
    label: 'Gender',
    value: 'M',
    type: 'radio',
    options: [{ label: 'Male', value: 'M' }, { label: 'Female', value: 'F' }]
  },
  city: {
    label: 'City',
    value: '39010',
    type: 'select',
    options: [
      { label: '(choose one)', value: '' },
      { label: 'Bolzano', value: '39100' },
      { label: 'Meltina', value: '39010' },
      { label: 'Appiano', value: '39057' }
    ],
    validation: {
      required: true
    }
  }
};

var personObject  = {
  settlementDate: {
    label: 'Name',
    value: 'Juri',
    type: 'text',
    validation: {
      required: true
    }
  },
  processingDate: {
    label: 'Name',
    value: 'Juri',
    type: 'text',
    validation: {
      required: true
    }
  }
};

// sample JSON 

var jsonResponse = '{"name":"venkatesh","Age":"20"}';


var response  = '{"uiconfig": [{"key": "settlementDate","label": "Settlement Date","value": "Juri","type": "text","validation": {"required": true}}, {"key": "processingStartDate","label": "Processing Start Date","value": "","type": "text","validation": {"required": true}},{"key": "processingStartDate","label": "Processing Start Date","value": "","type": "select","validation": {"required": true},"options": [{"label": "Male","value": "M"}, {"label": "Female","value": "F"}]}]}';

// (SERIALIZE) -   CONVERTS JAVASCRIPT OBJECT TO JSON.

console.log("(SERIALIZE) - CONVERTS JAVASCRIPT OBJECT TO JSON using JSON.stringify()");
console.log(JSON.stringify(personObject));


// (DESERIALIZE) -  CONVERT  JSON OBJECT TO JAVASCRIPT OBJECT.
console.log("(DESERIALIZE) - CONVERT a JSON TO JAVASCRIPT OBJECT using JSON.parse()");
console.log(JSON.parse(response));

	</script>
</body>

</html>
