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

https://stackblitz.com/edit/angular-snackbar?file=app%2Fapp.component.ts
