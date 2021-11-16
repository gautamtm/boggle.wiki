### Code sample to load grid in contract index page
```
<div class="row">
    <div class="col">
        <div id="ContractGrid1" class="table-grid table-grid-r">
        </div>
    </div>
</div>

//js script section
@section Scripts {
    <script type="text/javascript">
        (function () {
            window.contract.contractList.loadContractList('Contract List', '@User.Claims.Where(c=>c.Type.ToString() == "fullName").ToList()[0].Value','@cdnUrl', @isSysAdmin,@isRepresentative);
        })()
    </script>
}

```