### Rendering KendoGrid with attribute and their purpose in react component

```
ReactDOM.render(<KendoGrid

printTitle=”Group List” - This is used as title of PDF

printBy=”User name” - This is used as printed by in PDF

showSearchBox={true}  - This is evaluated to show/hide search text box in grid.

dataURL="/IAM/Group/GroupList" – Data will be fetched from this URL. Pagination will be applied internally by GridDataLoad component.

fieldUrl="/GridFields/Group" – This is used to get all fields from database and render grid according to settings on each field.

exportFieldUrl="/Export/Group" – This is used to get all fields for PDF or Excel export.

identityField="groupGuid" – This will be uniqueid field for each row. Which will be the parameter for details/edit/delete screens.

rowMenus={groupRowMenu} – This will renders the menu for each row.

gridMenu={groupGridMenu} 

addRecord={groupAddButton} 

advancedSearchEntity={["Group"]} 

gridWidth={document.getElementById("groupGrid").clientWidth} 

parent="groupGrid" />, document.getElementById("groupGrid"));
``` 

### Grid Row Menu Configuration
let groupRowMenu = [

        {
            text: "Manage User(s) and Permission", resource: 'Admin', resourceAction: 'List', icon: "plus", action: (data: any, grid: any) => { 
                window.location = "/IAM/Group/Details/" + data.dataItem.groupGuid

            }
        },
        {
            text: "Edit", icon: "pencil", resource: 'Admin', resourceAction: 'List', action: (data: any, grid: any) => {
                let editView = {
                    text: "Edit 'Group'",
                    getUrl: "/IAM/Group/Edit/" + data.dataItem.groupGuid,
                    postUrl: "/IAM/Group/Edit",
                    method: 'post',
                    buttons: [
                        { primary: true, requireValidation: true, text: "Save", action: (e: any, o: any) => { groupPermissionView.onSubmit() } },
                        { primary: false, requireValidation: false, text: "Cancel", action: (e: any, o: any) => { } }
                    ],
                    redirect: false,
                    updateView: true,
                    action: function (data: any) {

                    }
                }
                let g: KendoGrid = grid;
                grid.openSubmittableForm(editView)
            }
        },
        {
            text: "Delete", icon: "delete", resource: 'Admin', resourceAction: 'List', action: (data: any, grid: any) => {
                let deleteView = {
                    text: "Delete Confirmation",
                    getUrl: "/IAM/Group/Delete/" + data.dataItem.groupGuid,
                    postUrl: "/IAM/Group/Delete",
                    method: 'post',
                    buttons: [
                        { primary: true, requireValidation: true, text: "Yes", action: (e: any, o: any) => { } },
                        { text: "No", action: (e: any, o: any) => { } }
                    ],
                    redirect: false,
                    updateView: true,
                    action: function (data: any) {

                    }
                }
                grid.openSubmittableForm(deleteView);
            }
        }
    ];


### Grid Menu Configuration
```
let groupGridMenu = [

        { text: 'Export to PDF', resource: 'Admin', resourceAction: 'List', icon: 'pdf', action: (data: any, grid: any) => { grid.exportToPDF() } },
        { text: 'Export to Excel', resource: 'Admin', resourceAction: 'List', icon: 'excel', action: (data: any, grid: any) => { grid.exportToExcel() } },
        {
            text: 'Delete Groups', resource: 'Admin', resourceAction: 'List', icon: 'delete', action: (data: any, grid: any) => {
                grid.getSelectedItems((items: any[]) => {
                    if (items.length > 0) {
                        let deleteMassView = {
                            text: "Delete Confirmation",
                            getUrl: "/IAM/Group/DeleteBatch",
                            postData: items,
                            getMethod: 'post',
                            postUrl: "/IAM/Group/DeleteBatchPost",
                            method: 'post',
                            buttons: [
                                { primary: true, requireValidation: true, text: "Yes", action: (e: any, o: any) => { } },
                                { text: "No", action: (e: any, o: any) => { } }
                            ],
                            redirect: false,
                            updateView: true,
                            action: function (data: any) {

                            }
                        }
                        grid.openSubmittableForm(deleteMassView);
                    }
                    else {
                        window.Dialog.alert("Please select group/groups first to delete.")
                    }
                });

            }
        }
    ];
```

### Grid Other Buttons configuration
```
let groupAddButton = {
        resource: 'Admin',
        resourceAction: 'List',
        text: "Add Group",
        icon: "plus-sm",
        getUrl: "/IAM/Group/Add",
        postUrl: "/IAM/Group/Add",
        method: 'post',
        redirect: false,
        buttons: [
            { primary: true, requireValidation: true, text: "Save", action: (e: any, o: any) => { } },
            { primary: false, requireValidation: true, saveAndNew: true, text: "Save And New", action: (e: any, o: any) => { } },
            { primary: true, text: "Cancel", action: (e: any, o: any) => { } },
        ],
        updateView: true,
        action: function (data: any) {

        }
    }
```
### Grid Switch Button Configuration:
```
var switchButton = {
        onLabel: "Hide Task Orders",
        offLabel: "Show Task Orders",
        checked: false,
        action: (status: any) => {
            if (status === true) {
                openContractWithTaskOrder();
            }
            else {
                openContractOnly();
            }
        }
    }
```

### Grid Component Execution Flow:
> Constructor – Line 141

> ComponentWillMount: Used to prevent calling APIs more than once. This was article on this
Due to the fact that JavaScript events are async, when you make an API call, the browser continues to do other work while the call is still in motion. With React, while a component is rendering it doesn’t wait for componentWillMount() to finish, so the component continues to render. – Line 543

> componentDidMount : Line 547
Following actions are doing under this event

* Resize the grid in respect to its parent
* Evaluate and Prepare Add-Record button. Buttons are multi-dimensional. It mean, multiple buttons can have multiple child buttons.
* Evaluate and prepare Grid Menu
* Evaluate and prepare Row Menu and evaluate authorization to the button.
* Load and Evaluates all fields for Grid, default visibility vs Available Fields and search fields.
* Initiate GridDataLoader to load Griddata.

> Render – Line 2119

 * renderFields(): this is the important function to evaluate and render fields according to type, format and functionality like navigation link, or dialog for add edit etc

* renderDialog(): renders other dialogs for add/edit/delete confirmation etc.
* renderSearch and advanced Search()

> Export PDF – downloadPDF() – Line 1311
> Export Excel – downloadExcel() – Line 1477


