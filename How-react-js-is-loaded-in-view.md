### Code sample to load grid
```
@section Scripts {
    <script type="text/javascript">
        (function () {
            window.contract.contractList.loadContractList('Contract List', '@User.Claims.Where(c=>c.Type.ToString() == "fullName").ToList()[0].Value','@cdnUrl', @isSysAdmin,@isRepresentative);
        })()
    </script>
}

```