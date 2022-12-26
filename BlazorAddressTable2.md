# Address Table Stage 2
The original address table just displayed the list of addresses as a table.  In stage 2 a Blazor EditForm<> has been used to provide inline Create, Edit and Delete without needing separate pages or a page refresh.  

The blue edit buttons take the user to a separate AdddressUpsert page for add or edit.  The green buttons add or edit in this page.

[The Blazor Source Code is found here!](https://github.com/sambaker149/BlazorShoes/tree/shoes)
## Final AddressTable
![Address Table Version 2](https://github.com/BNU-550/WebApps21/blob/main/images/Blazor%20Address%20Table%203.png)

## Adding New Address
This is done using a Blazor <EditForm>, notice that DataAnnotations are enforced and there is a summary of any validation errors.

```html
<EditForm Model="@address" OnValidSubmit="@AddAddress">

    <h2 class="mb-3">Add New Addresses</h2>

    <DataAnnotationsValidator />
    <ValidationSummary />

    <button type="submit" class="btn btn-success">Add New Address</button>

    <table class="table table-bordered">
        <thead>
            <tr>
                <th style="width:100px;">House No</th>
                <th>House Name</th>
                <th>Road Name</th>
                <th>Town</th>
                <th>Postcode</th>
            </tr>
        </thead>
        <tbody>
            <tr>
                <td style="width:100px;">
                    <InputNumber @bind-Value="address.HouseNumber" class="form-control" />
                </td>
                <td>
                    <InputText @bind-Value="address.HouseName" class="form-control" />
                </td>
                <td>
                    <InputText @bind-Value="address.RoadName" class="form-control" />
                </td>
                <td>
                    <InputText @bind-Value="address.PostTown" class="form-control" />
                </td>
                <td>
                    <InputText @bind-Value="address.Postcode" class="form-control" />
                </td>
            </tr>
        </tbody>
    </table>
    
</EditForm>
```
## Listing all Addresses 
This is performed using a table and html <input> elements, but there is no enforcement of data annotations and therefore no data validation.  This could however be added by using html 5.
```html
<table class="table table-bordered">
    <thead>
        <tr class="bg-info">
            <th class="text-center" style="width:100px;">House No</th>
            <th>House Name</th>
            <th>Road Name</th>
            <th>Town</th>
            <th>Postcode</th>
            <th>Actions</th>
        </tr>
    </thead>
    <tbody>
        @foreach (var item in Addresses)
        {
            <tr>
                <td class="text-center">
                    <input @bind="item.HouseNumber" type="number" class="form-control" />
                </td>
                <td>
                    <input @bind="item.HouseName" class="form-control" />
                </td>
                <td>
                    <input @bind="item.RoadName" class="form-control" />
                </td>
                <td>
                    <input @bind="item.PostTown" class="form-control" />
                </td>
                <td>
                    <input @bind="item.Postcode" class="form-control" />
                </td>
                <td style="width:200px;">
                    <input type="button" class="btn btn-success"
                        @onclick="(() => UpdateAddress(item))" value="Update" />
                    
                    <input type="button" class="btn btn-danger"
                        @onclick="(() => DeleteAddress(item.AddressId))" value="Delete"/>
                </td>
            </tr>
        }
    </tbody>
</table>
```
## AddressTable Code
There List<Address> is loaded from the database using the Address Service or the Address Web API.
The local address is used to add a new address.
```c#
@code
{
    public List<Address> Addresses { get; set; }

    private Address address { get; set; } = new();

    //private AddressesController controller;

    protected override void OnInitialized()
    {
        GetAddresses();
    }

    public void AddAddress()
    {
        addressService.CreateAddress(address);
        GetAddresses();
        this.StateHasChanged();
    }

    public void DeleteAddress(int id)
    {
        addressService.RemoveAddress(id);
        GetAddresses();
        this.StateHasChanged();
    }

    public void GetAddresses()
    {
        //  Addresses = controller.GetAddresses();
        Addresses = addressService.GetAddresses();
    }

    public void UpdateAddress(Address newAddress)
    {
        addressService.UpdateAddress(newAddress);
        GetAddresses();
    }
}
```



```