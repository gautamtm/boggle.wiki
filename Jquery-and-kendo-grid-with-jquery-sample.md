### jQuery in CMS
In the CMS project along with reactjs, jQuery is also used in UI. All jQuery scripts are in cdn.

**Location of jquery script:** ..\Northwind.Web.CDN\wwwroot\js\proj

### Kendo Grid with jquery
Sample: Job Request
View:  ../Views/JobRequest/Index.cshtml
```
 <div class="col-12 mt-3">
        <div id="jobRequestGrid" class="k-table-custom">
        </div>
 </div>

@section Scripts{
    <script src="@cdnUrl/js/proj/JobRequest.js?v=@resourceVersion" class="clause" data-farClauseID="" data-isEditable="true"></script>
}
```
**Script to load grid**
```
function LoadGrids() {
        var searchValue = $("#SearchValue").val() || '';
        var filterBy = $("#ddl-jobStatus option:selected").val();
        var dataUrl = "/JobRequest/Get?SearchValue=" + searchValue + '&sortField=ProjectNumber&sortDirection=asc&additionalFilterValue=' + filterBy;
        $($(gridId)).kendoGrid({
            dataSource: {
                transport: {
                    read: {
                        contentType: "application/json",
                        url: dataUrl,
                        dataType: "json"
                    }
                },
                batch: true,
                sort: {
                    field: 'jobRequestTitle',
                    dir: 'asc'
                },
                schema: {
                    data: "data",
                    total: "total",
                    model: {
                        id: "jobRequestGuid",
                        fields: {
                            jobRequestTitle: { type: "string" },
                            initiatedBy: { type: "string" },
                            jobRequestStatus: { type: "string" },
                            contractReview: { type: "string" },
                            JobRequestControlReview: { type: "string" },
                            JobRequestManagerReview: { type: "string" },
                            JobRequestPrincipalEngineerReview: { type: "string" },
                            accountingReview: { type: "string" }
                            //isActiveStatus: { type: "string" }
                        }
                    }
                },
                serverPaging: true,
                pageSize: 10
            },
            height: 650,
            scrollable: true,
            sortable: true,
            resizable: true,
            dataBound: function () {
                new GridExtention().loadGridMenu($(gridId));
                var totalheader = $(".k-header-column-menu").length;
                $(".k-header-column-menu").each(function (i) {
                    if (i < parseInt(totalheader - 1)) {
                        $(this).remove();
                    }
                });
            },
            columnMenu: false,
            filterable: false,
            pageable: {
                input: true,
                numeric: true
            },
            columns: [
                { selectable: true, width: "35px", locked: false, lockable: true },
                { name: 'open', width: 30, click: open, template: "<div class='gridToolBar'></div>" },
                { field: "jobRequestTitle", title: "Job Request", width: 150 },
                { field: "initiatedBy", title: "Initiated By", width: 150 },
                { field: "jobRequestStatus", title: "Job Request Status", width: 250 },
                { field: "contractReview", title: "Contract Review", width: 150 },
                { field: "projectControlReview", title: "Control Review", width: 150 },
                { field: "projectManagerReview", title: "Manager Review", width: 150 },
                { field: "principalEngineerReview", title: "Principal Engineer Review", width: 150 },
                { field: "accountingReview", title: "Accounting Review", width: 150 },
                //{ field: "isActiveStatus", title: "Status", width: 150 }
            ],
            editable: "",
            progress: false,
            events: [
                {
                    title: "Detail",
                    event: "onClick",
                    icon: 'info',
                    onClick: function (e) {
                        window.location.href = "/JobRequest/Detail/" + e.item.options.data.contractGuid;
                    }
                },
                {
                    title: "Edit",
                    event: "onClick",
                    icon: 'pencil',
                    onClick: function (e) {
                        window.location.href = "/JobRequest/Edit/" + e.item.options.data.contractGuid;
                    }
                },
                {
                    title: "Delete",
                    event: "onDelete",
                    icon: 'delete',
                    onDelete: function (e) {
                        var data = {}
                        data.data = e.item.options.data;
                        var id = e.item.options.data.jobRequestGuid;
                        var ids = [];
                        ids.push(id);
                        Dialog.confirm({
                            text: "Are you sure you want to  delete JobRequest?",
                            title: "Confirm",
                            ok: function (e) {
                                ajaxPost('/JobRequest/Delete', ids);
                                ReloadGrid();
                            },
                            cancel: function (e) {
                            }
                        });
                    }
                },
                {
                    title: "Disable",
                    event: "onDisable",
                    icon: 'cancel',
                    onDisable: function (e) {
                        var data = {}
                        data.data = e.item.options.data;
                        var id = e.item.options.data.jobRequestGuid;
                        var ids = [];
                        ids.push(id);
                        Dialog.confirm({
                            text: "Are you sure you want to  disable JobRequest?",
                            title: "Confirm",
                            ok: function (e) {
                                ajaxPost('/JobRequest/Disable', ids);
                                ReloadGrid();
                            },
                            cancel: function (e) {
                            }
                        });
                    }
                },
                {
                    title: "Enable",
                    event: "onEnable",
                    icon: 'check',
                    onEnable: function (e) {
                        var data = {}
                        data.data = e.item.options.data;
                        var id = e.item.options.data.jobRequestGuid;
                        var ids = [];
                        ids.push(id);
                        Dialog.confirm({
                            text: "Are you sure you want to  enable JobRequest?",
                            title: "Confirm",
                            ok: function (e) {
                                ajaxPost('/JobRequest/Enable', ids);
                                ReloadGrid();
                            },
                            cancel: function (e) {
                            }
                        });
                    }
                }
            ]
        }).data("kendoGrid");

    } // end of grid..

```
